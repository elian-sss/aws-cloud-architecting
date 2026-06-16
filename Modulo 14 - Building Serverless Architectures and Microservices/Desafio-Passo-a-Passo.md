# Módulo 14 – Challenge Lab (Desafio): Arquitetura Serverless da Cafeteria

> **Versão:** AWS Academy Cloud Architecting v3.x  
> **Duração estimada:** 90–120 minutos  
> **Nível:** Iniciante orientado (clica a clica)

---

## Objetivo e Cenário

A cafeteria quer automatizar relatórios de vendas diários. Hoje os dados de vendas ficam em um banco de dados Amazon RDS (MySQL) dentro de uma VPC. O desafio é construir uma arquitetura **totalmente serverless** que:

1. Extrai os dados de vendas do banco RDS por meio de uma função Lambda (`salesAnalysisReportDataExtractor`) implantada dentro da VPC.
2. Gera e envia o relatório por e-mail usando outra função Lambda (`salesAnalysisReport`) que aciona o Amazon SNS.
3. Agenda a execução diária automática via Amazon EventBridge.

**Diagrama simplificado:**

```
EventBridge (cron diário)
        |
        v
Lambda: salesAnalysisReport
        |
        +---> Lambda: salesAnalysisReportDataExtractor (VPC + RDS)
        |
        +---> SNS Topic: SalesReportTopic ---> E-mail
```

**Serviços usados:** AWS Lambda, Amazon RDS (MySQL já provisionado), Amazon VPC, Amazon SNS, Amazon EventBridge, Amazon CloudWatch Logs.

**Papel IAM usado:** `LabRole` (já existente no Learner Lab — NÃO crie um novo papel IAM).

---

## Parte 0 – Iniciar o Lab no AWS Academy (Vocareum)

1. Acesse **https://awsacademy.instructure.com** e faça login.
2. No menu lateral, clique em **Courses** e depois no seu curso de **Cloud Architecting**.
3. Clique em **Modules** no menu superior, depois em **Module 14**.
4. Localize o **Challenge Lab: Implementing a Serverless Architecture for the Café** e clique em **Launch Activity**.
5. Na tela Vocareum, clique no botão verde **Start Lab**.
   - Aguarde a bolinha do lado de **AWS** ficar **verde** (pode levar 2–5 minutos).
6. Clique na bolinha verde (ou em **AWS**) para abrir o Console AWS em uma nova aba.
7. Verifique a **região** no canto superior direito. O lab normalmente usa **us-east-1 (N. Virginia)**. Mantenha essa região durante todo o lab.
8. Anote o tempo restante exibido no painel Vocareum para não perder o progresso.

---

## Parte 1 – Baixar os Pacotes de Código-Fonte

> O lab fornece dois arquivos ZIP com o código Python das funções Lambda.  
> Eles geralmente ficam disponíveis como links na página de instruções do lab (dentro do Vocareum) OU em um bucket S3 pré-criado.

### Passo 1.1 – Localizar e baixar os ZIPs

1. Na tela de instruções do lab (painel Vocareum), procure pelos links de download ou pelo nome do bucket S3.
2. Se os arquivos estiverem em um bucket S3:
   - No Console AWS, clique em **Services** > **S3**.
   - Encontre o bucket cujo nome contenha algo como `cafe-` ou `lab-resources`.
   - Clique no bucket, navegue até a pasta de código e baixe os dois arquivos:
     - `salesAnalysisReportDataExtractor.zip`
     - `salesAnalysisReport.zip`
3. Se os links estiverem diretamente nas instruções, clique nos dois links e salve os arquivos no seu computador.

### Passo 1.2 – Examinar o conteúdo (opcional, mas recomendado)

Descompacte cada ZIP localmente para ver o código. Você encontrará:

- **salesAnalysisReportDataExtractor.zip**
  - `salesAnalysisReportDataExtractor.py` — função que conecta ao RDS e retorna dados de vendas
  - `package/` — bibliotecas Python necessárias (ex.: `pymysql`)

- **salesAnalysisReport.zip**
  - `salesAnalysisReport.py` — função que formata o relatório e publica no SNS

> Você NÃO precisa modificar o código; apenas fazer o upload como está para o Lambda.

---

## Parte 2 – Criar o Security Group para a Função Lambda

A função `salesAnalysisReportDataExtractor` roda **dentro da VPC** para acessar o RDS. Ela precisa de um Security Group próprio.

### Passo 2.1 – Criar o Security Group LambdaSG

1. No Console AWS, clique em **Services** > **EC2**.
2. No painel esquerdo, clique em **Security Groups** (dentro de "Network & Security").
3. Clique no botão laranja **Create security group**.
4. Preencha os campos:
   | Campo | Valor |
   |-------|-------|
   | Security group name | `LambdaSG` |
   | Description | `Security group para a funcao Lambda DataExtractor` |
   | VPC | Selecione **Lab VPC** (ou a VPC do lab, que pode ter outro nome — procure a que não é "default") |
5. Na seção **Inbound rules**: NÃO adicione nenhuma regra (Lambda não precisa receber tráfego).
6. Na seção **Outbound rules**: verifique se já existe a regra padrão:
   - Type: `All traffic`, Destination: `0.0.0.0/0`
   - Se não existir, clique em **Add rule** e adicione.
7. Clique em **Create security group**.
8. Anote o **Security group ID** (formato `sg-xxxxxxxxxxxxxxxxx`) — você vai precisar logo.

### Passo 2.2 – Atualizar o Security Group do Banco de Dados (DatabaseSG)

Agora permita que a Lambda acesse o RDS adicionando uma regra de entrada no SecurityGroup do banco.

1. Ainda na lista de Security Groups, localize o security group chamado **DatabaseSG** (ou similar — procure o que está associado ao RDS).
2. Clique no nome **DatabaseSG** para abrir os detalhes.
3. Clique na aba **Inbound rules** e depois em **Edit inbound rules**.
4. Clique em **Add rule** e preencha:
   | Campo | Valor |
   |-------|-------|
   | Type | `MYSQL/Aurora` |
   | Protocol | TCP (preenchido automaticamente) |
   | Port range | 3306 (preenchido automaticamente) |
   | Source | Selecione **Custom** e no campo de pesquisa digite `LambdaSG` — selecione o security group criado no passo anterior |
5. Clique em **Save rules**.

---

## Parte 3 – Criar a Função Lambda `salesAnalysisReportDataExtractor`

Esta função extrai dados de vendas do RDS MySQL e roda dentro da VPC.

### Passo 3.1 – Criar a função

1. No Console AWS, clique em **Services** > **Lambda**.
2. Clique em **Create function**.
3. Selecione **Author from scratch**.
4. Preencha as configurações básicas:
   | Campo | Valor |
   |-------|-------|
   | Function name | `salesAnalysisReportDataExtractor` |
   | Runtime | **Python 3.9** (ou Python 3.8 se 3.9 não aparecer) |
   | Architecture | x86_64 |
5. Em **Permissions**, expanda **Change default execution role**:
   - Selecione **Use an existing role**
   - No campo **Existing role**, selecione **LabRole**
6. Clique em **Create function**.

### Passo 3.2 – Fazer upload do código

1. Na página da função, clique na aba **Code**.
2. No painel **Code source**, clique em **Upload from** > **.zip file**.
3. Clique em **Upload**, selecione o arquivo `salesAnalysisReportDataExtractor.zip` do seu computador e clique em **Save**.
4. Aguarde o upload terminar.

### Passo 3.3 – Configurar o Handler

1. Role a página até a seção **Runtime settings** e clique em **Edit**.
2. No campo **Handler**, verifique se está `salesAnalysisReportDataExtractor.lambda_handler`.
3. Clique em **Save**.

### Passo 3.4 – Configurar memória e timeout

1. Clique na aba **Configuration** > **General configuration** > **Edit**.
2. Ajuste os valores:
   | Campo | Valor |
   |-------|-------|
   | Memory | `128 MB` |
   | Timeout | `0 min 30 sec` |
3. Clique em **Save**.

### Passo 3.5 – Configurar a VPC (para acesso ao RDS)

1. Ainda na aba **Configuration**, clique em **VPC** no painel esquerdo.
2. Clique em **Edit**.
3. Configure:
   | Campo | Valor |
   |-------|-------|
   | VPC | **Lab VPC** (selecione a mesma VPC do RDS) |
   | Subnets | Selecione **pelo menos duas** sub-redes **privadas** (Private Subnet 1, Private Subnet 2) |
   | Security groups | Selecione **LambdaSG** (criado na Parte 2) |
4. Clique em **Save**.
   - Aguarde a mensagem "Successfully updated your function's VPC settings".

> **Atenção:** A configuração de VPC pode levar 1–2 minutos para ser aplicada.

### Passo 3.6 – Configurar variáveis de ambiente

A função precisa saber o endpoint e as credenciais do banco. Verifique nas instruções do lab se há variáveis de ambiente específicas a configurar. Geralmente são:

1. Aba **Configuration** > **Environment variables** > **Edit** > **Add environment variable**:
   | Key | Value (consulte as instruções do lab) |
   |-----|--------------------------------------|
   | `dbUrl` | Endpoint do RDS (ex.: `cafe-db.xxxxxxxxx.us-east-1.rds.amazonaws.com`) |
   | `dbName` | `cafe_db` (ou o nome informado no lab) |
   | `dbUser` | `admin` (ou conforme o lab) |
   | `dbPassword` | Senha fornecida pelo lab |
2. Clique em **Save**.

---

## Parte 4 – Criar a Função Lambda `salesAnalysisReport`

Esta função chama a DataExtractor, formata o relatório e publica no SNS.

### Passo 4.1 – Criar a função

1. No Console, clique em **Lambda** > **Create function**.
2. Selecione **Author from scratch**.
3. Configure:
   | Campo | Valor |
   |-------|-------|
   | Function name | `salesAnalysisReport` |
   | Runtime | **Python 3.9** |
   | Architecture | x86_64 |
4. Em **Permissions** > **Change default execution role**:
   - **Use an existing role** > **LabRole**
5. Clique em **Create function**.

### Passo 4.2 – Fazer upload do código

1. Aba **Code** > **Upload from** > **.zip file**.
2. Selecione `salesAnalysisReport.zip` e clique em **Save**.

### Passo 4.3 – Configurar Handler, memória e timeout

1. **Runtime settings** > **Edit**: confirme `salesAnalysisReport.lambda_handler`.
2. Aba **Configuration** > **General configuration** > **Edit**:
   - Memory: `128 MB`
   - Timeout: `0 min 30 sec`
3. Clique em **Save**.

> Esta função **NÃO** precisa de configuração de VPC (ela chama a outra Lambda via AWS SDK e o SNS diretamente pela internet da AWS).

---

## Parte 5 – Criar o Tópico SNS e a Assinatura de E-mail

### Passo 5.1 – Criar o tópico SNS

1. No Console AWS, clique em **Services** > **Simple Notification Service (SNS)**.
2. No painel esquerdo, clique em **Topics**.
3. Clique em **Create topic**.
4. Configure:
   | Campo | Valor |
   |-------|-------|
   | Type | **Standard** |
   | Name | `SalesReportTopic` |
   | Display name | `Sales Report Topic` |
5. Deixe as demais configurações padrão e clique em **Create topic**.
6. Na página do tópico criado, copie o campo **ARN** — algo como:
   ```
   arn:aws:sns:us-east-1:123456789012:SalesReportTopic
   ```
   Salve esse valor; você vai usá-lo logo.

### Passo 5.2 – Adicionar o ARN como variável de ambiente na função salesAnalysisReport

1. Volte para o serviço **Lambda** e abra a função `salesAnalysisReport`.
2. Aba **Configuration** > **Environment variables** > **Edit** > **Add environment variable**:
   | Key | Value |
   |-----|-------|
   | `topicARN` | Cole o ARN do SNS copiado no passo anterior |
3. Clique em **Save**.

### Passo 5.3 – Criar assinatura de e-mail no tópico

1. Volte ao serviço **SNS** > **Topics** > clique em `SalesReportTopic`.
2. Clique em **Create subscription**.
3. Configure:
   | Campo | Valor |
   |-------|-------|
   | Topic ARN | Já preenchido automaticamente |
   | Protocol | **Email** |
   | Endpoint | Digite seu endereço de e-mail (use um que você consiga acessar agora) |
4. Clique em **Create subscription**.
5. Verifique sua caixa de e-mail — você receberá uma mensagem de confirmação da AWS (assunto: "AWS Notification - Subscription Confirmation").
6. Abra o e-mail e clique no link **Confirm subscription**.
   - Uma página de confirmação será exibida no navegador: "Subscription confirmed!".

> **Importante:** O relatório SÓ será entregue se você confirmar a assinatura. Sem confirmação, o SNS descarta as mensagens.

---

## Parte 6 – Testar a Função `salesAnalysisReport`

### Passo 6.1 – Criar um evento de teste

1. No Console, vá para **Lambda** > `salesAnalysisReport`.
2. Clique na aba **Test**.
3. Clique em **Create new test event**.
4. Configure:
   | Campo | Valor |
   |-------|-------|
   | Event name | `TestReport` |
   | Template | `hello-world` (padrão) |
   | Corpo do evento | `{}` (chaves vazias — a função não precisa de parâmetros de entrada) |
5. Clique em **Save**.

### Passo 6.2 – Executar o teste

1. Clique no botão **Test** (laranja).
2. Aguarde a execução — pode levar até 30 segundos (a função chama o DataExtractor que acessa o RDS).
3. Verifique o resultado na aba **Execution results**:
   - Um resultado verde com `"statusCode": 200` indica sucesso.
   - Se aparecer erro, veja a seção "Solução de Problemas" no final deste documento.

### Passo 6.3 – Verificar o e-mail

1. Acesse sua caixa de entrada do e-mail.
2. Você deve receber uma mensagem com assunto semelhante a **"Daily Sales Report"** ou **"Café Sales Analysis Report"**.
3. O e-mail conterá os dados de vendas do dia extraídos do banco RDS.

---

## Parte 7 – Configurar o Agendamento Diário com Amazon EventBridge

### Passo 7.1 – Criar a regra de agendamento

1. No Console AWS, clique em **Services** > **Amazon EventBridge**.
2. No painel esquerdo, clique em **Rules**.
3. Clique em **Create rule**.
4. Preencha:
   | Campo | Valor |
   |-------|-------|
   | Name | `dailySalesReportRule` |
   | Description | `Aciona o relatorio de vendas diariamente` |
   | Event bus | `default` |
   | Rule type | **Schedule** |
5. Clique em **Continue in EventBridge Scheduler** (se aparecer) ou continue na mesma tela.

### Passo 7.2 – Definir o horário com expressão cron

1. Na seção **Schedule pattern**, selecione **A fine-grained schedule** (ou "Cron expression").
2. Escolha **Cron-based schedule** e insira a expressão. Por exemplo, para rodar todo dia às **8:00 AM UTC**:
   ```
   cron(0 8 * * ? *)
   ```
   | Campo cron | Valor | Significado |
   |------------|-------|-------------|
   | Minutes | `0` | No minuto zero |
   | Hours | `8` | Às 8h UTC |
   | Day-of-month | `*` | Qualquer dia |
   | Month | `*` | Qualquer mês |
   | Day-of-week | `?` | Não especificado |
   | Year | `*` | Qualquer ano |

   > Para fins de teste, você pode usar um horário próximo ao atual (em UTC). Lembre-se: Brasília = UTC-3.

3. Clique em **Next**.

### Passo 7.3 – Definir o destino (Target)

1. Na seção **Target**, configure:
   | Campo | Valor |
   |-------|-------|
   | Target type | **AWS service** |
   | Select a target | **Lambda function** |
   | Function | Selecione `salesAnalysisReport` |
2. Clique em **Next**.

### Passo 7.4 – Configurar permissões do agendador

1. Em **Execution role**, selecione **Use existing role** e escolha **LabRole**.
2. Clique em **Next** e depois em **Create rule** (ou **Create schedule**).
3. Você verá a confirmação: "Rule created successfully".

---

## Parte 8 – Verificar os Logs no CloudWatch

### Passo 8.1 – Acessar os logs da função salesAnalysisReport

1. No Console AWS, clique em **Services** > **CloudWatch**.
2. No painel esquerdo, clique em **Log groups**.
3. Procure pelo log group `/aws/lambda/salesAnalysisReport`.
4. Clique no log group.
5. Clique no **Log Stream** mais recente (o de cima na lista).
6. Você verá as entradas de log com carimbo de tempo. Procure por:
   - Mensagens de `START`, `END`, `REPORT`
   - Linha com `Event received by Lambda function`
   - Linha indicando sucesso no envio do SNS

### Passo 8.2 – Acessar os logs da função DataExtractor

1. No CloudWatch > **Log groups**, procure `/aws/lambda/salesAnalysisReportDataExtractor`.
2. Clique no log stream mais recente.
3. Verifique se os dados foram extraídos corretamente do banco.

### Passo 8.3 – Interpretar uma entrada de log típica

```
START RequestId: abc123 Version: $LATEST
Event received by Lambda function: {}
Connecting to RDS database...
Fetched 42 rows from cafe_db
END RequestId: abc123
REPORT RequestId: abc123  Duration: 1523.45 ms  Billed Duration: 1524 ms  Memory Size: 128 MB  Max Memory Used: 87 MB
```

> Se aparecer `errorMessage` ou `errorType`, veja a seção "Solução de Problemas".

---

## Parte 9 – Encerrar o Lab

1. Volte para a aba do **Vocareum** (painel do AWS Academy).
2. Clique em **End Lab** (botão vermelho ou laranja).
3. Na caixa de confirmação, clique em **Yes** para encerrar.
4. Aguarde a mensagem de confirmação.

> **Atenção:** Encerrar o lab destrói todos os recursos criados. Se precisar revisar, não encerre antes de anotar seus resultados.

---

## Resumo dos Recursos Criados

| Recurso | Nome | Serviço |
|---------|------|---------|
| Security Group | `LambdaSG` | EC2 |
| Função Lambda | `salesAnalysisReportDataExtractor` | Lambda |
| Função Lambda | `salesAnalysisReport` | Lambda |
| Tópico SNS | `SalesReportTopic` | SNS |
| Assinatura SNS | E-mail pessoal | SNS |
| Regra de agendamento | `dailySalesReportRule` | EventBridge |

---

## Código Python de Referência

### salesAnalysisReportDataExtractor.py (estrutura típica)

```python
import json
import boto3
import pymysql
import os

def lambda_handler(event, context):
    # Conecta ao banco RDS usando variáveis de ambiente
    db_url  = os.environ['dbUrl']
    db_name = os.environ['dbName']
    db_user = os.environ['dbUser']
    db_pass = os.environ['dbPassword']

    connection = pymysql.connect(
        host=db_url,
        user=db_user,
        password=db_pass,
        db=db_name,
        charset='utf8mb4',
        cursorclass=pymysql.cursors.DictCursor
    )

    try:
        with connection.cursor() as cursor:
            sql = """
                SELECT product_name, SUM(quantity) AS total_sold
                FROM orders
                WHERE order_date = CURDATE()
                GROUP BY product_name
                ORDER BY total_sold DESC
            """
            cursor.execute(sql)
            results = cursor.fetchall()
        return results
    finally:
        connection.close()
```

### salesAnalysisReport.py (estrutura típica)

```python
import json
import boto3
import os
import datetime

def lambda_handler(event, context):
    # Chama a função DataExtractor
    lambda_client = boto3.client('lambda')
    response = lambda_client.invoke(
        FunctionName='salesAnalysisReportDataExtractor',
        InvocationType='RequestResponse'
    )
    payload = json.loads(response['Payload'].read())

    # Formata o relatório
    today = datetime.date.today().strftime('%d/%m/%Y')
    report_lines = [f"=== Relatorio de Vendas - {today} ===", ""]
    for item in payload:
        report_lines.append(f"  {item['product_name']}: {item['total_sold']} unidades")
    report_body = "\n".join(report_lines)

    # Publica no SNS
    sns_client = boto3.client('sns')
    topic_arn  = os.environ['topicARN']
    sns_client.publish(
        TopicArn=topic_arn,
        Subject=f'Relatorio Diario de Vendas - Cafeteria ({today})',
        Message=report_body
    )

    return {
        'statusCode': 200,
        'body': 'Relatorio enviado com sucesso!'
    }
```

---

## Solução de Problemas

| Sintoma | Causa provável | Solução |
|---------|---------------|---------|
| Erro `Task timed out after 30 seconds` | A Lambda não conseguiu conectar ao RDS | Verifique a configuração de VPC, subnets privadas e o security group DatabaseSG |
| Erro `Connection refused` ou `Host unreachable` | SecurityGroup errado | Confirme que DatabaseSG tem regra de entrada MYSQL/Aurora com origem LambdaSG |
| Não recebeu e-mail | Assinatura SNS não confirmada | Verifique a caixa de spam e clique no link de confirmação |
| Erro `AccessDeniedException` | Política do LabRole incompleta | No Learner Lab, o LabRole tem permissões amplas — se ocorrer, relance o lab |
| Erro `Runtime.ImportModuleError` | Módulo `pymysql` não está no ZIP | Certifique-se de que a pasta `package/` está incluída no ZIP; baixe o arquivo correto |
| Bolinha do lab não ficou verde | Timeout do Vocareum | Recarregue a página e tente novamente; verifique sua conexão de internet |
| Variável de ambiente `dbUrl` vazia | Não foi configurada | Acesse Lambda > Configuration > Environment variables e adicione os valores do lab |
| Logs não aparecem no CloudWatch | Permissão ou delay | Aguarde 1–2 minutos; o Lambda cria o log group automaticamente na primeira execução |

---

*Documento de estudo criado para o AWS Academy Cloud Architecting – Módulo 14 Challenge Lab.*
