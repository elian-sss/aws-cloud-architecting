# Modulo 11 - Challenge Lab: Automatizar a Implantação da Infraestrutura

> **Tipo:** Challenge Lab (Desafio — sem instruções passo a passo dentro do lab)
> **Versão do curso:** AWS Academy Cloud Architecting v3.x
> **ID interno do lab:** `15-lab-mod11-challenge-CFn`
> **Tempo estimado:** 90 a 120 minutos
> **Dificuldade:** Intermediária

---

## Objetivo e Cenário

### Contexto

A **cafeteria fictícia ("the cafe")** precisa expandir para novas regiões AWS para atender novas localizações em diferentes países. Até agora, toda a infraestrutura foi criada manualmente no Console AWS — processo lento, inconsistente e propenso a erros.

**Sofia**, a arquiteta de nuvem da cafeteria, decide automatizar tudo usando **Infrastructure as Code (IaC)** com **AWS CloudFormation**. O objetivo é criar templates reutilizáveis que provisionem a infraestrutura de forma reproduzível em qualquer região.

### O que você vai construir

Ao concluir este challenge lab, você terá:

1. Criado um template CloudFormation YAML para provisionar uma **camada de rede** (VPC, subnet pública, Internet Gateway, Route Table)
2. Criado um template CloudFormation YAML para provisionar uma **camada de aplicação** (Security Group + instância EC2 com LAMP stack)
3. Usado **AWS CodeCommit** (Git) para versionar os templates
4. Usado **AWS CodePipeline** para automatizar o deploy das stacks quando os templates são atualizados no repositório
5. Replicado toda a infraestrutura em uma **segunda região AWS** (us-west-2 / Oregon)

### Diagrama simplificado da arquitetura final

```
us-east-1 (N. Virginia)
┌──────────────────────────────────────────────────────┐
│  VPC: 10.0.0.0/16                                    │
│  ┌────────────────────────────────────────────────┐  │
│  │  Public Subnet: 10.0.0.0/24                    │  │
│  │  ┌──────────────────────┐                      │  │
│  │  │  EC2 (Amazon Linux 2)│ ← LAMP + cafe-app   │  │
│  │  │  SG: TCP 80 + TCP 22 │                      │  │
│  │  └──────────────────────┘                      │  │
│  └────────────────────────────────────────────────┘  │
│  Internet Gateway ↔ Route Table (0.0.0.0/0 → IGW)   │
└──────────────────────────────────────────────────────┘
         ↕ replicado via CloudFormation
us-west-2 (Oregon) — mesma arquitetura
```

---

## Pré-requisitos: Iniciar o Lab no AWS Academy

### Passo 1 — Abrir o Learner Lab (Vocareum)

1. Acesse o portal do seu curso no **Canvas** (LMS da sua instituição).
2. No menu lateral esquerdo, clique em **AWS Academy Learner Lab** (ou no módulo correspondente).
3. Na página do Learner Lab, clique no botão azul **"Start Lab"** (canto superior direito ou central).
4. Aguarde: a **bolinha/círculo** ao lado de "AWS" ficar **VERDE**. Isso pode levar de 1 a 3 minutos.
   - Vermelho = lab parado
   - Amarelo/laranja = inicializando
   - Verde = pronto para uso
5. Com a bolinha verde, clique em **"AWS"** (link azul) para abrir o Console AWS em uma nova aba.

### Passo 2 — Verificar a região

1. No Console AWS, olhe para o **canto superior direito** da barra de navegação.
2. Confirme que a região está definida como **"US East (N. Virginia) us-east-1"**.
3. Se estiver em outra região, clique no nome da região e selecione **"US East (N. Virginia)"**.

> **Importante:** O AWS Academy Learner Lab usa a região **us-east-1** por padrão. Não altere a região no início — você vai trabalhar nela nas primeiras tarefas e só vai mudar para us-west-2 no Challenge 4.

### Passo 3 — Abrir o terminal do Cloud9 (ou CloudShell)

Muitos comandos neste lab são executados via terminal. Você pode usar:

**Opção A — AWS CloudShell (mais simples):**
1. Na barra de navegação do Console AWS, clique no ícone de terminal **">_"** (CloudShell), ao lado do ícone de busca.
2. Aguarde o ambiente inicializar (aparece um terminal preto).

**Opção B — AWS Cloud9 (se disponível no lab):**
1. Na barra de busca do Console AWS, digite **"Cloud9"** e clique no serviço.
2. Clique em **"Open"** no ambiente existente chamado algo como `CafeDevEnvironment`.

---

## Challenge 1: Criar um Bucket S3 via CloudFormation

Neste primeiro desafio, você vai criar um template CloudFormation para provisionar um bucket S3 configurado para hospedagem de site estático.

### Tarefa 1.1 — Criar o arquivo S3.yaml

No terminal (CloudShell ou Cloud9), execute os comandos abaixo para criar o arquivo de template:

```bash
# Criar o diretório de trabalho (se não existir)
mkdir -p ~/challenge-lab && cd ~/challenge-lab

# Criar o arquivo S3.yaml
cat > S3.yaml << 'EOF'
AWSTemplateFormatVersion: "2010-09-09"
Description: "Cafe - Template para bucket S3 com hospedagem de site estatico"

Resources:

  S3Bucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain           # O bucket NAO sera deletado ao deletar a stack
    Properties:
      WebsiteConfiguration:
        IndexDocument: index.html    # Pagina principal do site estatico
EOF

echo "Arquivo S3.yaml criado com sucesso!"
cat S3.yaml
```

### Tarefa 1.2 — Implantar a stack S3 via AWS CLI

```bash
# Criar a stack CloudFormation a partir do template
aws cloudformation create-stack \
  --stack-name CreateBucket \
  --template-body file://S3.yaml \
  --region us-east-1

# Aguardar a criação completar (opcional, mas útil)
aws cloudformation wait stack-create-complete \
  --stack-name CreateBucket \
  --region us-east-1

echo "Stack criada! Verificando..."

# Ver os detalhes da stack
aws cloudformation describe-stacks \
  --stack-name CreateBucket \
  --region us-east-1 \
  --query "Stacks[0].StackStatus"
```

O resultado esperado é `"CREATE_COMPLETE"`.

### Tarefa 1.3 — Verificar a stack no Console AWS

1. Na barra de busca do Console AWS, digite **"CloudFormation"** e clique no serviço.
2. Na lista de stacks, você verá **"CreateBucket"** com status **"CREATE_COMPLETE"** (fundo verde).
3. Clique no nome **"CreateBucket"** para ver os detalhes.
4. Clique na aba **"Resources"** — você verá o bucket S3 listado.
5. Clique no link do bucket para abrir o S3.

> **Nota:** O `DeletionPolicy: Retain` significa que, mesmo se você deletar a stack CloudFormation, o bucket S3 permanecerá. Isso é útil para proteger dados importantes.

---

## Challenge 2: Versionar os Templates no AWS CodeCommit

Neste desafio, você vai armazenar os templates CloudFormation em um repositório Git no AWS CodeCommit. O repositório já existe no ambiente do lab — você só precisa cloná-lo e adicionar os arquivos.

### Tarefa 2.1 — Localizar o repositório CodeCommit

1. Na barra de busca do Console AWS, digite **"CodeCommit"** e clique no serviço.
2. Você verá um repositório chamado **`CFTemplatesRepo`** já criado pelo lab.
3. Clique no nome do repositório.
4. Clique em **"Clone URL"** → **"Clone HTTPS"** para copiar a URL.
   - A URL terá o formato: `https://git-codecommit.us-east-1.amazonaws.com/v1/repos/CFTemplatesRepo`

### Tarefa 2.2 — Configurar credenciais Git e clonar o repositório

No terminal (CloudShell ou Cloud9):

```bash
# Configurar identidade Git (obrigatório para commits)
git config --global user.name "estudante"
git config --global user.email "estudante@exemplo.com"

# Mover para o diretório home
cd ~

# Clonar o repositório CodeCommit
# (O ambiente do lab já tem credenciais configuradas via IAM Role)
git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/CFTemplatesRepo

# Entrar no diretório clonado
cd CFTemplatesRepo

# Verificar conteúdo atual (pode estar vazio)
ls -la
```

### Tarefa 2.3 — Copiar os templates para o repositório e fazer commit

```bash
# Copiar o S3.yaml criado anteriormente
cp ~/challenge-lab/S3.yaml .

# Ver status do Git
git status

# Adicionar o arquivo ao staging area
git add S3.yaml

# Verificar o que será commitado
git status

# Criar o commit
git commit -m "Adiciona template S3 para bucket de site estatico"

# Enviar para o CodeCommit
git push

echo "Templates enviados para o CodeCommit!"
```

### Tarefa 2.4 — Verificar no Console CodeCommit

1. Volte para o Console AWS → **CodeCommit** → **CFTemplatesRepo**.
2. Clique em **"Code"** (menu lateral esquerdo do repositório).
3. Você verá o arquivo `S3.yaml` listado com a data e mensagem do commit.

---

## Challenge 3: Camada de Rede e Aplicação via CodePipeline

Este é o desafio principal. Você vai criar dois templates CloudFormation — um para a rede e outro para a aplicação — e o CodePipeline vai automaticamente criar as stacks quando você fizer `git push`.

### Visão geral do fluxo

```
Você edita template → git push → CodeCommit → CodePipeline detecta mudança
   → CloudFormation cria/atualiza a stack → Infraestrutura atualizada
```

### Tarefa 3.1 — Verificar os pipelines existentes

1. Na barra de busca, digite **"CodePipeline"** e clique no serviço.
2. Você verá dois pipelines já criados pelo lab:
   - **`CafeNetworkPipeline`** — monitora `cafe-network.yaml` e cria a stack `update-cafe-network`
   - **`CafeAppPipeline`** — monitora `cafe-app.yaml` e cria a stack da aplicação
3. Clique em cada pipeline para entender sua estrutura:
   - **Source:** CodeCommit (`CFTemplatesRepo`)
   - **Deploy:** CloudFormation (cria/atualiza stack)

> **Atenção:** Esses pipelines já estão configurados e prontos. Você só precisa criar os arquivos de template corretos e fazer `git push` — o pipeline cuida do resto automaticamente.

---

### Tarefa 3.2 — Criar o template de rede (cafe-network.yaml)

No terminal, dentro do diretório `~/CFTemplatesRepo`:

```bash
cd ~/CFTemplatesRepo

cat > cafe-network.yaml << 'EOF'
AWSTemplateFormatVersion: 2010-09-09

Description: Template de Rede - Cafeteria (VPC, Subnet Publica, IGW, Route Table)

Resources:

  # =========================================================
  # VPC PRINCIPAL
  # =========================================================
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16          # Bloco CIDR da VPC (65.536 enderecos IP)
      EnableDnsSupport: true           # Habilita resolucao DNS dentro da VPC
      EnableDnsHostnames: true         # Habilita hostnames DNS para instancias
      Tags:
        - Key: Name
          Value: Cafe VPC

  # =========================================================
  # INTERNET GATEWAY
  # Permite comunicacao entre a VPC e a internet
  # =========================================================
  IGW:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: Cafe IGW

  # Anexa o Internet Gateway a VPC
  VPCtoIGWConnection:
    Type: AWS::EC2::VPCGatewayAttachment
    DependsOn:
      - IGW
      - VPC
    Properties:
      InternetGatewayId: !Ref IGW     # Referencia ao IGW criado acima
      VpcId: !Ref VPC                 # Referencia a VPC criada acima

  # =========================================================
  # ROUTE TABLE PUBLICA
  # Tabela de rotas para a subnet publica
  # =========================================================
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    DependsOn: VPC
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: Cafe Public Route Table

  # Rota padrao: todo trafego (0.0.0.0/0) vai para o IGW
  PublicRoute:
    Type: AWS::EC2::Route
    DependsOn:
      - PublicRouteTable
      - VPCtoIGWConnection            # Aguarda o IGW estar anexado
    Properties:
      DestinationCidrBlock: 0.0.0.0/0  # Qualquer destino...
      GatewayId: !Ref IGW              # ...passa pelo Internet Gateway
      RouteTableId: !Ref PublicRouteTable

  # =========================================================
  # SUBNET PUBLICA
  # Sub-rede com acesso direto a internet
  # =========================================================
  PublicSubnet:
    Type: AWS::EC2::Subnet
    DependsOn: VPC
    Properties:
      VpcId: !Ref VPC
      MapPublicIpOnLaunch: true        # Instancias recebem IP publico automaticamente
      CidrBlock: 10.0.0.0/24           # 256 enderecos IP (10.0.0.0 a 10.0.0.255)
      AvailabilityZone: !Select        # Seleciona a primeira AZ da regiao atual
        - 0
        - !GetAZs
          Ref: AWS::Region
      Tags:
        - Key: Name
          Value: Cafe Public Subnet

  # Associa a subnet publica a route table publica
  PublicRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    DependsOn:
      - PublicRouteTable
      - PublicSubnet
    Properties:
      RouteTableId: !Ref PublicRouteTable
      SubnetId: !Ref PublicSubnet

# =========================================================
# OUTPUTS
# Valores exportados para uso por outras stacks (como cafe-app.yaml)
# =========================================================
Outputs:

  PublicSubnet:
    Description: ID da subnet publica para servidores web
    Value:
      Ref: PublicSubnet
    Export:
      Name:
        'Fn::Sub': '${AWS::StackName}-SubnetID'   # Exporta como: update-cafe-network-SubnetID

  VpcId:
    Description: ID da VPC criada
    Value:
      Ref: VPC
    Export:
      Name:
        'Fn::Sub': '${AWS::StackName}-VpcID'       # Exporta como: update-cafe-network-VpcID
EOF

echo "Arquivo cafe-network.yaml criado!"
```

### Tarefa 3.3 — Enviar o template de rede para o CodeCommit

```bash
# Verificar o que mudou
git status

# Adicionar o novo arquivo
git add cafe-network.yaml

# Criar commit
git commit -m "Adiciona template de rede VPC para a cafeteria"

# Fazer push — isso vai disparar o CafeNetworkPipeline automaticamente!
git push

echo "Push realizado! O pipeline vai criar a stack de rede agora."
```

### Tarefa 3.4 — Monitorar o pipeline e a stack de rede

1. No Console AWS, vá para **CodePipeline**.
2. Clique em **`CafeNetworkPipeline`**.
3. Observe as etapas:
   - **Source** — em azul "In Progress" → depois "Succeeded"
   - **Deploy** — em azul "In Progress" → depois "Succeeded"
4. Enquanto aguarda, vá para **CloudFormation** → observe a stack **`update-cafe-network`** sendo criada.
5. Clique na stack → aba **"Events"** → você vê cada recurso sendo criado em tempo real.
6. Aguarde o status ficar **CREATE_COMPLETE** (fundo verde).

### Tarefa 3.5 — Verificar os Outputs da stack de rede

1. Clique na stack **`update-cafe-network`**.
2. Clique na aba **"Outputs"**.
3. Você verá dois valores exportados:
   - `PublicSubnet` → ID da subnet (algo como `subnet-0abc123...`)
   - `VpcId` → ID da VPC (algo como `vpc-0xyz456...`)
4. **Anote esses valores** — você vai precisar deles para verificar a aplicação.

---

### Tarefa 3.6 — Criar o template de aplicação (cafe-app.yaml)

```bash
cd ~/CFTemplatesRepo

cat > cafe-app.yaml << 'EOF'
AWSTemplateFormatVersion: 2010-09-09
Description: Template de Aplicacao - Cafeteria (Security Group + EC2 com LAMP stack)

# =========================================================
# PARAMETROS
# Valores que o usuario pode personalizar ao criar a stack
# =========================================================
Parameters:

  LatestAmiId:
    # Busca automaticamente a AMI mais recente do Amazon Linux 2 via SSM Parameter Store
    # Funciona em QUALQUER regiao sem precisar hardcodar o AMI ID
    Type: 'AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>'
    Default: '/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2'

  CafeNetworkParameter:
    # Nome da stack de rede — usado para importar os Outputs (VPC ID e Subnet ID)
    Type: String
    Default: update-cafe-network

  InstanceTypeParameter:
    Description: Escolha o tipo de instancia EC2. Padrao e t2.small.
    Type: String
    Default: t2.small
    AllowedValues:
      - t2.micro
      - t2.small
      - t3.micro
      - t3.small

# =========================================================
# MAPPINGS
# Tabela de valores fixos por regiao
# Aqui mapeia qual key pair usar em cada regiao
# =========================================================
Mappings:

  RegionMap:
    us-east-1:
      "keypair": "vockey"           # Key pair padrao do AWS Academy em N. Virginia
    us-west-2:
      "keypair": "cafe-oregon"      # Key pair criado manualmente para Oregon

# =========================================================
# RECURSOS
# =========================================================
Resources:

  # -------------------------------------------------------
  # SECURITY GROUP
  # Firewall virtual para a instancia EC2
  # -------------------------------------------------------
  CafeSG:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: Permite acesso SSH (22) e HTTP (80)
      # Importa o VPC ID da stack de rede via Cross-Stack Reference
      VpcId: !ImportValue
        'Fn::Sub': '${CafeNetworkParameter}-VpcID'
      Tags:
        - Key: Name
          Value: CafeSG
      SecurityGroupIngress:
        # Regra 1: Permite HTTP (porta 80) de qualquer IP
        - IpProtocol: tcp
          FromPort: '80'
          ToPort: '80'
          CidrIp: 0.0.0.0/0
        # Regra 2: Permite SSH (porta 22) de qualquer IP
        # Em producao, restrinja ao seu IP: ex. 203.0.113.0/32
        - IpProtocol: tcp
          FromPort: '22'
          ToPort: '22'
          CidrIp: 0.0.0.0/0

  # -------------------------------------------------------
  # INSTANCIA EC2
  # Servidor web com LAMP stack (Linux + Apache + MariaDB + PHP)
  # -------------------------------------------------------
  CafeInstance:
    Type: "AWS::EC2::Instance"
    Properties:
      # Usa a AMI mais recente do Amazon Linux 2 (via SSM Parameter)
      ImageId: !Ref LatestAmiId

      # Tipo de instancia (definido pelo parametro)
      InstanceType: !Ref InstanceTypeParameter

      # Key pair: buscado do RegionMap conforme a regiao atual
      KeyName: !FindInMap [RegionMap, !Ref "AWS::Region", keypair]

      # IAM Instance Profile pre-existente no ambiente do lab
      # Da permissao para a instancia acessar SSM Parameter Store
      IamInstanceProfile: CafeRole

      NetworkInterfaces:
        - DeviceIndex: '0'
          AssociatePublicIpAddress: 'true'   # Recebe IP publico automaticamente
          # Importa o Subnet ID da stack de rede
          SubnetId: !ImportValue
            'Fn::Sub': '${CafeNetworkParameter}-SubnetID'
          # Associa ao Security Group criado acima
          GroupSet:
            - !Ref CafeSG

      # UserData: script executado na primeira inicializacao da instancia
      # Instala e configura o LAMP stack + aplicacao da cafeteria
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

# =========================================================
# OUTPUTS
# Valores exibidos apos a criacao da stack
# =========================================================
Outputs:

  WebServerPublicIP:
    Description: Endereco IP publico do servidor web da cafeteria
    Value: !GetAtt 'CafeInstance.PublicIp'
EOF

echo "Arquivo cafe-app.yaml criado!"
```

### Tarefa 3.7 — Enviar o template de aplicação para o CodeCommit

```bash
cd ~/CFTemplatesRepo

git status
git add cafe-app.yaml
git commit -m "Adiciona template de aplicacao EC2 com LAMP stack para a cafeteria"
git push

echo "Push realizado! O CafeAppPipeline vai criar a stack de aplicacao agora."
```

### Tarefa 3.8 — Monitorar o pipeline de aplicação

1. No Console AWS, vá para **CodePipeline** → clique em **`CafeAppPipeline`**.
2. Acompanhe as etapas até ambas ficarem com status **"Succeeded"** (verde).
3. Vá para **CloudFormation** → você verá uma nova stack com status **CREATE_COMPLETE**.

### Tarefa 3.9 — Verificar o site da cafeteria

1. Clique na stack da aplicação → aba **"Outputs"**.
2. Copie o valor de **`WebServerPublicIP`**.
3. Abra uma nova aba do navegador e acesse: `http://SEU-IP-AQUI/cafe`
   - Substitua `SEU-IP-AQUI` pelo IP copiado.
4. O site da cafeteria deve aparecer com o menu de itens.

> **Se o site não carregar:** Aguarde 3 a 5 minutos. O UserData demora para executar após a instância iniciar. Recarregue a página.

---

## Challenge 4: Replicar a Infraestrutura em uma Segunda Região

Neste último challenge, você vai implantar a mesma infraestrutura em **us-west-2 (Oregon)**, demonstrando a portabilidade dos templates CloudFormation.

### Tarefa 4.1 — Criar o key pair na região Oregon

1. No Console AWS, **mude a região** para **"US West (Oregon) us-west-2"** (canto superior direito).
2. Na barra de busca, digite **"EC2"** e clique no serviço.
3. No menu lateral esquerdo, em "Network & Security", clique em **"Key Pairs"**.
4. Clique em **"Create key pair"**.
5. Preencha os campos:
   - **Name:** `cafe-oregon`
   - **Key pair type:** RSA
   - **Private key file format:** .pem
6. Clique em **"Create key pair"**.
7. O arquivo `.pem` será baixado automaticamente. Guarde-o em local seguro.

### Tarefa 4.2 — Implantar a stack de rede em Oregon via CLI

**Mude de volta para o terminal** e execute:

```bash
# Implantar a stack de rede na regiao Oregon
aws cloudformation create-stack \
  --stack-name update-cafe-network \
  --template-body file://~/CFTemplatesRepo/cafe-network.yaml \
  --region us-west-2

# Aguardar a criação (pode demorar 1-2 minutos)
aws cloudformation wait stack-create-complete \
  --stack-name update-cafe-network \
  --region us-west-2

echo "Stack de rede criada em Oregon!"

# Verificar o status
aws cloudformation describe-stacks \
  --stack-name update-cafe-network \
  --region us-west-2 \
  --query "Stacks[0].StackStatus"
```

### Tarefa 4.3 — Fazer upload do template de aplicação para o S3

O CloudFormation em Oregon vai precisar do template `cafe-app.yaml`. Vamos fazer upload para um bucket S3 acessível por ambas as regiões:

```bash
# Descobrir o nome do bucket S3 do lab (geralmente já existe um bucket)
aws s3 ls --region us-east-1

# Fazer upload do template para o S3
# Substitua "SEU-BUCKET" pelo nome do bucket S3 que apareceu acima
# Ou crie um bucket novo em us-west-2:
aws s3 mb s3://cafe-templates-oregon-$(date +%s) --region us-west-2
BUCKET_NAME=$(aws s3 ls --region us-west-2 | grep "cafe-templates-oregon" | awk '{print $3}')

aws s3 cp ~/CFTemplatesRepo/cafe-app.yaml s3://$BUCKET_NAME/ --region us-west-2

# Obter a URL do template
echo "URL do template: https://$BUCKET_NAME.s3.us-west-2.amazonaws.com/cafe-app.yaml"
```

### Tarefa 4.4 — Implantar a stack de aplicação em Oregon via Console AWS

1. No Console AWS, confirme que a região está em **"US West (Oregon) us-west-2"**.
2. Na barra de busca, digite **"CloudFormation"** e clique no serviço.
3. Clique em **"Create stack"** → **"With new resources (standard)"**.
4. Em **"Specify template"**:
   - Selecione **"Amazon S3 URL"**
   - Cole a URL do template (obtida no passo anterior)
5. Clique em **"Next"**.
6. Em **"Stack name"**, digite: `update-cafe-app`
7. Em **"Parameters"**, verifique:
   - **LatestAmiId:** mantenha o valor padrão (SSM busca automaticamente a AMI correta para Oregon)
   - **CafeNetworkParameter:** `update-cafe-network`
   - **InstanceTypeParameter:** `t2.small`
8. Clique em **"Next"**.
9. Na página de configurações avançadas, deixe tudo padrão. Clique em **"Next"**.
10. Na página de revisão, marque a caixa **"I acknowledge that AWS CloudFormation might create IAM resources."** (se aparecer).
11. Clique em **"Submit"** (ou **"Create stack"**).

### Tarefa 4.5 — Verificar o site da cafeteria em Oregon

1. Aguarde a stack `update-cafe-app` ficar com status **CREATE_COMPLETE**.
2. Clique na stack → aba **"Outputs"**.
3. Copie o valor de **`WebServerPublicIP`**.
4. Acesse: `http://SEU-IP-OREGON/cafe`
5. O site da cafeteria deve aparecer — desta vez rodando em Oregon!

---

## Encerrar o Lab

> **Atenção:** Não encerre o lab antes de verificar que todas as tarefas foram concluídas. O ambiente é destruído ao encerrar.

### Limpeza manual (opcional, antes de encerrar)

Se quiser praticar a limpeza de recursos:

```bash
# Deletar stacks em us-west-2 (ordem importa: app antes de network)
aws cloudformation delete-stack --stack-name update-cafe-app --region us-west-2
aws cloudformation wait stack-delete-complete --stack-name update-cafe-app --region us-west-2

aws cloudformation delete-stack --stack-name update-cafe-network --region us-west-2
aws cloudformation wait stack-delete-complete --stack-name update-cafe-network --region us-west-2

echo "Stacks de Oregon deletadas!"

# Deletar stacks em us-east-1 (app antes de network)
# CUIDADO: O pipeline pode recriar se você fizer push novamente
aws cloudformation delete-stack --stack-name update-cafe-app --region us-east-1
aws cloudformation delete-stack --stack-name update-cafe-network --region us-east-1
aws cloudformation delete-stack --stack-name CreateBucket --region us-east-1

echo "Limpeza concluida!"
```

### Encerrar o Learner Lab

1. Volte para o portal do Learner Lab no Canvas (Vocareum).
2. Clique no botão **"End Lab"**.
3. Confirme clicando em **"Yes"** na janela de confirmação.
4. Aguarde a bolinha ficar **VERMELHA** — isso confirma que o lab foi encerrado.

> **Nota sobre o `DeletionPolicy: Retain`:** O bucket S3 criado no Challenge 1 pode persistir mesmo após encerrar o lab, pois tem `DeletionPolicy: Retain`. Em um ambiente de produção, você precisaria deletá-lo manualmente para evitar custos.

---

## Resumo do que foi aprendido

| Conceito | Onde Aplicado |
|---|---|
| AWS CloudFormation — Templates YAML | Todos os challenges |
| Recursos: VPC, Subnet, IGW, Route Table, SG, EC2 | cafe-network.yaml + cafe-app.yaml |
| `DeletionPolicy: Retain` | S3.yaml |
| `Outputs` e `Export` para Cross-Stack References | cafe-network.yaml |
| `!ImportValue` para consumir exports | cafe-app.yaml |
| `Parameters` com `AllowedValues` | cafe-app.yaml |
| `Mappings` com `!FindInMap` | cafe-app.yaml (key pairs por região) |
| `!Select` + `!GetAZs` | cafe-network.yaml (AZ automática) |
| SSM Parameter Store para AMI ID | cafe-app.yaml (LatestAmiId) |
| `Fn::Base64` para UserData | cafe-app.yaml (LAMP stack) |
| AWS CodeCommit — repositório Git | Challenge 2 |
| AWS CodePipeline — CI/CD para IaC | Challenge 3 |
| Deploy multi-região | Challenge 4 |

---

## Solução de Problemas

### Problema: Pipeline falhou com erro "Template format error"

**Causa:** Erro de indentação no arquivo YAML (YAML é sensível a espaços).
**Solução:**
```bash
# Validar o template antes de fazer push
aws cloudformation validate-template \
  --template-body file://~/CFTemplatesRepo/cafe-network.yaml

aws cloudformation validate-template \
  --template-body file://~/CFTemplatesRepo/cafe-app.yaml
```
Se houver erro, a mensagem vai indicar o problema. Corrija e faça novo push.

---

### Problema: Stack falhou com "Export already exists"

**Causa:** Já existe uma stack exportando o mesmo nome (ex.: outra stack `update-cafe-network`).
**Solução:** Delete a stack antiga antes de criar a nova:
```bash
aws cloudformation delete-stack --stack-name update-cafe-network --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name update-cafe-network --region us-east-1
```

---

### Problema: Site da cafeteria não abre

**Causas possíveis e soluções:**

1. **UserData ainda executando:** Aguarde 5 minutos e recarregue.
2. **URL errada:** O formato correto é `http://IP/cafe` (com `/cafe` no final, sem HTTPS).
3. **Security Group bloqueando:** Verifique no Console EC2 → Security Groups → CafeSG → Inbound rules (porta 80 de 0.0.0.0/0).
4. **EC2 ainda inicializando:** Verifique no Console EC2 se a instância está com "Status checks: 2/2 checks passed".

---

### Problema: Erro "ImportValue could not be resolved" na stack de aplicação

**Causa:** A stack de rede ainda não foi criada ou não tem os Outputs corretos.
**Solução:**
1. Verifique se a stack `update-cafe-network` existe com status `CREATE_COMPLETE`.
2. Verifique se ela tem os Outputs `PublicSubnet` e `VpcId` na aba Outputs.
3. Confirme que o parâmetro `CafeNetworkParameter` no cafe-app.yaml está com o valor `update-cafe-network`.

---

### Problema: Erro no git push "Authentication failed"

**Causa:** Credenciais do CodeCommit não configuradas corretamente.
**Solução no Cloud9/CloudShell do lab:** O ambiente já tem credenciais via IAM Role. Tente:
```bash
# Verificar a URL remote do repositório
git remote -v

# Se necessário, reconfigurar
git remote set-url origin \
  https://git-codecommit.us-east-1.amazonaws.com/v1/repos/CFTemplatesRepo
```

---

### Problema: Stack em Oregon falha — "IamInstanceProfile 'CafeRole' is invalid"

**Causa:** A role `CafeRole` não existe automaticamente em us-west-2 no ambiente do lab.
**Solução:** Verifique se o lab cria a role em Oregon automaticamente. Se não, remova temporariamente a linha `IamInstanceProfile: CafeRole` do template (a instância funcionará, mas sem permissões SSM).

---

*Material de estudo criado para AWS Academy Cloud Architecting v3.x — Módulo 11 Challenge Lab*
*Baseado nos recursos públicos da AWS Academy e documentação oficial da AWS CloudFormation*
