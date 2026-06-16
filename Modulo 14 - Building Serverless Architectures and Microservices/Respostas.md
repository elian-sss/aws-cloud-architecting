# Módulo 14 – Respostas: Building Serverless Architectures and Microservices

> **Instrucao importante:** As questoes do Knowledge Check podem variar entre turmas e versoes do AWS Academy. As respostas abaixo sao baseadas nos temas canonicos do Modulo 14 (versao 3.x). Antes de submeter, **confirme a pergunta exata no seu Canvas** – as alternativas de texto podem diferir levemente. Questoes rotuladas com "(confirme no seu Canvas)" sao especialmente sujeitas a variacoes de enunciado.

---

## Parte 1 – Perguntas do Laboratorio Guiado

Estas perguntas aparecem durante ou ao final do laboratorio no Vocareum. As respostas refletem o que voce executa no proprio lab.

---

### Pergunta L1 – Qual e o nome do grupo de logs criado automaticamente pelo Lambda para a funcao `LambdaCRUD`?

**Resposta correta:** `/aws/lambda/LambdaCRUD`

**Justificativa:** O AWS Lambda cria automaticamente um **log group** no Amazon CloudWatch Logs com o padrao de nomenclatura `/aws/lambda/<nome-da-funcao>`. Voce nao precisa criar esse grupo manualmente – ele e gerado na primeira execucao da funcao, desde que a execution role possua as permissoes `logs:CreateLogGroup`, `logs:CreateLogStream` e `logs:PutLogEvents`. A `LabRole` ja inclui essas permissoes.

---

### Pergunta L2 – Qual e o papel (role) de execucao utilizado pela funcao Lambda neste laboratorio e por que nao podemos criar uma nova role?

**Resposta correta:** A execution role utilizada e a **LabRole**, que ja existe no ambiente AWS Academy.

**Justificativa:** O AWS Academy Learner Lab (Vocareum) restringe permissoes de IAM para impedir a criacao arbitraria de roles e politicas, preservando a seguranca do ambiente compartilhado. A `LabRole` e pre-configurada com as permissoes necessarias para os laboratorios do curso (acesso ao DynamoDB, CloudWatch Logs, S3, entre outros). Ao criar a funcao Lambda, voce seleciona **Use an existing role** > **LabRole**.

---

### Pergunta L3 – O que acontece quando voce faz o deploy de um stage no API Gateway?

**Resposta correta:** Um **snapshot** da configuracao atual da API (recursos, metodos, integracoes) e publicado e recebe uma URL publica chamada **Invoke URL**.

**Justificativa:** No API Gateway, o conceito de **stage** (ex.: `producao`, `dev`, `test`) representa uma versao publicada da API. Sem o deploy, as alteracoes feitas nos recursos e metodos nao ficam acessiveis externamente. Cada stage possui sua propria Invoke URL no formato:
```
https://<api-id>.execute-api.<regiao>.amazonaws.com/<stage>
```
O deploy e necessario sempre que voce alterar a API e quiser que as mudancas reflitam no endpoint publico.

---

### Pergunta L4 – Qual e o tipo de banco de dados do Amazon DynamoDB e quais sao suas caracteristicas serverless?

**Resposta correta:** O DynamoDB e um banco de dados **NoSQL gerenciado e serverless**, com escalabilidade automatica, alta disponibilidade em multiplas zonas de disponibilidade (AZs) e modelo de cobranca por requisicao ou capacidade provisionada.

**Justificativa:** O DynamoDB e serverless no sentido de que voce nao provisiona ou gerencia servidores, patches de SO ou dimensionamento manual. Basta criar a tabela, definir a chave primaria (partition key) e comecar a usar. Ele escala automaticamente em resposta ao volume de requisicoes e oferece replicacao multi-AZ por padrao, garantindo alta disponibilidade.

---

### Pergunta L5 – No codigo Python da Lambda deste lab, qual funcao e o ponto de entrada que o servico Lambda chama?

**Resposta correta:** `lambda_handler(event, context)`

**Justificativa:** Por convencao (e por configuracao no console do Lambda, campo **Handler**), o AWS Lambda sempre chama a funcao cujo nome e especificado no handler. O padrao para Python e `lambda_function.lambda_handler`, onde `lambda_function` e o nome do arquivo Python (sem `.py`) e `lambda_handler` e o nome da funcao dentro do arquivo. O parametro `event` contem os dados enviados pelo acionador (neste caso, o body da requisicao do API Gateway), e `context` contem informacoes sobre o ambiente de execucao.

---

## Parte 2 – Knowledge Check do Modulo 14

As questoes abaixo sao as mais frequentes no Knowledge Check do Modulo 14 do AWS Academy Cloud Architecting. Para cada questao ha: o enunciado tipico, a resposta correta e a justificativa tecnica.

> **Lembrete:** Confirme o enunciado exato no seu Canvas antes de responder. As respostas corretas estao indicadas com **(CORRETA)**.

---

### Questao KC-1 – Beneficios de uma arquitetura serverless

**Enunciado (confirme no seu Canvas):**
*"Um arquiteto de solucoes deseja propor uma arquitetura de microsservicos na AWS para a diretoria da empresa. Quais beneficios da computacao serverless ele deve incluir na proposta? (Selecione TRES)"*

**Alternativas tipicas:**
- A) Alta disponibilidade incorporada
- B) Necessidade de gerenciar o sistema operacional dos servidores
- C) Escalonamento continuo e automatico
- D) Pagamento apenas pelo valor consumido (pay-for-value)
- E) Controle total sobre o hardware fisico

**Resposta correta:** **(A), (C), (D)**

**Justificativa:**
- **(A) Alta disponibilidade incorporada:** Servicos serverless como Lambda e DynamoDB replicam automaticamente dados e execucao em multiplas Zonas de Disponibilidade (AZs), sem configuracao adicional.
- **(C) Escalonamento continuo:** O Lambda escala automaticamente de zero ate milhares de execucoes concorrentes em milissegundos, sem intervencao manual.
- **(D) Pay-for-value:** Com Lambda, voce paga apenas pelo numero de invocacoes e pelo tempo de execucao em milissegundos. Nao ha custo em periodos ociosos.
- **(B) e (E)** estao erradas pois descrevem caracteristicas da computacao tradicional com servidores (IaaS/on-premises), que sao justamente o que o modelo serverless **elimina**.

---

### Questao KC-2 – Solucao serverless para formulario web

**Enunciado (confirme no seu Canvas):**
*"Um desenvolvedor precisa criar um formulario web simples para capturar informacoes de trajeto dos funcionarios no site interno da empresa. Qual solucao serverless seria mais adequada?"*

**Alternativas tipicas:**
- A) Hospedar os arquivos estaticos no Amazon EC2 com Auto Scaling, usar Amazon RDS para o banco e AWS Elastic Beanstalk para o backend.
- B) Hospedar os ativos estaticos no Amazon S3, usar Amazon DynamoDB para armazenar os dados e usar Amazon API Gateway com AWS Lambda para interagir com o banco.
- C) Hospedar o site no Amazon EC2, usar Amazon Aurora Serverless para o banco e AWS Lambda para o backend.
- D) Usar o AWS Elastic Beanstalk para hospedar tudo e Amazon RDS Multi-AZ para persistencia.

**Resposta correta:** **(B)**

**Justificativa:** A alternativa B descreve uma arquitetura **100% serverless**:
- **S3** hospeda os arquivos HTML, CSS e JavaScript estaticos sem necessidade de servidor web.
- **API Gateway** expoe um endpoint HTTP seguro para receber os dados do formulario.
- **Lambda** processa os dados recebidos sem necessidade de servidor de aplicacao.
- **DynamoDB** armazena os dados de forma serverless e escalavel.

As demais alternativas incluem EC2, Elastic Beanstalk ou RDS, que sao servicos que exigem gerenciamento de servidores (IaaS ou PaaS com servidores subjacentes), nao sendo plenamente serverless.

---

### Questao KC-3 – Caracteristicas dos microsservicos

**Enunciado (confirme no seu Canvas):**
*"Quais das seguintes opcoes descrevem caracteristicas de uma arquitetura de microsservicos? (Selecione DUAS)"*

**Alternativas tipicas:**
- A) Os componentes sao fortemente acoplados e dependentes uns dos outros
- B) Cada servico pode ser desenvolvido, implantado e escalado de forma independente
- C) A aplicacao inteira deve ser reimplantada quando qualquer componente e atualizado
- D) Os servicos se comunicam por meio de APIs bem definidas
- E) Microsservicos exigem que todos os servicos usem a mesma linguagem de programacao

**Resposta correta:** **(B) e (D)**

**Justificativa:**
- **(B)** A independencia de deploy e uma das caracteristicas centrais de microsservicos. Cada servico tem seu proprio ciclo de vida, podendo ser atualizado, escalado ou substituido sem afetar os demais.
- **(D)** A comunicacao via APIs (tipicamente REST ou mensageria como SQS/SNS) e o que permite o desacoplamento entre servicos, substituindo a comunicacao interna de monolitos.
- **(A)** descreve um **monolito** (acoplamento forte).
- **(C)** tambem e caracteristica de monolito.
- **(E)** e falsa: microsservicos podem usar linguagens diferentes (Python, Node.js, Java etc.).

---

### Questao KC-4 – O que o AWS Lambda elimina em relacao a infraestrutura

**Enunciado (confirme no seu Canvas):**
*"Quais das seguintes tarefas de infraestrutura sao eliminadas ao usar o AWS Lambda? (Selecione DUAS)"*

**Alternativas tipicas:**
- A) Escrever o codigo da aplicacao
- B) Gerenciar e aplicar patches no sistema operacional dos servidores
- C) Provisionar e escalar servidores manualmente
- D) Definir a logica de negocios da funcao
- E) Configurar variaveis de ambiente

**Resposta correta:** **(B) e (C)**

**Justificativa:** O Lambda e um servico de computacao **sem servidor** (serverless), o que significa que a AWS gerencia toda a infraestrutura subjacente:
- **(B)** A AWS aplica patches de seguranca e atualizacoes do SO automaticamente.
- **(C)** A AWS provisiona e escala a capacidade computacional automaticamente com base na demanda.
- **(A) e (D)** sao responsabilidades do desenvolvedor – voce ainda precisa escrever o codigo.
- **(E)** Variaveis de ambiente ainda sao configuradas pelo desenvolvedor no console do Lambda.

---

### Questao KC-5 – Modelo de cobranca do AWS Lambda

**Enunciado (confirme no seu Canvas):**
*"Com base no modelo de preco do AWS Lambda, quando o cliente e cobrado?"*

**Alternativas tipicas:**
- A) A cobranca e feita por hora, independentemente de a funcao ser executada ou nao.
- B) A cobranca e feita pelo numero de invocacoes e pela duracao da execucao, medida em milissegundos.
- C) A cobranca e feita pelo tamanho do codigo da funcao em megabytes.
- D) A cobranca e feita pelo numero de funcoes criadas na conta AWS.

**Resposta correta:** **(B)**

**Justificativa:** O Lambda usa um modelo de preco **pay-per-use**:
1. **Numero de invocacoes:** O Free Tier inclui 1 milhao de invocacoes gratuitas por mes. Apos isso, cobra-se por cada invocacao.
2. **Duracao da execucao:** Cobrada em incrementos de 1 ms, com base na memoria configurada para a funcao (de 128 MB a 10.240 MB).

Isso significa que se a funcao nunca for chamada, o custo e zero. Esse modelo torna o Lambda economicamente eficiente para cargas de trabalho variaveis ou esporadicas.

---

### Questao KC-6 – Gatilhos (triggers) do AWS Lambda

**Enunciado (confirme no seu Canvas):**
*"Quais dos seguintes servicos AWS podem ser configurados como gatilhos (triggers) para uma funcao AWS Lambda? (Selecione TRES)"*

**Alternativas tipicas:**
- A) Amazon API Gateway
- B) Amazon EC2
- C) Amazon S3
- D) Amazon RDS
- E) Amazon DynamoDB Streams

**Resposta correta:** **(A), (C), (E)**

**Justificativa:** O Lambda pode ser acionado por dezenas de servicos AWS. Os mais comuns e cobrados no Modulo 14 sao:
- **(A) Amazon API Gateway:** Invoca Lambda ao receber uma requisicao HTTP (REST ou WebSocket).
- **(C) Amazon S3:** Invoca Lambda quando um objeto e criado, modificado ou deletado em um bucket (ex.: processar imagens, carregar CSV).
- **(E) Amazon DynamoDB Streams:** Invoca Lambda ao detectar alteracoes em uma tabela DynamoDB (ex.: notificacoes em tempo real, replicacao de dados).
- **(B) Amazon EC2:** E um servico de computacao, nao um gatilho de Lambda.
- **(D) Amazon RDS:** Nao possui integracao nativa de trigger com Lambda (ao contrario do DynamoDB Streams).

---

### Questao KC-7 – Papel do Amazon API Gateway em uma arquitetura serverless

**Enunciado (confirme no seu Canvas):**
*"Qual e o principal papel do Amazon API Gateway em uma arquitetura serverless com AWS Lambda?"*

**Alternativas tipicas:**
- A) Armazenar o codigo da funcao Lambda em um bucket S3.
- B) Atuar como um endpoint HTTP seguro que recebe requisicoes de clientes e as repassa para a funcao Lambda.
- C) Provisionar servidores EC2 para executar a funcao Lambda.
- D) Monitorar automaticamente os logs da funcao Lambda no CloudWatch.

**Resposta correta:** **(B)**

**Justificativa:** O Amazon API Gateway funciona como a "porta de entrada" da sua aplicacao serverless:
- Expoe a funcao Lambda via um endpoint HTTPS publico, sem necessidade de configurar servidores web.
- Gerencia autenticacao (IAM, Cognito, API Keys), autorizacao, throttling (limitacao de taxa) e cache de respostas.
- Converte a requisicao HTTP recebida em um evento JSON e o passa para a funcao Lambda.
- Converte a resposta JSON da Lambda de volta em uma resposta HTTP para o cliente.
- **(A)** e funcao do S3, nao do API Gateway.
- **(C)** contradiz o conceito serverless.
- **(D)** e funcao do CloudWatch, nao do API Gateway.

---

### Questao KC-8 – Diferenca entre arquitetura monolitica e de microsservicos

**Enunciado (confirme no seu Canvas):**
*"Qual das seguintes afirmacoes descreve corretamente a diferenca entre uma arquitetura monolitica e uma arquitetura de microsservicos?"*

**Alternativas tipicas:**
- A) Em uma arquitetura monolitica, cada componente e implantado de forma independente; em microsservicos, tudo e implantado junto.
- B) Em uma arquitetura monolitica, todos os componentes sao construidos, implantados e escalados como uma unica unidade; em microsservicos, cada componente e independente.
- C) Arquiteturas de microsservicos sao mais simples de desenvolver do que monolitos.
- D) Microsservicos exigem mais infraestrutura do que monolitos na AWS.

**Resposta correta:** **(B)**

**Justificativa:**
- **Monolito:** Toda a aplicacao e desenvolvida como uma unica base de codigo. Para atualizar um modulo, e necessario reimplantar toda a aplicacao. O escalonamento deve ser feito para toda a aplicacao, mesmo que apenas um componente esteja sob alta demanda.
- **Microsservicos:** Cada servico e autonomo, com seu proprio repositorio, ciclo de implantacao e escalonamento. Falhas em um servico nao propagam para os demais. Permite times independentes trabalhando em paralelo.
- **(A)** inverte as definicoes.
- **(C)** e falsa: microsservicos tem maior complexidade operacional (redes, contratos de API, observabilidade distribuida).
- **(D)** e contextual – microsservicos na AWS podem usar menos infraestrutura (serverless) ou mais (containers), dependendo da implementacao.

---

### Questao KC-9 – Monitoramento de funcoes Lambda com CloudWatch

**Enunciado (confirme no seu Canvas):**
*"Como o Amazon CloudWatch e usado para monitorar funcoes AWS Lambda?"*

**Alternativas tipicas:**
- A) O CloudWatch armazena o codigo da funcao Lambda para backup automatico.
- B) O CloudWatch coleta automaticamente metricas (invocacoes, duracao, erros) e armazena os logs gerados pela funcao em grupos de logs.
- C) O CloudWatch provisiona servidores adicionais quando a Lambda atinge o limite de concorrencia.
- D) O CloudWatch envia e-mails ao desenvolvedor sempre que uma funcao e invocada.

**Resposta correta:** **(B)**

**Justificativa:** O CloudWatch oferece duas formas de observabilidade para Lambda:
1. **Metricas automaticas (CloudWatch Metrics):** Lambda publica metricas como `Invocations`, `Duration`, `Errors`, `Throttles` e `ConcurrentExecutions` automaticamente. Voce pode criar alarmes baseados nessas metricas.
2. **Logs (CloudWatch Logs):** Todo `print()` ou chamada de logging no codigo Python aparece no grupo de logs `/aws/lambda/<nome-da-funcao>`. Cada execucao gera entradas com `START`, `END` e `REPORT`.

Alertas por e-mail exigem configuracao manual de **CloudWatch Alarms + SNS** – nao acontecem automaticamente.

---

### Questao KC-10 – Escalonamento automatico e concorrencia no Lambda

**Enunciado (confirme no seu Canvas):**
*"Como o AWS Lambda lida com um grande aumento repentino no numero de requisicoes simultaneas?"*

**Alternativas tipicas:**
- A) O Lambda faz fila de todas as requisicoes e as processa sequencialmente em uma unica instancia.
- B) O Lambda escala automaticamente, criando novas instancias da funcao em paralelo para atender a demanda, ate o limite de concorrencia da conta.
- C) O Lambda rejeita todas as requisicoes que ultrapassem 100 execucoes simultaneas.
- D) O desenvolvedor deve configurar manualmente o numero de instancias antes de um pico de demanda.

**Resposta correta:** **(B)**

**Justificativa:** O Lambda usa um modelo de **escalonamento automatico horizontal**:
- Quando multiplas requisicoes chegam simultaneamente, o Lambda cria instancias paralelas da funcao (cada invocacao e independente).
- O limite de **concorrencia** padrao e 1.000 execucoes simultaneas por regiao (pode ser aumentado por requisicao de suporte).
- O conceito de **concorrencia reservada** permite garantir capacidade para funcoes criticas.
- **Cold start:** As primeiras invocacoes de novas instancias podem ter latencia adicional (cold start). Instancias "aquecidas" (warm) reutilizam o mesmo container e sao mais rapidas.
- Esse modelo elimina a necessidade de Auto Scaling Groups, load balancers e pre-provisionamento de capacidade.

---

## Resumo das Respostas Rapidas

| Questao | Resposta Correta |
|---|---|
| KC-1 – Beneficios serverless (marque 3) | Alta disponibilidade, Escalonamento automatico, Pay-for-value |
| KC-2 – Formulario web serverless | S3 + API Gateway + Lambda + DynamoDB |
| KC-3 – Caracteristicas de microsservicos (marque 2) | Implantacao independente + Comunicacao via API |
| KC-4 – O que Lambda elimina (marque 2) | Gerenciamento de SO + Provisionamento de servidores |
| KC-5 – Modelo de cobranca do Lambda | Por invocacoes + duracao em ms |
| KC-6 – Gatilhos do Lambda (marque 3) | API Gateway + S3 + DynamoDB Streams |
| KC-7 – Papel do API Gateway | Endpoint HTTP seguro que aciona a Lambda |
| KC-8 – Monolito vs. Microsservicos | Monolito = uma unidade; Microsservicos = independentes |
| KC-9 – CloudWatch e Lambda | Coleta metricas e armazena logs automaticamente |
| KC-10 – Escalabilidade do Lambda | Cria instancias paralelas automaticamente |

---

> **Nota final:** Este material e de apoio ao estudo. As respostas foram elaboradas com base na documentacao oficial da AWS e no curriculo publico do AWS Academy Cloud Architecting v3.x. Sempre confirme o enunciado exato das questoes no Canvas da sua turma antes de submeter, pois o texto pode variar entre versoes do curso.
