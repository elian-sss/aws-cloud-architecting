# Módulo 13 – Building Decoupled Architectures – Laboratório Guiado: Criando Arquiteturas Desacopladas com Amazon SQS e Amazon SNS

---

## Objetivo

Ao concluir este laboratório você será capaz de:

- Criar uma fila **Amazon SQS Standard** pelo Console da AWS.
- Criar um tópico **Amazon SNS Standard**.
- Inscrever (subscribe) a fila SQS no tópico SNS para receber mensagens automaticamente.
- Publicar uma mensagem no tópico SNS e verificar que ela chegou na fila SQS.
- Consumir (poll) mensagens da fila SQS pelo Console.
- Entender o conceito de arquitetura desacoplada (loosely coupled) e por que ela é mais resiliente do que uma arquitetura fortemente acoplada (tightly coupled).

---

## Visão Geral / Arquitetura

```
Produtor (você, via Console)
        |
        | Publica mensagem
        v
  [Tópico SNS: MeuTopico]
        |
        | Entrega automática (subscription)
        v
  [Fila SQS: MinhaFila]
        |
        | Poll / consumo
        v
  Consumidor (você, via Console)
```

**Por que desacoplar?**

Em uma arquitetura **fortemente acoplada**, o produtor chama diretamente o consumidor. Se o consumidor estiver fora do ar, a mensagem se perde e o produtor falha. Em uma arquitetura **desacoplada**:

- O **SNS** (pub/sub) distribui a mensagem para todos os assinantes ao mesmo tempo (fan-out).
- A **SQS** (fila) armazena a mensagem duramente até o consumidor estar disponível para processá-la.
- Os componentes não precisam estar disponíveis ao mesmo tempo — maior resiliência e escalabilidade.

**Serviços utilizados neste laboratório:**

| Serviço | Papel |
|---|---|
| Amazon SQS | Fila de mensagens — armazena e entrega mensagens ao consumidor |
| Amazon SNS | Serviço de notificação pub/sub — distribui mensagens para múltiplos assinantes |

---

## Iniciar o Laboratório (Start Lab)

> Siga estes passos toda vez que começar uma sessão no AWS Academy.

1. Acesse o portal do **AWS Academy** (canvas.instructure.com) e faça login com seu e-mail institucional.
2. No painel, clique no curso **AWS Academy Cloud Architecting**.
3. No menu lateral esquerdo, clique em **Módulos** (Modules).
4. Localize o **Módulo 13 – Building Decoupled Architectures** e clique em **Laboratório Guiado** (Guided Lab).
5. A página do lab abre no ambiente **Vocareum**. Localize o botão verde **Start Lab** no canto superior esquerdo e clique nele.
6. Aguarde. O indicador ao lado de **AWS** (bolinha) ficará **vermelho** enquanto o ambiente é provisionado. Quando ficar **verde**, o lab está pronto (pode demorar de 1 a 3 minutos).
7. Clique na bolinha **verde** ao lado de "AWS" para abrir o **AWS Management Console** em uma nova aba do navegador.
8. Verifique a **região** no canto superior direito do Console. O AWS Academy geralmente usa **us-east-1 (N. Virginia)**. Confirme a região antes de criar qualquer recurso — todos os recursos do lab devem estar na mesma região.

> **Atenção:** Não clique em "End Lab" enquanto estiver trabalhando. O temporizador no topo da página Vocareum indica quanto tempo de sessão ainda resta.

---

## Tarefa 1 — Criar a Fila SQS Standard

Nesta tarefa você vai criar a fila que receberá as mensagens enviadas pelo tópico SNS.

### Passo 1 — Abrir o serviço Amazon SQS

1. No Console da AWS, clique na caixa de pesquisa no topo (ou pressione `Alt+S`).
2. Digite `SQS` e clique em **Simple Queue Service** nos resultados.
3. Você está na página inicial do Amazon SQS.

### Passo 2 — Criar a fila

1. Clique no botão laranja **Create queue** (Criar fila) no canto superior direito da tela.

### Passo 3 — Escolher o tipo de fila

Na seção **Details**:

1. Em **Type**, selecione **Standard** (é a opção padrão — ela oferece throughput máximo, entrega de melhor esforço e pelo menos uma vez).
   - *Não selecione FIFO agora. FIFO garante ordem e entrega exatamente uma vez, mas não é necessária neste lab.*
2. Em **Name**, digite exatamente:
   ```
   MinhaFila
   ```
   > Você pode usar outro nome, mas anote-o pois vai precisar depois.

### Passo 4 — Configurações (manter os valores padrão)

Role a página para baixo. Você verá a seção **Configuration**. Deixe todos os valores padrão:

| Campo | Valor padrão | Significado |
|---|---|---|
| Visibility timeout | 30 segundos | Tempo que a mensagem fica oculta para outros consumidores após ser recebida |
| Message retention period | 4 dias | Por quanto tempo a fila guarda mensagens não processadas |
| Delivery delay | 0 segundos | Atraso antes de tornar a mensagem disponível |
| Maximum message size | 256 KB | Tamanho máximo de cada mensagem |
| Receive message wait time | 0 segundos | Short polling (0 = sem espera); 1-20 segundos = long polling |

### Passo 5 — Access policy (política de acesso)

Role até a seção **Access policy**. Deixe a opção **Basic** selecionada e mantenha as configurações padrão (somente o proprietário pode enviar e receber mensagens).

> Mais tarde, quando inscrever a fila no SNS, a AWS adicionará automaticamente as permissões necessárias para o SNS enviar mensagens para esta fila.

### Passo 6 — Criar a fila

1. Role até o final da página.
2. Clique no botão laranja **Create queue**.
3. Aguarde alguns segundos. A AWS redirecionará para a página de **detalhes da fila**.

### Passo 7 — Anotar o ARN da fila

Na página de detalhes da fila **MinhaFila**:

1. Na seção **Details**, localize o campo **ARN** (Amazon Resource Name).
2. O ARN terá o formato:
   ```
   arn:aws:sqs:us-east-1:XXXXXXXXXXXX:MinhaFila
   ```
3. Clique no ícone de cópia ao lado do ARN e cole em um bloco de notas. Você vai precisar desse ARN na Tarefa 3.

> Fila criada com sucesso! Agora vamos criar o tópico SNS.

---

## Tarefa 2 — Criar o Tópico SNS Standard

Nesta tarefa você vai criar o tópico que distribui mensagens para os assinantes (no nosso caso, a fila SQS).

### Passo 1 — Abrir o serviço Amazon SNS

1. No Console da AWS, clique na caixa de pesquisa no topo.
2. Digite `SNS` e clique em **Simple Notification Service** nos resultados.
3. Você está na página inicial do Amazon SNS.

### Passo 2 — Iniciar a criação do tópico

1. No menu lateral esquerdo, clique em **Topics** (Tópicos).
2. Clique no botão laranja **Create topic** (Criar tópico).

### Passo 3 — Escolher o tipo de tópico

Na seção **Details**:

1. Em **Type**, selecione **Standard**.
   - *Standard* permite enviar para múltiplos protocolos (e-mail, HTTP, SQS, Lambda) sem garantia de ordem.
   - *FIFO* só suporta SQS FIFO como destino e mantém ordem estrita — não é necessário aqui.
2. Em **Name**, digite:
   ```
   MeuTopico
   ```

### Passo 4 — Configurações adicionais (opcional)

- **Display name**: campo opcional. Se você planeja enviar e-mails via SNS, este é o nome que aparece no remetente. Pode deixar em branco.
- **Encryption**: deixe desabilitado para o lab.
- **Access policy**: deixe a opção **Basic** selecionada (somente o proprietário pode publicar).
- **Delivery retry policy** e **Delivery status logging**: deixe os padrões.
- **Tags**: opcional, pule por enquanto.

### Passo 5 — Criar o tópico

1. Role até o final da página.
2. Clique no botão laranja **Create topic**.
3. A AWS redireciona para a página de detalhes de **MeuTopico**.

### Passo 6 — Anotar o ARN do tópico

Na página de detalhes do tópico **MeuTopico**:

1. Na seção **Details**, localize o campo **ARN**.
2. O ARN terá o formato:
   ```
   arn:aws:sns:us-east-1:XXXXXXXXXXXX:MeuTopico
   ```
3. Copie e cole em seu bloco de notas ao lado do ARN da fila SQS.

> Tópico criado! Agora vamos conectar os dois serviços.

---

## Tarefa 3 — Inscrever a Fila SQS no Tópico SNS (Subscription)

Nesta tarefa você vai criar a **assinatura (subscription)**: quando uma mensagem for publicada em **MeuTopico**, o SNS entregará automaticamente uma cópia para **MinhaFila**.

> **Dica de caminho mais simples:** Você pode criar a subscription a partir do console do **SQS** (Tarefa 3A) OU a partir do console do **SNS** (Tarefa 3B). O método 3A é mais prático pois a AWS configura as permissões automaticamente. Use o 3A.

### Método 3A — Via Console do SQS (recomendado para iniciantes)

1. No Console da AWS, navegue de volta ao **Amazon SQS**.
2. Na lista de filas, clique no nome **MinhaFila** para abrir a página de detalhes.
3. No canto superior direito da página de detalhes, clique no menu suspenso **Actions** (Ações) — ou no botão **Subscribe to Amazon SNS topic** se aparecer diretamente.
4. Clique em **Subscribe to Amazon SNS topic**.
5. Na janela que abrir (**Subscribe to Amazon SNS topic**):
   - Em **Specify an Amazon SNS topic available for this queue**, clique no campo de busca. Se o tópico **MeuTopico** aparecer na lista suspensa, selecione-o.
   - Se não aparecer, clique em **Enter Amazon SNS topic ARN** e cole o ARN que você copiou na Tarefa 2.
6. Clique em **Save** (Salvar).
7. Aguarde a confirmação. Uma mensagem de sucesso aparecerá no topo da tela.

**O que aconteceu nos bastidores:**
- A AWS criou automaticamente uma **Subscription** com protocolo "Amazon SQS" apontando para **MinhaFila**.
- A AWS também atualizou a **Access policy** da fila para permitir que o SNS envie mensagens para ela (permissão `sqs:SendMessage` concedida ao serviço SNS).

### Verificar a subscription criada

1. Navegue para o console do **Amazon SNS** → **Topics** → clique em **MeuTopico**.
2. Role até a seção **Subscriptions**.
3. Você verá uma linha com:
   - **Protocol:** Amazon SQS
   - **Endpoint:** ARN da sua fila (arn:aws:sqs:...:MinhaFila)
   - **Status:** Confirmed
4. Status "Confirmed" significa que a subscription foi automaticamente confirmada (por se tratar da mesma conta da AWS).

> Excelente! Os dois serviços estão conectados. Vamos publicar uma mensagem.

---

## Tarefa 4 — Publicar uma Mensagem no Tópico SNS

Agora você vai simular um produtor publicando uma mensagem no tópico. O SNS vai entregar essa mensagem automaticamente para a fila SQS.

### Passo 1 — Abrir o tópico

1. No Console, vá para **Amazon SNS** → **Topics**.
2. Clique em **MeuTopico**.

### Passo 2 — Publicar a mensagem

1. No canto superior direito da página de detalhes do tópico, clique no botão laranja **Publish message** (Publicar mensagem).

### Passo 3 — Preencher os campos da mensagem

Na página **Publish message to topic**:

**Seção Message details (Detalhes da mensagem):**

| Campo | Valor a inserir |
|---|---|
| Subject (Assunto) — opcional | `Teste de mensagem desacoplada` |
| Message structure | Deixe em **Identical payload for all delivery protocols** (mesmo conteúdo para todos os protocolos) |

**Seção Message body (Corpo da mensagem):**

1. No campo **Message body to send to the endpoint**, digite:
   ```
   Olá! Esta é minha primeira mensagem publicada via Amazon SNS para uma fila SQS. Arquitetura desacoplada funcionando!
   ```

**Seção Message attributes (Atributos — opcional):**
- Deixe em branco para este lab.

### Passo 4 — Publicar

1. Role até o final da página.
2. Clique no botão laranja **Publish message**.
3. Uma mensagem de confirmação verde aparecerá:
   ```
   Message published successfully to MeuTopico
   ```

> A mensagem foi enviada para o tópico SNS, que a entregou automaticamente para a fila SQS **MinhaFila**. Agora vamos recuperar essa mensagem.

---

## Tarefa 5 — Consumir (Poll) Mensagens da Fila SQS

Nesta tarefa você vai "puxar" (poll) a mensagem da fila e inspecionar o conteúdo que chegou do SNS.

### Passo 1 — Abrir a fila

1. No Console da AWS, navegue para **Amazon SQS**.
2. Na lista de filas, clique em **MinhaFila**.

### Passo 2 — Verificar o contador de mensagens

Na seção **Details** da página da fila, observe:

| Campo | Valor esperado |
|---|---|
| Messages available | 1 (a mensagem que você publicou) |
| Messages in flight | 0 |
| Messages delayed | 0 |

> Se estiver 0 em "Messages available", aguarde 10 a 20 segundos e recarregue a página (F5). Pode haver um pequeno atraso de propagação.

### Passo 3 — Abrir a ferramenta Send and receive messages

1. No canto superior direito da página de detalhes da fila, clique no botão laranja **Send and receive messages** (Enviar e receber mensagens).
2. Uma nova página abre com duas seções: **Send a message** (acima) e **Receive messages** (abaixo).

### Passo 4 — Fazer o poll das mensagens

1. Role até a seção **Receive messages** (Receber mensagens).
2. Clique no botão **Poll for messages** (Sondar mensagens).
3. Aguarde alguns segundos. A tabela abaixo do botão será preenchida com as mensagens disponíveis na fila.
4. Você verá uma linha aparecer na tabela com as colunas:
   - **ID:** identificador único da mensagem
   - **Sent:** data e hora de envio
   - **Size:** tamanho da mensagem em bytes
   - **Receive count:** quantas vezes a mensagem foi recebida (deve ser 1)

### Passo 5 — Inspecionar o conteúdo da mensagem

1. Clique na linha da mensagem (ou clique em **More details** / **Ver detalhes** que aparece ao passar o mouse).
2. Uma janela lateral ou modal abre com os detalhes completos. O **Body** (Corpo) da mensagem será um JSON gerado automaticamente pelo SNS, no seguinte formato:

```json
{
  "Type" : "Notification",
  "MessageId" : "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "TopicArn" : "arn:aws:sns:us-east-1:XXXXXXXXXXXX:MeuTopico",
  "Subject" : "Teste de mensagem desacoplada",
  "Message" : "Olá! Esta é minha primeira mensagem publicada via Amazon SNS para uma fila SQS. Arquitetura desacoplada funcionando!",
  "Timestamp" : "2026-06-13T00:00:00.000Z",
  "SignatureVersion" : "1",
  "Signature" : "EXAMPLE...",
  "SigningCertURL" : "https://sns.us-east-1.amazonaws.com/...",
  "UnsubscribeURL" : "https://sns.us-east-1.amazonaws.com/?Action=Unsubscribe&..."
}
```

> Observe que o campo `"Message"` contém exatamente o texto que você digitou na Tarefa 4. O SNS encapsulou a mensagem em um envelope JSON antes de entregar para a fila.

### Passo 6 — Fechar o modal

1. Clique em **Close** (Fechar) para fechar a janela de detalhes.

### Passo 7 (Opcional) — Enviar uma mensagem diretamente pela fila SQS

Você também pode testar enviando uma mensagem diretamente pela fila (sem passar pelo SNS):

1. Ainda na página **Send and receive messages**, role até a seção **Send a message**.
2. No campo **Message body**, digite:
   ```
   Mensagem enviada diretamente para a fila SQS, sem passar pelo SNS.
   ```
3. Em **Delivery delay**, deixe `0`.
4. Clique em **Send message**.
5. Uma confirmação aparecerá: "Message sent successfully".
6. Na seção **Receive messages**, clique novamente em **Poll for messages** para visualizar esta nova mensagem.

> Perceba a diferença: mensagens enviadas diretamente chegam com um Body simples (apenas o texto). Mensagens vindas via SNS chegam encapsuladas no JSON de notificação.

---

## Tarefa 6 (Opcional Avançado) — Publicar uma Segunda Mensagem e Observar o Fan-Out

Este passo opcional demonstra o poder do padrão fan-out do SNS.

### Criar uma segunda fila

1. Vá para **Amazon SQS** e crie uma nova fila chamada `MinhaFila2` (repita a Tarefa 1).
2. Inscreva **MinhaFila2** também em **MeuTopico** (repita a Tarefa 3).
3. Volte para **Amazon SNS** → **MeuTopico** → **Publish message** e publique mais uma mensagem.
4. Acesse **MinhaFila** e faça poll: a mensagem chegou.
5. Acesse **MinhaFila2** e faça poll: a **mesma** mensagem também chegou.

> Isso demonstra o **fan-out**: uma única publicação no SNS entrega cópias para todos os assinantes simultaneamente, sem que o produtor precise saber quantos consumidores existem.

---

## Encerrar o Laboratório (End Lab)

> Sempre encerre o lab corretamente para liberar os recursos e evitar cobranças desnecessárias na conta de laboratório.

1. Volte para a aba do **Vocareum** (a aba com o lab, não o Console da AWS).
2. Clique no botão vermelho **End Lab** no canto superior esquerdo ou superior direito da página.
3. Uma caixa de diálogo de confirmação aparecerá perguntando se você tem certeza que deseja encerrar o lab.
4. Clique em **Yes** (Sim) para confirmar.
5. Aguarde. O indicador ao lado de "AWS" voltará para **vermelho** e depois ficará **cinza**, confirmando que o ambiente foi encerrado.
6. Todos os recursos criados (filas, tópico, subscription) serão automaticamente destruídos ao fim da sessão.

> **Importante:** Se você não clicar em End Lab, a sessão expira automaticamente quando o temporizador chegar a zero. Seus recursos também serão destruídos nesse caso.

---

## Resumo

Neste laboratório você realizou as seguintes etapas:

1. **Iniciou o ambiente** AWS Academy Learner Lab via Vocareum e acessou o Console da AWS.
2. **Criou uma fila SQS Standard** (`MinhaFila`) com configurações padrão para armazenar mensagens de forma durável.
3. **Criou um tópico SNS Standard** (`MeuTopico`) para distribuir mensagens no modelo publish/subscribe.
4. **Criou uma subscription** vinculando a fila SQS ao tópico SNS (protocolo Amazon SQS), com confirmação automática e permissões configuradas automaticamente.
5. **Publicou uma mensagem** no tópico SNS e verificou que ela foi entregue automaticamente à fila SQS.
6. **Consumiu mensagens** da fila SQS usando a ferramenta "Poll for messages" do Console e inspecionou o envelope JSON gerado pelo SNS.

**Conceitos-chave revisados:**

- **Desacoplamento:** Produtor e consumidor não se comunicam diretamente — a mensagem é armazenada na fila até ser processada.
- **SNS (pub/sub):** Distribui mensagens para múltiplos assinantes simultaneamente (fan-out).
- **SQS (fila):** Garante durabilidade e processamento assíncrono das mensagens.
- **Visibility timeout:** Impede que dois consumidores processem a mesma mensagem ao mesmo tempo.
- **Subscription confirmada:** Em contas da mesma AWS, a confirmação é automática; entre contas diferentes, exige confirmação manual.

---

## Solução de Problemas

### O botão "Start Lab" não responde ou carrega por muito tempo

- Aguarde até 5 minutos. O ambiente pode demorar na primeira inicialização.
- Tente recarregar a página do Vocareum (F5) e clique em Start Lab novamente.
- Se o problema persistir, entre em contato com o professor ou abra um ticket no portal AWS Academy.

### A bolinha ao lado de "AWS" não fica verde

- Aguarde mais tempo (até 3 minutos).
- Se após 5 minutos ainda estiver vermelha, clique em "End Lab" e tente reiniciar.

### Não consigo ver a subscription na fila ou no tópico

- Verifique se está na **mesma região** em ambos os consoles (SQS e SNS). Mude para a mesma região se necessário.
- Confirme que o ARN copiado não tem espaços extras.

### "Messages available" aparece como 0 após publicar no SNS

- Aguarde 15 a 30 segundos e recarregue a página da fila (F5).
- Verifique se a subscription está com status "Confirmed" no console do SNS.
- Verifique se a Access policy da fila SQS contém a permissão `sqs:SendMessage` para o SNS. Para verificar: na página de detalhes da fila → aba **Access policy**.

### Poll for messages não retorna nenhuma mensagem

- Clique no botão **Poll for messages** mais de uma vez.
- Verifique se o **Visibility timeout** da mensagem expirou. Se a mensagem já foi recebida antes e o processador não a deletou, ela voltará a ficar disponível após o timeout (padrão: 30 segundos).
- Certifique-se de que ninguém mais está recebendo mensagens da mesma fila ao mesmo tempo.

### Erro "Access Denied" ao tentar publicar no SNS ou acessar SQS

- O ambiente Learner Lab tem permissões pré-configuradas. Se aparecer "Access Denied", pode ser que a permissão específica não esteja habilitada no lab. Anote o erro e consulte o professor.
- Nunca tente criar usuários IAM adicionais ou alterar políticas de conta no Learner Lab.

### Diferença entre Standard e FIFO que pode confundir

| Característica | Standard | FIFO |
|---|---|---|
| Ordem | Best-effort (não garantida) | Garantida (first-in, first-out) |
| Throughput | Ilimitado | 3.000 mensagens/s com batching |
| Entrega | Pelo menos uma vez (pode duplicar) | Exatamente uma vez |
| Uso típico | Processamento em larga escala | Pedidos, transações financeiras |
