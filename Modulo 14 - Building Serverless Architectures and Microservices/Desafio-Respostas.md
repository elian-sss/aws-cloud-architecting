# Módulo 14 – Respostas do Challenge Lab: Arquitetura Serverless da Cafeteria

> **Nota:** As perguntas do challenge lab variam ligeiramente entre turmas e versões do curso.  
> As respostas abaixo cobrem as perguntas mais frequentes reportadas por estudantes do AWS Academy Cloud Architecting (v2.x / v3.x).  
> **Confirme sempre no seu Canvas** qual a versão exata das perguntas apresentadas a você.

---

## Pergunta 1

**"Por que o arquivo `salesAnalysisReportDataExtractor.zip` tem uma pasta chamada `package`?"**

### Resposta

O arquivo ZIP contém uma **pasta `package/`** porque a função Lambda usa bibliotecas Python de terceiros que **não estão incluídas no ambiente de execução padrão do AWS Lambda**.

No caso desta função, a biblioteca **`PyMySQL`** (usada para conectar ao banco de dados MySQL/RDS) não faz parte do runtime Python padrão do Lambda. Para que a função funcione sem precisar de uma Lambda Layer separada, o pacote PyMySQL é empacotado diretamente junto com o código da função dentro da pasta `package/`.

Quando você faz o upload do ZIP, o Lambda consegue importar o módulo `pymysql` a partir dessa pasta, mesmo sem instalação adicional.

**Justificativa técnica:** O AWS Lambda executa funções Python em um ambiente Linux mínimo. Apenas bibliotecas da biblioteca padrão do Python (ex.: `json`, `os`, `datetime`, `boto3`) estão disponíveis por padrão. Qualquer outra dependência deve ser empacotada junto com o código ou incluída em uma Lambda Layer.

> **Confirme no seu Canvas** se a pergunta pede especificamente sobre `pymysql` ou sobre outra biblioteca.

---

## Pergunta 2

**"Por que a função `salesAnalysisReportDataExtractor` foi configurada para ser executada dentro de uma VPC?"**

### Resposta

A função `salesAnalysisReportDataExtractor` precisa ser executada **dentro da VPC** porque o banco de dados Amazon RDS (MySQL) que contém os dados de vendas da cafeteria **não está acessível publicamente pela internet**.

O RDS foi implantado em **sub-redes privadas** da VPC, sem um IP público e com um security group que bloqueia conexões externas. Para que a função Lambda consiga se conectar ao banco na porta 3306 (MySQL), ela precisa estar na mesma rede privada — por isso é configurada com as sub-redes privadas e o security group `LambdaSG`.

**Justificativa:** Esta é uma prática recomendada de segurança ("defense in depth"): bancos de dados com dados sensíveis devem ficar em sub-redes privadas, acessíveis apenas por recursos autorizados dentro da mesma VPC.

> **Confirme no seu Canvas** se a pergunta menciona especificamente sub-redes privadas ou simplesmente "por que a Lambda está na VPC".

---

## Pergunta 3

**"O `topicARN` poderia ser armazenado como um parâmetro do AWS Systems Manager (SSM Parameter Store) em vez de uma variável de ambiente (assumindo que o código pudesse ser atualizado)?"**

### Resposta

**Sim**, o ARN do tópico SNS poderia ser armazenado no **AWS Systems Manager Parameter Store** em vez de uma variável de ambiente Lambda.

**Como funcionaria:**
- O ARN seria salvo como um parâmetro no SSM (ex.: `/cafe/salesReport/topicARN`).
- O código da função usaria o SDK da AWS (`boto3.client('ssm').get_parameter(...)`) para buscar o valor em tempo de execução.

**Vantagens do SSM Parameter Store:**
1. **Centralização:** Um único local para gerenciar configurações de múltiplas funções e aplicações.
2. **Auditoria:** O SSM registra quem leu/alterou o parâmetro (via CloudTrail).
3. **Criptografia:** Parâmetros do tipo `SecureString` são criptografados com AWS KMS, ideal para senhas e segredos.
4. **Atualização sem redeploy:** Alterar o valor no SSM não exige republicar a função Lambda.

**Desvantagem em comparação com variáveis de ambiente:**
- Adiciona latência (a função precisa fazer uma chamada de API ao SSM a cada execução).
- Requer que o papel IAM da função tenha permissão `ssm:GetParameter`.

**Conclusão:** Para um ARN de tópico SNS simples, variáveis de ambiente são suficientes. Para configurações sensíveis (senhas, tokens), o SSM Parameter Store (com SecureString) é mais seguro.

> **Confirme no seu Canvas** se a resposta esperada é "Sim" simples ou se pedem a justificativa completa.

---

## Pergunta 4

**"Você receberá a mensagem do e-mail de relatório se NÃO confirmar a assinatura do tópico SNS?"**

### Resposta

**Não.** Se a assinatura de e-mail no tópico SNS não for confirmada, **nenhuma mensagem será entregue** ao endereço cadastrado.

**Por quê:** O Amazon SNS utiliza um mecanismo de **"double opt-in"** (confirmação dupla) para assinaturas de e-mail. Quando você cria uma assinatura com o protocolo Email, o SNS envia uma mensagem de confirmação para o endereço cadastrado. O status da assinatura permanece como **"Pending Confirmation"** até que você clique no link de confirmação.

O SNS **não entrega mensagens de publicação** para assinaturas com status "Pending Confirmation". Apenas assinaturas com status **"Confirmed"** recebem as mensagens publicadas no tópico.

**Como corrigir:** Verifique a caixa de entrada (e a pasta de spam) pelo e-mail com assunto `"AWS Notification - Subscription Confirmation"` e clique em `"Confirm subscription"`.

> **Confirme no seu Canvas** se a questão apresenta alternativas de múltipla escolha.

---

## Pergunta 5

**"Frank diz que não recebeu o relatório de e-mail nos últimos dias. O que você poderia fazer para investigar e solucionar o problema?"**

### Resposta

Esta é uma pergunta de troubleshooting aberta. As etapas de investigação recomendadas são:

**1. Verificar os logs do CloudWatch:**
- Acesse CloudWatch > Log Groups > `/aws/lambda/salesAnalysisReport`
- Abra o log stream mais recente e verifique se a função foi invocada nos dias em questão
- Procure por erros (`ERROR`, `Exception`, `Task timed out`)

**2. Verificar o status da regra do EventBridge:**
- Acesse Amazon EventBridge > Rules > `dailySalesReportRule`
- Confirme se a regra está **Enabled** (habilitada)
- Verifique se o horário da expressão cron está correto (fuso UTC)

**3. Verificar o status da assinatura SNS:**
- Acesse SNS > Topics > `SalesReportTopic` > Subscriptions
- Confirme se a assinatura do e-mail de Frank está com status **"Confirmed"** (e não "Pending Confirmation")

**4. Verificar a caixa de spam do e-mail:**
- E-mails automáticos da AWS frequentemente são filtrados como spam

**5. Verificar se a função Lambda `salesAnalysisReportDataExtractor` consegue acessar o RDS:**
- Nos logs do CloudWatch da função DataExtractor, verifique se há erros de conexão
- Confirme que o Security Group `DatabaseSG` ainda tem a regra de entrada para `LambdaSG`

**6. Testar manualmente:**
- Execute a função `salesAnalysisReport` com um evento de teste vazio (`{}`) e observe o resultado

> **Confirme no seu Canvas** se a questão pede uma lista ou uma resposta dissertativa.

---

## Pergunta 6

**"Qual serviço AWS é responsável por acionar (trigger) automaticamente a função `salesAnalysisReport` todos os dias?"**

### Resposta

**Amazon EventBridge** (anteriormente chamado de Amazon CloudWatch Events).

O EventBridge permite criar regras de agendamento baseadas em **expressões cron** ou **expressões de taxa** (ex.: `rate(1 day)`). Quando o horário agendado chega, o EventBridge invoca automaticamente a função Lambda configurada como destino.

**Expressão cron usada no lab:**
```
cron(0 8 * * ? *)
```
Isso significa: executar todos os dias às 08:00 UTC.

**Justificativa:** O EventBridge é o serviço de orquestração de eventos serverless da AWS. Ele não cobra por regras inativas e elimina a necessidade de servidores de agendamento.

> **Confirme no seu Canvas** se a resposta esperada é "EventBridge" ou "CloudWatch Events" (nomes equivalentes, mas versões do lab mais antigas podem usar CloudWatch Events).

---

## Pergunta 7

**"O que aconteceria se a função `salesAnalysisReportDataExtractor` fosse configurada com um timeout de apenas 3 segundos?"**

### Resposta

A função provavelmente **falharia com erro de timeout** (`Task timed out after 3.00 seconds`).

A função `salesAnalysisReportDataExtractor` precisa:
1. Estabelecer uma conexão TCP com o banco de dados RDS (dentro da VPC)
2. Autenticar no MySQL
3. Executar a consulta SQL
4. Retornar os resultados

Mesmo em condições normais, cada uma dessas etapas leva dezenas a centenas de milissegundos. Com um banco que contém dados reais e uma consulta de agregação, o tempo total facilmente ultrapassa 3 segundos.

**Configuração recomendada para o lab:** 30 segundos — tempo suficiente para cobrir latências de rede da VPC e tempo de processamento do banco.

> **Confirme no seu Canvas** se a questão apresenta cenários específicos com alternativas.

---

## Pergunta 8

**"Por que foi necessário criar um Security Group separado (`LambdaSG`) para a função Lambda, em vez de usar o mesmo Security Group do banco de dados (`DatabaseSG`)?"**

### Resposta

Criar um Security Group separado para a Lambda segue o **princípio de menor privilégio** e as boas práticas de segurança na AWS:

1. **Separação de responsabilidades:** `LambdaSG` define as regras de rede DA Lambda. `DatabaseSG` define quem pode ACESSAR o banco. São preocupações distintas.

2. **Controle granular:** Ao usar `LambdaSG` como *source* na regra de entrada do `DatabaseSG`, você garante que APENAS recursos com `LambdaSG` podem se conectar ao RDS na porta 3306. Se futuramente outras Lambdas forem criadas, você controla individualmente quais delas acessam o banco.

3. **Evitar loops:** Um recurso dentro do `DatabaseSG` não deve se auto-referenciar como fonte de tráfego de entrada sem uma análise cuidadosa — isso pode criar configurações confusas.

4. **Auditoria e clareza:** Ter `LambdaSG` como identity da Lambda facilita entender, de uma olhada nas regras do `DatabaseSG`, quem tem acesso ao banco.

> **Confirme no seu Canvas** se a questão é de múltipla escolha ou dissertativa.

---

## Resumo das Respostas Rápidas

| # | Pergunta (síntese) | Resposta curta |
|---|-------------------|---------------|
| 1 | Por que tem a pasta `package/` no ZIP? | Para incluir bibliotecas de terceiros (ex.: PyMySQL) não disponíveis no runtime padrão do Lambda |
| 2 | Por que a Lambda está dentro da VPC? | Para acessar o RDS que está em sub-redes privadas sem IP público |
| 3 | O `topicARN` poderia estar no SSM Parameter Store? | Sim, com vantagens de centralização, auditoria e criptografia |
| 4 | Recebe e-mail sem confirmar a assinatura SNS? | Não — status "Pending Confirmation" bloqueia entrega |
| 5 | Frank não recebeu o e-mail — como investigar? | CloudWatch Logs, status EventBridge, status assinatura SNS, teste manual |
| 6 | Qual serviço aciona a Lambda diariamente? | Amazon EventBridge (expressão cron) |
| 7 | O que acontece com timeout de 3 segundos? | A função falha com erro de timeout |
| 8 | Por que criar `LambdaSG` separado? | Menor privilégio, separação de responsabilidades, controle granular de acesso |

---

*Documento de estudo criado para o AWS Academy Cloud Architecting – Módulo 14 Challenge Lab.*  
*Sempre confirme as perguntas e respostas exatas no seu ambiente Canvas/AWS Academy.*
