# AWS Academy Cloud Architecting — Avaliação Final

> Gabarito comentado da **avaliação final** do curso (cobre todos os módulos).
> ⚠️ As questões e a ordem das alternativas variam entre turmas/versões. Confira no seu Canvas.

---

### Pergunta 1 — Um fabricante quer conceder permissões a um novo CTO, com acesso permanente para criar, modificar e excluir recursos da AWS. Qual tipo de identidade do IAM deve ser usado?
- ✅ **Usuário do IAM**
- ❌ Grupo do IAM *(grupo só agrupa usuários para aplicar permissões em lote; não é uma identidade que faz login)*
- ❌ Perfil do IAM *(role é para acesso temporário/assumido por serviços ou federação, não acesso pessoal permanente)*
- ❌ Usuário-raiz do IAM *(o root nunca deve ser usado no dia a dia; serve só para tarefas iniciais da conta)*

**Por quê:** o CTO é uma **pessoa** que precisa de credenciais **permanentes e próprias** para gerenciar a AWS — caso de uso de um **Usuário do IAM**, com credenciais de longo prazo e políticas anexadas.

---

### Pergunta 2 — Organização com várias contas usando AWS Organizations quer impor restrições (ex.: impedir que contas ativem certos serviços) aplicáveis a todas as contas. Qual mecanismo de permissão é mais adequado?
- ❌ Política de permissão *(termo genérico; não é o mecanismo do Organizations para restringir contas)*
- ❌ Política de recursos *(anexada a um recurso específico, ex.: bucket S3; não abrange todas as contas)*
- ❌ Política de identidade *(anexada a usuário/grupo/role dentro de uma conta; não controla a organização inteira)*
- ✅ **Política de controle de serviço (SCP)**

**Por quê:** as **SCPs (Service Control Policies)** são o mecanismo do **AWS Organizations** para definir o **limite máximo de permissões** (guardrails) aplicado a contas inteiras, OUs ou à organização toda. Elas **não concedem** permissões — apenas **restringem** o que as identidades das contas podem fazer.

---

### Pergunta 3 — Um desenvolvedor quer armazenar dez anos de logs de forma econômica. Qual serviço atende a esse workload?
- ✅ **Amazon S3**
- ❌ Amazon EFS *(sistema de arquivos compartilhado NFS; bem mais caro por GB que o S3 para arquivamento)*
- ❌ Amazon FSx *(sistemas de arquivos gerenciados como Windows/Lustre; voltado a cargas ativas, não arquivamento barato)*
- ❌ Amazon EBS *(volumes de bloco ligados a uma instância EC2; caro e não pensado para retenção de longo prazo)*

**Por quê:** o **Amazon S3** é o armazenamento de **objetos** ideal para grandes volumes de logs com **baixo custo** e durabilidade de 11 noves. Com **regras de ciclo de vida** você move dados antigos automaticamente para **S3 Glacier / Glacier Deep Archive**, perfeito para reter logs por dez anos pagando pouco.

---

### Pergunta 4 — Conceder acesso seguro de longo prazo a um bucket do S3 em várias contas da AWS. Qual opção usar?
- ❌ O recurso Bloqueio de acesso público *(serve para impedir exposição pública; não concede acesso entre contas)*
- ❌ URLs pré-atribuídos *(dão acesso temporário e expiram; não servem para acesso de longo prazo)*
- ❌ Criptografia do lado do cliente *(protege os dados, mas não concede permissão de acesso)*
- ✅ **Política de bucket**

**Por quê:** a **política de bucket** é uma **política baseada em recurso** anexada ao bucket. Permite conceder acesso **entre contas (cross-account)** de forma permanente e controlada, especificando quais principals podem fazer quais ações. URLs pré-assinados são temporários, então não atendem ao "longo prazo".

---

### Pergunta 5 — Empresa vai iniciar uma instância Linux para processamento em lote. Qual tipo de instância deve selecionar?
- ❌ Tipo de instância de uso geral *(equilíbrio CPU/memória/rede; não é o mais eficiente para carga intensiva de CPU)*
- ❌ Tipo de instância otimizada para memória *(ideal para bancos de dados/cache na memória, não para batch)*
- ❌ Tipo de instância com computação acelerada *(usa GPU/FPGA — para ML, gráficos, HPC; exagerado/caro aqui)*
- ✅ **Tipo de instância otimizada para computação**

**Por quê:** o **processamento em lote** é tipicamente **intensivo em CPU**. As instâncias **otimizadas para computação** (família C) oferecem a maior proporção de CPU por custo — escolha recomendada para batch, transcodificação e cargas com uso pesado de processador.

---

### Pergunta 6 — Instância Linux que hospeda um banco de dados e precisa ser interrompida de vez em quando para manutenção. Qual solução de armazenamento escolher para os dados?
- ❌ Amazon FSx para Windows File Server *(serviço de arquivos para ambientes Windows/SMB; não combina com banco em Linux)*
- ✅ **Amazon Elastic Block Store (Amazon EBS)**
- ❌ Armazenamento de instâncias da Amazon *(instance store é efêmero — os dados são perdidos ao interromper a instância; fatal para um banco)*
- ❌ Amazon Elastic File System (Amazon EFS) *(armazenamento de arquivos NFS compartilhado; não é o storage de bloco indicado para o disco de um banco)*

**Por quê:** o detalhe-chave é "precisa ser interrompida". O **instance store é volátil** (perde tudo ao parar a instância). O **Amazon EBS** é um **volume de bloco persistente**: os dados permanecem intactos em stop/start e oferece o desempenho de bloco que um banco em instância única precisa.

---

### Pergunta 7 — App multicamadas (EC2 web + RDS for SQL Server). Banco com carga muito alta em relatórios semanais. Como melhorar o desempenho com o MÍNIMO esforço administrativo?
- ❌ Modificar a instância existente para multi-AZ *(multi-AZ é para alta disponibilidade/failover; o standby não atende leituras, então não alivia a carga)*
- ❌ Converter o banco RDS em Amazon DynamoDB *(esforço enorme de remodelagem relacional → NoSQL; o oposto de "mínimo esforço")*
- ❌ Colocar a instância em seu próprio grupo de Auto Scaling *(instâncias RDS não escalam via Auto Scaling de EC2)*
- ✅ **Criar réplicas de leitura e configurar os relatórios para usar esses novos endpoints**

**Por quê:** os relatórios são carga **pesada de leitura**. As **réplicas de leitura** do RDS atendem consultas de leitura e **descarregam** a instância principal. Basta apontar os relatórios para o **endpoint da réplica** — nativo do RDS e com pouquíssimo esforço administrativo. Multi-AZ não serve porque o standby não recebe leituras.

---

### Pergunta 8 — Tabela DynamoDB com chave de partição "User_ID". A nova funcionalidade exige consultar a tabela usando o campo "resident_Email". O que fazer para o melhor desempenho?
- ❌ Configurar o DynamoDB Accelerator (DAX) para garantir a menor latência em todas as consultas *(DAX é cache de leitura; não permite consultar por outro atributo que não seja a chave)*
- ❌ Criar um índice secundário **local** (LSI) usando "resident_Email" como chave de partição *(um LSI obriga a mesma chave de partição da tabela base — só pode variar a chave de classificação)*
- ❌ Criar uma segunda tabela duplicada com chave de hash "resident_Email" *(duplicação de dados e problemas de sincronização; não é a prática recomendada)*
- ✅ **Criar um índice secundário global (GSI) usando "resident_Email" como chave de partição**

**Por quê:** consultar por um atributo **diferente da chave de partição** original exige um **GSI** — o único índice que permite definir uma **chave de partição própria** (`resident_Email`), distinta da tabela base. O LSI não serve porque mantém a mesma partição (`User_ID`), variando só a sort key.

---

### Pergunta 9 — App no EC2 processa dados sigilosos no S3 acessados pela internet. A equipe teme que a conectividade pela internet seja um risco de segurança. Qual solução resolve a preocupação?
- ❌ Acessar os dados por meio de um gateway NAT *(o NAT ainda envia o tráfego pela internet pública; não elimina o risco)*
- ✅ **Acessar os dados por meio de um endpoint de nuvem privada virtual (VPC) do Amazon S3**
- ❌ Acessar os dados por meio de uma conexão VPN *(VPN liga a rede on-premises à VPC; não muda como o EC2 alcança o S3)*
- ❌ Acessar os dados por meio de um gateway da internet *(é justamente expor o tráfego à internet — o oposto do desejado)*

**Por quê:** um **VPC endpoint** (para o S3, um **gateway endpoint**) permite que as instâncias acessem o S3 **pela rede interna da AWS**, sem o tráfego sair para a internet pública. Isso elimina a preocupação: os dados sigilosos trafegam de forma **privada**, sem passar por IGW/NAT.

---

### Pergunta 10 — App de compras no EC2 + banco gerenciado pelo cliente. Sem acesso ao banco pela internet, mas o banco precisa receber patches pela internet. Qual projeto de VPC atende?
- ❌ Sub-redes públicas para o app e privadas para o banco *(sem NAT, o banco na sub-rede privada não consegue baixar patches)*
- ❌ Sub-redes públicas para o app e para o banco *(colocar o banco em sub-rede pública o expõe à internet — viola o requisito)*
- ✅ **Sub-redes públicas para a camada do aplicativo e para o gateway NAT. Em seguida, sub-rede privada para a camada do banco de dados**
- ❌ Sub-rede pública para o app; depois sub-rede privada para o banco **e o gateway NAT** *(o NAT precisa ficar em sub-rede pública para alcançar a internet)*

**Por quê:** requisito duplo — o banco **não pode receber entrada da internet** (sub-rede **privada**), mas **precisa iniciar saída** para patches. Isso exige um **NAT Gateway**, que **fica obrigatoriamente em sub-rede pública** (depende do IGW). Logo: app e NAT em públicas; banco em privada com rota `0.0.0.0/0 → NAT`. Fluxo: Banco → NAT → IGW → Internet (só saída).

---

### Pergunta 11 — VPC do consumidor precisa interagir com VPC do provedor de serviços, e as duas podem ter intervalos de IP sobrepostos. Qual solução conectar as VPCs?
- ✅ **AWS PrivateLink**
- ❌ AWS Site-to-Site VPN *(roteamento IP que não funciona com CIDRs sobrepostos)*
- ❌ Peering da Amazon VPC *(o peering exige CIDRs não sobrepostos; falha nesse cenário)*
- ❌ AWS Direct Connect *(conecta on-premises à AWS via link dedicado; também depende de roteamento sem sobreposição)*

**Por quê:** o **AWS PrivateLink** expõe um **serviço específico** via **endpoint (interface)** na VPC do consumidor, em vez de conectar as redes inteiras. Sem roteamento entre os CIDRs, ele **funciona mesmo com IPs sobrepostos** — e o modelo "consumidor ↔ provedor de serviços" é exatamente o caso de uso do PrivateLink (geralmente com um NLB no lado do provedor).

---

### Pergunta 12 — Empresa financeira precisa conectar a rede on-premises às VPCs da AWS, com conectividade segura IPsec e rede previsível/alto desempenho em linhas privadas. (Selecione DUAS opções.)
- ✅ **AWS VPN**
- ✅ **AWS Direct Connect**
- ❌ AWS Transit Gateway *(é um hub que interliga várias VPCs/redes; não estabelece por si só o link com on-premises nem o IPsec)*
- ❌ AWS PrivateLink *(expõe serviços específicos via endpoint dentro da AWS; não conecta a rede on-premises inteira)*
- ❌ Conexão de peering da Amazon VPC *(conecta VPC a VPC, não on-premises à AWS)*

**Por quê:** dois requisitos → duas tecnologias complementares. **AWS VPN (Site-to-Site)** atende a **segurança IPsec** (túnel criptografado). **AWS Direct Connect** atende a **rede previsível e de alto desempenho em linhas privadas** (conexão física dedicada, fora da internet pública). Na prática, usa-se Direct Connect com VPN IPsec por cima.

---

### Pergunta 13 — Aplicação precisa gerenciar identidades temporárias de usuários e o acesso correspondente entre usuários do IAM em várias contas da AWS. Qual serviço é mais apropriado?
- ❌ Centro de Identidade do AWS IAM *(IAM Identity Center é para SSO da força de trabalho/permissões a humanos, não para emitir credenciais temporárias a uma aplicação)*
- ✅ **AWS Security Token Service (AWS STS)**
- ❌ Amazon Cognito *(gerencia identidades de usuários finais de apps web/móveis, não acesso entre contas do IAM)*
- ❌ Amazon Macie *(serviço de segurança de dados que descobre dados sensíveis no S3; nada a ver com identidades)*

**Por quê:** palavras-chave: "**identidades temporárias**" e "**acesso entre contas**". O **AWS STS** emite **credenciais de segurança temporárias** (via `AssumeRole`), permitindo que usuários/aplicações obtenham acesso de curta duração e **assumam perfis em outras contas**.

---

### Pergunta 14 — Armazenar grandes quantidades de PDFs com criptografia do lado do servidor e armazenamento MAIS econômico. Qual combinação? (Selecione DUAS opções.)
- ❌ Usar o AWS Security Hub para criptografia do lado do servidor *(agrega alertas de segurança/compliance; não criptografa dados)*
- ❌ Usar o Amazon EBS para armazenar os dados *(volume de bloco ligado a uma instância; mais caro e inadequado para muitos arquivos)*
- ✅ **Usar o AWS Key Management Service (AWS KMS) para criptografia do lado do servidor**
- ✅ **Usar o Amazon S3 para armazenar os dados**
- ❌ Usar o AWS Secrets Manager para criptografia do lado do servidor *(gerencia segredos/credenciais, não criptografa objetos)*

**Por quê:** **Amazon S3** é o armazenamento de objetos **mais econômico** para grandes volumes de arquivos, e o **AWS KMS** fornece/gerencia as **chaves de criptografia do lado do servidor** (SSE-KMS) que protegem os objetos em repouso. Security Hub e Secrets Manager não criptografam dados de storage.

---

### Pergunta 15 — Arquitetura com várias contas da AWS. Quer reduzir custos gerais e gerenciar/controlar melhor quais serviços e recursos podem ser provisionados em uma conta. Qual serviço ajuda?
- ❌ AWS Outposts *(leva infraestrutura AWS para o data center on-premises; não gerencia contas nem custos)*
- ✅ **AWS Organizations**
- ❌ AWS Security Hub *(centraliza achados de segurança/compliance; não controla provisionamento nem custos)*
- ❌ AWS Trusted Advisor *(dá recomendações de otimização, mas não impõe controle de serviços nem unifica faturamento)*

**Por quê:** o **AWS Organizations** gerencia **múltiplas contas** centralizadamente: reduz custos com **faturamento consolidado** (e descontos por volume) e **controla quais serviços/recursos** cada conta pode usar via **SCPs**. Une os dois objetivos: economia e governança.

---

### Pergunta 16 — App com alto volume de tráfego. O tráfego deve ser direcionado para funções específicas do Lambda com base na rota de chamada da API. Qual balanceador de carga?
- ❌ Classic Load Balancer *(legado; não roteia por caminho nem suporta Lambda como destino)*
- ✅ **Application Load Balancer**
- ❌ Gateway Load Balancer *(para inserir appliances virtuais de rede/segurança em linha; não roteia por rota de API)*
- ❌ Network Load Balancer *(camada 4/TCP; não faz roteamento por caminho nem aciona Lambda)*

**Por quê:** o **ALB** opera na **camada 7 (HTTP/HTTPS)** e faz **roteamento baseado em caminho/host**, encaminhando cada rota da API ao destino certo. Além disso, **suporta funções Lambda como destino** (target group do tipo Lambda) — o único que combina roteamento por rota + invocação de Lambda.

---

### Pergunta 17 — Aplicação interna UDP em EC2 com latência ultrabaixa. A instância lida com TLS, mas o dev quer descarregamento TLS no balanceador. Qual balanceador é mais adequado?
- ❌ Classic Load Balancer *(legado; não suporta UDP nem o offload TLS moderno)*
- ✅ **Network Load Balancer**
- ❌ Gateway Load Balancer *(para inserir appliances de segurança em linha; não é balanceador de aplicação UDP com offload TLS)*
- ❌ Application Load Balancer *(camada 7, só HTTP/HTTPS — não suporta UDP)*

**Por quê:** o **NLB** opera na **camada 4**, é o único que **suporta UDP** com **latência ultrabaixa** e alta taxa de transferência, e faz **terminação/descarregamento de TLS** (tirando esse trabalho da EC2). Como a aplicação é UDP, o ALB (só HTTP/HTTPS) está descartado.

---

### Pergunta 18 — Aplicação em CloudFormation exige código que se integre a soluções da AWS menos familiares ao arquiteto. Qual serviço oferece sugestões de código em tempo real para ajudá-lo a codificar com êxito?
- ❌ AWS Quick Starts *(arquiteturas de referência prontas em CloudFormation; não dão sugestões enquanto você digita)*
- ❌ AWS Amplify *(framework para criar/hospedar apps web/móveis; não é assistente de código)*
- ✅ **Amazon Q Developer**
- ❌ AWS Lambda *(computação serverless para executar código; não sugere código)*

**Por quê:** o **Amazon Q Developer** (sucessor do CodeWhisperer) é o **assistente de codificação com IA** que gera **sugestões de código em tempo real** no IDE, ajudando a escrever código para serviços menos conhecidos.

---

### Pergunta 19 — Bucket S3 com vídeos: usuários dos EUA têm baixa latência, mas Europa e outras Regiões reclamam de downloads lentos. Qual solução mantém boa experiência independentemente da Região do usuário?
- ❌ Configurar o Amazon API Gateway e conectar ao bucket S3 como origem *(API Gateway é para APIs, não para distribuir/cachear vídeos globalmente)*
- ❌ Ativar a replicação entre Regiões do S3 para as Regiões das reclamações *(copia dados, mas exigiria gerenciar vários buckets/endpoints; não resolve latência global automaticamente)*
- ✅ **Configurar o Amazon CloudFront e conectar-se ao bucket do S3 como uma origem**
- ❌ Criar funções do AWS Lambda para entregar o conteúdo diretamente *(complexo, caro e sem cache de borda)*

**Por quê:** o **Amazon CloudFront** é a **CDN** da AWS — coloca o conteúdo em **edge locations** pelo mundo. Com o bucket S3 como **origem**, os vídeos ficam **cacheados perto dos usuários** em qualquer Região, reduzindo a latência globalmente.

---

### Pergunta 20 — Plataforma social com redimensionamento de imagens síncrono pressionando o servidor principal (EC2 processa e armazena no S3); picos causam latência. Como o Amazon SQS pode desacoplar a arquitetura?
- ❌ Usar o SQS para armazenar as imagens antes de serem processadas pelo EC2 *(o SQS guarda mensagens pequenas, não arquivos; as imagens ficam no S3)*
- ❌ Implementar o SQS para substituir o servidor principal *(SQS é uma fila, não um servidor de processamento)*
- ✅ **Fazer upload da imagem diretamente no S3 e fazer com que um gatilho adicione uma mensagem ao SQS, e o EC2 processe a imagem**
- ❌ Usar o SQS para diminuir a velocidade de processamento de imagens *(o objetivo é melhorar vazão/latência, não reduzir velocidade)*

**Por quê:** desacoplar = separar quem **produz** o trabalho de quem **processa**. A imagem vai ao **S3**; um **evento do S3** põe uma **mensagem** na fila **SQS**; as instâncias **EC2 consomem a fila** e processam **de forma assíncrona**. Picos de upload **enchem a fila** em vez de sobrecarregar o servidor. No SQS trafegam **referências leves**, nunca as imagens.

---

### Pergunta 21 — Empresa tem cinco aplicações de consumo que precisam processar um único evento. Como fazer isso?
- ✅ **Usar o Amazon SNS para transmitir o evento a cinco assinantes do Amazon SQS que as aplicações possam sondar**
- ❌ Usar mensagens síncronas com um Elastic Load Balancer *(ELB entrega a um destino por requisição, não o mesmo evento para cinco apps; e seria acoplamento síncrono)*
- ❌ Criar o evento usando o Amazon EventBridge *(roteia para vários destinos, mas a resposta clássica de fan-out com buffer por consumidor é SNS + SQS)*
- ❌ Criar o evento usando o Amazon MQ e enviá-lo diretamente às aplicações *(broker para mensageria legada; "enviar diretamente" recria acoplamento)*

**Por quê:** padrão clássico de **fan-out**. Um **tópico SNS** publica o evento **uma vez** e o entrega a **vários assinantes**. Cada uma das cinco apps tem sua **própria fila SQS** assinando o tópico e a **sonda** no seu ritmo — processamento **desacoplado, paralelo e resiliente** (a fila guarda o evento se a app estiver ocupada/offline).

---

### Pergunta 22 — Aplicação em escala de produção com contêineres no Amazon ECS. Depois de configurar o cluster, quais etapas para criar o ambiente de produção?
- ✅ **Criar e executar uma definição de tarefa (task definition) para implantar contêineres nos nós EC2. Configurar um Application Load Balancer para rotear o tráfego para os contêineres**
- ❌ Criar uma definição de serviço e executar o serviço para implantar contêineres nos nós EC2 *(faltou o balanceador de carga para produção; e o termo base no ECS é task definition)*
- ❌ Criar um PodSpec e usá-lo para iniciar um contêiner nos nós EC2 + ALB *(PodSpec é do Kubernetes/EKS, não do ECS)*
- ❌ Criar um PodSpec e implantar contêineres nos nós EC2 + especificar um serviço Kubernetes *(PodSpec e serviço Kubernetes são do EKS, não do ECS)*

**Por quê:** no **ECS** a unidade base é a **definição de tarefa (task definition)** — descreve contêineres, imagens, CPU/memória, portas. Você cria e executa a task (em geral como um **service**) para implantar nos nós **EC2** e, em produção, coloca um **ALB** na frente para distribuir o tráfego. **PodSpec** e **serviço Kubernetes** são do **EKS**, então opções que os citam estão erradas para o ECS.

---

### Pergunta 23 — Corretora quer uma API segura e dimensionável. Plano gratuito limita solicitações por dia; plano pago é ilimitado. Qual tipo de API atende?
- ❌ API HTTP do Amazon API Gateway *(mais simples/barata, mas não oferece planos de uso / chaves de API com cotas)*
- ✅ **API REST do Amazon API Gateway**
- ❌ APIs GraphQL do AWS AppSync *(serviço GraphQL; não é o modelo de planos de uso com cota diária)*
- ❌ APIs WebSocket do Amazon API Gateway *(comunicação bidirecional em tempo real, não controle de cotas/níveis)*

**Por quê:** o requisito pede **níveis de assinatura** com **cotas e limites de taxa** distintos. A **API REST do API Gateway** é a única com **planos de uso (usage plans) + chaves de API (API keys)**, permitindo definir **cota (ex.: X req/dia)** e **throttling** por cliente — exatamente os planos gratuito e pago.

---

### Pergunta 24 — Engenheiro de dados quer usar scripts Spark para ETL em lote (CSV → Parquet), sem equipe de TI para configurar/monitorar infraestrutura nem escrever código. Qual serviço atende melhor?
- ❌ Amazon EMR *(roda Spark, mas exige provisionar e gerenciar clusters — precisa de equipe de infra)*
- ✅ **AWS Glue**
- ❌ AWS Batch *(executa jobs em lote genéricos em contêineres; não é ETL Spark gerenciado nem gera código)*
- ❌ Amazon Elastic Kubernetes Service (Amazon EKS) *(orquestração Kubernetes; muito trabalho de infra)*

**Por quê:** o **AWS Glue** é um serviço de **ETL serverless** baseado em **Apache Spark** — provisiona/gerencia a infraestrutura automaticamente (sem clusters), processa em paralelo, converte **CSV → Parquet** e ainda pode **gerar o código ETL**. Ideal para quem não tem equipe de TI/dev.

---

### Pergunta 25 — Estratégia de DR para workload não essencial: custos baixos importam mais que velocidade de recuperação. Qual implementar?
- ❌ Espera passiva (warm standby) *(versão reduzida sempre rodando — rápida, mas custo maior)*
- ✅ **Backup e restauração**
- ❌ Multissite ativo (active/active) *(ambientes completos em paralelo — recuperação quase instantânea, porém o mais caro)*
- ❌ Luz-piloto (pilot light) *(núcleo mínimo sempre ligado — custo/velocidade intermediários)*

**Por quê:** da mais barata/lenta à mais cara/rápida: **Backup e restauração → Luz-piloto → Espera passiva → Multissite ativo**. Priorizando **menor custo** e aceitando **recuperação lenta**, a escolha é **Backup e restauração**: guardam-se apenas backups (snapshots/S3) e recria-se a infraestrutura no desastre, sem pagar por recursos ociosos.

---

## Gabarito rápido
| # | Resposta |
|---|----------|
| 1 | Usuário do IAM |
| 2 | Política de controle de serviço (SCP) |
| 3 | Amazon S3 |
| 4 | Política de bucket |
| 5 | Tipo de instância otimizada para computação |
| 6 | Amazon Elastic Block Store (Amazon EBS) |
| 7 | Criar réplicas de leitura e configurar os relatórios para usar esses novos endpoints |
| 8 | Criar um índice secundário global (GSI) usando "resident_Email" como chave de partição |
| 9 | Acessar os dados por meio de um endpoint de VPC do Amazon S3 |
| 10 | Sub-redes públicas para o app e o gateway NAT; sub-rede privada para o banco de dados |
| 11 | AWS PrivateLink |
| 12 | AWS VPN · AWS Direct Connect |
| 13 | AWS Security Token Service (AWS STS) |
| 14 | AWS KMS (criptografia do lado do servidor) · Amazon S3 (armazenamento) |
| 15 | AWS Organizations |
| 16 | Application Load Balancer |
| 17 | Network Load Balancer |
| 18 | Amazon Q Developer |
| 19 | Configurar o Amazon CloudFront com o bucket do S3 como origem |
| 20 | Upload no S3 → gatilho adiciona mensagem ao SQS → EC2 processa a imagem |
| 21 | Amazon SNS transmitindo a cinco filas SQS (fan-out) que as apps sondam |
| 22 | Criar/executar task definition nos nós EC2 + Application Load Balancer |
| 23 | API REST do Amazon API Gateway |
| 24 | AWS Glue |
| 25 | Backup e restauração |
