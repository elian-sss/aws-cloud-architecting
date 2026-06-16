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

## Knowledge Check — Módulo 16: Planning for Disaster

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
