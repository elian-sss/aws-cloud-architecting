# Módulo 11 – Desafio: Automating Infrastructure Deployment — SÓ OS PASSOS

> Você cria **modelos do CloudFormation**, versiona no **CodeCommit** e deixa o **CodePipeline**
> criar/atualizar as pilhas. No fim, **duplica** rede + app em **us-west-2 (Oregon)**.
> Tudo é feito no **VS Code IDE** (terminal Bash) + Console da AWS.
> **Indentação YAML é tudo:** use **espaços** (nunca Tab); 2 espaços por nível.

## Iniciar
1. **Start Lab** → espera bolinha **verde** → clica em **AWS** (abre o Console).
2. Em **AWS Details**, copia `LabIDEURL` e `LabIDEPassword`.
3. Abre o `LabIDEURL` em outra aba → cola a senha → **Submit** (abre o VS Code IDE).

---

# DESAFIO 1 — Site estático com CloudFormation

## Tarefa 2 – Criar o modelo `S3.yaml` e a pilha
1. No IDE: **File → New File** → salva como `S3.yaml` (em `/home/ec2-user/environment`).
2. Conteúdo inicial (descrição já preenchida):
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Description: cafe S3 template
   Resources:
     S3Bucket:
       Type: AWS::S3::Bucket
   ```
   Salva (**Ctrl+S**).
3. No terminal Bash:
   ```bash
   aws configure get region
   aws cloudformation create-stack --stack-name CreateBucket --template-body file://S3.yaml
   ```
   Saiu um JSON com `StackId` = ok.
4. Console → **CloudFormation** → pilha **CreateBucket** (vê Events/Resources/Outputs/Template).
5. Console → **S3** → acha o bucket `createbucket-s3bucket-<aleatório>`. **Anota esse nome.**

> Responde **Perguntas 1, 2 e 3** agora (ver `Desafio-Respostas.md`). Deixa a aba das perguntas aberta.

## Tarefa 3 – Configurar o bucket como site e atualizar a pilha
1. No terminal, **troca `<BUCKET-NAME>` pelo nome real** (3 vezes):
   ```bash
   wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/15-lab-mod11-challenge-CFn/s3/static-website.zip
   unzip static-website.zip -d static
   cd static
   aws s3api put-bucket-ownership-controls --bucket <BUCKET-NAME> --ownership-controls Rules=[{ObjectOwnership=BucketOwnerPreferred}]
   aws s3api put-public-access-block --bucket <BUCKET-NAME> --public-access-block-configuration "BlockPublicAcls=false,RestrictPublicBuckets=false,IgnorePublicAcls=false,BlockPublicPolicy=false"
   aws s3 cp --recursive . s3://<BUCKET-NAME>/ --acl public-read
   ```
   Saiu vários `upload:<arquivo>` = ok.
2. Edita o `S3.yaml` para ficar **exatamente assim** (as 4 linhas do bucket + a saída):
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Description: cafe S3 template
   Resources:
     S3Bucket:
       Type: AWS::S3::Bucket
       DeletionPolicy: Retain
       Properties:
         WebsiteConfiguration:
           IndexDocument: index.html
   Outputs:
     WebsiteURL:
       Value: !GetAtt S3Bucket.WebsiteURL
       Description: URL for website hosted on S3
   ```
   Salva.
3. Valida e atualiza:
   ```bash
   cd ../
   aws cloudformation validate-template --template-body file://S3.yaml
   aws cloudformation update-stack --stack-name CreateBucket --template-body file://S3.yaml
   ```
4. Console → **CloudFormation** → **CreateBucket** vira **UPDATE_COMPLETE**.
5. Aba **Outputs** → clica no link **WebsiteURL** → abre o site da cafeteria = ok.

> Se der erro: aba **Events** procura `UPDATE_FAILED` e lê o motivo. Corrige a indentação e roda `update-stack` de novo.

---

# DESAFIO 2 — Versionar modelos no CodeCommit

## Tarefa 4 – Clonar o repositório `CFTemplatesRepo`
1. Console → **CodeCommit** → **CFTemplatesRepo** → **Clone URL → Clone HTTPS (GRC)** (copia o URL).
2. No terminal Bash:
   ```bash
   git clone <url>
   cd CFTemplatesRepo
   git status
   ```
   Mostrou `working tree clean` na branch `main` = ok.

---

# DESAFIO 3 — Rede + Aplicação via CI/CD

## Tarefa 5 – Camada de rede (`cafe-network.yaml`)
1. No IDE, abre `CFTemplatesRepo/templates`.
2. Botão direito em **`template1.yaml` → Duplicate** → renomeia para **`cafe-network.yaml`**.
3. Abre o arquivo → na linha `Description:` coloca `Network layer for the cafe` → salva.
4. (Confere no Console → **CodePipeline → Pipelines** que existem **CafeNetworkPipeline** e **CafeAppPipeline**; o status “Failed” inicial é esperado.)
5. No terminal (dentro de `CFTemplatesRepo`), envia pro CodeCommit:
   ```bash
   git status
   git add templates/cafe-network.yaml
   git commit -m 'initial commit of network template' templates/cafe-network.yaml
   git status
   git push
   ```
6. Console → **CodePipeline → CafeNetworkPipeline**: o pipeline dispara sozinho. Espera **Source** e **Deploy** ficarem **Succeeded** (1–2 min).
7. Console → **CloudFormation**: pilha **update-cafe-network** com **CREATE_COMPLETE**.
8. Console → **VPC**: confirma **Cafe VPC** e **Cafe Public Subnet** criadas.

## Tarefa 6 – Atualizar a rede para exportar saídas
1. No IDE, adiciona no **final** do `cafe-network.yaml` (cuida da indentação) e salva:
   ```yaml
   Outputs:
     PublicSubnet:
       Description: The subnet ID to use for public web servers
       Value:
         Ref: PublicSubnet
       Export:
         Name:
           'Fn::Sub': '${AWS::StackName}-SubnetID'
     VpcId:
       Description: The VPC ID
       Value:
         Ref: VPC
       Export:
         Name:
           'Fn::Sub': '${AWS::StackName}-VpcID'
   ```
2. No terminal:
   ```bash
   git add templates/cafe-network.yaml
   git commit -m 'add outputs to network template' templates/cafe-network.yaml
   git push
   ```
3. O pipeline roda de novo → CloudFormation atualiza a pilha.
4. **CloudFormation → update-cafe-network → Outputs** mostra:
   | Nome | Export name |
   |------|-------------|
   | PublicSubnet | `update-cafe-network-SubnetID` |
   | VpcId | `update-cafe-network-VpcID` |

## Tarefa 7 – Camada de aplicação (`cafe-app.yaml`)
1. No IDE, em `templates`, duplica **`template2.yaml`** → renomeia para **`cafe-app.yaml`**.
2. Abre o `cafe-app.yaml`. Na seção **Parameters**, adiciona um 3º parâmetro de tipo de instância:
   ```yaml
   InstanceTypeParameter:
     Type: String
     Default: t2.small
     AllowedValues:
       - t2.micro
       - t2.small
       - t3.micro
       - t3.small
     Description: Choose the EC2 instance type (t2.micro, t2.small, t3.micro, t3.small). Default t2.small.
   ```
3. Na seção **Resources**, adiciona o recurso da instância (ID lógico **CafeInstance**):
   ```yaml
   CafeInstance:
     Type: AWS::EC2::Instance
     Properties:
       ImageId: !Ref LatestAmiId
       InstanceType: !Ref InstanceTypeParameter
       KeyName: !FindInMap [RegionMap, !Ref "AWS::Region", keypair]
       IamInstanceProfile: CafeRole
       NetworkInterfaces:
         - DeviceIndex: '0'
           AssociatePublicIpAddress: 'true'
           SubnetId: !ImportValue
             'Fn::Sub': '${CafeNetworkParameter}-SubnetID'
           GroupSet:
             - !Ref CafeSG
       Tags:
         - Key: Name
           Value: Cafe Web Server
       UserData:
         Fn::Base64:
           !Sub |
             #!/bin/bash
             yum -y update
             yum install -y httpd mariadb-server wget
             amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2
             systemctl enable httpd
             systemctl start httpd
             systemctl enable mariadb
             systemctl start mariadb
             wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/15-lab-mod11-challenge-CFn/s3/cafe-app.sh
             chmod +x cafe-app.sh
             ./cafe-app.sh
   ```
   Salva.
4. Valida:
   ```bash
   aws cloudformation validate-template --template-body file:///home/ec2-user/environment/CFTemplatesRepo/templates/cafe-app.yaml
   ```
   Voltou JSON com os 3 parâmetros = ok.
5. Envia pro CodeCommit:
   ```bash
   git add templates/cafe-app.yaml
   git commit -m 'initial commit of app template' templates/cafe-app.yaml
   git push
   ```
6. Console → **CodePipeline → CafeAppPipeline**: espera **Deploy = Succeeded**.
7. **CloudFormation → update-cafe-app** com **CREATE_COMPLETE**.
8. **EC2**: vê a instância **Cafe Web Server**. Quando passar **2/2 checks**, abre:
   `http://<IP-PÚBLICO>/cafe` → site dinâmico aparece.

> Responde **Perguntas 4, 5 e 6** agora (ver `Desafio-Respostas.md`).

---

# DESAFIO 4 — Duplicar tudo em us-west-2 (Oregon)

## Tarefa 7 (parte 2) – Rede + App em outra Região
1. No terminal, cria a **rede** em Oregon:
   ```bash
   aws cloudformation create-stack --stack-name update-cafe-network --template-body file:///home/ec2-user/environment/CFTemplatesRepo/templates/cafe-network.yaml --region us-west-2
   ```
   Saiu `StackId` = ok.
2. Console → **CloudFormation** → muda a Região para **US West (Oregon) us-west-2** → `update-cafe-network` chega a **CREATE_COMPLETE**.
3. Console → **VPC** (em **us-west-2**): confirma os recursos de rede.
4. Console → **EC2** (em **us-west-2**) → **Key Pairs** → **Create key pair**:
   - Nome: **`cafe-oregon`** → **Create key pair**.
   - (O `cafe-app.yaml` usa o mapeamento `RegionMap`: em `us-west-2` ele exige a chave `cafe-oregon`.)
5. Copia o `cafe-app.yaml` para o bucket de repositório (troca `<repobucket-bucketname>` pelo nome real, contém `repobucket`):
   ```bash
   aws s3 cp templates/cafe-app.yaml s3://<repobucket-bucketname>/
   ```
6. Console → **S3** → seleciona o objeto `cafe-app.yaml` → **Copy URL** (URL do objeto).
7. Console → **CloudFormation** (em **us-west-2**) → **Create stack → With new resources (standard)**:
   - **Amazon S3 URL**: cola o URL do objeto → **Next**.
   - **Stack name**: um nome qualquer (ex.: `cafe-app-oregon`).
   - **InstanceType**: escolhe **t3.micro** (dá pra escolher porque virou parâmetro).
   - **Next** → **Next** → aceita padrões → **Submit**.
8. Espera **CREATE_COMPLETE**.
9. Console → **EC2** (us-west-2): vê a instância. Note que usa a chave **cafe-oregon** e tipo **t3.micro**.
10. Quando subir, abre `http://<IP-PÚBLICO>/cafe` → site mostra **Região us-west-2** (o 1º servidor estava em us-east-1).

---

## Enviar
1. Responde as **6 perguntas** (ver `Desafio-Respostas.md`).
2. Topo das instruções: **Submit / Enviar** → **Sim** (pode reenviar quantas vezes quiser).
3. **End Lab → Sim**.

---

## Checklist
- [ ] `S3.yaml` criado → `create-stack CreateBucket` → bucket criado na Região padrão
- [ ] `S3.yaml` com `DeletionPolicy: Retain` + `WebsiteConfiguration/IndexDocument` + Output `WebsiteURL` → `update-stack` → site abre
- [ ] `git clone CFTemplatesRepo` ok (`working tree clean`)
- [ ] `cafe-network.yaml` (duplicado de template1) → commit/push → **CafeNetworkPipeline** Succeeded → `update-cafe-network` CREATE_COMPLETE
- [ ] Outputs com Export `-SubnetID` e `-VpcID` adicionados → push → pilha atualizada
- [ ] `cafe-app.yaml` (duplicado de template2): parâmetro de tipo (t2.micro/t2.small/t3.micro/t3.small, default t2.small) + recurso `CafeInstance` (ImageId, InstanceType, KeyName FindInMap, IamInstanceProfile CafeRole, NetworkInterfaces, Tag Name=Cafe Web Server, UserData)
- [ ] validate-template ok → push → **CafeAppPipeline** Succeeded → `http://<IP>/cafe` abre
- [ ] Oregon: `create-stack ... --region us-west-2` (rede) + key pair `cafe-oregon` + upload do `cafe-app.yaml` no bucket repobucket + Create stack via S3 URL com InstanceType t3.micro
- [ ] 2º site em us-west-2 abre e mostra a Região us-west-2
