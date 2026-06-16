# Módulo 11 – Automating Your Architecture – Laboratório Guiado: Automatizar a Infraestrutura com AWS CloudFormation

> **Versão do curso:** AWS Academy Cloud Architecting v3.x  
> **Ambiente:** AWS Academy Learner Lab / Vocareum  
> **Duração estimada:** 60–90 minutos

---

## Objetivo

Ao final deste laboratório você será capaz de:

- Compreender a estrutura de um template AWS CloudFormation em formato YAML.
- Criar uma stack CloudFormation fazendo upload de um template YAML.
- Monitorar o progresso da criação por meio das abas **Events**, **Resources** e **Outputs**.
- Atualizar uma stack existente com uma versão modificada do template.
- Deletar uma stack e confirmar a remoção automática dos recursos.

---

## Visão Geral / Arquitetura

O laboratório demonstra o conceito de **Infraestrutura como Código (IaC)**. Em vez de clicar manualmente no Console para criar recursos, você descreve toda a infraestrutura em um arquivo de texto (o *template*) e o AWS CloudFormation provisiona, configura e desfaz tudo de forma automática e repetível.

**Recursos criados pelo template deste laboratório:**

```
┌─────────────────────────────────────────────────────────┐
│                   AWS CloudFormation Stack               │
│                                                         │
│   ┌──────────────────┐      ┌────────────────────────┐  │
│   │  Security Group  │ ───► │  Instância EC2          │  │
│   │  (porta 80 HTTP) │      │  (Amazon Linux 2,       │  │
│   └──────────────────┘      │   Apache HTTP Server)   │  │
│                             └────────────────────────┘  │
│                                                         │
│   Output: URL pública do servidor web                   │
└─────────────────────────────────────────────────────────┘
```

**Fluxo geral:**

1. Você escreve (ou recebe) um template YAML.
2. Faz upload no CloudFormation via Console.
3. O CloudFormation cria todos os recursos na ordem certa.
4. Você verifica os recursos, testa o servidor e depois atualiza/deleta a stack.

---

## Iniciar o Laboratório (Start Lab)

1. Acesse o ambiente Vocareum/AWS Academy pelo link fornecido pelo seu instrutor.
2. Na tela do **Learner Lab**, clique no botão verde **Start Lab** (canto superior esquerdo ou central).
3. Aguarde até que a bolinha ao lado de **AWS** fique **verde** (pode levar de 1 a 3 minutos).
   - Enquanto estiver amarela: o ambiente está inicializando.
   - Verde = pronto para uso.
4. Clique em **AWS** (o link com a bolinha verde) para abrir o **AWS Management Console** em uma nova aba.
5. No Console, verifique a região no canto superior direito. O AWS Academy Learner Lab geralmente usa **us-east-1 (N. Virginia)**. Confirme e não troque de região durante o lab.

> **Dica:** Não feche a aba do Vocareum. O laboratório tem um cronômetro; se acabar o tempo, seus recursos são removidos automaticamente.

---

## Tarefa 0 – Preparar o Template YAML

Antes de criar a stack, você precisa de um template CloudFormation salvo no seu computador.

### O que é um template CloudFormation?

Um template é um arquivo de texto (YAML ou JSON) que descreve os recursos AWS que você quer criar. As seções principais de um template YAML são:

| Seção | Obrigatória? | Finalidade |
|---|---|---|
| `AWSTemplateFormatVersion` | Não (recomendado) | Versão do formato do template |
| `Description` | Não | Texto descritivo da stack |
| `Parameters` | Não | Valores que o usuário passa ao criar a stack |
| `Mappings` | Não | Tabela de valores fixos (ex.: AMI por região) |
| `Conditions` | Não | Lógica condicional (ex.: "somente em produção") |
| `Resources` | **SIM** | Os recursos AWS a criar (única seção obrigatória) |
| `Outputs` | Não | Valores retornados após a criação (ex.: URL) |

### Template do Laboratório

Copie o conteúdo abaixo, cole em um editor de texto simples (Bloco de Notas, VS Code, Notepad++), e salve como **`lab11-webserver.yaml`** em uma pasta fácil de achar (ex.: Área de Trabalho).

**ATENÇÃO:** YAML é sensível à indentação. Use espaços, nunca tabulações (Tab).

```yaml
# ============================================================
# Template CloudFormation – Módulo 11 – AWS Academy
# Cria: Security Group + Instância EC2 com Apache HTTP Server
# ============================================================

AWSTemplateFormatVersion: '2010-09-09'

Description: >
  Lab Módulo 11 – Cria um servidor web simples (EC2 + Security Group)
  usando AWS CloudFormation para demonstrar Infraestrutura como Código.

# ----------------------------------------------------------
# PARÂMETROS: valores que o usuário informa ao criar a stack
# ----------------------------------------------------------
Parameters:

  InstanceType:
    Description: Tipo da instância EC2 para o servidor web
    Type: String
    Default: t3.micro          # valor padrão sugerido
    AllowedValues:
      - t2.micro
      - t3.micro
    ConstraintDescription: Deve ser t2.micro ou t3.micro.

  LatestAmiId:
    Description: AMI mais recente do Amazon Linux 2 (obtida automaticamente via SSM)
    Type: 'AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>'
    Default: '/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2'
    # Essa sintaxe especial busca o ID da AMI no Parameter Store da AWS
    # automaticamente, sem precisar digitar "ami-0abcd1234..." manualmente.

  AllowedCidr:
    Description: >
      Endereço IP permitido para acessar o servidor (formato CIDR).
      Use 0.0.0.0/0 para acesso aberto (apenas para laboratório).
    Type: String
    Default: '0.0.0.0/0'
    AllowedPattern: '^(\d{1,3}\.){3}\d{1,3}\/\d{1,2}$'
    ConstraintDescription: Deve ser um endereço CIDR válido (ex. 0.0.0.0/0).

# ----------------------------------------------------------
# RESOURCES: recursos AWS que serão criados
# ----------------------------------------------------------
Resources:

  # --- Security Group: define regras de firewall para a EC2 ---
  WebServerSecurityGroup:
    Type: AWS::EC2::SecurityGroup           # tipo de recurso AWS
    Properties:
      GroupDescription: Permite trafego HTTP na porta 80
      SecurityGroupIngress:                  # regras de entrada
        - IpProtocol: tcp
          FromPort: 80                       # porta de início do intervalo
          ToPort: 80                         # porta de fim do intervalo
          CidrIp: !Ref AllowedCidr          # !Ref referencia o parâmetro acima
      Tags:
        - Key: Name
          Value: Lab11-WebServer-SG

  # --- Instância EC2: servidor web com Apache ---
  WebServerInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId             # usa a AMI do parâmetro
      InstanceType: !Ref InstanceType       # usa o tipo do parâmetro
      SecurityGroupIds:
        - !Ref WebServerSecurityGroup       # associa o Security Group criado acima
      Tags:
        - Key: Name
          Value: Lab11-WebServer
      UserData:
        # UserData: script executado automaticamente no primeiro boot da instância
        # !Base64 converte o texto para Base64, formato necessário para UserData
        Fn::Base64: |
          #!/bin/bash
          # Atualiza todos os pacotes do sistema
          yum update -y
          # Instala o Apache HTTP Server
          yum install -y httpd
          # Inicia o serviço Apache
          systemctl start httpd
          # Configura o Apache para iniciar automaticamente com o sistema
          systemctl enable httpd
          # Cria uma página HTML simples para confirmar que o servidor está ativo
          echo "<html>
            <head><title>Lab Módulo 11</title></head>
            <body>
              <h1>Servidor Web Criado com AWS CloudFormation!</h1>
              <p>Infraestrutura como Código funcionando.</p>
            </body>
          </html>" > /var/www/html/index.html

# ----------------------------------------------------------
# OUTPUTS: valores exibidos após a criação da stack
# ----------------------------------------------------------
Outputs:

  WebServerPublicURL:
    Description: URL pública do servidor web (acesse no navegador)
    Value: !Join
      - ''
      - - 'http://'
        - !GetAtt WebServerInstance.PublicDnsName
        # !GetAtt obtém um atributo de um recurso criado na stack
        # PublicDnsName = nome DNS público da instância EC2

  InstanceId:
    Description: ID da instância EC2 criada
    Value: !Ref WebServerInstance
    # !Ref em um recurso retorna o ID físico (ex.: i-0abc123def456789)

  SecurityGroupId:
    Description: ID do Security Group criado
    Value: !Ref WebServerSecurityGroup
```

---

## Tarefa 1 – Criar a Stack CloudFormation

### Passo 1.1 – Acessar o serviço CloudFormation

1. No **AWS Management Console**, clique na barra de pesquisa no topo da página (ou pressione `Alt+S`).
2. Digite **CloudFormation** e clique em **CloudFormation** nos resultados.
3. Você verá a tela **Stacks** com a lista de stacks (pode estar vazia).

### Passo 1.2 – Iniciar a criação da stack

1. Clique no botão laranja **Create stack** (canto superior direito).
2. No menu que aparece, clique em **With new resources (standard)**.
   - Existe também a opção "With existing resources (import resources)" – não use agora.

### Passo 1.3 – Especificar o template

Você verá a tela **Create stack – Specify template**.

1. Em **Prerequisite – Prepare template**, selecione **Choose an existing template** (deve estar selecionado por padrão).
2. Em **Specify template**, selecione **Upload a template file**.
3. Clique no botão **Choose file**.
4. Navegue até onde você salvou o arquivo **`lab11-webserver.yaml`** e selecione-o.
5. Após selecionar, você verá o nome do arquivo ao lado do botão e uma URL S3 gerada automaticamente será exibida no campo **S3 URL** (isso significa que o CloudFormation fará upload do arquivo para um bucket S3 temporário).
6. Clique em **Next**.

> **O que acontece aqui?** O CloudFormation valida o YAML automaticamente. Se houver erro de sintaxe, ele avisará antes de continuar.

### Passo 1.4 – Especificar detalhes da stack

Você verá a tela **Specify stack details**.

1. Em **Stack name**, digite:
   ```
   Lab11-WebServer-Stack
   ```
   - O nome não pode ter espaços. Use hífen (`-`) se necessário.

2. Em **Parameters**, você verá os três parâmetros definidos no template:

   | Parâmetro | Ação |
   |---|---|
   | **InstanceType** | Mantenha `t3.micro` (ou selecione `t2.micro` se a região não suportar t3) |
   | **LatestAmiId** | Mantenha o valor padrão – o CloudFormation busca automaticamente |
   | **AllowedCidr** | Mantenha `0.0.0.0/0` para o laboratório |

3. Clique em **Next**.

### Passo 1.5 – Configurar opções da stack

Você verá a tela **Configure stack options** (opcional).

1. Em **Tags**, você pode adicionar tags opcionais. Para o lab, deixe como está.
2. Em **Permissions**, deixe em branco (usa as permissões da sua sessão AWS Academy).
3. Em **Stack failure options**, mantenha **Roll back all stack resources** selecionado.
   - Isso significa: se algum recurso falhar na criação, todos os outros são revertidos automaticamente.
4. Ignore as seções avançadas por ora.
5. Clique em **Next**.

### Passo 1.6 – Revisar e criar

Você verá a tela **Review and create** com um resumo de tudo.

1. Role a página para baixo e revise:
   - Nome da stack: `Lab11-WebServer-Stack`
   - Template: o arquivo que você fez upload
   - Parâmetros: os valores que você inseriu

2. Se tiver recursos IAM, aparecerá uma caixa de aviso. Se aparecer, marque a opção:
   - **I acknowledge that this template may create IAM resources**
   - (Nosso template não cria IAM, mas fique atento para labs futuros.)

3. Clique no botão laranja **Submit** para criar a stack.

### Passo 1.7 – Monitorar a criação via aba Events

Após clicar em **Submit**, o CloudFormation começa a criar os recursos.

1. Você será redirecionado para a página da stack **Lab11-WebServer-Stack**.
2. O status no topo mostrará **CREATE_IN_PROGRESS** (em laranja).
3. Clique na aba **Events** para ver o log em tempo real.

**O que você verá na aba Events:**

| Horário | Nome Lógico | Status |
|---|---|---|
| 00:00 | Lab11-WebServer-Stack | CREATE_IN_PROGRESS |
| 00:01 | WebServerSecurityGroup | CREATE_IN_PROGRESS |
| 00:02 | WebServerSecurityGroup | CREATE_COMPLETE |
| 00:03 | WebServerInstance | CREATE_IN_PROGRESS |
| 00:03 | WebServerInstance | Resource creation initiated |
| ~5 min | WebServerInstance | CREATE_COMPLETE |
| ~5 min | Lab11-WebServer-Stack | CREATE_COMPLETE |

> A lista atualiza automaticamente a cada 60 segundos. Você pode clicar no botão de **refresh** (ícone de seta circular) para forçar a atualização.

4. Aguarde até o status principal mudar para **CREATE_COMPLETE** (em verde).

### Passo 1.8 – Explorar as abas Resources e Outputs

**Aba Resources:**

1. Clique na aba **Resources**.
2. Você verá a lista de recursos físicos criados:

   | Nome Lógico | Tipo | ID Físico |
   |---|---|---|
   | WebServerSecurityGroup | AWS::EC2::SecurityGroup | sg-0abc123... |
   | WebServerInstance | AWS::EC2::Instance | i-0def456... |

3. Clique no link do ID físico da instância EC2 para abrir o Console do EC2 diretamente.

**Aba Outputs:**

1. Clique na aba **Outputs**.
2. Você verá os três outputs definidos no template:

   | Chave | Valor |
   |---|---|
   | WebServerPublicURL | http://ec2-XX-XX-XX-XX.compute-1.amazonaws.com |
   | InstanceId | i-0def456789abcdef0 |
   | SecurityGroupId | sg-0abc1234567890abc |

3. Copie o valor de **WebServerPublicURL** e cole em uma nova aba do navegador.
4. Você deverá ver a página HTML com a mensagem **"Servidor Web Criado com AWS CloudFormation!"**.

> **Importante:** Pode levar de 2 a 5 minutos extras após o `CREATE_COMPLETE` para o Apache inicializar completamente na instância. Se a página não abrir, aguarde e tente novamente.

---

## Tarefa 2 – Atualizar a Stack

Agora você vai modificar o template para adicionar uma tag extra na instância e atualizar a stack. O CloudFormation identificará *apenas* o que mudou e aplicará somente essas alterações.

### Passo 2.1 – Modificar o template localmente

1. Abra novamente o arquivo **`lab11-webserver.yaml`** no seu editor de texto.
2. Localize o bloco de `Tags` da instância `WebServerInstance`:

```yaml
      Tags:
        - Key: Name
          Value: Lab11-WebServer
```

3. Adicione uma segunda tag logo abaixo:

```yaml
      Tags:
        - Key: Name
          Value: Lab11-WebServer
        - Key: Environment
          Value: Laboratorio
```

4. Opcionalmente, você também pode alterar a mensagem HTML na seção `UserData`:

```bash
echo "<html>
  <head><title>Lab Módulo 11 – ATUALIZADO</title></head>
  <body>
    <h1>Stack Atualizada com AWS CloudFormation!</h1>
    <p>Esta é a versão 2 do servidor web.</p>
  </body>
</html>" > /var/www/html/index.html
```

> **Nota:** Alterar o `UserData` provoca a **substituição** da instância EC2 (CloudFormation termina a antiga e cria uma nova), pois `UserData` é uma propriedade que requer recriação do recurso.

5. Salve o arquivo.

### Passo 2.2 – Atualizar a stack no Console

1. No Console CloudFormation, com a stack **Lab11-WebServer-Stack** selecionada (clique no nome dela).
2. Clique em **Update** (botão no canto superior direito).
3. Na tela **Update stack**, selecione **Replace current template**.
4. Em **Specify template**, selecione **Upload a template file**.
5. Clique em **Choose file** e selecione o arquivo **`lab11-webserver.yaml`** modificado.
6. Clique em **Next**.

### Passo 2.3 – Confirmar parâmetros

1. Na tela **Specify stack details**, os parâmetros aparecem com os valores anteriores.
2. Não altere nada. Clique em **Next**.
3. Na tela **Configure stack options**, não altere nada. Clique em **Next**.

### Passo 2.4 – Revisar as mudanças

1. Na tela **Review and create**, role até a seção **Change preview** (ou "Changes").
2. O CloudFormation mostrará exatamente o que vai mudar:
   - Se só adicionou tag: `Modify` – WebServerInstance (sem interrupção).
   - Se alterou UserData: `Replace` – WebServerInstance (instância será recriada).
3. Revise e clique em **Submit**.

### Passo 2.5 – Monitorar a atualização

1. O status mudará para **UPDATE_IN_PROGRESS**.
2. Clique na aba **Events** para acompanhar.
3. Aguarde até o status virar **UPDATE_COMPLETE**.
4. Verifique a aba **Resources** para confirmar que os recursos foram atualizados.
5. Se a instância foi recriada, vá à aba **Outputs** para pegar a nova URL.

---

## Tarefa 3 – Usar Change Sets (Pré-visualizar Mudanças)

Change Sets permitem ver **o que vai mudar antes de aplicar**. São especialmente úteis em produção.

### Passo 3.1 – Criar um Change Set

1. Com a stack **Lab11-WebServer-Stack** selecionada, clique em **Stack actions** (botão com seta para baixo).
2. Clique em **Create change set for current stack**.
3. Na tela que abrir, selecione **Replace current template**.
4. Faça upload de uma nova versão do template (ex.: mude o `InstanceType` nos parâmetros de `t3.micro` para `t2.micro`).
5. Clique em **Next** e passe pelas telas de parâmetros e opções sem alterar nada.
6. Na tela **Review**, em vez de **Submit**, clique em **Create change set**.
7. Dê um nome ao Change Set: `cs-mudar-instance-type` e clique em **Create change set**.

### Passo 3.2 – Analisar o Change Set

1. Você será levado para a tela do Change Set.
2. Na aba **Changes**, você verá uma tabela mostrando:
   - **Action:** Modify / Replace / Add / Remove
   - **Resource:** o nome lógico do recurso afetado
   - **Replacement:** se o recurso será substituído (Yes/No/Conditional)
3. Leia com atenção antes de prosseguir.

### Passo 3.3 – Executar ou descartar o Change Set

- Para **aplicar**: clique em **Execute change set** → **Execute change set**.
- Para **descartar sem aplicar**: clique em **Delete** (o Change Set é removido, a stack permanece inalterada).

---

## Tarefa 4 – Deletar a Stack

Quando você deleta a stack, **todos os recursos criados por ela são removidos automaticamente**.

### Passo 4.1 – Deletar a stack

1. No Console CloudFormation, na lista de stacks, marque a caixa de seleção ao lado de **Lab11-WebServer-Stack**.
2. Clique em **Delete** (botão no topo da lista).
3. Uma caixa de confirmação aparecerá: clique em **Delete**.

### Passo 4.2 – Monitorar a deleção

1. O status muda para **DELETE_IN_PROGRESS** (em vermelho).
2. Clique na aba **Events** para acompanhar a remoção de cada recurso:

   | Ordem de remoção | Recurso |
   |---|---|
   | 1 | WebServerInstance (EC2 precisa ser terminada primeiro) |
   | 2 | WebServerSecurityGroup (só pode ser removida após a EC2 sair) |
   | 3 | Lab11-WebServer-Stack (a própria stack é removida) |

3. Quando concluído, a stack desaparece da lista (ou aparece com status **DELETE_COMPLETE** por alguns segundos).

### Passo 4.3 – Verificar que os recursos foram removidos

1. Na barra de pesquisa do Console, acesse **EC2**.
2. Clique em **Instances (running)**.
3. Confirme que a instância `Lab11-WebServer` não está mais na lista (ou está com status `Terminated`).
4. Vá em **Security Groups** e confirme que `Lab11-WebServer-SG` foi removido.

> **Bônus:** Perceba como deletar uma stack é muito mais fácil e seguro do que excluir recursos manualmente um por um. Esse é um dos grandes benefícios do CloudFormation.

---

## Encerrar o Laboratório (End Lab)

1. Volte para a aba do **Vocareum / AWS Academy Learner Lab**.
2. Clique em **End Lab** (botão no canto superior direito ou inferior).
3. Confirme clicando em **Yes** quando perguntado se deseja encerrar.
4. Aguarde a mensagem de confirmação. A bolinha voltará a ficar **vermelha**.
5. Seus recursos serão automaticamente removidos pelo ambiente Vocareum após o encerramento.

> **Importante:** Sempre encerre o lab ao terminar para preservar os créditos do laboratório.

---

## Resumo

Neste laboratório você aprendeu a:

| Atividade | Conceito-chave |
|---|---|
| Escrever um template YAML | Seções: Parameters, Resources, Outputs; funções `!Ref`, `!GetAtt`, `!Join` |
| Criar uma stack | Upload do template → definir parâmetros → monitorar via Events |
| Ler a aba Events | Status: `CREATE_IN_PROGRESS`, `CREATE_COMPLETE`, `CREATE_FAILED` |
| Ler a aba Resources | ID físico dos recursos criados (links diretos para outros consoles) |
| Ler a aba Outputs | Valores exportados após a criação (ex.: URL do servidor) |
| Atualizar uma stack | Upload de template modificado; CloudFormation atualiza somente o que mudou |
| Usar Change Sets | Pré-visualizar mudanças antes de aplicar (importante em produção) |
| Deletar uma stack | Todos os recursos são removidos automaticamente em ordem correta |

**Conceitos fundamentais do Módulo 11:**

- **IaC (Infraestrutura como Código):** Descrever infraestrutura em arquivos de texto versionáveis, repetíveis e auditáveis.
- **Template:** Arquivo YAML/JSON que descreve os recursos. Um template pode criar N stacks idênticas.
- **Stack:** Coleção de recursos AWS gerenciados como uma unidade. Criar/atualizar/deletar a stack gerencia todos os recursos juntos.
- **Rollback automático:** Se um recurso falhar na criação, o CloudFormation desfaz tudo automaticamente.
- **AWS Quick Starts:** Templates CloudFormation pré-construídos e validados pela AWS para soluções populares.

---

## Solução de Problemas

### "Template format error: YAML not valid"
- **Causa:** Indentação incorreta (aba em vez de espaços) ou erro de sintaxe.
- **Solução:** Abra o arquivo no VS Code, configure para "Spaces" em vez de "Tab", e verifique a indentação com `Ctrl+Shift+P` → "Format Document" ou use um validador online como [yamlchecker.com](https://yamlchecker.com).

### Stack fica em "ROLLBACK_IN_PROGRESS"
- **Causa:** Um recurso falhou na criação.
- **Solução:** Clique na aba **Events** e procure a linha com status `CREATE_FAILED`. Leia a coluna **Status Reason** para entender o erro. Erros comuns:
  - AMI não disponível na região → verifique a região.
  - Permissões insuficientes → confirme as permissões do Learner Lab.
  - VPC padrão deletada → crie uma nova VPC padrão no Console do EC2.

### "No default VPC available"
- **Causa:** A VPC padrão foi deletada na conta.
- **Solução:** Acesse o Console do **VPC** → **Your VPCs** → **Actions** → **Create default VPC**.

### Página web não abre após CREATE_COMPLETE
- **Causa:** O Apache ainda está sendo instalado pelo script UserData.
- **Solução:** Aguarde 3–5 minutos após o `CREATE_COMPLETE` e tente novamente.
- Certifique-se de usar **http://** (não https://) na URL, pois o template abre apenas a porta 80.

### Stack não deleta (fica em DELETE_FAILED)
- **Causa:** Algum recurso tem proteção contra deleção ou dependência externa.
- **Solução:** Na aba **Events**, identifique o recurso que falhou. Acesse o Console desse serviço, remova o recurso manualmente e tente deletar a stack novamente.

### Região errada
- **Causa:** Você abriu o Console em uma região diferente da que o lab especifica.
- **Solução:** Sempre confirme a região no canto superior direito do Console antes de qualquer ação. O Learner Lab geralmente usa **us-east-1**.

---

*Material de estudo elaborado para o curso AWS Academy Cloud Architecting – Módulo 11.*
*Instruções originais baseadas na documentação oficial da AWS e no currículo do AWS Academy v3.x.*
