# Atividade individual 2 – Mensageria (Rota Vital)
 
Infraestrutura de Software · ADS · CESAR School · 2026.2
 
Comunicação assíncrona com fila: um **produtor** publica pedidos de guia de transporte do Rota Vital, e um ou mais **consumidores** retiram, processam e só então confirmam (apagam) cada mensagem.
 
## Caminho escolhido
 
**Caminho A – ElasticMQ local**, uma fila que implementa a API do Amazon SQS e roda em Docker, sem conta na AWS. O mesmo código funciona com o SQS real trocando só o endereço (`endpoint_url`) e as credenciais.
 
## Estrutura do repositório
 
```
.
├── README.md
├── consumidor.py     # retira mensagens, gera a guia e só então apaga
├── produtor.py       # publica 20 pedidos válidos e 1 inválido (sem requisicaoId)
└── evidencias/       # prints dos comandos e saídas (01 a 07)
```
 
## Como rodar
 
### Ambiente usado
 
- Pop!_OS 22.04 (x86_64)
- Docker 29.10.1 (usuário no grupo `docker`, sem sudo)
- AWS CLI 2.43.1
- Python 3.10.12 + boto3 1.44.17. O enunciado sugere Python 3.12, mas os scripts só usam o boto3 e funcionaram sem alteração no 3.10.
Instalação do boto3:
 
```bash
python3 -m pip install --user boto3
```
 
### Passo a passo
 
**Terminal 1 – subir a fila (deixar rodando):**
 
```bash
docker run --rm -p 9324:9324 softwaremill/elasticmq-native
```
 
**Terminal 2 – criar a fila com visibility timeout de 15 s:**
 
```bash
export AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x AWS_DEFAULT_REGION=us-east-1 AWS_PAGER=""
 
aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 \
    --endpoint-url http://localhost:9324
 
aws sqs get-queue-attributes --queue-url http://localhost:9324/000000000000/guias \
    --attribute-names VisibilityTimeout --endpoint-url http://localhost:9324
```
 
As credenciais são falsas: o ElasticMQ aceita qualquer valor, mas a CLI exige que existam. O `AWS_PAGER=""` evita que a CLI abra a saída no paginador (`less`).
 
**Um consumidor (Passo 5.1):**
 
```bash
# terminal 2
python3 consumidor.py
# terminal 3
python3 produtor.py
```
 
**Dois consumidores (Passo 5.2):** antes, limpe a fila, porque a mensagem inválida da rodada anterior continua lá:
 
```bash
aws sqs purge-queue --queue-url http://localhost:9324/000000000000/guias \
    --endpoint-url http://localhost:9324
```
 
Depois:
 
```bash
# terminal 2 e terminal 4
python3 consumidor.py
# terminal 3, com os dois consumidores já rodando
python3 produtor.py
```
 
Pare os consumidores com `Ctrl+C`.
 
## Resultados registrados
 
### Um consumidor
 
- As 20 guias (`G-R-001` a `G-R-020`) foram geradas pelo mesmo PID (176677), em ordem.
- A mensagem inválida falhou e voltou à fila a cada 15 s, com `ApproximateReceiveCount` subindo de 1 a 4.
### Dois consumidores
 
| PID | Guias geradas | Total |
|---|---|---|
| 187143 | R-002, 003, 005, 006, 010, 011, 014, 016, 018, 020 | 10 |
| 187260 | R-001, 004, 007, 008, 009, 012, 013, 015, 017, 019 | 10 |
 
| Tentativa da mensagem inválida | Consumidor que recebeu |
|---|---|
| 1 | 187260 |
| 2 | 187260 |
| 3 | 187143 |
| 4 | 187260 |
 
## Respostas
 
### 1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?
 
Porque apagar a mensagem é a forma de o consumidor confirmar para a fila que terminou o trabalho. Enquanto ela não é apagada, a fila considera que o trabalho pode não ter sido feito e, depois do visibility timeout, entrega a mensagem de novo. Assim, se o consumidor travar, cair ou der erro no meio do processamento, o pedido não se perde.
 
Se apagasse antes de processar, qualquer falha depois disso faria o pedido sumir para sempre: a mensagem já teria saído da fila e ninguém geraria aquela guia. No experimento, a mensagem inválida deu erro em `processar`, o `delete_message` não rodou e ela voltou para a fila. Se o delete viesse antes, ela teria sido descartada sem aviso, e o mesmo aconteceria com um pedido válido se o processo caísse no meio.
 
### 2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?
 
As 20 mensagens se dividiram meio a meio (10 para cada PID), de forma intercalada. Os dois consumidores ficam pedindo mensagens ao mesmo tempo, e a fila entrega cada mensagem para um só deles. Cada um processou as suas em ordem crescente, mas a ordem global não foi mantida: R-001 foi para um, R-002 e R-003 para o outro, e assim por diante. Não houve guia duplicada. A mensagem inválida também alternou entre os dois.
 
A documentação do SQS diz que a fila **padrão** faz ordenação de "melhor esforço" (*best-effort ordering*): normalmente as mensagens saem na ordem em que entraram, mas isso não é garantido, e elas podem chegar fora de ordem. Quem precisa de ordem garantida deve usar uma fila **FIFO**, que mantém a ordem dentro de um mesmo grupo de mensagens (`MessageGroupId`), com menor vazão.
 
### 3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?
 
Exige que o consumidor seja **idempotente**: processar a mesma mensagem duas vezes precisa dar o mesmo resultado que processar uma vez. No Rota Vital, isso evita, por exemplo, gerar duas guias para a mesma requisição ou reservar duas vezes a mesma bolsa de sangue. A duplicata pode acontecer se o consumidor processar e cair antes do `delete_message`, ou se o processamento demorar mais que o visibility timeout e outro consumidor pegar a mesma mensagem.
 
Para tornar o consumidor idempotente, eu usaria o `requisicaoId` como chave única da guia:
- antes de gerar a guia, verificar no banco se já existe guia para aquele `requisicaoId`. Se existir, só apagar a mensagem e seguir;
- melhor ainda, deixar o banco garantir isso com uma restrição de unicidade (`UNIQUE`) na coluna `requisicaoId`, ou com uma escrita condicional (no DynamoDB, `attribute_not_exists`). Assim, mesmo dois consumidores ao mesmo tempo não conseguem criar duas guias;
- como o ID da guia é derivado da requisição (`G-` + `requisicaoId`), refazer a operação gera a mesma guia, e não uma nova.
### 4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?
 
Quando um consumidor recebe uma mensagem, ela não sai da fila: fica **invisível** para os outros consumidores durante o visibility timeout (15 s nesta fila). Se o consumidor apagar a mensagem dentro desse prazo, ela some. Se não apagar, ao fim do prazo a fila considera que o processamento falhou e torna a mensagem visível de novo.
 
Foi o que aconteceu com a mensagem sem `requisicaoId`: o `processar` lançou erro, o consumidor não apagou, e depois de 15 s ela foi entregue outra vez, com `ApproximateReceiveCount` subindo (1, 2, 3, 4). Com dois consumidores, ela foi parar ora num, ora no outro, porque quando volta a ficar visível qualquer consumidor pode pegá-la.
 
O problema é que essa mensagem nunca vai dar certo, e sem nada que a pare ela fica voltando para sempre, gastando processamento e poluindo o log. A **DLQ** (*dead-letter queue*, fila de mensagens mortas) serve para isso: define-se um limite de tentativas (`maxReceiveCount`, por exemplo 3) e, quando a mensagem passa desse limite, a fila a move para a DLQ. Ela sai do fluxo principal, mas não se perde: fica guardada para alguém investigar, corrigir e, se for o caso, reenviar.
 
### 5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?
 
**Síncrono:** o sistema do hospital chama o serviço de emissão de guia e fica esperando a resposta. Ele sabe na hora se deu certo e já recebe a guia. Em compensação, fica acoplado ao serviço: se a emissão estiver fora do ar, lenta ou sobrecarregada, a requisição do hospital falha ou trava junto.
 
**Assíncrono (com fila):** o hospital só publica o pedido na fila e segue. A guia é gerada depois, por um consumidor.
 
**O que se ganha:**
- desacoplamento: se o serviço de emissão cair, os pedidos ficam guardados na fila e são processados quando ele voltar, sem perder nenhuma requisição;
- absorção de picos: se muitos hospitais pedirem ao mesmo tempo, a fila segura a demanda e os consumidores processam no ritmo deles;
- escala horizontal: basta subir mais consumidores para dividir o trabalho, como no experimento com dois;
- reentrega automática em caso de falha, e DLQ para os casos que não se resolvem sozinhos.
**O que se perde:**
- resposta imediata: o hospital não recebe a guia na hora e precisa ser avisado depois, ou consultar o status;
- simplicidade: é preciso lidar com mensagens duplicadas (idempotência), fora de ordem e com o monitoramento de mais uma peça da infraestrutura;
- consistência imediata: por um tempo, o pedido existe mas a guia ainda não, e o sistema precisa mostrar esse estado intermediário ("em processamento").
Num contexto de bolsas de sangue, a fila faz sentido para a emissão da guia e das notificações, que podem esperar alguns segundos. Uma consulta que o hospital precisa ver na hora, como a disponibilidade de uma bolsa, continua melhor de forma síncrona.
 
## Evidências
 
Prints na pasta [`evidencias/`](evidencias/):
 
| Arquivo | O que mostra |
|---|---|
| `01-environment.png` | Versões do Docker, AWS CLI, Python e boto3 |
| `02-elasticmq-running.png` | ElasticMQ no ar na porta 9324 |
| `03-queue-created.png` | Fila `guias` criada (`QueueUrl`) |
| `04-queue-attributes.png` | `VisibilityTimeout` de 15 s |
| `05-one-consumer.png` | Produtor enviando 21 mensagens; um consumidor gerando as 20 guias; mensagem inválida voltando com `ApproximateReceiveCount` 1 a 4 |
| `06-queue-purged.png` | Fila limpa antes do teste com dois consumidores |
| `07-two-consumers.png` | Dois consumidores (PIDs diferentes) dividindo as mensagens; inválida alternando entre eles |
 
Vídeo (até 3 min): _adicionar link_
 
## Uso de IA
 
Declaração conforme a PO-CESAR-021.
 
- **Ferramenta:** Claude (Anthropic).
- **Finalidade:** suporte durante a atividade e correção de erros. A IA orientou a instalação do AWS CLI e do boto3 no Pop!_OS, explicou o paginador do AWS CLI (`AWS_PAGER`) e sugeriu limpar a fila (`purge-queue`) antes do teste com dois consumidores. Também ajudou a organizar e redigir este README a partir dos resultados que obtive, incluindo o rascunho das respostas.
- **Como validei:** executei todos os comandos na minha máquina e conferi as saídas (prints em `evidencias/`). Contei a divisão das guias entre os dois PIDs e as tentativas da mensagem inválida a partir dos meus próprios prints. Revisei as respostas comparando com o que observei e com o conteúdo das Aulas 006 e 007.
 