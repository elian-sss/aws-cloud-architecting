# Módulo 13 – Respostas: Building Decoupled Architectures

> **Como usar este arquivo:**
> - As respostas do **laboratório** são baseadas nas tarefas práticas que você executou.
> - As respostas do **Knowledge Check** são baseadas nos conceitos cobrados pelo módulo 13 do AWS Academy Cloud Architecting (versão 3.x). As questões do seu Canvas podem ter enunciados ligeiramente diferentes ou estar em ordem diferente. Sempre confirme no Canvas antes de submeter.
> - Questões marcadas com ⚠️ **"confirme no seu Canvas"** têm variações conhecidas entre turmas.

---

## Perguntas do Laboratório

As perguntas a seguir são as que costumam aparecer ao longo das tarefas do laboratório guiado (nas caixas "Question" ou ao final do lab).

---

### Pergunta L1 — Por que foi necessário criar a fila SQS *antes* de criar a subscription no SNS?

**Resposta:** O SNS precisa do ARN da fila para configurar a entrega de mensagens. Ao criar a subscription, o SNS valida se o endpoint (a fila) existe e, no caso de protocolo Amazon SQS dentro da mesma conta, confirma a subscription automaticamente. Se a fila não existisse, não haveria ARN para informar ao SNS e a subscription não poderia ser criada.

**Justificativa:** A subscription é a "ligação" entre o tópico e o destino. O destino (fila) precisa existir antes para que a ligação possa ser estabelecida e as permissões de `sqs:SendMessage` possam ser aplicadas na Access policy da fila.

---

### Pergunta L2 — O que acontece com uma mensagem publicada no SNS se a fila SQS estiver temporariamente indisponível?

**Resposta:** O SNS tentará entregar a mensagem de acordo com sua **política de retentativas** (retry policy). Para o protocolo SQS, o SNS tentará entregar novamente em intervalos progressivos. Se o SNS não conseguir entregar após esgotar as tentativas, a mensagem poderá ser enviada para uma **Dead-Letter Queue (DLQ) do SNS**, se configurada. No contexto do Amazon SQS em si, a fila é um serviço gerenciado de alta disponibilidade e raramente fica indisponível — o desacoplamento garante justamente que as mensagens não se percam mesmo que o consumidor esteja fora do ar, pois ficam armazenadas na fila.

**Justificativa:** Um dos principais benefícios do desacoplamento com SQS é a durabilidade — mensagens permanecem na fila por até 14 dias (padrão: 4 dias) mesmo que não sejam processadas imediatamente.

---

### Pergunta L3 — Qual é a diferença entre o corpo da mensagem recebida quando você publica diretamente na fila SQS versus quando publica via tópico SNS?

**Resposta:**
- **Publicação direta na fila SQS:** O corpo da mensagem é exatamente o texto que você digitou (ex.: `"Mensagem de teste"`).
- **Publicação via tópico SNS:** O corpo da mensagem é um **JSON envelope** gerado pelo SNS contendo metadados: `Type`, `MessageId`, `TopicArn`, `Subject`, `Message` (seu texto original), `Timestamp`, `Signature`, `SigningCertURL` e `UnsubscribeURL`.

**Justificativa:** O SNS empacota a mensagem em um envelope JSON para permitir que o consumidor saiba a origem da mensagem, valide a assinatura e, se necessário, cancele a subscription.

---

### Pergunta L4 — O que é o "Visibility Timeout" e por que ele é importante?

**Resposta:** O **Visibility Timeout** é o período durante o qual uma mensagem recebida por um consumidor fica oculta para outros consumidores. O padrão é **30 segundos**, com máximo de **12 horas**.

**Por que é importante:** Sem esse mecanismo, dois consumidores poderiam receber e processar a mesma mensagem simultaneamente, causando processamento duplicado. Com o Visibility Timeout:
1. Consumidor A recebe a mensagem — ela fica oculta por 30 segundos.
2. Consumidor A processa e deleta a mensagem antes dos 30 segundos — sucesso.
3. Se Consumidor A falhar e não deletar, após 30 segundos a mensagem volta a ficar visível e pode ser processada por Consumidor B.

---

### Pergunta L5 — Qual é o protocolo selecionado ao inscrever a fila SQS no tópico SNS? Por que não foi usado e-mail?

**Resposta:** O protocolo selecionado foi **Amazon SQS**. Não foi usado e-mail porque o objetivo é comunicação **sistema-a-sistema** (machine-to-machine), onde a mensagem precisa ser armazenada e processada por uma aplicação de forma programática. O protocolo de e-mail é voltado para comunicação **pessoa-para-aplicação (A2P)** — notificações para humanos lerem —, enquanto a fila SQS permite processamento assíncrono e automático por aplicações.

---

## Knowledge Check do Módulo 13

> ⚠️ **Confirme as questões no seu Canvas.** Os enunciados abaixo são os mais frequentemente reportados para o módulo 13 do AWS Academy Cloud Architecting (versão 3.x / SAAC03). A ordem e o número de questões podem variar por turma.

---

### Questão KC-1

**Enunciado:** Uma empresa tem uma arquitetura em que o serviço A chama diretamente o serviço B de forma síncrona. Se o Serviço B ficar indisponível, o Serviço A também falha. Qual mudança arquitetural resolve esse problema?

**Resposta correta:** Adicionar uma fila **Amazon SQS** entre os dois serviços, de modo que o Serviço A publique mensagens na fila e o Serviço B as consuma de forma assíncrona.

**Justificativa:** Essa mudança transforma uma arquitetura **fortemente acoplada** (tightly coupled) em uma **fracamente acoplada** (loosely coupled). O Serviço A continua funcionando mesmo que o Serviço B esteja indisponível, pois as mensagens são armazenadas duramente na fila SQS até que o Serviço B se recupere. Isso aumenta a resiliência e a disponibilidade geral do sistema.

---

### Questão KC-2

**Enunciado:** Uma empresa precisa que uma mesma mensagem seja entregue simultaneamente para múltiplos consumidores (por exemplo, um sistema de inventário, um sistema de e-mail e um sistema de analytics). Qual serviço AWS deve ser usado para implementar esse padrão?

**Resposta correta:** **Amazon SNS** (Simple Notification Service).

**Justificativa:** O Amazon SNS utiliza o modelo **publish/subscribe (pub/sub)** com suporte a múltiplos assinantes (subscribers). Quando uma mensagem é publicada em um tópico SNS, ela é entregue simultaneamente para todos os assinantes inscritos. Isso implementa o padrão **fan-out**: um produtor, múltiplos consumidores, sem que o produtor precise conhecer ou gerenciar cada destinatário individualmente.

---

### Questão KC-3

**Enunciado:** Qual das seguintes afirmações descreve corretamente o Amazon SQS?

**Resposta correta:** Amazon SQS é um serviço de filas de mensagens totalmente gerenciado que permite desacoplar e dimensionar microsserviços, sistemas distribuídos e aplicações serverless.

**Justificativa:** O SQS é um serviço **fully managed** (sem servidores para gerenciar), que armazena mensagens em filas de forma durável. Ele decouples os componentes de um sistema — o produtor envia para a fila e o consumidor lê da fila de forma assíncrona, no seu próprio ritmo.

> ⚠️ Confirme no seu Canvas. Alternativas incorretas típicas: "SQS envia e-mails", "SQS é igual ao SNS", "SQS entrega para múltiplos consumidores simultaneamente" (isso é SNS, não SQS padrão).

---

### Questão KC-4

**Enunciado:** Uma empresa deseja migrar uma aplicação on-premises que usa **Apache ActiveMQ** como broker de mensagens para a AWS, com o mínimo de alterações no código da aplicação. Qual serviço AWS deve ser usado?

**Resposta correta:** **Amazon MQ**.

**Justificativa:** O Amazon MQ é um serviço gerenciado de broker de mensagens compatível com **Apache ActiveMQ** e **RabbitMQ**. Ele permite migrar aplicações existentes que usam protocolos de mensageria padrão do setor (AMQP, MQTT, OpenWire, STOMP) sem precisar reescrever o código para usar APIs nativas da AWS como SQS ou SNS. Se a aplicação já usa ActiveMQ, Amazon MQ é a escolha de menor esforço de migração.

---

### Questão KC-5

**Enunciado:** Qual é a diferença fundamental entre uma fila SQS **Standard** e uma fila SQS **FIFO**?

**Resposta correta:** Uma fila **Standard** oferece throughput praticamente ilimitado, entrega pelo menos uma vez (pode haver duplicatas) e ordem de melhor esforço (não garantida). Uma fila **FIFO** garante que as mensagens sejam processadas **exatamente uma vez** e na **ordem exata em que foram enviadas**, porém com throughput limitado (até 3.000 mensagens por segundo com batching).

**Justificativa:**

| Característica | Standard | FIFO |
|---|---|---|
| Ordem de entrega | Best-effort (não garantida) | Garantida (First-In-First-Out) |
| Entrega | Pelo menos uma vez (possível duplicata) | Exatamente uma vez |
| Throughput | Ilimitado | 300/s simples; 3.000/s com batching |
| Caso de uso típico | Processamento de logs, tarefas paralelas | Pedidos de e-commerce, transações financeiras |

> ⚠️ Confirme no seu Canvas. Esta questão pode pedir para identificar qual fila é adequada para um cenário específico.

---

### Questão KC-6

**Enunciado:** Uma aplicação está processando mensagens de uma fila SQS. Às vezes, certas mensagens causam erros no processamento e são recebidas repetidamente sem nunca serem deletadas. Qual recurso do SQS pode ser usado para isolar essas mensagens problemáticas?

**Resposta correta:** **Dead-Letter Queue (DLQ)** — Fila de Mensagens Mortas.

**Justificativa:** A Dead-Letter Queue (DLQ) é uma fila SQS separada configurada para receber mensagens que não conseguem ser processadas com sucesso após um número máximo de tentativas (**maxReceiveCount**). Por exemplo, se `maxReceiveCount = 5`, uma mensagem recebida 5 vezes sem ser deletada é automaticamente movida para a DLQ. Isso evita que uma mensagem "envenenada" (poison message) bloqueie o processamento das demais e permite que a equipe de engenharia investigue o problema sem perder a mensagem.

---

### Questão KC-7

**Enunciado:** Uma empresa tem um bucket S3. Quando um novo objeto é carregado no bucket, ela precisa disparar automaticamente uma função Lambda E também salvar uma notificação em uma fila SQS. Qual é a melhor forma de implementar isso?

**Resposta correta:** Configurar o bucket S3 para enviar eventos para um **tópico SNS**, e inscrever tanto a função **Lambda** quanto a fila **SQS** no tópico SNS (padrão **fan-out**).

**Justificativa:** O S3 suporta notificações de eventos diretas para SNS, SQS ou Lambda. Para acionar múltiplos destinos com um único evento, o padrão ideal é usar o SNS como intermediário (fan-out): o S3 publica o evento no tópico SNS, e o SNS entrega uma cópia simultaneamente para a Lambda e para a fila SQS. Isso evita a necessidade de configurar múltiplas notificações de evento no S3 ou criar dependências entre os consumidores.

---

### Questão KC-8

**Enunciado:** Qual das seguintes opções descreve o modelo de comunicação do Amazon SNS?

**Resposta correta:** **Publish/Subscribe (pub/sub)** — o produtor publica mensagens em um tópico e os assinantes recebem automaticamente as mensagens do tópico ao qual estão inscritos.

**Justificativa:** No modelo pub/sub do SNS:
- **Publisher (produtor):** envia mensagens para um **tópico** sem saber quem são os assinantes.
- **Topic (tópico):** repositório central que recebe e distribui as mensagens.
- **Subscriber (assinante):** qualquer endpoint inscrito no tópico (SQS, Lambda, HTTP/HTTPS, e-mail, SMS, mobile push).
Essa separação entre produtor e consumidor é o que caracteriza o desacoplamento.

---

### Questão KC-9 ⚠️ Confirme no seu Canvas

**Enunciado:** Uma empresa precisa enviar notificações SMS e e-mail para clientes quando uma transação é concluída. Qual serviço AWS é mais adequado?

**Resposta correta:** **Amazon SNS**.

**Justificativa:** O Amazon SNS suporta entrega direta para os protocolos de **e-mail** (Email/Email-JSON) e **SMS** (mensagens de texto para celulares) além de suportar comunicação sistema-a-sistema. É o serviço projetado para comunicação **application-to-person (A2P)** e **system-to-system** com múltiplos protocolos. O SQS, por outro lado, é exclusivamente para comunicação sistema-a-sistema e não entrega mensagens para e-mail ou SMS nativamente.

---

### Questão KC-10 ⚠️ Confirme no seu Canvas

**Enunciado:** Qual é o período padrão de retenção de mensagens em uma fila Amazon SQS, e qual é o período máximo?

**Resposta correta:** O padrão é **4 dias**. O máximo é **14 dias**. O mínimo é **1 minuto**.

**Justificativa:** O Message Retention Period define por quanto tempo o SQS mantém uma mensagem na fila antes de descartá-la automaticamente, independentemente de ter sido processada ou não. Configurar um período longo é útil quando os consumidores podem ficar offline por longos períodos; um período curto é adequado quando mensagens antigas perdem a validade rapidamente.

---

### Questão KC-11 ⚠️ Confirme no seu Canvas

**Enunciado:** O que é o "Visibility Timeout" (tempo limite de visibilidade) em uma fila SQS?

**Resposta correta:** É o período de tempo durante o qual uma mensagem, após ser recebida por um consumidor, fica **oculta** para outros consumidores. Se o consumidor que recebeu a mensagem não a deletar antes do Visibility Timeout expirar, ela se torna visível novamente na fila para ser recebida por outro consumidor. O padrão é **30 segundos** e o máximo é **12 horas**.

**Justificativa:** O Visibility Timeout previne o processamento duplicado em cenários com múltiplos consumidores. Ele não é o mesmo que deletar a mensagem — a mensagem só é removida permanentemente da fila quando o consumidor chama explicitamente a ação `DeleteMessage`.

---

### Questão KC-12 ⚠️ Confirme no seu Canvas

**Enunciado:** Qual serviço AWS é mais adequado para migrar uma aplicação que usa RabbitMQ on-premises para a nuvem, mantendo compatibilidade com o protocolo AMQP?

**Resposta correta:** **Amazon MQ**.

**Justificativa:** O Amazon MQ gerencia brokers **Apache ActiveMQ** e **RabbitMQ** na nuvem, mantendo compatibilidade total com protocolos padrão do setor como **AMQP, MQTT, OpenWire, STOMP**. Isso permite migrar aplicações legadas sem reescrever o código de mensageria. Diferente do SQS e SNS, que exigem uso de APIs proprietárias da AWS, o Amazon MQ é para lift-and-shift de sistemas com brokers existentes.

---

## Resumo dos Conceitos Mais Cobrados no Módulo 13

| Conceito | Serviço | Ponto Chave |
|---|---|---|
| Fila de mensagens assíncronas | Amazon SQS | Desacopla produtor e consumidor; durabilidade; Standard vs FIFO |
| Publish/Subscribe | Amazon SNS | Fan-out para múltiplos assinantes; múltiplos protocolos |
| Migração de broker legado | Amazon MQ | ActiveMQ / RabbitMQ; protocolos padrão AMQP, MQTT |
| Mensagens problemáticas | SQS Dead-Letter Queue | Isola mensagens não processáveis após N tentativas |
| Evitar duplicação | SQS Visibility Timeout | Oculta mensagem enquanto é processada |
| Durabilidade | SQS Message Retention | Padrão 4 dias; máximo 14 dias |
| Fan-out com S3 | SNS + SQS + Lambda | S3 → SNS → múltiplos destinos simultaneamente |
| Acoplamento | Tightly vs Loosely Coupled | Tight: falha em cascata. Loose: componentes independentes |
