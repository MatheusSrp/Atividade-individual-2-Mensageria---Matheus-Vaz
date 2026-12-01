# Atividade Individual 2 — Mensageria (Amazon SQS / ElasticMQ)

**Disciplina:** Infraestrutura de Software — ADS (CESAR School 2026.2)  
**Estudante:** Matheus Do Nascimento Gomes Vaz  
**Vídeo de demonstração:** https://youtu.be/XqsrAPLi3GA

---

## Caminho Escolhido e Arquitetura

Foi escolhido o **Caminho A (Local)** utilizando o **ElasticMQ** em container Docker para emular localmente a API do Amazon SQS, integrado a scripts em Python 3 com a biblioteca `boto3`. A aplicação simula a emissão assíncrona de guias de transporte hospitalar do sistema **Rota Vital**.

### Estrutura da Pasta

    Mensageria/
    ├── consumidor.py
    ├── produtor.py
    ├── README.md
    └── evidencias/
        ├── 01-criacao-fila.png
        ├── 02-um-consumidor.png
        └── 03-dois-consumidores.png

---

## Como Executar

### Pré-requisitos
- Docker Desktop em execução
- Python 3.12+ com `boto3` instalado (`pip install boto3`)

### Passo a passo

1. **Subir o servidor ElasticMQ (Terminal 1):**

    docker run --rm -p 9324:9324 softwaremill/elasticmq-native

2. **Criar a fila `guias` com `VisibilityTimeout` de 15 segundos (Terminal 2):**

    python -c "import boto3; sqs = boto3.client('sqs', endpoint_url='http://localhost:9324', region_name='us-east-1', aws_access_key_id='x', aws_secret_access_key='x'); print(sqs.create_queue(QueueName='guias', Attributes={'VisibilityTimeout': '15'}))"

3. **Executar um ou dois consumidores simultâneos:**
   Abra um ou dois terminais na pasta `Mensageria` e execute:

    python .\consumidor.py

4. **Publicar as mensagens com o produtor (em outro terminal):**

    python .\produtor.py

---

## Evidências

- **Criação da fila (`01-criacao-fila.png`):** retorno `HTTPStatusCode: 200` com a `QueueUrl` da fila `guias` configurada com `VisibilityTimeout=15`.
- **Um consumidor e reentrega (`02-um-consumidor.png`):** consumidor (`PID: 11328`) processando as 20 guias (`G-R-001` a `G-R-020`) e reprocessando a mensagem inválida a cada 15 segundos com `ApproximateReceiveCount` incrementando.
- **Dois consumidores (`03-dois-consumidores.png`):** processos paralelos (`PID: 19816` e `PID: 14084`) dividindo o consumo do lote e alternando as tentativas sobre a mensagem inválida.

---

## Respostas às Perguntas

### 1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?
O consumidor só executa `delete_message` ao final do bloco `try` para confirmar que a guia foi efetivamente gerada sem falhas. Se apagasse a mensagem assim que a recebesse e ocorresse um erro de validação, queda de rede ou travamento do processo no meio do caminho, a mensagem seria perdida definitivamente da fila e aquela requisição de transporte nunca seria atendida.

### 2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?
Nos testes realizados com dois processos ativos (`PID 19816` e `PID 14084`), as 20 mensagens válidas foram distribuídas entre ambos em paralelo (um consumidor processou majoritariamente as requisições pares e o outro as ímpares mais a última), e **a ordem sequencial não foi mantida**. Segundo a documentação do Amazon SQS, filas padrão (*Standard Queues*) oferecem ordenação de melhor esforço (*best-effort ordering*), procurando preservar a sequência de envio, mas sem garantia estrita devido à arquitetura distribuída e ao consumo concorrente (para ordem estrita, seria necessário usar uma fila FIFO).

### 3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?
A garantia de entrega pelo menos uma vez (*at-least-once delivery*) exige que o consumidor seja **idempotente**, ou seja, capaz de processar a mesma mensagem múltiplas vezes sem gerar efeitos colaterais duplicados (como emitir duas guias para o mesmo paciente). Para tornar o consumidor do Rota Vital idempotente, eu registraria o `requisicaoId` (ex.: `R-001`) em um banco de dados com restrição de chave única (ou cache persistente) antes ou durante a emissão da guia; caso a mesma mensagem chegasse novamente, o consumidor verificaria que aquele `requisicaoId` já foi processado e apenas confirmaria o `delete_message` sem gerar nova guia.

### 4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?
Quando um consumidor lê uma mensagem da fila, o *visibility timeout* (configurado em 15 segundos) torna essa mensagem temporariamente invisível para outros consumidores enquanto ela está sendo processada. Na mensagem sem `requisicaoId`, a função `processar` lançou um `ValueError` antes de chegar ao `delete_message`; assim, após 15 segundos sem confirmação de exclusão, o ElasticMQ devolveu a mensagem para a fila e incrementou o contador `ApproximateReceiveCount` (`1`, `2`, `3`...), fazendo com que ela ficasse em loop infinito de reentrega. Uma **DLQ (Dead-Letter Queue / Fila de Mensagens Mortas)** serve justamente para interromper esse ciclo: após atingir um limite máximo de tentativas falhas (`maxReceiveCount`, por exemplo, 3 vezes), a mensagem problemática é movida automaticamente para uma fila separada para análise posterior, evitando desperdício de processamento e bloqueio lógico.

### 5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?
Na chamada **síncrona** (ex.: requisição HTTP direta), o sistema do hospital envia o pedido e fica bloqueado aguardando o serviço de guias processar e responder; se o serviço estiver lento ou fora do ar, o hospital recebe erro na hora. Na abordagem **assíncrona com fila**, o hospital apenas publica o pedido na fila e recebe confirmação imediata de recebimento, enquanto os consumidores processam em segundo plano.
- **O que se ganha:** desacoplamento entre produtor e consumidor, maior tolerância a falhas (mensagens ficam retidas na fila se os consumidores caírem), absorção de picos de demanda e facilidade para escalar horizontalmente adicionando mais consumidores.
- **O que se perde:** a resposta imediata da guia pronta na mesma requisição (exigindo consulta posterior de status ou notificação/webhook) e maior complexidade operacional para lidar com eventual consistência, duplicidade de mensagens e monitoramento de DLQ.

---

## Uso de IA (PO-CESAR-021)

- **Ferramenta utilizada:** Google Gemini.
- **Finalidade:** Apoio na compreensão do enunciado da atividade, adaptação dos comandos de criação da fila via Python/`boto3` para o ambiente Windows PowerShell, revisão do código fornecido (identificação de erro de digitação na chave `requisicaoId`) e estruturação do `README.md`.
- **Como foi validado:** Todos os comandos e scripts foram executados localmente no Windows com Docker Desktop (`softwaremill/elasticmq-native`) e Python, validando na prática a criação da fila, o consumo individual, a divisão de carga entre dois processos (`PIDs` distintos) e a reentrega após o *visibility timeout* de 15 segundos, conforme registrado na pasta `evidencias/` e no vídeo de demonstração.