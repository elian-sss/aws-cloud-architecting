# Módulo 11 – Desafio: Respostas (6 perguntas do lab)

> Perguntas de **múltipla escolha** que aparecem em **AWS Details → Access the multiple choice questions**.
> (No Canvas elas podem aparecer rotuladas como "Module 10 Challenge Lab Questions" — é o mesmo lab de automação.)

---

### Pergunta 1 — Foi criado um bucket do S3 mesmo sem você especificar um nome? Em caso afirmativo, qual nome foi dado?
- ❌ No, the bucket was not created. *(foi criado sim — o `create-stack` rodou com sucesso e gerou o recurso)*
- ❌ Yes, and it was given a name in the format `[logical ID]-[stack name]-[random]` *(a ordem está invertida: o nome da pilha vem primeiro)*
- ✅ **Yes, and it was given a name in the format `[stack name]-[logical ID of resource in the template]-[some random letters and numbers]`**
- ❌ Yes, and it was given a name in the format `[logical ID]-[stack name]` *(falta a string aleatória que garante unicidade global)*

**Por quê:** sem a propriedade `BucketName`, o CloudFormation gera o nome juntando **nome da pilha** (`CreateBucket`) + **ID lógico** (`S3Bucket`) + sufixo aleatório → `createbucket-s3bucket-<aleatório>`. O sufixo garante que o nome seja único globalmente no S3.

---

### Pergunta 2 — Em que Região o bucket foi criado e por quê?
- ❌ us-east-1, porque essa é **sempre** a Região padrão de todo cliente AWS CLI. *(falso — o padrão depende da configuração de cada cliente, não é fixo em us-east-1)*
- ✅ **It was created in the AWS Region in which the CloudFormation `create-stack` command was run.**
- ❌ ap-northeast-1, por ser o padrão do AWS CLI no Lab IDE. *(não é a Região configurada neste lab)*
- ❌ eu-west-2, por ser o padrão do AWS CLI no Lab IDE. *(idem)*

**Por quê:** o comando `create-stack` **não** trazia `--region`, então a pilha (e o bucket) foi criada na **Região padrão do cliente AWS CLI do IDE** — a mesma que `aws configure get region` retorna. Para criar em outra Região, basta acrescentar `--region <regiao>` (foi o que você fez no Desafio 4 com `--region us-west-2`).

---

### Pergunta 3 — Quantas linhas você precisou na seção `Resources:` para definir o bucket?
- ❌ 2 lines
- ✅ **3 lines**
- ❌ 4 lines
- ❌ 5 lines

```yaml
Resources:
  S3Bucket:          # 1 – ID lógico
    Type: AWS::S3::Bucket   # (Type)  → 3 linhas no total com Resources:
```
**Por quê:** o `AWS::S3::Bucket` não tem propriedade obrigatória, então o bloco mínimo é `Resources:` + **ID lógico** + **Type** = **3 linhas**.

---

### Pergunta 4 — Na guia Parameters da pilha `update-cafe-app`, qual o valor de `LatestAmiId`?
- ❌ `/aws/service/ami-windows-latest` *(é caminho de AMI Windows; o app roda em Amazon Linux 2)*
- ❌ `/aws/service/ami-amazon-linux-latest/amzn-ami-minimal-hvm-x86_64-ebs` *(é a imagem *minimal* do Amazon Linux 1, não a usada)*
- ❌ The value is blank *(o parâmetro tem valor — é uma busca no SSM)*
- ✅ **`/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2`**

**Por quê:** o parâmetro é do tipo `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>`. Em vez de fixar um `ami-...`, ele consulta o **SSM Parameter Store** e pega sempre a **AMI mais recente do Amazon Linux 2** da Região onde a pilha roda. Por isso o mesmo modelo funciona em us-east-1 e us-west-2 sem edição.

---

### Pergunta 5 — Na guia Stack info da `update-cafe-app`, qual o ARN do IAM role que concede permissão para criar/atualizar a pilha?
- ✅ **CustomCFnRole**
- ❌ MyCloudFormationRole *(não existe nesta conta de lab)*
- ❌ AWSCloudFormationReadOnlyAccess *(é uma policy somente-leitura, não daria permissão de criar/atualizar)*
- ❌ AWSCloudFormationFullAccess *(é uma policy gerenciada, não o role usado pela pilha)*

**Por quê:** quando o CodePipeline aciona o CloudFormation, ele passa um **service role** que o CloudFormation **assume** para criar/alterar os recursos. Nesta conta de lab esse role é o **CustomCFnRole** (o ARN completo aparece como `arn:aws:iam::<ACCOUNT-ID>:role/CustomCFnRole`). Não é o seu papel `voclabs` de login no Console.

---

### Pergunta 6 — Ao abrir um commit no CodeCommit (Commits → escolher o commit ID), o que você observa?
- ❌ A listing of the files affected by the commit. *(verdadeiro em parte, mas a tela do commit mostra mais que só a lista)*
- ❌ The timestamp of when the commit was made and by whom. *(também aparece, mas não é o que a tela do commit destaca)*
- ✅ **Details including what lines of which files were changed as part of the commit and what the lines now contain.**
- ❌ I did not have permission to view the commit details. *(você tem permissão — clonou e fez push no repositório)*

**Por quê:** ao abrir um commit o CodeCommit mostra o **diff completo**: quais **linhas** de quais **arquivos** mudaram e o conteúdo atual delas (verde = adicionado, vermelho = removido). É um repositório **Git gerenciado**, então cada `git push` vira um commit versionado — exatamente o que permite rastrear/reverter mudanças nos modelos de IaC (o requisito do Desafio 2).

---

## Gabarito rápido
| # | Resposta |
|---|----------|
| 1 | `[stack name]-[logical ID]-[random]` |
| 2 | Na Região em que o `create-stack` foi executado |
| 3 | 3 linhas |
| 4 | `/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2` |
| 5 | CustomCFnRole |
| 6 | Detalhes das linhas/arquivos alterados e o conteúdo atual |

*Confirme o enunciado e a ordem das opções no AWS Details antes de enviar — podem variar entre turmas.*
