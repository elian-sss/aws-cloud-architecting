# Módulo 09 – Respostas: Securing User, Application, and Data Access

> **Aviso:** Este documento apresenta respostas prováveis e justificativas educacionais baseadas na documentação oficial da AWS e no currículo público do AWS Academy Cloud Architecting (versão 3.x). As perguntas do Knowledge Check variam entre turmas e versões do curso. **Confirme cada resposta no seu Canvas antes de submeter.** Itens marcados com "[confirme no seu Canvas]" são especialmente sujeitos a variação.

---

## Perguntas do Laboratório

### Pergunta de Lab 1 — Por que usar uma IAM role em vez de configurar credenciais de acesso diretamente na instância EC2?

**Resposta correta:** Porque as credenciais fornecidas via IAM role são **temporárias e rotacionadas automaticamente** pelo AWS STS. Elas são entregues ao ambiente da instância pelo endpoint de metadata (`169.254.169.254`) sem precisar ser armazenadas em arquivos ou variáveis de ambiente. Credenciais estáticas (access key + secret key) fixadas no código ou em arquivos de configuração representam risco de segurança se o repositório for exposto ou se o servidor for comprometido.

**Justificativa técnica:**
- O endpoint de metadata (`IMDSv1` ou `IMDSv2`) retorna um JSON com `AccessKeyId`, `SecretAccessKey` e `Token` com validade de ~1 hora.
- A AWS CLI e todos os SDKs oficiais consultam esse endpoint automaticamente — nenhuma configuração adicional é necessária.
- A AWS Well-Architected Framework (pilar de Segurança) recomenda explicitamente o uso de roles e credenciais temporárias em vez de credenciais de longo prazo.

---

### Pergunta de Lab 2 — O que é um Instance Profile e qual é a diferença entre ele e uma IAM Role?

**Resposta correta:** Uma **IAM Role** é a entidade que define quais permissões e qual trust policy existem. Um **Instance Profile** é o contêiner que "empacota" uma IAM Role e a entrega a uma instância EC2. Quando você cria uma IAM Role pelo console AWS e seleciona EC2 como use case, o console cria automaticamente um instance profile com o mesmo nome. A EC2 não trabalha diretamente com a IAM Role — ela usa o instance profile como ponte.

**Justificativa técnica:**
- O instance profile pode conter apenas uma IAM role por vez.
- Se você criar a role via AWS CLI ou API, precisará criar o instance profile separadamente com `aws iam create-instance-profile` e depois associá-la com `aws iam add-role-to-instance-profile`.
- Pelo console, esse processo é transparente — você só vê "IAM Role", mas o instance profile é criado nos bastidores.

---

### Pergunta de Lab 3 — Como verificar qual identidade está sendo usada pela AWS CLI dentro de uma EC2?

**Resposta correta:** Executando o comando:
```bash
aws sts get-caller-identity
```
A saída mostra o `UserId`, o número da conta (`Account`) e o `Arn` da entidade que está fazendo as chamadas. Quando uma role via instance profile está ativa, o ARN terá o formato `arn:aws:sts::CONTA:assumed-role/NOME-DA-ROLE/INSTANCE-ID`, confirmando que a instância está operando com a identidade da role, não de um usuário IAM.

---

### Pergunta de Lab 4 — O que a Bucket Policy criada no laboratório faz exatamente?

**Resposta correta:** A bucket policy implementa três proteções:

1. **`DenyNonKMSEncryption`:** Nega qualquer `PutObject` onde o header `s3:x-amz-server-side-encryption` não seja `aws:kms`. Isso força que todo upload seja criptografado com SSE-KMS.

2. **`DenyWrongKMSKey`:** Nega uploads que usem uma chave KMS diferente da chave especificada pela ARN. Isso garante que apenas a chave gerenciada pelo seu time seja usada — evitando que alguém use a chave padrão `aws/s3` ou outra chave qualquer.

3. **`DenyHTTP`:** Nega qualquer operação no bucket se a conexão não for HTTPS (`aws:SecureTransport: false`). Isso protege os dados em trânsito contra interceptação.

---

### Pergunta de Lab 5 — Por que habilitar o S3 Bucket Key ao usar SSE-KMS?

**Resposta correta:** O **S3 Bucket Key** reduz o número de chamadas que o Amazon S3 faz ao AWS KMS. Sem o Bucket Key, cada operação de upload ou download de objeto gera uma chamada ao KMS para criar ou usar uma chave de dados. Com o Bucket Key habilitado, o S3 cria uma chave de nível de bucket no KMS e a usa localmente para derivar chaves individuais por objeto, reduzindo as chamadas ao KMS em até 99%. Isso diminui tanto o custo (chamadas ao KMS têm preço) quanto a latência.

---

## Knowledge Check do Módulo 9

> As questões abaixo são representativas do conteúdo do Módulo 9. O número exato de questões e a ordem podem variar. **[confirme no seu Canvas]** indica que a resposta pode ter variações na versão do seu curso.

---

### Questão 1 — Qual é a vantagem do ABAC (Attribute-Based Access Control) em relação ao RBAC (Role-Based Access Control) em AWS IAM?

**Resposta correta:** O ABAC requer **menos políticas** do que o RBAC para gerenciar permissões em escala.

**Justificativa:**
No RBAC tradicional, você precisa criar uma política diferente para cada função (ex: uma para desenvolvedor, outra para analista, outra para operações). No ABAC, você cria uma política única baseada em **atributos/tags** (ex: `aws:PrincipalTag/Department == aws:ResourceTag/Department`). Quando um novo funcionário entra, basta atribuir a tag correta ao usuário — sem criar novas políticas. Isso é especialmente útil em organizações grandes que escalam rapidamente.

**Exemplo prático:** Em vez de criar políticas separadas para "DevTeam-S3-Access" e "OpsTeam-S3-Access", você cria uma política que permite acesso quando a tag `Team` do usuário coincide com a tag `Team` do recurso.

[confirme no seu Canvas]

---

### Questão 2 — Quais afirmações sobre grupos IAM estão corretas? (Selecione DUAS)

**Resposta correta:**
- Um usuário pode pertencer a **mais de um grupo** ao mesmo tempo.
- Novos usuários adicionados a um grupo **herdam automaticamente** as permissões das políticas anexadas ao grupo.

**Justificativa:**
- Grupos IAM não são uma entidade de segurança — você não pode fazer login como grupo nem usar um grupo como Principal em uma policy.
- Um usuário pode pertencer a múltiplos grupos e sua permissão efetiva é a **união** de todas as políticas aplicadas a ele (usuário + todos os grupos).
- Grupos não podem conter outros grupos (sem aninhamento).
- Grupos não têm credenciais próprias.

[confirme no seu Canvas]

---

### Questão 3 — Quais funções o AWS Key Management Service (AWS KMS) fornece? (Selecione DUAS ou TRÊS conforme a versão)

**Resposta correta (versão mais comum):**
- **Criação e gerenciamento de chaves de criptografia** (Customer Managed Keys — CMKs).
- **Controle de acesso centralizado** a chaves via key policies, integrado ao IAM e CloudTrail.
- **Criptografia e descriptografia de dados** usando chaves gerenciadas.

**O que o KMS NÃO faz:**
- Não armazena dados — apenas as chaves.
- Não é um serviço de HSM dedicado (isso é o AWS CloudHSM).
- Não transfere arquivos.

**Justificativa:**
O AWS KMS é um serviço gerenciado para criação, rotação, desativação e auditoria de chaves de criptografia. Ele se integra com mais de 100 serviços AWS (S3, EBS, RDS, Lambda etc.) e registra toda operação de uso de chave no AWS CloudTrail, permitindo auditoria completa de quem usou qual chave e quando.

[confirme no seu Canvas]

---

### Questão 4 — Um desenvolvedor pertence a um grupo IAM que PERMITE acesso ao Amazon S3 e ao Amazon EC2, mas tem uma política no nível do usuário que NEGA o acesso ao Amazon ECS. Qual acesso efetivo o desenvolvedor tem ao Amazon ECS?

**Resposta correta:** O desenvolvedor tem acesso **negado** ao Amazon ECS.

**Justificativa:**
A lógica de avaliação de políticas IAM segue esta ordem:
1. **Deny explícito** sempre prevalece — se qualquer política aplicável nega uma ação, ela é negada.
2. **Allow explícito** — se não houver deny, uma permissão de allow concede acesso.
3. **Deny implícito (default)** — tudo que não foi explicitamente permitido é negado por padrão.

Neste caso, o deny explícito no nível do usuário para ECS prevalece sobre qualquer allow que pudesse existir em um grupo. Esta é a regra mais importante do IAM: **um Deny explícito sempre vence**.

---

### Questão 5 — Qual serviço AWS permite fazer federação de identidades de um provedor corporativo (como Microsoft Active Directory) para acessar recursos AWS?

**Resposta correta:** **AWS IAM Identity Center** (anteriormente chamado de AWS Single Sign-On — AWS SSO) ou **AWS STS com SAML 2.0**.

**Justificativa:**
O AWS IAM Identity Center permite configurar federação de identidades com provedores que suportam SAML 2.0 (como Microsoft AD, Okta, Azure AD). Usuários do diretório corporativo podem fazer login usando suas credenciais existentes e receber acesso temporário à AWS via STS. Isso elimina a necessidade de criar e gerenciar usuários IAM separados para cada funcionário.

[confirme no seu Canvas]

---

### Questão 6 — O que é o princípio do menor privilégio (least privilege) e como ele se aplica ao IAM?

**Resposta correta:** O princípio do menor privilégio determina que uma entidade (usuário, role ou serviço) deve receber **apenas as permissões mínimas necessárias** para executar suas funções, e nada além disso.

**Justificativa e aplicação prática:**
- Em vez de atribuir `AdministratorAccess` a uma role de EC2, você atribui apenas `AmazonS3ReadOnlyAccess` se a aplicação só precisa ler do S3.
- Você pode usar o **IAM Access Analyzer** para identificar permissões concedidas mas nunca utilizadas e refiná-las.
- A política padrão do IAM é "deny all" — você só adiciona o que é necessário.
- Aplicar menor privilégio limita o raio de impacto de um comprometimento de credenciais.

---

### Questão 7 — Qual é a diferença entre AWS Managed Policy e Customer Managed Policy?

**Resposta correta:**

| Característica | AWS Managed Policy | Customer Managed Policy |
|---|---|---|
| Criada por | AWS | Você (cliente) |
| Exemplo | `AmazonS3ReadOnlyAccess` | `MinhaEmpresa-S3-LeituraSetor` |
| Atualização | AWS atualiza automaticamente quando novos serviços são lançados | Você controla e é responsável por atualizar |
| Personalização | Não é possível editar | Total controle |
| Reutilização | Compartilhada entre todas as contas AWS | Reutilizável dentro da mesma conta |

**Justificativa:**
AWS Managed Policies são convenientes para permissões comuns, mas Customer Managed Policies permitem aplicar o princípio do menor privilégio de forma precisa, concedendo apenas as ações e recursos específicos de que você precisa.

[confirme no seu Canvas]

---

### Questão 8 — Qual é a diferença entre SSE-S3, SSE-KMS e SSE-C?

**Resposta correta:**

| Tipo | Gerencia a chave | Audita uso da chave | Rotação automática | Custo extra |
|---|---|---|---|---|
| **SSE-S3** | AWS (totalmente) | Não | Sim (anual) | Não |
| **SSE-KMS** | AWS KMS (você controla via key policy) | Sim (CloudTrail) | Configurável | Sim (por chamada KMS) |
| **SSE-C** | Você (envia a chave em cada request) | Não (você gerencia) | Você gerencia | Não (mas risco operacional) |

**Justificativa:**
- **SSE-S3:** A AWS gerencia tudo. Sem controle sobre rotação ou uso das chaves. Adequado para dados não sensíveis.
- **SSE-KMS:** Você define quem pode usar a chave via key policy, e toda operação com a chave é registrada no CloudTrail. Melhor para dados sensíveis que precisam de auditoria.
- **SSE-C:** Você fornece a chave em cada request HTTP. A AWS nunca armazena a chave. Alto controle, mas alta responsabilidade operacional — se perder a chave, perde o acesso aos dados.

---

### Questão 9 — Qual componente do IAM define QUEM pode assumir uma IAM Role?

**Resposta correta:** A **Trust Policy** (política de confiança) da role.

**Justificativa:**
Toda IAM Role tem dois tipos de documento de política:
1. **Trust Policy (Política de Confiança):** Define o `Principal` que pode assumir a role (ex: `ec2.amazonaws.com`, outro usuário IAM, outra conta AWS). É configurada na aba "Trust relationships" da role no console.
2. **Permission Policy (Política de Permissão):** Define o que a entidade que assumiu a role pode fazer (ex: `s3:GetObject`, `ec2:DescribeInstances`).

Para uma EC2 usar uma role, a trust policy deve conter:
```json
{
  "Principal": { "Service": "ec2.amazonaws.com" },
  "Action": "sts:AssumeRole"
}
```

---

### Questão 10 — O que acontece com os dados quando um objeto é deletado de um bucket S3 com SSE-KMS habilitado?

**Resposta correta:** O objeto é deletado do S3, mas a **chave KMS permanece** no AWS KMS e pode ser reutilizada para outros objetos. A deleção do objeto S3 não afeta a chave KMS.

**Justificativa:**
- A chave KMS (CMK) e os objetos S3 são entidades independentes.
- Para tornar dados irrecuperáveis, você precisaria deletar o objeto E depois deletar (ou agendar a deleção) da chave KMS.
- A deleção de uma chave KMS no AWS KMS tem um período mínimo de espera de 7 a 30 dias, durante o qual você pode cancelar a deleção.
- Se você deletar a chave antes de deletar os objetos, os objetos criptografados com ela se tornam inacessíveis permanentemente.

[confirme no seu Canvas]

---

### Questão 11 — Uma empresa precisa garantir que todos os objetos enviados ao S3 usem criptografia do lado do servidor. Qual é a melhor abordagem?

**Resposta correta:** Adicionar uma **Bucket Policy** com condição que nega `s3:PutObject` quando o header `s3:x-amz-server-side-encryption` não estiver presente ou não for `aws:kms`.

**Justificativa:**
A criptografia padrão do bucket (default encryption) criptografa os objetos durante o upload se o cliente não especificar uma opção de criptografia. Porém, isso não impede que alguém tente enviar com outro tipo de criptografia ou sem criptografia. A bucket policy com deny explícito é a única forma de **forçar** e **garantir** que nenhum objeto possa ser armazenado sem a criptografia correta.

---

### Questão 12 — Qual a diferença entre autenticação e autorização no contexto do AWS IAM?

**Resposta correta:**
- **Autenticação:** Verificar **quem você é** — processo de validar a identidade. No AWS IAM, isso envolve apresentar credenciais válidas (senha + MFA para usuários, ou credenciais temporárias STS para roles).
- **Autorização:** Verificar **o que você pode fazer** — processo de avaliar as políticas IAM para determinar se a ação solicitada é permitida ou negada.

**Justificativa:**
Você pode estar autenticado (login bem-sucedido) mas não autorizado (sem permissão para executar uma ação específica). O IAM separa esses dois conceitos: o Cognito/STS/IAM cuida da autenticação, enquanto as políticas IAM cuidam da autorização. Isso segue o modelo de segurança padrão da indústria.

---

### Questão 13 — O que é o AWS CloudTrail e como ele se relaciona com a segurança de IAM e KMS? [confirme no seu Canvas]

**Resposta correta:** O **AWS CloudTrail** registra todas as chamadas de API feitas na conta AWS, incluindo: quem fez a chamada (usuário/role/serviço), qual ação foi executada, em qual recurso, e quando. Ele se integra com IAM e KMS para fornecer auditoria completa.

**Exemplos de uso:**
- Detectar quando uma role foi assumida por uma instância EC2 não autorizada.
- Verificar quais usuários tentaram acessar uma chave KMS.
- Identificar tentativas de alteração de políticas IAM.
- Rastrear quem deletou um bucket S3.

**Justificativa:**
O CloudTrail é o serviço de auditoria fundamental da AWS e é obrigatório para conformidade com PCI-DSS, HIPAA, SOC 2 e outros padrões de segurança. Ele funciona em conjunto com o AWS KMS: toda operação de `Decrypt`, `GenerateDataKey` ou `CreateKey` é registrada automaticamente no CloudTrail.
