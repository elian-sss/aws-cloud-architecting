# Modulo 11 - Respostas do Challenge Lab: Automatizar a Implantação da Infraestrutura

> **Aviso importante:** As perguntas exatas do seu lab podem variar conforme a versão e configuração da sua turma.
> As respostas abaixo cobrem os conceitos e questões tipicamente avaliados neste challenge.
> **Confirme cada resposta no seu Canvas antes de submeter.**

---

## Bloco 1 — Perguntas sobre CloudFormation e Templates

---

### Pergunta 1
**O que é Infrastructure as Code (IaC) e qual é a principal vantagem de usar AWS CloudFormation para provisionar infraestrutura?**

**Resposta:**
Infrastructure as Code (IaC) é a prática de gerenciar e provisionar infraestrutura de TI por meio de arquivos de configuração legíveis por humanos e processáveis por máquinas (como YAML ou JSON), em vez de configuração manual via console ou scripts ad-hoc.

A principal vantagem do AWS CloudFormation é a **reprodutibilidade**: o mesmo template pode ser usado para criar infraestrutura idêntica em múltiplas regiões, contas ou ambientes (dev, test, prod) com um único comando, eliminando inconsistências causadas por configuração manual.

**Outras vantagens relevantes:**
- **Gerenciamento de estado:** CloudFormation rastreia todos os recursos criados na stack e garante que uma atualização do template modifique apenas o que mudou.
- **Rollback automático:** Se a criação de um recurso falhar, CloudFormation reverte automaticamente todos os recursos já criados.
- **Gratuidade do serviço:** Você paga apenas pelos recursos provisionados, não pelo uso do CloudFormation em si.
- **Portabilidade:** Um template bem escrito funciona em qualquer região AWS sem modificações (usando `!GetAZs`, SSM Parameter Store para AMI, etc.).

> Confirme no seu Canvas

---

### Pergunta 2
**Qual é a diferença entre `!Ref` e `!GetAtt` no CloudFormation? Dê um exemplo de uso de cada um.**

**Resposta:**

| Função | O que retorna | Quando usar |
|---|---|---|
| `!Ref` | O identificador principal do recurso (geralmente o ID ou nome) | Quando você precisa do ID do recurso para referenciar em outro recurso |
| `!GetAtt` | Um atributo específico do recurso | Quando você precisa de uma propriedade que não é o ID padrão |

**Exemplo `!Ref`:**
```yaml
PublicRoute:
  Type: AWS::EC2::Route
  Properties:
    GatewayId: !Ref IGW          # Retorna o ID do Internet Gateway
    RouteTableId: !Ref PublicRouteTable
```

**Exemplo `!GetAtt`:**
```yaml
Outputs:
  WebServerPublicIP:
    Value: !GetAtt 'CafeInstance.PublicIp'  # Retorna o atributo PublicIp da instância EC2
```

> Confirme no seu Canvas

---

### Pergunta 3
**O que faz o `DeletionPolicy: Retain` no template S3.yaml? Por que ele é usado?**

**Resposta:**
O `DeletionPolicy: Retain` instrui o CloudFormation a **NÃO deletar o recurso** quando a stack for excluída ou quando o recurso for removido do template.

**Comportamento:**
- Sem `DeletionPolicy`: quando a stack é deletada, o bucket S3 também é deletado (e todo o seu conteúdo é perdido).
- Com `DeletionPolicy: Retain`: quando a stack é deletada, o bucket S3 continua existindo na conta AWS. O CloudFormation simplesmente "desassocia" o recurso da stack sem excluí-lo.

**Por que é usado aqui:**
Buckets S3 frequentemente contêm dados importantes (arquivos de site, backups, logs). O `Retain` protege contra perda acidental de dados caso alguém delete a stack sem perceber que o bucket contém dados críticos.

**Implicação:** O bucket precisará ser deletado manualmente depois, se necessário. Isso também significa que ao recriar a stack, o bucket existente pode gerar conflito (nome já em uso).

> Confirme no seu Canvas

---

### Pergunta 4
**O que são "Outputs" em um template CloudFormation e como o `Export` permite o compartilhamento entre stacks (Cross-Stack References)?**

**Resposta:**

**Outputs:** São valores que o CloudFormation exibe após a criação da stack e que podem ser consultados posteriormente. Eles aparecem na aba "Outputs" da stack no Console.

**Export:** Quando um Output tem a propriedade `Export`, o valor fica disponível para outras stacks na mesma conta e região via `!ImportValue`.

**Exemplo no cafe-network.yaml:**
```yaml
Outputs:
  VpcId:
    Value: !Ref VPC
    Export:
      Name: 'update-cafe-network-VpcID'   # Nome de exportação
```

**Consumo no cafe-app.yaml:**
```yaml
CafeSG:
  Properties:
    VpcId: !ImportValue 'update-cafe-network-VpcID'   # Importa o valor exportado
```

**Vantagem:** Permite modularização da infraestrutura em stacks menores e independentes (rede separada da aplicação), mantendo o acoplamento mínimo entre elas.

**Restrição importante:** Enquanto uma stack importa um valor exportado, a stack que exporta **não pode ser deletada** sem primeiro deletar (ou atualizar) a stack importadora.

> Confirme no seu Canvas

---

### Pergunta 5
**Por que o template `cafe-app.yaml` usa `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>` para o parâmetro `LatestAmiId` em vez de hardcodar um AMI ID?**

**Resposta:**
AMI IDs são **específicos por região** — o mesmo Amazon Linux 2 tem IDs diferentes em us-east-1, us-west-2, eu-west-1, etc. Além disso, AMIs são atualizadas periodicamente, então um ID hardcoded pode ficar obsoleto.

Usando `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>` com o caminho `/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2`:

1. **Portabilidade regional:** O CloudFormation automaticamente resolve o AMI ID correto para a região onde a stack está sendo criada.
2. **Sempre atualizado:** Aponta sempre para a versão mais recente do Amazon Linux 2 com as últimas atualizações de segurança.
3. **Sem manutenção:** Não é necessário atualizar o template quando uma nova AMI é lançada.

**Analogia:** É como usar "obter a versão mais recente" no lugar de "versão 1.2.3" — o sistema se mantém atualizado automaticamente.

> Confirme no seu Canvas

---

## Bloco 2 — Perguntas sobre a Rede (cafe-network.yaml)

---

### Pergunta 6
**Quais recursos de rede são criados pelo template `cafe-network.yaml`? Descreva a função de cada um.**

**Resposta:**

| Recurso | Tipo CloudFormation | Função |
|---|---|---|
| **VPC** | `AWS::EC2::VPC` | Rede virtual isolada na AWS. CIDR `10.0.0.0/16` permite até 65.536 endereços IP |
| **Internet Gateway (IGW)** | `AWS::EC2::InternetGateway` | Componente que permite comunicação bidirecional entre a VPC e a internet pública |
| **VPC-IGW Attachment** | `AWS::EC2::VPCGatewayAttachment` | "Liga" o IGW à VPC. Sem esse recurso, o IGW existe mas não tem efeito |
| **Route Table Pública** | `AWS::EC2::RouteTable` | Tabela de decisão de roteamento para a subnet pública |
| **Rota Pública** | `AWS::EC2::Route` | Regra que envia todo tráfego com destino externo (`0.0.0.0/0`) para o IGW |
| **Subnet Pública** | `AWS::EC2::Subnet` | Sub-rede com CIDR `10.0.0.0/24`. Instâncias aqui recebem IP público automático |
| **Associação Subnet-RouteTable** | `AWS::EC2::SubnetRouteTableAssociation` | Aplica a route table pública à subnet pública |

**Fluxo de tráfego resultante:**
```
Internet → IGW → Route Table (0.0.0.0/0 → IGW) → Subnet Pública → EC2
```

> Confirme no seu Canvas

---

### Pergunta 7
**O que significa `MapPublicIpOnLaunch: true` na subnet pública? O que acontece se esse valor for `false`?**

**Resposta:**

`MapPublicIpOnLaunch: true` configura a subnet para **atribuir automaticamente um endereço IPv4 público** a toda instância EC2 lançada nessa subnet.

**Com `true` (como no lab):**
- A instância EC2 recebe um IP público ao ser criada, sem nenhuma configuração adicional.
- O IP público permite acesso direto da internet (sujeito às regras do Security Group).

**Com `false`:**
- A instância recebe apenas um IP privado (ex.: `10.0.0.15`).
- Para acesso externo, seria necessário um Elastic IP (EIP) atribuído manualmente, ou um Load Balancer/NAT Gateway na frente.
- Cenário típico de subnets privadas (bancos de dados, serviços internos).

**No contexto do lab:** A cafeteria precisa que o servidor web seja acessível publicamente pela internet (clientes acessando o site), portanto `true` é o valor correto.

> Confirme no seu Canvas

---

### Pergunta 8
**Por que o template usa `!Select [0, !GetAZs !Ref AWS::Region]` para definir a Availability Zone da subnet, em vez de hardcodar "us-east-1a"?**

**Resposta:**
Hardcodar `us-east-1a` tornaria o template **não portável**: ao implantar em us-west-2 (Oregon), a AZ `us-east-1a` não existe e a stack falharia.

A expressão `!Select [0, !GetAZs !Ref AWS::Region]` funciona assim:
1. `!Ref AWS::Region` → retorna o nome da região atual (ex.: `us-west-2`)
2. `!GetAZs us-west-2` → retorna a lista de AZs disponíveis (ex.: `[us-west-2a, us-west-2b, us-west-2c]`)
3. `!Select [0, ...]` → seleciona o primeiro elemento da lista (ex.: `us-west-2a`)

**Resultado:** O template automaticamente usa a primeira AZ disponível em qualquer região, tornando-o verdadeiramente portável — como demonstrado no Challenge 4 ao implantar em Oregon.

> Confirme no seu Canvas

---

## Bloco 3 — Perguntas sobre Segurança e EC2 (cafe-app.yaml)

---

### Pergunta 9
**Quais portas estão abertas no Security Group `CafeSG`? Para qual intervalo de IPs? Isso representa algum risco de segurança?**

**Resposta:**

| Porta | Protocolo | CIDR de Origem | Serviço |
|---|---|---|---|
| 22 | TCP | `0.0.0.0/0` (qualquer IP) | SSH — acesso remoto ao servidor |
| 80 | TCP | `0.0.0.0/0` (qualquer IP) | HTTP — tráfego web |

**Porta 80 aberta para qualquer IP:** Correto para um servidor web público. Qualquer usuário na internet deve poder acessar o site da cafeteria.

**Porta 22 aberta para qualquer IP (`0.0.0.0/0`):** Representa um **risco de segurança** em produção. Qualquer pessoa na internet pode tentar conexões SSH ao servidor. Em um ambiente real, o correto seria:
- Restringir ao IP do administrador: ex. `203.0.113.50/32`
- Usar AWS Systems Manager Session Manager (sem necessidade de porta 22)
- Usar um Bastion Host em subnet privada

**No contexto do lab:** A abertura ampla é aceitável para fins de aprendizado em ambiente temporário e controlado (AWS Academy Learner Lab que expira automaticamente).

> Confirme no seu Canvas

---

### Pergunta 10
**O que é um `Mapping` no CloudFormation? Como o `RegionMap` no `cafe-app.yaml` determina qual key pair usar?**

**Resposta:**

**Mappings** são tabelas de valores estáticos definidos no template que permitem lookup baseado em chaves. São usados para valores que variam conforme a região, ambiente (dev/prod) ou outro critério.

**Estrutura do RegionMap:**
```yaml
Mappings:
  RegionMap:
    us-east-1:
      "keypair": "vockey"
    us-west-2:
      "keypair": "cafe-oregon"
```

**Uso com `!FindInMap`:**
```yaml
KeyName: !FindInMap [RegionMap, !Ref "AWS::Region", keypair]
```

**Como funciona:**
1. `!Ref "AWS::Region"` → retorna a região atual (ex.: `us-west-2`)
2. `!FindInMap [RegionMap, us-west-2, keypair]` → navega até `RegionMap → us-west-2 → keypair`
3. Resultado: `"cafe-oregon"`

**Resultado prático:**
- Stack criada em **us-east-1** → usa key pair **`vockey`** (pré-existente no lab)
- Stack criada em **us-west-2** → usa key pair **`cafe-oregon`** (criado manualmente no Challenge 4)

> Confirme no seu Canvas

---

### Pergunta 11
**O que é `UserData` na instância EC2? O que o script do UserData faz no `cafe-app.yaml`?**

**Resposta:**

**UserData** é um script que o EC2 executa automaticamente **uma única vez**, na primeira inicialização da instância. É codificado em Base64 (o CloudFormation faz isso automaticamente com `Fn::Base64`).

**O que o script faz no cafe-app.yaml:**

```bash
# 1. Atualiza todos os pacotes do sistema
yum -y update

# 2. Instala Apache (servidor web), MariaDB (banco de dados) e wget
yum install -y httpd mariadb-server wget

# 3. Instala extensões PHP para trabalhar com MariaDB e PHP 7.2
amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2

# 4. Habilita e inicia o Apache para funcionar como serviço (persiste após reboot)
systemctl enable httpd
systemctl start httpd

# 5. Habilita e inicia o MariaDB
systemctl enable mariadb
systemctl start mariadb

# 6. Baixa o script de instalação da aplicação da cafeteria do S3 da AWS
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/.../cafe-app.sh

# 7. Torna o script executável e executa
chmod +x cafe-app.sh
./cafe-app.sh
```

**Resultado:** A instância EC2 se configura automaticamente como um servidor LAMP completo com a aplicação PHP da cafeteria, sem nenhuma intervenção manual.

> Confirme no seu Canvas

---

## Bloco 4 — Perguntas sobre CodeCommit, CodePipeline e CI/CD

---

### Pergunta 12
**Qual é o papel do AWS CodeCommit neste lab? O que acontece automaticamente quando você faz `git push`?**

**Resposta:**

**AWS CodeCommit** é um serviço gerenciado de repositório Git privado da AWS. Neste lab, ele armazena os templates CloudFormation (`cafe-network.yaml`, `cafe-app.yaml`).

**Fluxo após `git push`:**

```
git push → CodeCommit detecta novo commit
    → EventBridge (CloudWatch Events) dispara evento
    → CodePipeline é notificado automaticamente
    → CodePipeline executa o stage "Source" (baixa o template)
    → CodePipeline executa o stage "Deploy" (chama CloudFormation)
    → CloudFormation cria ou ATUALIZA a stack com o novo template
```

**Vantagem chave:** O desenvolvedor/arquiteto não precisa lembrar de atualizar manualmente a stack após mudar o template. O pipeline garante que a infraestrutura sempre reflita o estado do repositório Git — princípio de **GitOps**.

> Confirme no seu Canvas

---

### Pergunta 13
**Por que o template de aplicação usa `!ImportValue` em vez de hardcodar o ID da VPC e da Subnet? Qual é a dependência entre as stacks?**

**Resposta:**

**Por que usar `!ImportValue`:**

1. **Desacoplamento:** A stack de rede (`update-cafe-network`) e a stack de aplicação (`update-cafe-app`) são independentes. Você pode atualizar a rede sem recriar a aplicação.

2. **Valores dinâmicos:** Os IDs de VPC e Subnet são gerados pela AWS e desconhecidos antes da criação. Você não pode hardcodá-los no template — eles mudam a cada nova stack.

3. **Consistência:** Se a rede for recriada e os IDs mudarem, basta atualizar o Output da stack de rede — a stack de aplicação automaticamente usa o novo valor na próxima execução.

**Dependência entre stacks:**
```
cafe-network.yaml  →  cria VPC, Subnet  →  exporta IDs
        ↓
cafe-app.yaml  →  importa IDs via !ImportValue  →  cria SG e EC2 dentro da rede correta
```

**Restrição:** Você DEVE criar a stack de rede ANTES da stack de aplicação. Se tentar criar a app stack sem a network stack existir, o `!ImportValue` falhará com erro "Export not found".

> Confirme no seu Canvas

---

## Bloco 5 — Perguntas sobre Deploy Multi-Região

---

### Pergunta 14
**O que foi necessário fazer diferente para implantar a infraestrutura em us-west-2 (Oregon) em comparação com us-east-1?**

**Resposta:**

| Etapa | us-east-1 (via Pipeline) | us-west-2 (manual) |
|---|---|---|
| Template de rede | git push → Pipeline cria automaticamente | `aws cloudformation create-stack --region us-west-2` |
| Template de aplicação | git push → Pipeline cria automaticamente | Upload para S3 → Console CloudFormation |
| Key pair | `vockey` (pré-existente) | `cafe-oregon` (criado manualmente no Console) |
| AMI ID | Resolvido automaticamente via SSM | Resolvido automaticamente via SSM (mesmo template!) |
| CodePipeline | Usado | Não disponível em us-west-2 (pipeline está em us-east-1) |

**Principais diferenças:**
1. **Key pair novo:** O key pair `vockey` existe apenas em us-east-1. Foi necessário criar `cafe-oregon` em us-west-2.
2. **Sem pipeline em Oregon:** O CodePipeline foi configurado apenas em us-east-1. Em Oregon, o deploy foi feito manualmente via CLI e Console.
3. **Upload do template:** O template precisou ser disponibilizado via S3 para o CloudFormation de Oregon acessar.

**O que NÃO foi necessário alterar:** O próprio template YAML — exatamente o mesmo arquivo funcionou nas duas regiões, demonstrando a portabilidade do CloudFormation.

> Confirme no seu Canvas

---

### Pergunta 15
**Por que a cafeteria beneficia-se de implantar infraestrutura em múltiplas regiões AWS?**

**Resposta:**

A cafeteria quer expandir para novas localizações em diferentes países. Implantar em múltiplas regiões AWS oferece:

1. **Latência reduzida:** Usuários em São Paulo acessam servidores em sa-east-1; usuários no Oregon acessam us-west-2. Menos distância = site mais rápido.

2. **Conformidade regulatória (Data Sovereignty):** Alguns países exigem que dados de cidadãos sejam armazenados dentro do território nacional. Regiões locais garantem conformidade.

3. **Alta disponibilidade e resiliência:** Se uma região AWS tiver problemas, as outras continuam operando. A cafeteria continua vendendo mesmo com falhas regionais.

4. **Consistência garantida pelo IaC:** Sem CloudFormation, criar a mesma infraestrutura manualmente em 5 regiões diferentes levaria horas e resultaria em configurações inconsistentes. Com o template, é questão de minutos e o resultado é idêntico.

> Confirme no seu Canvas

---

## Bloco 6 — Verificação e Troubleshooting

---

### Pergunta 16
**Como você verifica se a instância EC2 da cafeteria está acessível publicamente? Quais são os pré-requisitos na rede e no Security Group?**

**Resposta:**

**Verificação:**
1. Copie o IP público da instância do Output `WebServerPublicIP` da stack.
2. Acesse `http://SEU-IP/cafe` no navegador.
3. O site da cafeteria deve aparecer com o cardápio.

**Pré-requisitos para acesso público funcionar — todos criados pelo CloudFormation:**

| Pré-requisito | Onde configurado | Valor |
|---|---|---|
| IP público na instância | cafe-app.yaml → `AssociatePublicIpAddress: true` | true |
| Subnet com IPs públicos | cafe-network.yaml → `MapPublicIpOnLaunch: true` | true |
| Internet Gateway | cafe-network.yaml → `AWS::EC2::InternetGateway` | Criado |
| IGW anexado à VPC | cafe-network.yaml → `VPCGatewayAttachment` | Configurado |
| Rota para internet | cafe-network.yaml → `AWS::EC2::Route` | `0.0.0.0/0 → IGW` |
| Porta 80 aberta no SG | cafe-app.yaml → `SecurityGroupIngress` | TCP 80 de `0.0.0.0/0` |
| Subnet associada à route table | cafe-network.yaml → `SubnetRouteTableAssociation` | Configurado |

**Se algum desses pré-requisitos estiver faltando, o site não será acessível.**

> Confirme no seu Canvas

---

### Pergunta 17
**O que acontece se você tentar deletar a stack `update-cafe-network` enquanto a stack `update-cafe-app` ainda a está usando (via `!ImportValue`)?**

**Resposta:**

O CloudFormation **bloqueará a exclusão** da stack `update-cafe-network` com uma mensagem de erro similar a:

```
Export update-cafe-network-VpcID cannot be deleted as it is in use by update-cafe-app
```

**Por quê:** O CloudFormation rastreia todas as dependências de exportação/importação entre stacks. Deletar uma stack exportadora enquanto outra importa seus valores quebraria a stack importadora.

**Ordem correta para deletar:**
```
1. Delete a stack update-cafe-app (importadora) primeiro
2. Aguarde DELETE_COMPLETE
3. Então delete a stack update-cafe-network (exportadora)
```

**Essa proteção é intencional:** Evita que você acidentalmente delete infraestrutura que outra stack ainda está usando.

> Confirme no seu Canvas

---

## Referência Rápida — Funções Intrínsecas Usadas no Lab

| Função | Sintaxe YAML | O que faz | Onde foi usado |
|---|---|---|---|
| Ref | `!Ref NomeRecurso` | Retorna o ID principal do recurso | Referenciar VPC, IGW, Subnets entre si |
| GetAtt | `!GetAtt Recurso.Atributo` | Retorna atributo específico | `CafeInstance.PublicIp` nos Outputs |
| Sub | `!Sub 'texto ${Var}'` | Substitui variáveis em strings | Export names com nome da stack |
| ImportValue | `!ImportValue 'NomeExport'` | Importa valor exportado de outra stack | VpcID e SubnetID em cafe-app.yaml |
| FindInMap | `!FindInMap [Mapa, Chave1, Chave2]` | Busca valor em tabela Mappings | Key pair por região (RegionMap) |
| Select | `!Select [índice, lista]` | Seleciona elemento de lista | Primeira AZ da região |
| GetAZs | `!GetAZs Região` | Lista AZs de uma região | Combinado com Select para AZ da subnet |
| Base64 | `Fn::Base64: !Sub \|` | Codifica string em Base64 | UserData da instância EC2 |

---

## Checklist de Conclusão do Challenge Lab

Use esta lista para confirmar que completou todos os desafios antes de encerrar o lab:

- [ ] **Challenge 1:** Stack `CreateBucket` com status CREATE_COMPLETE em us-east-1
- [ ] **Challenge 1:** Bucket S3 criado com `DeletionPolicy: Retain`
- [ ] **Challenge 2:** Repositório `CFTemplatesRepo` no CodeCommit contém `S3.yaml`
- [ ] **Challenge 3:** Stack `update-cafe-network` com status CREATE_COMPLETE em us-east-1
- [ ] **Challenge 3:** Stack de rede tem Outputs: `PublicSubnet` e `VpcId` visíveis
- [ ] **Challenge 3:** Stack da aplicação com status CREATE_COMPLETE em us-east-1
- [ ] **Challenge 3:** Site `http://IP-USEAST1/cafe` acessível no navegador
- [ ] **Challenge 4:** Key pair `cafe-oregon` criado em us-west-2
- [ ] **Challenge 4:** Stack `update-cafe-network` com CREATE_COMPLETE em us-west-2
- [ ] **Challenge 4:** Stack da aplicação com CREATE_COMPLETE em us-west-2
- [ ] **Challenge 4:** Site `http://IP-USWEST2/cafe` acessível no navegador

---

*Material de estudo criado para AWS Academy Cloud Architecting v3.x — Módulo 11 Challenge Lab*
*As respostas refletem os conceitos avaliados tipicamente neste challenge. Sempre confirme no Canvas da sua turma.*
