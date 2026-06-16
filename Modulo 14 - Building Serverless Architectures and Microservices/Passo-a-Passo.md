# Módulo 14 – Building Serverless Architectures and Microservices – Laboratório Guiado: Implementando uma Arquitetura Serverless com Lambda e API Gateway

---

## Objetivo

Ao concluir este laboratório, você será capaz de:

- Criar uma função AWS Lambda em Python que realiza operações CRUD em uma tabela do Amazon DynamoDB.
- Criar uma REST API no Amazon API Gateway e integrá-la à função Lambda.
- Fazer o deploy da API em um stage e obter a Invoke URL.
- Testar a API enviando requisições HTTP.
- Visualizar logs de execução da função Lambda no Amazon CloudWatch Logs.

---

## Visão Geral / Arquitetura

A arquitetura deste laboratório segue o padrão **serverless**, eliminando a necessidade de gerenciar servidores:

```
Cliente (navegador / curl / Postman)
        |
        v
Amazon API Gateway  (REST API – recurso /items – método POST)
        |
        v
AWS Lambda  (função Python – LambdaCRUD)
        |
        v
Amazon DynamoDB  (tabela lab-items, chave primária: id)
        |
        v
Amazon CloudWatch Logs  (grupo /aws/lambda/LambdaCRUD)
```

**Fluxo resumido:**
1. O cliente envia uma requisição HTTP POST para a Invoke URL do API Gateway.
2. O API Gateway repassa o evento para a função Lambda.
3. A Lambda executa a operação solicitada (criar, ler, atualizar ou deletar) na tabela DynamoDB.
4. A Lambda retorna uma resposta JSON, que o API Gateway devolve ao cliente.
5. Todos os logs de execução são gravados automaticamente no CloudWatch Logs.

**Serviços AWS utilizados:**

| Serviço | Papel |
|---|---|
| AWS Lambda | Lógica da aplicação (sem servidor) |
| Amazon API Gateway | Endpoint HTTP que aciona a Lambda |
| Amazon DynamoDB | Banco de dados NoSQL para persistência |
| Amazon CloudWatch Logs | Monitoramento e depuração |
| AWS IAM (LabRole) | Permissões de execução da Lambda |

---

## Iniciar o Laboratório (Start Lab)

> **Importante:** O ambiente AWS Academy usa o Vocareum. Cada sessão tem tempo limitado (geralmente 3 horas). Nao feche a aba do Vocareum enquanto trabalha.

### Passo 1 – Abrir o Vocareum e iniciar a sessão

1. Acesse o portal do **AWS Academy** (canvas.instructure.com ou o link fornecido pelo seu professor).
2. No menu lateral esquerdo, clique em **Modules** (Módulos).
3. Localize o **Module 14** e clique no link do laboratório guiado.
4. A página do Vocareum será carregada. Clique no botão verde **Start Lab** (Iniciar Laboratório).
5. Aguarde até que a bolinha no canto superior esquerdo da tela fique **verde**. Isso indica que o ambiente AWS esta pronto.
   - Enquanto a bolinha estiver **vermelha** ou **amarela**, aguarde. Pode levar de 1 a 3 minutos.
6. Quando a bolinha ficar verde, clique nela ou clique no botão **AWS** (tambem no canto superior) para abrir o Console da AWS em uma nova aba.

### Passo 2 – Verificar a região

1. No Console da AWS, olhe o canto superior direito da tela, ao lado do nome do usuario.
2. Verifique qual **Região** esta selecionada (ex.: `US East (N. Virginia) us-east-1`).
3. **Anote essa região.** Voce deve usar a mesma região em todos os serviços do laboratório.
   - O AWS Academy Learner Lab geralmente usa `us-east-1`. Nao troque de região durante o lab.

---

## Tarefa 1 – Criar a Tabela do Amazon DynamoDB

Antes de criar a função Lambda, crie a tabela que ela vai acessar.

### Passo 1 – Navegar até o DynamoDB

1. No Console da AWS, clique na barra de pesquisa no topo da tela (lupa ou campo "Search").
2. Digite `DynamoDB` e pressione **Enter**.
3. Clique em **DynamoDB** nos resultados.

### Passo 2 – Criar a tabela

1. No menu lateral esquerdo do DynamoDB, clique em **Tables** (Tabelas).
2. Clique no botão laranja **Create table** (Criar tabela).
3. Preencha os campos:

   | Campo | Valor |
   |---|---|
   | Table name | `lab-items` |
   | Partition key | `id` |
   | Partition key type | **String** (deixe como esta) |

4. Em **Table settings**, mantenha a opcao **Default settings** marcada.
5. Role a pagina para baixo e clique no botao laranja **Create table**.
6. Aguarde ate que o status da tabela mude de **Creating** para **Active** (pode levar 30 a 60 segundos). Voce pode atualizar a pagina clicando no icone de recarregar.

### Passo 3 – Anotar o nome da tabela

- Anote: o nome da tabela e `lab-items`. Voce vai usar esse valor no codigo Python da Lambda.

---

## Tarefa 2 – Criar a Função AWS Lambda

### Passo 1 – Navegar até o Lambda

1. Na barra de pesquisa do Console, digite `Lambda` e pressione **Enter**.
2. Clique em **Lambda** nos resultados.

### Passo 2 – Iniciar a criacao da funcao

1. No painel do Lambda, clique no botao laranja **Create function** (Criar funcao).
2. Na tela de criacao, selecione a opcao **Author from scratch** (Criar do zero). Ela ja deve estar selecionada por padrao.

### Passo 3 – Configurar as informacoes basicas

Preencha os campos da secao **Basic information**:

| Campo | Valor |
|---|---|
| Function name | `LambdaCRUD` |
| Runtime | **Python 3.12** (ou a versao Python mais recente disponivel) |
| Architecture | **x86_64** (deixe como esta) |

### Passo 4 – Configurar a execution role (LabRole)

> **Atencao:** No ambiente AWS Academy voce nao pode criar novas IAM Roles. Deve usar a **LabRole** ja existente.

1. Ainda na mesma tela, localize a secao **Permissions** (Permissoes).
2. Clique na seta ou no texto **Change default execution role** para expandir a secao.
3. Em **Execution role**, selecione a opcao **Use an existing role** (Usar uma role existente).
4. No campo **Existing role**, clique na caixa de selecao (dropdown) e escolha **LabRole**.
   - Se voce nao ver `LabRole` imediatamente, comece a digitar `Lab` no campo e ela aparecera.
5. Clique no botao laranja **Create function** (Criar funcao) no final da pagina.
6. Aguarde. Em alguns segundos voce sera redirecionado para a pagina de detalhes da funcao `LambdaCRUD`.

### Passo 5 – Escrever o codigo da funcao Lambda

1. Na pagina da funcao, role para baixo ate encontrar a secao **Code source** (Fonte do codigo).
2. Voce vera um editor de codigo embutido no navegador com um arquivo chamado `lambda_function.py`.
3. **Clique dentro do editor** para posicionar o cursor.
4. Selecione todo o conteudo atual (Ctrl+A) e **delete** tudo.
5. Cole o seguinte codigo Python no lugar:

```python
import boto3
import json

# Nome da tabela DynamoDB criada no Tarefa 1
TABLE_NAME = "lab-items"

# Cria o recurso DynamoDB apontando para a tabela
dynamo = boto3.resource('dynamodb').Table(TABLE_NAME)


def criar(payload):
    """Insere um item novo na tabela."""
    dynamo.put_item(Item=payload['Item'])
    return {"mensagem": "Item criado com sucesso", "item": payload['Item']}


def ler(payload):
    """Busca um item pelo campo 'id'."""
    resposta = dynamo.get_item(Key=payload['Key'])
    item = resposta.get('Item', None)
    if item:
        return {"mensagem": "Item encontrado", "item": item}
    return {"mensagem": "Item nao encontrado"}


def atualizar(payload):
    """Atualiza um item existente na tabela."""
    resposta = dynamo.update_item(
        Key=payload['Key'],
        UpdateExpression=payload['UpdateExpression'],
        ExpressionAttributeNames=payload.get('ExpressionAttributeNames', {}),
        ExpressionAttributeValues=payload.get('ExpressionAttributeValues', {}),
        ReturnValues="UPDATED_NEW"
    )
    return {"mensagem": "Item atualizado", "atributos": resposta.get('Attributes', {})}


def deletar(payload):
    """Remove um item da tabela pelo 'id'."""
    dynamo.delete_item(Key=payload['Key'])
    return {"mensagem": "Item deletado com sucesso"}


def eco(payload):
    """Retorna o proprio payload – util para testar a integracao."""
    return {"mensagem": "Eco", "payload_recebido": payload}


# Mapeamento de operacoes para funcoes
operacoes = {
    'criar': criar,
    'ler': ler,
    'atualizar': atualizar,
    'deletar': deletar,
    'eco': eco,
}


def lambda_handler(event, context):
    """
    Ponto de entrada da funcao Lambda.

    O evento deve conter:
      - operacao: uma das chaves em 'operacoes' acima
      - payload: objeto JSON com os parametros da operacao
    """
    print("Evento recebido:", json.dumps(event))  # Aparece no CloudWatch Logs

    operacao = event.get('operacao')
    payload = event.get('payload', {})

    if operacao not in operacoes:
        raise ValueError(f'Operacao desconhecida: "{operacao}". '
                         f'Opcoes validas: {list(operacoes.keys())}')

    resultado = operacoes[operacao](payload)
    print("Resultado:", json.dumps(resultado))  # Aparece no CloudWatch Logs
    return resultado
```

### Passo 6 – Fazer deploy do codigo

1. Apos colar o codigo, clique no botao **Deploy** (azul ou laranja, dependendo da versao do console).
   - O botao fica na barra acima do editor de codigo, proximo ao botao **Test**.
2. Aguarde a mensagem de confirmacao: **"Successfully updated the function LambdaCRUD."**

---

## Tarefa 3 – Testar a Funcao Lambda Diretamente no Console

Antes de integrar com o API Gateway, verifique se a funcao Lambda funciona corretamente enviando um evento de teste diretamente.

### Passo 1 – Abrir a aba de testes

1. Na pagina da funcao `LambdaCRUD`, clique na aba **Test** (no topo, ao lado de **Code**, **Configuration**, **Monitor**).

### Passo 2 – Criar um evento de teste

1. Voce vera um campo chamado **Event name** (Nome do evento de teste).
2. No campo **Event name**, apague o valor atual e escreva: `TesteEco`
3. No campo **Event JSON** (grande area de texto abaixo), apague o conteudo atual e cole:

```json
{
  "operacao": "eco",
  "payload": {
    "mensagem": "Ola, Lambda!"
  }
}
```

4. Clique no botao **Save** (Salvar) para salvar o evento de teste.
5. Em seguida, clique no botao **Test** para executar o teste.

### Passo 3 – Analisar o resultado

1. Apos alguns segundos, uma caixa de resultado aparece abaixo.
2. Procure por **"Execution result: succeeded"** (verde).
3. Clique em **Details** (Detalhes) para expandir e ver o retorno:

```json
{
  "mensagem": "Eco",
  "payload_recebido": {
    "mensagem": "Ola, Lambda!"
  }
}
```

4. Se aparecer um erro vermelho, verifique:
   - Se o codigo foi colado corretamente (indentacao Python e importante).
   - Se voce clicou em **Deploy** antes de clicar em **Test**.

### Passo 4 – Criar item no DynamoDB via Lambda

1. Ainda na aba **Test**, edite o campo **Event JSON** com o seguinte conteudo:

```json
{
  "operacao": "criar",
  "payload": {
    "Item": {
      "id": "001",
      "produto": "Caneta",
      "quantidade": 50
    }
  }
}
```

2. Clique em **Test**.
3. O resultado esperado e:

```json
{
  "mensagem": "Item criado com sucesso",
  "item": {
    "id": "001",
    "produto": "Caneta",
    "quantidade": 50
  }
}
```

### Passo 5 – Confirmar o item no DynamoDB

1. Navegue de volta ao **DynamoDB** (use a barra de pesquisa).
2. Clique em **Tables** > **lab-items**.
3. Clique em **Explore table items** (Explorar itens da tabela).
4. Voce devera ver o item `id = 001` com os atributos `produto` e `quantidade`.

---

## Tarefa 4 – Criar a REST API no Amazon API Gateway

### Passo 1 – Navegar ate o API Gateway

1. Na barra de pesquisa do Console, digite `API Gateway` e pressione **Enter**.
2. Clique em **API Gateway** nos resultados.

### Passo 2 – Criar uma nova API REST

1. Na pagina inicial do API Gateway, clique no botao **Create API** (Criar API).
2. Voce vera varias opcoes de tipo de API. Localize o bloco **REST API** (nao o "REST API Private").
3. Clique em **Build** (Construir) dentro do bloco **REST API**.
4. Se aparecer uma janela popup perguntando sobre uma API de exemplo, clique em **OK** ou feche o popup.

### Passo 3 – Configurar a API

Na tela de criacao, preencha:

| Campo | Valor |
|---|---|
| API details | **New API** (ja deve estar selecionado) |
| API name | `LabServerlessAPI` |
| Description | `API REST para o laboratorio de serverless do Modulo 14` (opcional) |
| API endpoint type | **Regional** |

Clique no botao laranja **Create API**.

### Passo 4 – Criar um recurso na API

Voce sera redirecionado para a pagina de **Resources** (Recursos) da sua API. Por padrao, existe apenas o recurso raiz `/`.

1. Certifique-se de que o recurso `/` esta selecionado (destacado) no painel de recursos a esquerda.
2. Clique no botao **Create resource** (Criar recurso).
3. Preencha os campos:

   | Campo | Valor |
   |---|---|
   | Resource name | `items` |
   | Resource path | `/items` (preenchido automaticamente) |
   | CORS | deixe **desmarcado** por enquanto |

4. Clique em **Create resource**.
5. O recurso `/items` aparecera na arvore de recursos.

### Passo 5 – Criar o metodo POST no recurso /items

1. No painel de recursos, clique em **/items** para selecioná-lo.
2. Clique no botao **Create method** (Criar metodo).
3. Preencha os campos do metodo:

   | Campo | Valor |
   |---|---|
   | Method type | **POST** |
   | Integration type | **Lambda function** |
   | Lambda proxy integration | **Deixe DESMARCADO** (nao ative o proxy) |
   | Lambda function | Comece a digitar `LambdaCRUD` e selecione a funcao |
   | Default timeout | deixe marcado (29 segundos) |

   > **Por que nao usar proxy integration?** Com a integracao direta (sem proxy), o API Gateway envia o body da requisicao diretamente como o evento da Lambda, o que simplifica o codigo para este laboratorio. Com proxy integration, o evento tem uma estrutura diferente (inclui headers, queryStringParameters etc.) e o codigo da Lambda precisaria ser adaptado.

4. Clique em **Create method**.
5. Uma janela pode aparecer perguntando se voce deseja conceder permissao ao API Gateway para invocar a Lambda. Clique em **OK**.

### Passo 6 – Verificar a integracao

1. Apos criar o metodo, voce vera o diagrama de integracao na tela:
   ```
   Method Request -> Integration Request -> Lambda (LambdaCRUD) -> Integration Response -> Method Response
   ```
2. Isso confirma que o metodo POST esta conectado a funcao Lambda.

---

## Tarefa 5 – Fazer Deploy da API e Obter a Invoke URL

### Passo 1 – Fazer o deploy

1. Na pagina de Resources da sua API, clique no botao **Deploy API** (canto superior direito ou no menu **Actions**).
2. Uma janela de dialogo aparece. Preencha:

   | Campo | Valor |
   |---|---|
   | Stage | **\*New Stage\*** (Nova etapa) |
   | Stage name | `producao` |
   | Stage description | `Stage do laboratorio Modulo 14` (opcional) |
   | Deployment description | (pode deixar em branco) |

3. Clique em **Deploy**.

### Passo 2 – Copiar a Invoke URL

1. Apos o deploy, voce sera redirecionado para a pagina de detalhes do stage `producao`.
2. No topo da pagina, localize o campo **Invoke URL** (URL de Invocacao). Ela tera um formato semelhante a:
   ```
   https://abc123xyz.execute-api.us-east-1.amazonaws.com/producao
   ```
3. **Copie essa URL** e salve em um bloco de notas. Voce vai precisar dela na proxima tarefa.
4. A URL completa para o recurso `/items` sera:
   ```
   https://abc123xyz.execute-api.us-east-1.amazonaws.com/producao/items
   ```

---

## Tarefa 6 – Testar a API com a Invoke URL

Existem duas formas de testar: pelo console do API Gateway ou por uma ferramenta externa. Faremos os dois.

### Metodo A – Testar pelo console do API Gateway

1. Na pagina de Resources, clique em **POST** (dentro do recurso `/items`).
2. Clique na aba **Test** (pode aparecer como uma aba ou como um link).
3. Na secao **Request body**, cole o seguinte JSON:

```json
{
  "operacao": "criar",
  "payload": {
    "Item": {
      "id": "002",
      "produto": "Lapis",
      "quantidade": 100
    }
  }
}
```

4. Clique no botao **Test**.
5. No painel de resposta a direita, voce deve ver:
   - **Status**: 200
   - **Response body**:
   ```json
   {
     "mensagem": "Item criado com sucesso",
     "item": {
       "id": "002",
       "produto": "Lapis",
       "quantidade": 100
     }
   }
   ```

### Metodo B – Testar com curl no terminal

> Use este metodo para simular um cliente real chamando sua API pela internet.

**Abra o terminal** (PowerShell no Windows, Terminal no macOS/Linux).

**Substitua a URL abaixo pela sua Invoke URL real** (copiada no Passo 2 da Tarefa 5).

**Teste 1 – Criar um item:**

```bash
# Linux / macOS
curl -X POST "https://SEU_ID.execute-api.us-east-1.amazonaws.com/producao/items" \
  -H "Content-Type: application/json" \
  -d '{"operacao": "criar", "payload": {"Item": {"id": "003", "produto": "Borracha", "quantidade": 30}}}'
```

```powershell
# Windows PowerShell
curl.exe -X POST "https://SEU_ID.execute-api.us-east-1.amazonaws.com/producao/items" -H "Content-Type: application/json" -d '{\"operacao\": \"criar\", \"payload\": {\"Item\": {\"id\": \"003\", \"produto\": \"Borracha\", \"quantidade\": 30}}}'
```

**Resultado esperado:**
```json
{"mensagem": "Item criado com sucesso", "item": {"id": "003", "produto": "Borracha", "quantidade": 30}}
```

**Teste 2 – Ler o item criado:**

```bash
# Linux / macOS
curl -X POST "https://SEU_ID.execute-api.us-east-1.amazonaws.com/producao/items" \
  -H "Content-Type: application/json" \
  -d '{"operacao": "ler", "payload": {"Key": {"id": "003"}}}'
```

```powershell
# Windows PowerShell
curl.exe -X POST "https://SEU_ID.execute-api.us-east-1.amazonaws.com/producao/items" -H "Content-Type: application/json" -d '{\"operacao\": \"ler\", \"payload\": {\"Key\": {\"id\": \"003\"}}}'
```

**Resultado esperado:**
```json
{"mensagem": "Item encontrado", "item": {"id": "003", "produto": "Borracha", "quantidade": 30}}
```

**Teste 3 – Atualizar a quantidade:**

```bash
# Linux / macOS
curl -X POST "https://SEU_ID.execute-api.us-east-1.amazonaws.com/producao/items" \
  -H "Content-Type: application/json" \
  -d '{"operacao": "atualizar", "payload": {"Key": {"id": "003"}, "UpdateExpression": "SET #qtd = :nova_qtd", "ExpressionAttributeNames": {"#qtd": "quantidade"}, "ExpressionAttributeValues": {":nova_qtd": 99}}}'
```

**Resultado esperado:**
```json
{"mensagem": "Item atualizado", "atributos": {"quantidade": 99}}
```

**Teste 4 – Deletar o item:**

```bash
# Linux / macOS
curl -X POST "https://SEU_ID.execute-api.us-east-1.amazonaws.com/producao/items" \
  -H "Content-Type: application/json" \
  -d '{"operacao": "deletar", "payload": {"Key": {"id": "003"}}}'
```

**Resultado esperado:**
```json
{"mensagem": "Item deletado com sucesso"}
```

### Verificar os itens no DynamoDB apos os testes

1. Navegue ate **DynamoDB** > **Tables** > **lab-items**.
2. Clique em **Explore table items**.
3. Voce devera ver os itens criados pelos testes (ex.: `id=001`, `id=002`). O `id=003` nao aparecera pois foi deletado.

---

## Tarefa 7 – Visualizar Logs no Amazon CloudWatch Logs

O Lambda grava automaticamente os logs de cada execucao no CloudWatch Logs. Voce pode acessar esses logs de duas formas.

### Metodo A – Acessar logs diretamente pelo console do Lambda

1. Navegue de volta para **Lambda** > **Functions** > **LambdaCRUD**.
2. Clique na aba **Monitor** (Monitorar).
3. Voce vera graficos com metricas como: invocacoes, duracoes e erros.
4. Clique no botao **View CloudWatch logs** (Ver logs do CloudWatch). Isso abrira o CloudWatch em uma nova aba, ja filtrado para a sua funcao.

### Metodo B – Acessar logs pelo console do CloudWatch

1. Na barra de pesquisa do Console, digite `CloudWatch` e pressione **Enter**.
2. Clique em **CloudWatch**.
3. No menu lateral esquerdo, expanda **Logs** e clique em **Log groups** (Grupos de logs).
4. Localize o grupo de logs chamado:
   ```
   /aws/lambda/LambdaCRUD
   ```
   > Se nao aparecer, aguarde 1-2 minutos e atualize a pagina. Os logs podem levar alguns minutos para serem indexados.
5. Clique no nome do grupo `/aws/lambda/LambdaCRUD`.

### Analisar os Log Streams

1. Voce vera uma lista de **Log streams** (fluxos de log). Cada invocacao da Lambda cria ou usa um log stream existente.
2. Clique no log stream mais recente (o primeiro da lista, com data/hora mais atual).
3. Voce vera as entradas de log da execucao da sua funcao, incluindo:
   - **START RequestId** – marca o inicio da execucao
   - **Evento recebido:** – mensagem que voce adicionou com `print()` no codigo
   - **Resultado:** – o resultado da operacao
   - **END RequestId** – marca o fim da execucao
   - **REPORT RequestId** – duracao, memoria usada e faturada

**Exemplo de log tipico:**
```
START RequestId: abc-123 Version: $LATEST
Evento recebido: {"operacao": "criar", "payload": {"Item": {"id": "001", ...}}}
Resultado: {"mensagem": "Item criado com sucesso", ...}
END RequestId: abc-123
REPORT RequestId: abc-123  Duration: 245.32 ms  Billed Duration: 246 ms  Memory Size: 128 MB  Max Memory Used: 67 MB
```

### Usar o filtro de logs (opcional)

1. Na pagina do log group, clique em **Search log group** (Pesquisar grupo de logs).
2. No campo de busca, digite `Evento recebido` e pressione **Enter**.
3. Voce vera apenas as entradas que contem essa frase, facilitando a depuracao.

---

## Encerrar o Laboratório (End Lab)

> **Atencao:** Ao encerrar, todos os recursos criados nesta sessao serao destruidos pelo Vocareum. Certifique-se de ter anotado a Invoke URL e capturado as screenshots necessarias antes de encerrar.

1. Retorne a aba do **Vocareum** (nao a aba do Console da AWS).
2. Clique no botao **End Lab** (Encerrar Laboratório).
3. Uma janela de confirmacao aparecera. Clique em **Yes** ou **Confirm** para encerrar.
4. Aguarde a bolinha voltar a cor **vermelha** ou cinza. Isso confirma que o ambiente foi encerrado.
5. O Vocareum pode exibir um relatorio com o tempo utilizado e os pontos obtidos.

---

## Resumo

Neste laboratorio voce:

1. **Criou uma tabela DynamoDB** (`lab-items`) como banco de dados NoSQL serverless.
2. **Criou uma funcao Lambda** (`LambdaCRUD`) em Python 3.12 com a `LabRole` como execution role, capaz de realizar operacoes CRUD (criar, ler, atualizar, deletar) na tabela DynamoDB.
3. **Testou a funcao Lambda** diretamente pelo console, usando eventos JSON simulados.
4. **Criou uma REST API** (`LabServerlessAPI`) no API Gateway com um recurso `/items` e metodo POST integrado a funcao Lambda.
5. **Fez o deploy da API** em um stage chamado `producao` e obteve a Invoke URL.
6. **Testou a API** pelo console do API Gateway e com comandos `curl` no terminal.
7. **Visualizou os logs** de execucao da Lambda no Amazon CloudWatch Logs.

**Conceitos-chave aprendidos:**

- **Serverless** significa que voce escreve o codigo e a AWS gerencia toda a infraestrutura (servidores, SO, atualizacoes, escalabilidade).
- O **Lambda** executa o codigo apenas quando acionado (event-driven), sem custo em periodos ociosos.
- O **API Gateway** atua como "porta de entrada" HTTP para a sua aplicacao serverless, adicionando seguranca, throttling e monitoramento.
- O **DynamoDB** e um banco NoSQL serverless que escala automaticamente.
- O **CloudWatch Logs** centraliza todos os logs, facilitando a depuracao sem acesso ao servidor.

---

## Solucao de Problemas

### Problema: A bolinha do Vocareum nao fica verde

- **Causa:** O ambiente esta sendo provisionado. Aguarde mais 2-3 minutos.
- **Solucao:** Nao recarregue a pagina. Aguarde. Se apos 5 minutos ainda nao ficar verde, clique em **End Lab** e depois em **Start Lab** novamente.

### Problema: LabRole nao aparece no dropdown da Lambda

- **Causa:** O ambiente pode nao ter sido totalmente inicializado.
- **Solucao:** Aguarde 1 minuto e atualize a pagina do Console. Se persistir, encerre e reinicie o lab.

### Problema: Erro 500 ao testar a API no API Gateway

- **Causa provavel:** O codigo Python tem erro de sintaxe ou a tabela DynamoDB nao foi criada.
- **Solucao:**
  1. Verifique se voce clicou em **Deploy** no editor de codigo Lambda antes de testar.
  2. Verifique se o nome da tabela no codigo (`TABLE_NAME = "lab-items"`) bate exatamente com o nome no DynamoDB.
  3. Verifique os logs no CloudWatch para ver a mensagem de erro completa.

### Problema: Erro 403 Forbidden ao usar a Invoke URL com curl

- **Causa:** A URL esta incorreta ou o stage nao foi criado corretamente.
- **Solucao:** Volte ao API Gateway, confira a Invoke URL no stage `producao` e certifique-se de adicionar `/items` ao final.

### Problema: Item nao aparece no DynamoDB apos o teste

- **Causa:** A Lambda pode ter retornado sucesso sem realmente salvar (erro na permissao).
- **Solucao:** Verifique no CloudWatch Logs se ha mensagens de erro como `AccessDenied`. Confirme que a `LabRole` esta associada a funcao Lambda.

### Problema: Logs nao aparecem no CloudWatch

- **Causa:** Os logs podem levar ate 5 minutos para aparecer apos as invocacoes.
- **Solucao:** Aguarde alguns minutos e atualize a pagina. Certifique-se tambem de que a funcao foi realmente invocada (deve existir pelo menos uma execucao bem-sucedida ou com erro).

### Problema: Erro `ValueError: Operacao desconhecida`

- **Causa:** O campo `operacao` no JSON enviado nao corresponde as opcoes validas do codigo.
- **Solucao:** Os valores validos sao exatamente: `criar`, `ler`, `atualizar`, `deletar`, `eco`. Verifique letras minusculas e sem acentos.
