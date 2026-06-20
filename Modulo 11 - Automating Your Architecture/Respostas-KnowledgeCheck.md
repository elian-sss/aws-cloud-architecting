# Módulo 11 – Respostas do Teste de Conhecimento (Knowledge Check)

> Gabarito comentado do Knowledge Check do Módulo 11 — *Automating Your Architecture*.
> ⚠️ As perguntas variam entre turmas/versões. Itens com `[confirme no seu Canvas]` são especialmente sujeitos a variação.

---

### Pergunta 1 — Quais são os motivos para usar a automação para provisionar recursos? (Selecione DUAS opções.)
- ✅ **Alinhamento com o princípio de design de confiabilidade**
- ❌ Requisito de automação para criar alguns recursos *(falso — automação não é requisito para criar recursos; dá para criá-los manualmente pelo Console)*
- ✅ **Processos manuais sem controle de versões**
- ❌ Requisito de automação para obter alta disponibilidade *(falso — automação ajuda, mas não é requisito para obter alta disponibilidade)*
- ❌ Despesas mais altas com processos manuais *(falso — a automação **não necessariamente reduz custos**; reduzir custo não é o motivo)*

**Por quê:** o pilar **Confiabilidade** do AWS Well-Architected inclui o princípio *"gerencie mudanças por automação"* — automatizar reduz erro humano e garante implantações repetíveis e confiáveis. E processos **manuais não têm controle de versão**: com IaC (CloudFormation + CodeCommit) cada mudança vira um commit versionado, rastreável e reversível — esse é o tema central deste lab. As demais alternativas confundem benefício com requisito (automação não é obrigatória para criar recursos nem para alta disponibilidade) ou supõem redução de custo, que **não é garantida**.

> Confirmado pelo feedback do próprio lab: "A automação não necessariamente reduz os custos (...) não é um requisito para alta disponibilidade (...) nem para a criação de recursos."

---

### Pergunta 2 — Quais são os benefícios de usar a infraestrutura como código (IaC) em vez de processos manuais? (Selecione DUAS opções.)
- ❌ Gerenciar todos os usuários da conta *(isso é responsabilidade do IAM, não um benefício de IaC)*
- ✅ **Propagar atualizações de um único ambiente para todos os ambientes**
- ✅ **Implantar ambientes com configuração consistente**
- ❌ Automatizar as verificações de segurança em todo o sistema *(função de serviços de segurança/auditoria, não o propósito de IaC)*
- ❌ Proteger os ambientes contra a exclusão *(é uma config pontual como `DeletionPolicy`/termination protection, não um benefício geral de IaC)*

**Por quê:** com IaC os recursos são definidos em **modelos reutilizáveis**, então você replica o mesmo modelo e obtém ambientes com **configuração idêntica e confiável** (dev = prod = outra Região) — foi o que você fez ao duplicar rede e app em `us-west-2`. E como tudo é versionado, uma alteração no modelo pode ser **propagada para todos os ambientes** que o usam, em vez de repetir cliques manualmente em cada um.

---

### Pergunta 3 — Um arquiteto quer configurar rapidamente uma implementação segura de um Amazon FSx for Windows File Server que siga as práticas recomendadas da AWS. Qual solução ele deve usar?
- ❌ Um modelo do AWS CloudFormation baixado da internet *(origem não confiável; não garante segurança nem práticas recomendadas)*
- ❌ AWS CloudFormation Designer *(ferramenta visual para desenhar/editar modelos — não entrega uma solução pronta e validada)*
- ✅ **AWS Quick Start**
- ❌ Imagem de máquina da Amazon (AMI) no AWS Marketplace *(AMI é imagem de instância EC2; não provisiona o FSx nem a arquitetura completa)*

**Por quê:** os **AWS Quick Starts** são arquiteturas de referência empacotadas em modelos do **CloudFormation já validados pela AWS** e parceiros, seguindo as **práticas recomendadas** de segurança e alta disponibilidade. Permitem implantar rapidamente cargas comuns (como o FSx for Windows File Server) com poucos cliques, sem montar tudo do zero.

---

### Pergunta 4 — O que é o Amazon Q Developer?
- ✅ **Um complemento de codificação baseado em inteligência artificial (IA)**
- ❌ Um ambiente de desenvolvimento integrado (IDE) *(ele funciona dentro de IDEs como VS Code e JetBrains, mas não é um IDE)*
- ❌ Um conjunto de arquiteturas de referência automatizadas *(isso descreve os AWS Quick Starts)*
- ❌ Um modelo para implantação rápida de aplicações *(isso é um modelo do CloudFormation)*

**Por quê:** o **Amazon Q Developer** (sucessor do Amazon CodeWhisperer) é um **assistente de codificação com IA generativa** — sugere código em tempo real, responde perguntas, ajuda a depurar e a explicar trechos direto no IDE e na AWS. É um "companion" do desenvolvedor, não um ambiente nem um modelo de implantação.

---

### Pergunta 5 — Quais são os motivos para usar o Amazon Q Developer? (Selecione DUAS opções.)
- ❌ Compartilhar código-fonte aberto *(não é função do Q Developer)*
- ✅ **Acelerar tarefas de codificação**
- ✅ **Melhorar a segurança da aplicação**
- ❌ Automatizar para obter alta disponibilidade *(alta disponibilidade é arquitetura/infra, não o objetivo de um assistente de código)*
- ❌ Escrever testes de conformidade *(ele ajuda a gerar testes, mas não é o motivo destacado)*

**Por quê:** o Amazon Q Developer **acelera a codificação** sugerindo trechos e funções inteiras em tempo real, e faz **varredura de segurança** do código, detectando vulnerabilidades e propondo correções — o que **melhora a segurança da aplicação**.

---

### Pergunta 6 — O que é o AWS CloudFormation?
- ❌ Uma descrição das práticas recomendadas para projetar uma implementação da AWS *(isso é o AWS Well-Architected Framework)*
- ❌ Um modelo que descreve a infraestrutura *(o modelo/template é só uma parte; o CloudFormation é o serviço que processa esse modelo)*
- ✅ **Uma solução da AWS que é possível usar para criar, modelar e gerenciar recursos da AWS**
- ❌ Um pacote com todas as informações necessárias para iniciar uma instância do Amazon EC2 *(isso descreve uma AMI)*

**Por quê:** o **AWS CloudFormation** é o **serviço de Infraestrutura como Código (IaC)** que provisiona e gerencia recursos da AWS a partir de modelos (YAML/JSON). Você descreve os recursos no modelo e o serviço se encarrega de **criar, atualizar e excluir** as pilhas de forma consistente. O modelo é a entrada; o serviço é a solução completa.

---

### Pergunta 7 — O que é o AWS CloudFormation Designer?
- ❌ Uma ferramenta para automatizar implantações *(quem automatiza implantações é o CodePipeline/CloudFormation)*
- ❌ Uma coleção de modelos reutilizáveis *(isso seriam os Quick Starts/biblioteca de templates)*
- ✅ **Uma interface gráfica de design para criação de modelos do AWS CloudFormation**
- ❌ Um repositório de código-fonte para modelos do AWS CloudFormation *(isso é o papel do CodeCommit/Git)*

**Por quê:** o **AWS CloudFormation Designer** é a **ferramenta visual** (arrastar-e-soltar) para **criar e editar modelos** do CloudFormation. Você monta os recursos graficamente e o Designer gera/edita o JSON ou YAML correspondente, ajudando a visualizar as relações entre os recursos.

---

### Pergunta 8 — Qual opção é possível usar para alcançar diferenças específicas de implantação em um modelo do AWS CloudFormation?
- ❌ Usar o AWS CloudFormation Designer *(é a ferramenta visual de criação de modelos; não controla diferenças entre implantações)*
- ❌ Usar detecção de desvios *(detecta alterações feitas **fora** do CloudFormation; não cria diferenças de implantação)*
- ❌ Usar conjuntos de alterações *(mostram uma **prévia** do que mudará antes de aplicar; não definem variações por ambiente)*
- ✅ **Usar condições**

**Por quê:** as **Conditions** permitem que o mesmo modelo se comporte de forma diferente conforme o contexto — criar certos recursos ou definir propriedades distintas em **dev vs prod** ou por **Região**. Combinadas com **parâmetros** e **mapeamentos** (como o `RegionMap` usado no lab), são o mecanismo para alcançar diferenças específicas de implantação sem manter modelos separados.

---

### Pergunta 9 — Qual opção é ideal para visualizar as alterações antes de implementá-las no AWS CloudFormation?
- ❌ Executar a detecção de desvios *(detecta mudanças feitas fora do CloudFormation depois do fato; não prevê uma atualização)*
- ✅ **Criar um conjunto de alterações**
- ❌ Executar a atualização da pilha *(isso aplica as mudanças direto, sem prévia)*
- ❌ Inspecionar o modelo visualmente *(mostra a estrutura do modelo, mas não o impacto nas alterações dos recursos existentes)*

**Por quê:** os **conjuntos de alterações (change sets)** geram uma **prévia** do que o CloudFormation fará antes de aplicar — quais recursos serão **adicionados, modificados ou removidos** (e quais substituições podem causar interrupção). Você revisa e só então executa, evitando mudanças destrutivas inesperadas.

---

### Pergunta 10 — Qual opção é ideal para saber quais recursos em um ambiente de aplicação foram modificados manualmente, se o ambiente foi criado executando uma pilha do AWS CloudFormation?
- ❌ Executar condições na pilha *(condições controlam o que é criado no modelo; não detectam mudanças manuais)*
- ✅ **Executar a detecção de desvios na pilha**
- ❌ Executar uma comparação no AWS CloudFormation Designer na pilha *(o Designer é para desenhar modelos, não para comparar com o estado real)*
- ❌ Executar um conjunto de alterações na pilha *(prevê o efeito de uma atualização do modelo, não desvios feitos fora do CloudFormation)*

**Por quê:** a **detecção de desvios (drift detection)** compara o **estado atual real** dos recursos com o que está definido no modelo da pilha, identificando recursos **alterados manualmente** (fora do CloudFormation) e quais propriedades divergiram.

---

## Gabarito rápido
| # | Resposta |
|---|----------|
| 1 | Alinhamento com o princípio de design de confiabilidade · Processos manuais sem controle de versões |
| 2 | Propagar atualizações de um único ambiente para todos os ambientes · Implantar ambientes com configuração consistente |
| 3 | AWS Quick Start |
| 4 | Um complemento de codificação baseado em inteligência artificial (IA) |
| 5 | Acelerar tarefas de codificação · Melhorar a segurança da aplicação |
| 6 | Uma solução da AWS que é possível usar para criar, modelar e gerenciar recursos da AWS |
| 7 | Uma interface gráfica de design para criação de modelos do AWS CloudFormation |
| 8 | Usar condições |
| 9 | Criar um conjunto de alterações |
| 10 | Executar a detecção de desvios na pilha |
