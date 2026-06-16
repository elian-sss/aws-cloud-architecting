# Módulo 15 – Respostas do Teste de Conhecimento (Knowledge Check)

> ⚠️ **Aviso:** as perguntas e a ordem das alternativas mudam entre turmas/versões. Confira o enunciado exato no seu Canvas antes de marcar. Itens sujeitos a variação estão sinalizados com `[confirme no seu Canvas]`.

---

## Questão 1 – Qual cenário descreve um desafio à velocidade dos dados?

✅ **Um site de compras coleta fluxos de cliques para fazer recomendações personalizadas enquanto o usuário está comprando; quando o site está muito ocupado, há atraso no retorno dos resultados aos clientes.**

❌ Um pipeline ingere dados de sites de vendas regionais e o lote noturno falha por falta de espaço em disco. (*isso é **Volume** — quantidade de dados acima da capacidade de armazenamento.*)

❌ Um departamento de vendas quer usar uma fonte de dados, mas não tem informações sobre linhagem ou qualidade. (*isso é **Veracidade** — confiabilidade/qualidade dos dados.*)

❌ Os escritórios regionais enviam dados em diferentes formatos de arquivos. (*isso é **Variedade** — múltiplos formatos/estruturas.*)

**Por quê:** entre os "V"s do Big Data (Volume, **Velocidade**, Variedade, Veracidade, Valor), **Velocidade** é a rapidez com que os dados são gerados e precisam ser processados/entregues, geralmente em tempo real. O cenário de fluxos de cliques exige resposta imediata enquanto o cliente navega — o atraso sob carga é um clássico desafio de velocidade (latência/throughput em tempo real).

---

## Questão 2 – Qual declaração descreve o objetivo de uma arquitetura de dados moderna?

✅ **Oferecer aos usuários a capacidade de acessar todos os dados de uma organização integrando um data lake, um data warehouse e outros armazenamentos de dados com propósito específico.**

❌ Selecionar um único serviço de ingestão compatível com todos os formatos, estruturas e requisitos de velocidade de todas as fontes. (*uma arquitetura moderna usa várias ferramentas com propósito específico, não um serviço único para tudo.*)

❌ Selecionar serviços de streaming criados especificamente para disponibilizar todos os dados para análise em tempo real. (*muito restrito; streaming é só uma parte, não cobre todos os dados/análises.*)

❌ Oferecer acesso a todos os dados por meio de um data warehouse altamente estruturado com consultas SQL rápidas. (*restrito a dados estruturados; ignora dados não/semiestruturados de um data lake.*)

**Por quê:** uma **arquitetura de dados moderna** assume que nenhuma ferramenta única atende a tudo. O objetivo é **integrar** um **data lake** (dados brutos/não estruturados), um **data warehouse** (dados estruturados para BI) e **outros armazenamentos com propósito específico** (NoSQL, séries temporais, busca etc.), dando aos usuários acesso a **todos os dados** com a ferramenta certa para cada caso.

---

## Questão 3 – Qual cenário de workload de analytics é caso de uso para ingestão em lotes (batch)?

✅ **Enviar dados de transações de vendas a um local central periodicamente; analisar à noite e entregar relatórios às filiais pela manhã.**

❌ Enviar pequenos bits de clickstream em ritmo contínuo para análise imediata. (*ingestão por **streaming** — contínua e em tempo real.*)

❌ Produzir alertas em tempo real de logs para identificar fraudes assim que ocorrerem. (*streaming/tempo real.*)

❌ Preencher um painel com taxas de erro em tempo real de sensores de fábrica. (*streaming/tempo real.*)

**Por quê:** a ingestão em **lotes** processa **grandes volumes** em **intervalos periódicos/agendados**, sem resposta imediata. Transações enviadas periodicamente, analisadas à noite e com relatórios pela manhã é o caso clássico de batch. As demais têm palavras-chave de tempo real ("imediata", "em tempo real", "assim que ocorrerem") = streaming.

---

## Questão 4 – Ingerir resultados de um sequenciador de RNA armazenados em file storage on-premises: como?

✅ **Usar o AWS DataSync para transferir os dados do armazenamento de arquivos on-premises para um bucket do Amazon S3 no data lake.**

❌ Usar o AWS Database Migration Service (DMS) para sincronizar o file storage com o S3. (*o DMS migra/sincroniza **bancos de dados**, não armazenamento de arquivos.*)

❌ Usar o Amazon AppFlow para conectar aos dados on-premises e movê-los para o pipeline. (*o AppFlow integra dados de **aplicações SaaS** (Salesforce, SAP etc.), não de file storage on-premises.*)

❌ Usar o AWS Data Exchange para assinar os dados de sequenciamento de RNA. (*serve para **assinar dados de terceiros**; aqui os dados são privados e próprios da empresa.*)

**Por quê:** os resultados estão em **armazenamento de arquivos (NAS) on-premises**. O **AWS DataSync** é feito para **transferir grandes volumes de dados de sistemas de arquivos on-premises** (NFS, SMB, NAS) para AWS (S3, EFS, FSx) de forma rápida, segura e automatizada — exatamente o caso de levar os arquivos ao bucket do data lake.

---

## Questão 5 – Descobrir o esquema de um novo JSON no S3 com menos etapas e sem código: qual recurso do AWS Glue?

✅ **Executar um crawler do AWS Glue no bucket do S3.**

❌ Configurar um fluxo de trabalho do Glue para orquestrar jobs que transformem os dados em formato colunar aberto. (*envolve transformação e orquestração — mais etapas, e o objetivo é só descobrir o esquema.*)

❌ Usar o AWS Glue Studio para escrever um script que converta JSON em Apache Parquet. (*exige escrever **código** e faz conversão, não descoberta de esquema.*)

❌ Usar o AWS Glue Studio para transformar os dados e movê-los para o data warehouse. (*é job de ETL/movimentação, não descoberta de esquema; mais etapas.*)

**Por quê:** um **crawler do AWS Glue** percorre os dados no S3, **infere automaticamente o esquema** (colunas, tipos, formato) e popula o **Glue Data Catalog** com a tabela de metadados — **sem código** e com o **menor número de etapas**.

---

## Questão 6 – Transformar clickstream em tempo real para dashboard no OpenSearch + relatório mensal: qual configuração?

✅ **Kinesis Data Streams para capturar → Amazon Managed Service for Apache Flink para consumir e transformar → Amazon Data Firehose para entregar os dados transformados ao OpenSearch Service.**

❌ Dois pipelines: um (Flink → OpenSearch) e outro (Kinesis Data Streams → S3). (*complexidade desnecessária e não liga o relatório ao dashboard.*)

❌ Data Firehose captura → S3 + crawler do AWS Glue para consultas. (*não atende a transformar em tempo real nem ao dashboard em tempo real no OpenSearch.*)

❌ Kinesis Data Streams → Flink → OpenSearch + Redshift Spectrum para SQL "no fluxo de dados". (*o Redshift Spectrum consulta dados no **S3**, não um fluxo; e nada é gravado em S3 nesse desenho. Incorreto.*)

**Por quê:** o cenário pede (1) **transformar conforme chega**, (2) **dashboard em tempo real no OpenSearch** e (3) **relatório mensal baseado no dashboard**. Fluxo correto: **Kinesis Data Streams** (captura) → **Managed Service for Apache Flink** (transforma em tempo real) → **Data Firehose** (entrega ao **OpenSearch**). O relatório mensal sai nativamente do **OpenSearch Dashboards** (reporting), sem serviços extras.

---

## Questão 7 – Qual declaração descreve com precisão uma consideração para criar armazenamento de pipeline?

✅ **Arquivar os dados fora de bancos de dados relacionais em uma opção de armazenamento mais econômica.**

❌ Armazenar os dados brutos que serão usados para analytics em um data warehouse. (*dados **brutos** vão para um **data lake** (ex.: S3); o warehouse guarda dados já estruturados.*)

❌ Escolher a opção que fornece as consultas mais rápidas, independentemente do caso de uso. (*errado: a escolha deve considerar o caso de uso.*)

❌ Escolher a opção de menor custo, independentemente do caso de uso pretendido. (*errado pelo mesmo motivo — ignorar o caso de uso não é boa consideração.*)

**Por quê:** uma consideração correta é **mover dados que não precisam ficar em bancos relacionais (caros) para opções mais econômicas** (S3, classes de arquivamento), adequando o armazenamento ao padrão de acesso. Alternativas que dizem "independentemente do caso de uso" são erradas por princípio; e dados brutos pertencem ao data lake, não ao warehouse.

---

## Questão 8 – Repositório central de baixo custo para dados estruturados E não estruturados: qual opção?

✅ **Amazon S3.**

❌ Amazon Quantum Ledger Database (QLDB). (*banco de razão (ledger) imutável para registros transacionais verificáveis; não é repositório central de dados variados.*)

❌ Amazon Redshift. (*data warehouse para dados **estruturados**; não armazena bem não estruturados e é mais caro que S3 para dados brutos.*)

❌ AWS Database Migration Service (DMS). (*serviço de **migração** de bancos, não um repositório de armazenamento.*)

**Por quê:** o requisito é um **repositório central de baixo custo** para dados **estruturados e não estruturados** — ou seja, um **data lake**. O **Amazon S3** é a base de data lakes na AWS: armazena qualquer tipo de objeto, é altamente durável e tem custo baixo, com classes de armazenamento para otimizar custos.

---

## Questão 9 – Migrar um cluster Apache Hadoop on-premises (jobs programados, processamento paralelo): solução MAIS adequada?

✅ **Amazon EMR.**

❌ AWS Glue. (*ETL serverless baseado em Spark; ótimo para transformações, mas não é a migração direta de um cluster Hadoop com seus frameworks/jobs.*)

❌ Amazon Managed Service for Apache Flink. (*processamento de **streams em tempo real**, não jobs Hadoop em lote/paralelo.*)

❌ AWS Glue DataBrew. (*preparação/limpeza visual de dados sem código; não roda cluster Hadoop.*)

**Por quê:** para **migrar um cluster Apache Hadoop** que roda **jobs programados com processamento paralelo**, o **Amazon EMR** é a plataforma gerenciada da AWS para big data com **Hadoop/Spark/Hive/Presto**. Permite migrar os workloads quase como estão, em clusters gerenciados e escaláveis.

---

## Questão 10 – Consultar diariamente agregados de vendas no S3, de forma pontual e MAIS econômica: qual serviço?

✅ **Amazon Athena.**

❌ Amazon Redshift. (*exige provisionar/manter um cluster; caro e excessivo para consultas pontuais.*)

❌ Amazon OpenSearch Service. (*busca e análise de logs/texto; não é a forma econômica de SQL ad-hoc sobre o S3.*)

❌ Amazon QuickSight. (*ferramenta de **BI/visualização**, não um motor de consulta SQL direto no S3; tem custo de assinatura.*)

**Por quê:** o cenário pede consultas **ad-hoc/pontuais** sobre dados no **S3**, da forma **mais econômica**. O **Amazon Athena** é **serverless** e cobra **por consulta** (dados escaneados), sem cluster nem custo fixo — consulta direto o S3 com SQL padrão, ideal para análises ocasionais.

---

## Gabarito rápido

| # | Resposta |
|---|----------|
| 1 | Site de compras com clickstream e atraso sob carga (Velocidade). |
| 2 | Integrar data lake + data warehouse + armazenamentos com propósito específico. |
| 3 | Transações enviadas periodicamente, analisadas à noite, relatórios pela manhã (batch). |
| 4 | AWS DataSync para transferir o file storage on-premises para o S3. |
| 5 | Executar um crawler do AWS Glue no bucket do S3. |
| 6 | Kinesis Data Streams → Apache Flink (transforma) → Data Firehose → OpenSearch. |
| 7 | Arquivar dados fora de bancos relacionais em armazenamento mais econômico. |
| 8 | Amazon S3. |
| 9 | Amazon EMR. |
| 10 | Amazon Athena. |
