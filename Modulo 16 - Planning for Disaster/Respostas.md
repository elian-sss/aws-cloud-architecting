# Módulo 16 — Planning for Disaster
## Respostas: Knowledge Check e Questões Frequentes

---

> **NOTA:** O Módulo 16 não possui um Guided Lab oficial com perguntas de laboratório
> numeradas no ACA v3.x. As questões abaixo são do **Knowledge Check** do módulo,
> derivadas de fontes públicas (Quizlet "Module 14/16 Planning for Disaster",
> YouTube "Module 16 Knowledge Check Answers - Planning for Disaster",
> Scribd ACAv3-EN-US-PDF-M16-Student-Guide) e do conteúdo técnico AWS confirmado.
>
> **Confirme cada questão e alternativa no seu Canvas (AWS Academy LMS) antes da prova,**
> pois a numeração, enunciados e alternativas podem variar entre turmas e versões.

---

## Knowledge Check — Módulo 16 (versão confirmada no Canvas)

> Esta seção traz as questões **exatamente como aparecem no Canvas** (enunciado e
> alternativas conferidos a partir das capturas de tela do aluno). É a versão
> autoritativa; a seção "derivada de fontes públicas" mais abaixo serve apenas
> como estudo complementar.

---

### Questão 1 (Canvas)

**Enunciado:**
Quais são as definições de objetivo de ponto de recuperação (RPO) e de objetivo de tempo de recuperação (RTO)?

**Alternativas:**
- ❌ RPO é o tempo esperado até a recuperação. RTO é o tempo médio para a recuperação. *(inverte os conceitos e usa "tempo médio"; RPO não trata do tempo de recuperação)*
- ❌ RPO é a maior perda aceitável de dados, medida em bytes. RTO é a maior perda de dados aceitável, medida de acordo com o tempo. *(RPO mede-se em tempo, não em bytes; e RTO não é "perda de dados")*
- ✅ **RPO é a maior perda de dados aceitável, medida de acordo com o tempo. RTO é o maior tempo aceitável até a recuperação.**
- ❌ RPO é a maior perda aceitável de dados, medida em bytes. RTO é o tempo médio necessário para a recuperação. *(RPO é medido em tempo, não em bytes)*

**Por quê:**
O **RPO** responde *"quantos dados (em tempo) posso perder?"* — define a janela máxima entre o último ponto de recuperação válido e o desastre, orientando a frequência de backup/replicação. O **RTO** responde *"por quanto tempo posso ficar indisponível?"* — é o tempo máximo aceitável até o sistema voltar a operar. Ambos são medidos **em tempo**; por isso qualquer alternativa que fale em "bytes" está errada.

---

### Questão 2 (Canvas)

**Enunciado:**
O que é possível fazer para replicar ou reimplantar ambientes rapidamente em caso de desastre?

**Alternativas:**
- ❌ Usar o AWS Elastic Beanstalk para implantar uma nova nuvem privada virtual (VPC) e sub-redes em uma outra Região. *(Beanstalk implanta/gerencia aplicações em uma plataforma; não é a ferramenta para provisionar VPC e sub-redes — isso é papel de IaC)*
- ❌ Usar o AWS CodeBuild para implantar contêineres de aplicações em uma nova nuvem privada virtual (VPC). *(CodeBuild apenas compila/testa código em pipeline CI/CD; não implanta infraestrutura nem contêineres)*
- ❌ Usar o AWS OpsWorks para recriar instâncias do Amazon RDS. *(OpsWorks é gerência de configuração via Chef/Puppet, voltado a instâncias/apps; não é a abordagem de "recriar ambientes" no contexto de DR)*
- ✅ **Usar modelos do AWS CloudFormation para implantar ambientes duplicados na mesma Região.**

**Por quê:**
O **AWS CloudFormation** trata infraestrutura como código (IaC): a partir de um template JSON/YAML você provisiona ambientes inteiros — VPC, sub-redes, security groups, EC2, RDS etc. — de forma automatizada e repetível. Em um desastre, basta executar o template para recriar ambientes idênticos rapidamente (na mesma ou em outra Região), reduzindo drasticamente o RTO e eliminando erros de configuração manual.

---

### Questão 3 (Canvas)

**Enunciado:**
Uma empresa armazena dados em um bucket do Amazon S3. Qual solução fornece a maneira mais eficiente para garantir que todos os objetos e metadados novos e existentes sejam copiados em outra Região para fins de recuperação de desastres (DR)?

**Alternativas:**
- ✅ **Ativar a replicação entre Regiões no bucket e copiar objetos existentes em si mesmos.**
- ❌ Usar uma função do AWS Lambda para copiar objetos, de modo que todos os eventos de criação de objetos acionem a função. *(solução manual e frágil — só cobre objetos novos, exige código/manutenção e não trata os já existentes de forma nativa)*
- ❌ Criar um fluxo de trabalho com o AWS Step Functions e o AWS Lambda para sincronizar os buckets. *(complexidade desnecessária; reinventa um recurso que o S3 já oferece de forma gerenciada)*
- ❌ Copiar objetos existentes para o bucket de destino e configurar clientes para gravar novos arquivos nos dois buckets. *(dupla escrita no lado do cliente é propensa a erro, não garante consistência e sobrecarrega cada aplicação)*

**Por quê:**
A **Cross-Region Replication (CRR)** do Amazon S3 é um recurso gerenciado que copia automaticamente objetos novos e seus metadados para um bucket em outra Região. Como a CRR replica apenas objetos criados/alterados **após** a ativação, o "macete" para incluir os objetos já existentes é executar uma cópia dos objetos sobre eles mesmos (S3 Batch Operations / copy in place), o que os marca como novos e dispara a replicação. É a solução mais eficiente porque é nativa, automática e não exige código próprio.

---

### Questão 4 (Canvas)

**Enunciado:**
Qual estratégia é a mais eficiente para a recuperação de desastres (DR) do Amazon EC2?

**Alternativas:**
- ✅ **Armazenar dados essenciais da instância separadamente e desenvolver processos de reconstrução rápida para instâncias de computação.**
- ❌ Fazer backup de instâncias regularmente. *(ajuda, mas o RTO é alto: restaurar tudo do zero é lento e o backup pode estar desatualizado em relação ao desastre)*
- ❌ Sincronizar as instâncias com instâncias em espera de maneira quase contínua. *(é caro e mais próximo de Warm Standby/Multi-Site; não é a abordagem "mais eficiente" recomendada para EC2 e mantém o estado preso à instância)*
- ❌ Reconstruir instâncias usando imagens de máquina da Amazon (AMIs) no AWS Marketplace. *(AMIs do Marketplace são de terceiros e genéricas; não contêm a aplicação nem a configuração da empresa)*

**Por quê:**
A prática recomendada para EC2 em DR é **separar estado (dados) da computação**: guardar os dados críticos fora da instância (Amazon S3, RDS, EFS) e ter processos/AMIs **próprias e pré-configuradas** para relançar instâncias rapidamente. Assim, se uma instância falha, você sobe uma nova a partir da AMI já preparada apontando para os dados externos íntegros — RTO de minutos, sem depender de restauração demorada nem manter infraestrutura cara em espera.

---

### Questão 5 (Canvas)

**Enunciado:**
Qual serviço fornece failover automático entre vários endpoints para apoiar uma estratégia de recuperação de desastres (DR) geográfica?

**Alternativas:**
- ❌ AWS Direct Connect *(é conexão de rede dedicada entre on-premises e a AWS; não faz failover entre endpoints)*
- ❌ Elastic Load Balancing (ELB) *(distribui tráfego entre destinos dentro de uma Região; não faz failover geográfico entre Regiões)*
- ✅ **Amazon Route 53**
- ❌ Amazon Virtual Private Cloud (Amazon VPC) *(é a rede virtual isolada onde os recursos rodam; não roteia tráfego nem faz failover)*

**Por quê:**
O **Amazon Route 53** é o serviço de DNS da AWS e oferece **políticas de roteamento de failover com health checks**. Quando o endpoint primário falha nas verificações de integridade, o Route 53 redireciona automaticamente as requisições DNS para um endpoint secundário em outra Região — exatamente o que se precisa para failover **geográfico** em uma estratégia de DR.

---

### Questão 6 (Canvas)

**Enunciado:**
Qual declaração sobre o padrão de backup e restauração de recuperação de desastres (DR) é verdadeira?

**Alternativas:**
- ❌ Menos econômico, porém com objetivo de tempo de recuperação (RTO) mais baixo. *(é o contrário: o Backup & Restore é o mais barato e tem RTO alto)*
- ❌ Menos econômico, porém com objetivo de ponto de recuperação (RPO) mais baixo. *(também invertido — é o mais econômico, não o menos)*
- ❌ Mais econômico, porém com objetivo de ponto de recuperação (RPO) mais alto. *(o "mais econômico" está certo, mas a característica que define o padrão é o RTO alto — a restauração demorada)*
- ✅ **Mais econômico, porém com objetivo de tempo de recuperação (RTO) mais alto.**

**Por quê:**
O **Backup & Restore** é a estratégia de DR **mais barata**, pois você paga apenas pelo armazenamento dos backups (snapshots, AMIs, S3) — não há infraestrutura em execução numa região secundária. Em troca, é a que tem o **maior RTO**: diante de um desastre é preciso provisionar e restaurar todo o ambiente do zero, o que leva horas. Por isso a afirmação verdadeira é "mais econômico, porém com RTO mais alto".

---

### Questão 7 (Canvas) — Selecione DUAS

**Enunciado:**
Quais declarações descrevem com precisão as características da infraestrutura dos padrões comuns de recuperação de desastres (DR)? (Selecione DUAS opções.)

**Alternativas:**
- ❌ A luz-piloto tem uma versão de escala reduzida verticalmente de toda a infraestrutura que é executada até a ocorrência de um desastre. *(isso descreve o Warm Standby, não a luz-piloto)*
- ❌ O padrão de espera passiva tem um segundo conjunto totalmente funcional de infraestrutura que é executado o tempo todo. *(infraestrutura completa em plena capacidade o tempo todo é Multi-Site/Hot Standby; o Warm Standby roda em escala reduzida)*
- ❌ A luz-piloto é executada com alguma infraestrutura em plena capacidade. O restante tem a escala aumentada verticalmente quando ocorre um desastre. *(descrição imprecisa — na luz-piloto o restante fica desligado e é provisionado/iniciado no desastre, não apenas "escalado")*
- ✅ **A luz-piloto tem uma infraestrutura mínima que é executada o tempo todo. O restante da infraestrutura só é executada quando ocorre um desastre.**
- ✅ **O padrão de espera passiva tem uma versão de escala reduzida verticalmente de toda a infraestrutura que permite escalar conforme necessário e dentro de limites predefinidos para atender à carga quando ocorre um desastre.**

**Por quê:**
- **Luz-piloto (Pilot Light):** mantém apenas o núcleo mínimo sempre ligado (tipicamente o banco de dados replicado); os servidores de aplicação ficam desligados e só são iniciados/provisionados no momento do desastre.
- **Espera passiva (Warm Standby):** mantém uma cópia **completa, porém em escala reduzida**, do ambiente sempre em execução; no failover basta escalar (up/out) até a capacidade de produção.

---

### Questão 8 (Canvas)

**Enunciado:**
O que o padrão de recuperação de desastres (DR) em vários locais envolve?

**Alternativas:**
- ❌ Os backups são armazenados em locais diferentes para que estejam protegidos caso ocorra um desastre. *(isso é Backup & Restore, não Multi-Site)*
- ❌ Envolve failover para outro local que só é executado caso seja necessário. *(descreve Pilot Light/Warm Standby — infraestrutura em espera; no Multi-Site o segundo ambiente já está totalmente ativo)*
- ✅ **Envolve failover automático para um segundo sistema totalmente funcional e constantemente operacional em outro local.**
- ❌ A carga é distribuída em vários locais separados geograficamente para reduzir o impacto dos desastres. *(é uma característica do active/active, mas a definição que descreve o padrão é o segundo sistema plenamente funcional com failover automático)*

**Por quê:**
O padrão **Multi-Site (Active/Active)** mantém um segundo ambiente **totalmente funcional e em operação contínua** em outro local/Região. Se o ambiente primário falha, o **failover é automático** (ex.: via Route 53 com health checks), sem interrupção perceptível — entregando RTO e RPO próximos de zero. É a estratégia mais cara, pois exige infraestrutura de produção completa rodando simultaneamente em mais de um local.

---

### Questão 9 (Canvas)

**Enunciado:**
Uma empresa requer uma solução de recuperação de desastres (DR) para uma aplicação essencial aos negócios que forneça um objetivo de tempo de recuperação (RTO) e um objetivo de ponto de recuperação (RPO) em minutos. Entretanto, a empresa não quer pagar além do necessário. Qual padrão de DR tem maior probabilidade de atender a esses requisitos?

**Alternativas:**
- ❌ Vários locais (Multi-Site) *(atende em segundos/zero, mas é o mais caro — seria "pagar além do necessário")*
- ✅ **Espera passiva (Warm Standby)**
- ❌ Luz-piloto (Pilot Light) *(mais barato, porém o RTO tende a ser maior/menos previsível, pois os servidores de aplicação precisam ser provisionados no failover)*
- ❌ Backup e restauração *(o mais barato, mas RTO e RPO em horas — não atende o requisito de "minutos")*

**Por quê:**
O **Warm Standby (espera passiva)** mantém uma cópia completa do ambiente sempre em execução, porém em **escala reduzida**. No failover basta escalar até a capacidade de produção, o que entrega **RTO e RPO em minutos**. Por rodar em escala reduzida (e não em produção plena como o Multi-Site), tem **custo médio** — atendendo ao requisito de não pagar além do necessário. É o melhor equilíbrio entre desempenho de recuperação e custo nesse cenário.

---

### Questão 10 (Canvas) — Selecione TRÊS

**Enunciado:**
O que o AWS Storage Gateway permite fazer? (Selecione TRÊS opções.)

**Alternativas:**
- ❌ Conceder às aplicações em uma nuvem privada virtual (VPC) acesso a todos os volumes de armazenamento em bloco on-premises. *(está invertido — o Storage Gateway leva armazenamento da nuvem para o on-premises, não o contrário)*
- ✅ **Apresentar volumes de armazenamento em bloco iSCSI baseados na nuvem para aplicações on-premises.** *(Volume Gateway)*
- ✅ **Transferir os trabalhos de backup de sistemas de fita ou biblioteca de fitas virtuais (VTL) para a nuvem.** *(Tape Gateway)*
- ✅ **Usar o Server Message Block (SMB) ou o Network File System (NFS) para estabelecer conexão com o Amazon S3.** *(File Gateway)*
- ❌ Fornecer um endpoint elástico de Network File System (NFS) totalmente gerenciado para sistemas on-premises e em uma VPC. *(isso descreve o Amazon EFS, não o Storage Gateway)*
- ❌ Estabelecer conexão com o Amazon S3 por meio de uma API. *(acesso direto via API do S3 não é função do Storage Gateway — ele expõe protocolos de arquivo/bloco/fita)*

**Por quê:**
O **AWS Storage Gateway** conecta o ambiente on-premises ao armazenamento da AWS por meio de três tipos de gateway, que correspondem exatamente às três respostas corretas:
- **Volume Gateway** → volumes em bloco **iSCSI** para apps locais;
- **Tape Gateway** → biblioteca de fitas virtuais (**VTL**) para backup na nuvem;
- **File Gateway** → arquivos via **SMB/NFS** mapeados para o **Amazon S3**.

---

## Knowledge Check — Banco de questões derivado (estudo complementar)

> As questões a seguir foram **derivadas de fontes públicas** e podem não bater
> palavra a palavra com o seu Canvas. Use como reforço de estudo.

---

### Questão 1

**Enunciado:**
Qual é a definição correta de **RPO** (Recovery Point Objective)?

**Alternativas:**
- A) O tempo máximo aceitável para que um sistema seja restaurado após uma falha
- B) A quantidade máxima aceitável de perda de dados medida em tempo
- C) O número máximo de instâncias EC2 que podem falhar simultaneamente
- D) O custo máximo permitido para uma operação de recuperação de desastres

**Resposta correta: B**

**Justificativa:**
O **RPO** responde à pergunta: *"Quantos dados posso perder?"*, expressa em tempo.
Exemplo: RPO = 4 horas significa que backups devem ocorrer a cada 4 horas no máximo — se um desastre ocorrer, a empresa aceita perder até 4 horas de dados.
O RPO orienta a frequência dos backups e a tecnologia de replicação escolhida.

---

### Questão 2

**Enunciado:**
Qual é a definição correta de **RTO** (Recovery Time Objective)?

**Alternativas:**
- A) A quantidade máxima de dados que podem ser perdidos em uma falha
- B) O tempo máximo aceitável que um sistema pode ficar indisponível após um incidente
- C) A taxa de transferência mínima exigida durante a recuperação
- D) O número de regiões AWS necessárias para alta disponibilidade

**Resposta correta: B**

**Justificativa:**
O **RTO** responde à pergunta: *"Por quanto tempo posso ficar fora do ar?"*, expressa em tempo.
Exemplo: RTO = 1 hora significa que, após um desastre, o sistema deve estar operacional novamente em no máximo 1 hora.
O RTO guia a escolha da estratégia de DR: Backup & Restore (RTO em horas) vs. Multi-Site (RTO em segundos).

---

### Questão 3

**Enunciado:**
Uma empresa precisa de uma estratégia de recuperação de desastres de **baixíssimo custo** e está disposta a aceitar um RTO de várias horas. Qual estratégia é mais indicada?

**Alternativas:**
- A) Multi-Site Active/Active
- B) Warm Standby
- C) Pilot Light
- D) Backup & Restore

**Resposta correta: D**

**Justificativa:**
A estratégia **Backup & Restore** é a mais econômica porque você paga apenas pelo armazenamento dos backups (S3, AMIs, snapshots) — não há infraestrutura em execução em uma região secundária.
A desvantagem é que o RTO e o RPO são os mais altos (horas), pois na ocorrência de desastre é necessário provisionar toda a infraestrutura do zero a partir dos backups.

Comparação de custo: Backup & Restore < Pilot Light < Warm Standby < Multi-Site.

---

### Questão 4

**Enunciado:**
Na estratégia **Pilot Light**, qual componente tipicamente permanece em execução continuamente na região de recuperação?

**Alternativas:**
- A) Toda a infraestrutura em escala de produção
- B) Apenas os sistemas core críticos, como o banco de dados replicado
- C) Nenhum componente — tudo é provisionado do zero no momento do desastre
- D) Um load balancer ativo processando 50% do tráfego de produção

**Resposta correta: B**

**Justificativa:**
Na metáfora do **Pilot Light** (chama piloto), apenas o núcleo crítico da aplicação fica "aceso" na região secundária — tipicamente o banco de dados com replicação ativa.
No momento de failover, os servidores de aplicação (EC2) são provisionados rapidamente (usando AMIs pré-configuradas ou CloudFormation) e apontam para o banco já existente.
Isso reduz o RTO para cerca de 10 minutos (versus horas no Backup & Restore), com custo apenas ligeiramente maior.

---

### Questão 5

**Enunciado:**
Qual é a principal diferença entre as estratégias **Pilot Light** e **Warm Standby**?

**Alternativas:**
- A) Pilot Light usa múltiplas regiões; Warm Standby usa uma única região
- B) No Warm Standby, uma versão completa (porém em escala reduzida) do ambiente está sempre em execução; no Pilot Light, apenas os componentes críticos mínimos estão ativos
- C) Pilot Light requer RDS; Warm Standby não
- D) Warm Standby não permite failover automático; Pilot Light sim

**Resposta correta: B**

**Justificativa:**
- **Pilot Light:** apenas o "mínimo vital" está em execução (ex.: banco de dados). Os servidores de aplicação são levantados somente quando ocorre o failover. RTO: ~10 minutos.
- **Warm Standby:** uma versão completa do ambiente está em execução, mas em capacidade reduzida (ex.: instâncias menores, menos nós). No failover, basta escalar (Scale Up/Out) para capacidade de produção. RTO: minutos.

Warm Standby é mais caro (infraestrutura completa rodando 24/7 em menor escala) mas tem RTO menor e é mais testável do que o Pilot Light.

---

### Questão 6

**Enunciado:**
Uma empresa de e-commerce global não pode tolerar nenhuma interrupção de serviço e exige que qualquer falha seja imperceptível para os clientes, com RTO e RPO próximos de zero. Qual estratégia de DR deve ser adotada?

**Alternativas:**
- A) Backup & Restore com snapshots a cada hora
- B) Pilot Light com banco de dados replicado
- C) Warm Standby com Auto Scaling
- D) Multi-Site Active/Active em múltiplas regiões AWS

**Resposta correta: D**

**Justificativa:**
A estratégia **Multi-Site Active/Active** é a única que oferece RTO ≈ 0 e RPO ≈ 0, pois a aplicação está em plena operação em duas ou mais regiões simultaneamente. Se uma região falhar, o tráfego é redirecionado automaticamente (ex.: via Amazon Route 53 com health checks) para as demais regiões, sem interrupção perceptível.
É a estratégia mais cara e complexa, pois requer manter infraestrutura completa de produção em múltiplas regiões ao mesmo tempo.

---

### Questão 7

**Enunciado:**
Um arquiteto precisa implementar failover geográfico automático entre duas regiões AWS. Qual serviço AWS fornece essa capacidade de roteamento automático com verificações de integridade (health checks)?

**Alternativas:**
- A) AWS CloudFormation
- B) Amazon Route 53
- C) Amazon CloudFront
- D) AWS Global Accelerator

**Resposta correta: B**

**Justificativa:**
O **Amazon Route 53** é o serviço de DNS da AWS e suporta políticas de roteamento de failover com health checks. Quando o endpoint primário falha nas verificações de integridade, o Route 53 redireciona automaticamente as requisições DNS para o endpoint secundário (outra região).
Embora o AWS Global Accelerator também suporte failover (D), o Route 53 é o serviço mais diretamente ensinado no contexto de DR geográfico no Módulo 16.

---

### Questão 8

**Enunciado:**
Uma equipe de DevOps quer garantir que consiga recriar ambientes de infraestrutura idênticos rapidamente durante uma recuperação de desastre, reduzindo o RTO. Qual abordagem é mais eficiente?

**Alternativas:**
- A) Documentar todos os passos manuais em um runbook PDF
- B) Usar AWS CloudFormation para tratar infraestrutura como código (IaC) e provisionar ambientes duplicados automaticamente
- C) Tirar screenshots de cada configuração do Console AWS
- D) Manter uma lista de AMIs por e-mail para o time de operações

**Resposta correta: B**

**Justificativa:**
O **AWS CloudFormation** (Infrastructure as Code) permite provisionar ambientes inteiros — VPC, subnets, grupos de segurança, instâncias EC2, bancos de dados — de forma automatizada e repetível a partir de um template JSON/YAML.
Durante um desastre, você executa o template na região secundária e o ambiente de recuperação é criado em minutos, sem intervenção manual propensa a erros. Isso reduz drasticamente o RTO.

---

### Questão 9

**Enunciado:**
Qual é a estratégia de EC2 mais eficiente para minimizar o RTO em um cenário de recuperação de desastres, assumindo que os dados são armazenados externamente (fora da instância)?

**Alternativas:**
- A) Manter snapshots EBS semanais e restaurar manualmente
- B) Armazenar dados críticos fora da instância (S3, RDS) e desenvolver processos de reconstrução rápida da instância (AMIs pré-configuradas)
- C) Usar instâncias Spot para reduzir custos de standby
- D) Duplicar manualmente cada instância em uma segunda região

**Resposta correta: B**

**Justificativa:**
A estratégia mais eficiente para EC2 no contexto de DR é **separar estado (dados) de computação**: armazenar dados em serviços gerenciados externos como Amazon S3, RDS ou EFS, e ter AMIs pré-configuradas (com a aplicação já instalada) prontas para lançamento rápido.
Quando a instância falha, uma nova instância é lançada a partir da AMI pré-configurada e aponta para os dados já disponíveis externamente — RTO de minutos.
Instâncias Spot (C) não são indicadas para DR pois podem ser interrompidas pela AWS a qualquer momento.

---

### Questão 10

**Enunciado:**
Quais serviços AWS podem ser protegidos pelo **AWS Backup** de forma centralizada? (Selecione as opções corretas)

**Alternativas:**
- A) Somente Amazon EC2 e Amazon EBS
- B) Amazon EC2, Amazon EBS, Amazon RDS, Amazon DynamoDB, Amazon EFS, Amazon S3 e AWS Storage Gateway
- C) Somente serviços de banco de dados (RDS, DynamoDB)
- D) Apenas serviços serverless (Lambda, Fargate)

**Resposta correta: B**

**Justificativa:**
O **AWS Backup** é um serviço totalmente gerenciado que centraliza e automatiza backups de múltiplos serviços AWS, incluindo:
- Amazon EC2 e EBS (volumes e instâncias)
- Amazon RDS (bancos relacionais)
- Amazon DynamoDB (NoSQL)
- Amazon EFS (sistema de arquivos elástico)
- Amazon S3 (armazenamento de objetos)
- AWS Storage Gateway
- Amazon FSx
- Amazon Neptune e Amazon DocumentDB

Isso permite uma política de backup unificada (RPO consistente) em vez de configurar backups separadamente em cada serviço.

---

### Questão 11

**Enunciado:**
Uma empresa realiza backups diários às 22h e sofre uma falha às 20h do dia seguinte. Qual é o RPO máximo neste cenário?

**Alternativas:**
- A) 2 horas
- B) 22 horas
- C) 24 horas
- D) 46 horas

**Resposta correta: B**

**Justificativa:**
O backup mais recente foi às 22h do dia anterior. A falha ocorreu às 20h do dia seguinte.
Intervalo = 22h de dados perdidos (de 22h00 do dia D até 20h00 do dia D+1).
Portanto, o RPO máximo é **22 horas** — é a quantidade de dados (em tempo) que a empresa perderá se o backup anterior às 22h for o ponto de restauração.
Isso ilustra por que a estratégia Backup & Restore tem RPO alto: o RPO é igual ao intervalo entre backups consecutivos mais o tempo transcorrido desde o último backup até o desastre.

---

## Conceitos-Chave do Módulo 16 para Revisão

| Conceito | Definição rápida |
|---|---|
| RPO (Recovery Point Objective) | Perda máxima aceitável de dados, medida em tempo |
| RTO (Recovery Time Objective) | Tempo máximo aceitável de indisponibilidade |
| Backup & Restore | Estratégia mais barata; RTO e RPO em horas; sem infraestrutura em standby |
| Pilot Light | Componentes core rodando em standby (ex.: BD); RTO ~10 min; custo baixo |
| Warm Standby | Ambiente completo em escala reduzida; RTO em minutos; custo médio |
| Multi-Site Active/Active | Dois+ ambientes em produção simultânea; RTO ~0; custo alto |
| AMI (Amazon Machine Image) | Snapshot completo de instância EC2 (SO + dados + configuração) |
| Snapshot EBS | Backup incremental de volume de disco |
| AWS Backup | Serviço gerenciado para centralizar e automatizar backups multi-serviço |
| AWS CloudFormation | IaC para recriar ambientes rapidamente; reduz RTO |
| Amazon Route 53 | DNS com health checks e failover automático entre regiões |

---

## Tabela Comparativa das Estratégias de DR

| Estratégia | RTO típico | RPO típico | Custo | Infraestrutura ativa |
|---|---|---|---|---|
| Backup & Restore | Horas | Horas | Muito baixo | Nenhuma |
| Pilot Light | ~10 minutos | Horas | Baixo | Apenas BD / componentes core |
| Warm Standby | Minutos | Minutos | Médio | Ambiente completo (escala reduzida) |
| Multi-Site | Segundos a zero | Segundos a zero | Alto | Ambiente completo em 2+ regiões |

---

> **Lembrete:** Confirme os enunciados exatos e alternativas no seu Canvas antes da prova.
> A ordem das alternativas e pequenas variações de texto são comuns entre turmas.
> O vídeo "Module 16 Knowledge Check Answers - Planning for Disaster - AWS Cloud
> Architecting SAA-C03" no YouTube pode ser um recurso adicional de estudo.
