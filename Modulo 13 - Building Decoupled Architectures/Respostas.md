# Módulo 13 – Respostas do Teste de Conhecimento (Knowledge Check)

> ⚠️ **Aviso:** as perguntas e a ordem das alternativas mudam entre turmas/versões. Confira o enunciado exato no seu Canvas antes de marcar. Itens sujeitos a variação estão sinalizados com `[confirme no seu Canvas]`.

---

## Questão 1 – Qual declaração descreve a diferença entre as arquiteturas com acoplamento forte e fraco?

✅ **Os componentes em uma arquitetura com acoplamento forte dependem muito uns dos outros. Em uma arquitetura com acoplamento fraco, os componentes não dependem muito uns dos outros.**

> ⚠️ **Atenção ao erro de tradução no Canvas:** a alternativa correta aparece com um **typo** — o enunciado mostra *"Os componentes em uma arquitetura com acoplamento **fraco** dependem muito uns dos outros…"*, mas o certo (e a intenção do original em inglês) é **acoplamento forte**. É a alternativa que **define** acoplamento forte × fraco. Marque essa.

❌ O acoplamento fraco aumenta a complexidade do scaling. O acoplamento forte reduz a complexidade. (*invertido: o acoplamento **fraco** é justamente o que **facilita** o scaling, porque cada componente escala de forma independente.*)

❌ As arquiteturas com acoplamento forte são mais propensas a falhar do que as arquiteturas com acoplamento fraco. (*afirmação **absoluta demais**: o feedback do Vocareum aponta que **é possível criar arquiteturas resilientes com acoplamento forte**. O acoplamento forte tende a ficar mais difícil de manter conforme cresce e o impacto de uma falha pode ser maior — mas isso **não** torna a frase "sempre mais propensas a falhar" verdadeira.*)

❌ As arquiteturas com acoplamento fraco devem usar serviços gerenciados, ao passo que as arquiteturas com acoplamento forte não têm essa limitação. (*não existe essa "obrigação"; o desacoplamento é um padrão de design, não uma exigência de usar serviço gerenciado.*)

**Por quê:** a diferença essencial está no **grau de dependência entre componentes**. No **acoplamento forte (tight coupling)** os componentes dependem **diretamente** uns dos outros (chamadas síncronas, ponto a ponto). No **acoplamento fraco (loose coupling)** eles se comunicam por **intermediários** (filas como o **Amazon SQS**, tópicos como o **Amazon SNS**, balanceadores), reduzindo a dependência mútua. Por isso a alternativa correta é a que **descreve essa diferença de dependência**. As demais ou invertem conceitos, ou fazem afirmações absolutas (como "sempre mais propensas a falhar"), que o próprio curso refuta — pois **dá para construir sistemas resilientes mesmo com acoplamento forte**.

---

## Questão 2 – Quais declarações descrevem o Amazon Simple Queue Service (Amazon SQS)? (Selecione TRÊS)

✅ **Exige que um consumidor faça uma pesquisa na fila de mensagens.** (*o SQS usa **polling** — o consumidor consulta a fila para puxar as mensagens; é um modelo **pull**.*)

✅ **Armazena e opcionalmente criptografa mensagens até elas serem processadas e excluídas.** (*a fila **retém** a mensagem (com criptografia opcional via SSE) até o consumidor processá-la e **deletá-la** explicitamente.*)

✅ **Permite desassociar e escalar microsserviços, sistemas distribuídos e aplicações sem servidor.** (*caso de uso principal: **desacoplar** produtores e consumidores e escalar de forma independente.*)

❌ É compatível com e-mail e mensagens de texto. (*isso é o **Amazon SNS**, que entrega por e-mail/SMS — não o SQS.*)

❌ Envia notificações por push aos consumidores. (*push (modelo **pub/sub**) é do **SNS**; o SQS é **pull/polling**.*)

❌ É compatível com filas e tópicos padrão. (*o SQS tem filas **Standard** e **FIFO** — **não** tem "tópicos". **Tópicos** são do **SNS**.*)

**Por quê:** o **SQS** é um serviço de **fila de mensagens** (modelo **pull**): o produtor envia mensagens para a fila, elas ficam **armazenadas** (com criptografia opcional) e o consumidor faz **polling** para retirá-las, processando e depois **excluindo**. Isso **desacopla** componentes e permite escalar microsserviços/serverless de forma independente. Entrega por **push**, e-mail, SMS e **tópicos** são características do **SNS**.

---

## Questão 3 – Quais declarações são verdadeiras ao usar uma fila padrão (Standard) do Amazon SQS? (Selecione DUAS)

✅ **Pode ser necessário entregar uma mensagem mais de uma vez.** (*a fila Standard tem entrega **at-least-once** ("pelo menos uma vez"), então **duplicatas** podem ocorrer.*)

✅ **É possível enviar as mensagens em qualquer ordem.** (*a fila Standard faz ordenação de **melhor esforço (best-effort)** — **não garante ordem**.*)

❌ Uma mensagem deve ser processada apenas uma vez. (*isso é **exactly-once** da fila **FIFO**; na Standard há duplicação, então o consumidor precisa ser **idempotente**.*)

❌ É possível atribuir uma prioridade às mensagens. (*o SQS **não** tem priorização de mensagens; para isso usa-se filas separadas.*)

❌ As mensagens devem ser processadas na ordem em que são enviadas. (*garantia de ordem é da fila **FIFO**, não da **Standard**.*)

**Por quê:** a fila **Standard** prioriza **alta vazão (throughput) ilimitada** abrindo mão de **ordem** (best-effort, pode sair fora de ordem) e **unicidade** (at-least-once, pode haver duplicatas). Quem precisa de **ordem exata** e **entrega única (exactly-once)** usa a fila **FIFO** (com vazão menor). Em nenhuma das duas existe **prioridade** de mensagens.

---

## Questão 4 – Uma frota de instâncias EC2 processa vídeos enviados por usuários. Qual função o Amazon SQS pode executar?

✅ **A aplicação coloca mensagens de trabalho em uma fila do SQS. As instâncias do EC2 com capacidade de processamento disponível extraem a próxima mensagem de trabalho da fila.**

❌ Uma fila do SQS recebe mensagens da aplicação e **notifica** todas as instâncias EC2 de que os vídeos estão disponíveis. (*o SQS **não notifica/push** — os consumidores fazem **polling**. "Notificar todas" é comportamento de **SNS**.*)

❌ As instâncias EC2 colocam **arquivos de vídeo** editados na fila e a aplicação os recupera. (*direção invertida e **não se colocam os arquivos de vídeo na fila** — o SQS guarda **mensagens** (limite de 256 KB), não arquivos grandes.*)

❌ A aplicação grava os **arquivos de vídeo** em uma fila do SQS e as instâncias extraem o próximo vídeo. (*mesmo erro: o vídeo em si não vai para a fila; vai uma **mensagem de trabalho** (ex.: referência ao objeto no **S3**).*)

**Por quê:** o padrão correto é **fila de trabalho (work queue)**: a aplicação publica uma **mensagem de tarefa** (tipicamente um **ponteiro** para o vídeo no S3, não o arquivo) na fila; as instâncias EC2 **disponíveis** fazem **polling** e puxam a **próxima tarefa**, processam e excluem a mensagem. Isso **desacopla** a recepção do trabalho do processamento e permite **escalar** a frota conforme a demanda. O SQS armazena **mensagens** (≤ 256 KB) e funciona por **pull**, não por push.

---

## Questão 5 – O que é o Amazon Simple Notification Service (Amazon SNS)?

✅ **Um serviço de mensagens totalmente gerenciado para comunicação de sistema para sistema e de aplicação para pessoa (A2P) que usa padrões de publicação/assinatura (pub/sub).**

❌ Um barramento de eventos sem servidor que permite conectar aplicações usando dados de SaaS e serviços da AWS. (*isso é o **Amazon EventBridge** (event bus), não o SNS.*)

❌ Um serviço de comunicação de marketing de entrada e saída... e-mail, SMS, push ou voz. (*descreve **Amazon Pinpoint** / Amazon Connect (engajamento/marketing), não o SNS.*)

❌ Um serviço de e-mail... que permite enviar e-mails de qualquer aplicação. (*isso é o **Amazon SES** (Simple Email Service).*)

**Por quê:** o **SNS** é um serviço **pub/sub** totalmente gerenciado: um **publicador** envia uma mensagem para um **tópico** e o SNS a entrega a **todos os assinantes** (modelo **push**, fan-out). Atende **A2A** (aplicação-para-aplicação: filas **SQS**, **Lambda**, HTTP/S) e **A2P** (aplicação-para-pessoa: **SMS**, **e-mail**, **push** móvel). As demais alternativas descrevem **EventBridge**, **Pinpoint** e **SES**.

---

## Questão 6 – Quais são alguns casos de uso do Amazon SNS? (Selecione TRÊS)

✅ **Notificar vários sistemas de que a entrada do usuário está pronta para processamento.** (*fan-out **pub/sub**: um tópico avisa **vários** assinantes ao mesmo tempo.*)

✅ **Enviar uma mensagem de texto aos operadores de sistemas quando uma atividade incomum for detectada.** (*entrega **A2P** por **SMS** — alerta clássico.*)

✅ **Enviar uma notificação por push aos aplicativos móveis quando uma nova atualização de software estiver disponível.** (*o SNS faz **mobile push** para apps.*)

❌ Acionar uma **única** função do AWS Lambda quando um objeto é criado em um bucket S3. (*para **uma só** função, o **S3** aciona o **Lambda diretamente**; o SNS serve quando há **fan-out** para vários destinos.*)

❌ Manter a entrada até que possa ser processada na ordem em que foi recebida. (*"reter" e "ordem de chegada" é **fila** — **SQS**, não SNS.*)

❌ Reunir dados de streaming de vários sistemas. (*ingestão de **streaming** é do **Amazon Kinesis**, não do SNS.*)

**Por quê:** o SNS brilha em **distribuição de uma mensagem para muitos destinos (fan-out)** e **notificação push** de pessoas/sistemas: avisar vários sistemas, mandar **SMS** de alerta e enviar **push** a apps móveis. Ele **não retém nem ordena** mensagens (isso é **SQS**), **não ingere streaming** (isso é **Kinesis**) e, para um **único** Lambda a partir do S3, usa-se o gatilho direto do **S3**.

---

## Questão 7 – Quais são alguns recursos do Amazon SNS? (Selecione DUAS)

✅ **Entrega de mensagens a um URL.** (*o SNS entrega a endpoints **HTTP/HTTPS** (um URL).*)

✅ **Entrega de mensagens a uma fila do Amazon SQS.** (*padrão **fan-out** clássico: um tópico SNS publica em uma ou mais filas **SQS**.*)

❌ Fornecer uma ordem estrita de mensagens com tópicos padrão. (*ordem **estrita** é dos tópicos **FIFO**, não dos **padrão (Standard)**, que fazem entrega best-effort.*)

❌ Entrega garantida de mensagens mesmo quando um endpoint não está acessível. (*o SNS faz **retentativas** segundo uma política, mas **não garante** entrega se o endpoint ficar inacessível; para **durabilidade** combina-se SNS com uma fila **SQS**.*)

❌ Recall de mensagens enviadas. (*não existe "desfazer/recall" — uma vez publicada, a mensagem não pode ser retirada.*)

**Por quê:** os destinos (assinantes) de um tópico SNS incluem **HTTP/HTTPS (URLs)**, filas **SQS**, **Lambda**, **SMS**, **e-mail** e **push** móvel — por isso as corretas são entrega a **URL** e a **fila SQS**. **Ordem estrita** só nos tópicos **FIFO**; **entrega garantida** a endpoint offline e **recall** **não** são recursos do SNS.

---

## Questão 8 – Duas funções Lambda diferentes devem processar simultaneamente PDFs enviados ao S3, mas a notificação do S3 permite apenas uma ação. Qual a solução menos complexa?

✅ **Enviar o evento do S3 a um tópico do Amazon SNS que as duas funções do Lambda assinam.**

❌ Enviar o evento do S3 a uma fila do Amazon SQS que ambas as funções do Lambda sondam. (*com **uma fila** compartilhada, cada mensagem é consumida **uma única vez** — só **uma** função processaria cada PDF.*)

❌ Enviar o evento do S3 ao Amazon MQ para distribuição às duas funções. (*o **Amazon MQ** resolveria, mas é **mais complexo** e pesado que o SNS para este caso.*)

❌ Fazer upload de duas cópias de cada PDF usando prefixos diferentes. (*gambiarra: **duplica armazenamento** e a lógica de upload.*)

**Por quê:** a notificação do S3 **dispara só uma ação**, mas é preciso **acionar duas funções ao mesmo tempo**. A solução **fan-out** mais simples é o **SNS**: o S3 publica o evento em **um tópico SNS** e **ambas** as funções Lambda são **assinantes**, recebendo **sua própria cópia** da notificação. É o caminho **menos complexo** e nativamente integrado (S3 → SNS → vários Lambdas). A fila SQS única entregaria a só um consumidor, e o Amazon MQ adiciona infraestrutura desnecessária.

---

## Questão 9 – O que é o Amazon MQ?

✅ **Serviço de broker de mensagens.**

❌ Serviço de monitoramento de aplicações. (*isso é o **Amazon CloudWatch**.*)

❌ Serviço de migração de dados. (*isso é o **AWS DMS** / DataSync.*)

❌ Serviço de intermediador de identidades. (*"identity broker" remete ao **IAM / IAM Identity Center / Cognito**.*)

**Por quê:** o **Amazon MQ** é um **broker de mensagens gerenciado** para **Apache ActiveMQ** e **RabbitMQ**. É a escolha ao **migrar** um sistema de mensageria existente que já usa **protocolos/padrões abertos** (JMS, AMQP, MQTT, STOMP, OpenWire), mantendo compatibilidade sem reescrever a aplicação. Para arquiteturas **novas** na AWS, o padrão é **SQS** (filas) e **SNS** (pub/sub).

---

## Questão 10 – Qual é um caso de uso comum do Amazon MQ?

✅ **Utilizar uma aplicação on-premises existente que usa o Apache ActiveMQ para se comunicar entre microsserviços.**

❌ Fazer upload de um site estático independente na AWS. (*isso é **S3** (static website hosting) + **CloudFront**.*)

❌ Conectar uma VPC a uma rede on-premises. (*isso é **VPN Site-to-Site** / **Direct Connect**, conectividade de rede.*)

❌ Desacoplar componentes em uma **nova** aplicação **nativa da nuvem**. (*para projetos **novos**, o recomendado é **SQS/SNS**; o Amazon MQ é voltado a **migrar** sistemas existentes.*)

**Por quê:** o **Amazon MQ** existe principalmente para **migração**: quando uma aplicação (muitas vezes **on-premises**) já usa um broker de **padrões abertos** como **Apache ActiveMQ** ou **RabbitMQ** (JMS, AMQP, MQTT, STOMP), o Amazon MQ a leva para a nuvem **sem reescrever** o código de mensageria. Para aplicações **novas e nativas da nuvem**, a AWS recomenda **SQS** e **SNS**.

---

## Gabarito rápido

| # | Resposta |
|---|----------|
| 1 | Componentes com acoplamento **forte** dependem muito uns dos outros; com acoplamento **fraco**, não (alternativa da **definição** — cuidado com o typo "fraco/forte" no Canvas). |
| 2 | Exige polling do consumidor • Armazena/criptografa até processar e excluir • Desacopla e escala microsserviços/serverless. |
| 3 | Pode entregar a mesma mensagem mais de uma vez (at-least-once) • Mensagens podem chegar em qualquer ordem (sem garantia de ordem). |
| 4 | A aplicação coloca **mensagens de trabalho** na fila; as instâncias EC2 disponíveis extraem a próxima tarefa por polling. |
| 5 | Serviço de mensagens gerenciado, A2A e A2P, baseado em **publicação/assinatura (pub/sub)**. |
| 6 | Notificar vários sistemas (fan-out) • Enviar SMS de alerta a operadores • Push para apps móveis. |
| 7 | Entrega a um **URL (HTTP/HTTPS)** • Entrega a uma fila **SQS**. |
| 8 | Enviar o evento do S3 a um **tópico SNS** que as duas funções Lambda assinam (fan-out). |
| 9 | Serviço de **broker de mensagens** (gerenciado, ActiveMQ/RabbitMQ). |
| 10 | Migrar uma aplicação on-premises existente que já usa **Apache ActiveMQ**. |
