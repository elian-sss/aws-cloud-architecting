# Módulo 11 – Respostas: Automating Your Architecture

> **Curso:** AWS Academy Cloud Architecting v3.x  
> **Módulo:** 11 – Automating Your Architecture  
> **Aviso:** As questões do Knowledge Check variam entre turmas e versões do curso. As respostas marcadas com "(confirme no seu Canvas)" devem ser verificadas no quiz oficial antes da entrega.

---

## Perguntas do Laboratório

As perguntas a seguir aparecem tipicamente dentro do laboratório guiado no ambiente Vocareum/Canvas. Responda-as enquanto executa os passos.

---

### Pergunta de laboratório 1
**O que acontece com os recursos AWS quando você deleta uma stack CloudFormation?**

**Resposta correta:** Todos os recursos criados pela stack são deletados automaticamente pelo CloudFormation.

**Justificativa:**  
O CloudFormation gerencia os recursos de uma stack como uma unidade. Ao deletar a stack, o serviço inverte o processo de criação: remove os recursos na ordem correta (respeitando dependências), sem necessidade de intervenção manual. Isso é uma das principais vantagens do IaC: o "desfazer" é tão simples quanto o "criar". Recursos criados fora da stack (manualmente) não são afetados.

---

### Pergunta de laboratório 2
**Qual aba do Console CloudFormation você usa para acompanhar o progresso da criação de uma stack em tempo real?**

**Resposta correta:** A aba **Events**.

**Justificativa:**  
A aba **Events** exibe um log cronológico de cada ação tomada pelo CloudFormation durante a criação, atualização ou deleção da stack. Cada linha mostra: horário, nome lógico do recurso, tipo do recurso e status (`CREATE_IN_PROGRESS`, `CREATE_COMPLETE`, `CREATE_FAILED`, etc.). A aba **Resources** mostra os recursos já criados com seus IDs físicos, e a aba **Outputs** mostra os valores exportados — mas nenhuma das duas tem o log de progresso em tempo real.

---

### Pergunta de laboratório 3
**Qual seção do template CloudFormation é a ÚNICA obrigatória?**

**Resposta correta:** A seção **Resources**.

**Justificativa:**  
Um template CloudFormation válido precisa ter ao menos um recurso declarado na seção `Resources`. Todas as outras seções (`AWSTemplateFormatVersion`, `Description`, `Parameters`, `Mappings`, `Conditions`, `Outputs`) são opcionais. Sem a seção `Resources`, o CloudFormation não sabe o que criar e rejeita o template.

---

### Pergunta de laboratório 4
**Qual é a diferença entre atualizar uma stack diretamente (Direct Update) e usar um Change Set?**

**Resposta correta:**  
- **Direct Update:** você envia as mudanças e o CloudFormation as aplica imediatamente, sem prévia.
- **Change Set:** você envia as mudanças, o CloudFormation calcula e exibe o que será modificado (quais recursos serão criados, alterados ou substituídos), e você decide se quer aplicar ou descartar.

**Justificativa:**  
Em ambientes de produção, Change Sets são preferidos porque permitem revisar o impacto antes de agir — especialmente para evitar substituições acidentais de recursos críticos (como bancos de dados). O Direct Update é útil para mudanças rápidas e de baixo risco em ambientes de desenvolvimento.

---

### Pergunta de laboratório 5
**Para que serve a função intrínseca `!Ref` em um template CloudFormation?**

**Resposta correta:**  
`!Ref` retorna o valor de um **parâmetro** ou o **ID físico** de um recurso referenciado pelo seu nome lógico.

**Justificativa:**  
Quando usada com um `Parameter`, `!Ref` retorna o valor que o usuário informou ao criar a stack. Quando usada com um `Resource`, retorna o identificador físico daquele recurso (ex.: o ID de uma instância EC2 como `i-0abc123`). Isso permite que recursos se referenciem entre si sem precisar conhecer os IDs com antecedência — o CloudFormation resolve os valores em tempo de execução.

---

### Pergunta de laboratório 6
**Para que serve a função intrínseca `!GetAtt` em um template CloudFormation?**

**Resposta correta:**  
`!GetAtt` retorna um **atributo específico** de um recurso criado na stack — não apenas o ID físico, mas propriedades como endereço IP, DNS público, ARN, etc.

**Justificativa:**  
Enquanto `!Ref` retorna apenas o ID primário de um recurso, `!GetAtt` acessa atributos secundários. Exemplo: `!GetAtt WebServerInstance.PublicDnsName` retorna o nome DNS público da instância EC2, que é diferente do ID da instância (`i-0abc...`). Cada tipo de recurso tem seus próprios atributos disponíveis para `!GetAtt`, documentados na referência da AWS.

---

### Pergunta de laboratório 7
**O que o campo `UserData` em um recurso `AWS::EC2::Instance` faz?**

**Resposta correta:**  
`UserData` especifica um script (normalmente Bash no Linux) que é executado automaticamente uma única vez no **primeiro boot** da instância EC2. É usado para instalar software, configurar serviços e personalizar a instância.

**Justificativa:**  
No template do laboratório, o `UserData` instala o Apache HTTP Server (`httpd`), inicia o serviço e cria uma página HTML básica. O script precisa ser codificado em Base64 (por isso usamos `Fn::Base64` ou `!Base64` no template). Sem o `UserData`, a instância seria criada sem o Apache instalado e o servidor web não funcionaria.

---

## Knowledge Check do Módulo 11

As questões abaixo refletem os temas mais frequentes no Knowledge Check do Módulo 11 – Automating Your Architecture. Confira o gabarito oficial no Canvas antes da sua avaliação.

---

### Q1 – Benefício do IaC com consistência de configuração
**Qual é um benefício principal de usar Infraestrutura como Código (IaC)?**

- A) Requer menos conhecimento técnico que o Console AWS
- B) Permite implantar ambientes complexos com **consistência de configuração**
- C) Elimina a necessidade de qualquer política de segurança
- D) Funciona apenas para ambientes de desenvolvimento

**Resposta correta: B**

**Justificativa:**  
O IaC permite que você descreva a infraestrutura em arquivos de texto e a provisioneie de forma idêntica em qualquer ambiente (dev, staging, produção). Isso elimina a variação causada por configurações manuais ("funciona na minha máquina"). Outros benefícios incluem: versionamento, rastreabilidade de mudanças, repetibilidade e redução de erros humanos.

---

### Q2 – Prévia de mudanças antes de atualizar
**Qual recurso do AWS CloudFormation permite visualizar as mudanças que serão feitas em uma stack ANTES de aplicá-las?**

- A) Stack Policy
- B) Drift Detection
- C) **Change Sets**
- D) Stack Notifications

**Resposta correta: C**

**Justificativa:**  
Change Sets são documentos no formato JSON gerados pelo CloudFormation que resumem exatamente quais recursos serão criados, modificados ou substituídos em uma atualização de stack. Você analisa o Change Set e só então decide executá-lo ou descartá-lo. Isso é fundamental para evitar substituições acidentais de recursos críticos como bancos de dados.

---

### Q3 – Identificar mudanças manuais fora do CloudFormation
**Um administrador suspeita que alguém modificou manualmente recursos da infraestrutura que foram criados por uma stack CloudFormation. Qual recurso do CloudFormation deve ser usado para identificar essas divergências?**

- A) Change Sets
- B) Stack Policy
- C) CloudTrail
- D) **Drift Detection**

**Resposta correta: D**

**Justificativa:**  
O **Drift Detection** (detecção de desvio) compara o estado atual dos recursos com o estado definido no template da stack. Se alguém modificou manualmente um recurso fora do CloudFormation, o Drift Detection marca esse recurso como "DRIFTED" e mostra exatamente o que mudou. Change Sets são para prévia de atualizações planejadas — não para detectar mudanças não gerenciadas.

---

### Q4 – Diferenças entre ambientes no mesmo template
**Qual opção do AWS CloudFormation permite configurar comportamentos diferentes (ex.: tamanho de instância em dev vs. produção) usando um único template?**

- A) Outputs
- B) Mappings
- C) **Conditions**
- D) Metadata

**Resposta correta: C**

**Justificativa:**  
**Conditions** (condições) permitem definir lógica no template que cria ou configura recursos de forma diferente dependendo de um valor passado como parâmetro. Exemplo: se o parâmetro `Environment` for `Production`, crie uma instância `m5.large`; se for `Development`, crie uma `t3.micro`. Mappings também podem ajudar (tabela de valores por região ou ambiente), mas Conditions oferecem lógica condicional direta sobre a criação de recursos.

---

### Q5 – AWS Quick Starts
**O que são os AWS Quick Starts?**

- A) Instâncias EC2 pré-configuradas disponíveis para aluguel
- B) Tutoriais em vídeo para iniciantes na AWS
- C) **Templates CloudFormation pré-construídos que implantam soluções populares seguindo as melhores práticas da AWS**
- D) Contratos de suporte de implantação rápida

**Resposta correta: C**

**Justificativa:**  
AWS Quick Starts são templates CloudFormation desenvolvidos e validados pela AWS e seus parceiros, que implantam soluções tecnológicas populares (ex.: WordPress, SAP, Microsoft Active Directory) em minutos, seguindo as melhores práticas de segurança e alta disponibilidade. Eles são ideais quando você precisa de uma implementação segura de uma solução conhecida sem criar o template do zero.

---

### Q6 – Rollback automático
**O que o AWS CloudFormation faz automaticamente quando a criação de um recurso falha durante o provisionamento de uma stack?**

- A) Pausa o processo e aguarda instrução manual
- B) Continua criando os outros recursos e ignora o erro
- C) Envia um e-mail de alerta para o administrador
- D) **Reverte (rollback) toda a stack, deletando os recursos que já foram criados**

**Resposta correta: D**

**Justificativa:**  
Por padrão, o CloudFormation trata todos os recursos de uma stack como uma unidade atômica: ou todos são criados com sucesso, ou nenhum fica. Se um recurso falha, o CloudFormation faz rollback — remove os recursos que já foram criados e deixa a stack no status `ROLLBACK_COMPLETE`. Isso evita ambientes em estado inconsistente. O comportamento pode ser alterado nas opções da stack para "Preserve successfully provisioned resources" em casos específicos.

---

### Q7 – CloudFormation Designer
**Qual ferramenta do AWS CloudFormation oferece uma interface visual (gráfica) para criar e visualizar templates?**

- A) AWS Systems Manager
- B) AWS CodePipeline
- C) **AWS CloudFormation Designer (Infrastructure Composer)**
- D) AWS Trusted Advisor

**Resposta correta: C**

**Justificativa:**  
O **AWS CloudFormation Designer** (renomeado para **Infrastructure Composer** no Console atual) é uma ferramenta de design visual integrada ao Console CloudFormation. Ela permite criar templates arrastando e soltando recursos, e mostra visualmente as dependências entre eles. O template YAML/JSON correspondente é gerado e atualizado automaticamente enquanto você design visualmente.

---

### Q8 – Cobrança do CloudFormation
**Como o AWS CloudFormation cobra pelo seu uso?**

- A) Por número de templates criados
- B) Por número de stacks ativas por mês
- C) Por cada recurso adicionado a um template
- D) **O CloudFormation em si é gratuito; você paga apenas pelos recursos AWS que ele provisiona**

**Resposta correta: D**

**Justificativa:**  
O serviço AWS CloudFormation não tem custo próprio. A cobrança vem dos recursos que ele cria em seu nome — instâncias EC2, buckets S3, bancos de dados RDS, etc. — da mesma forma que se você os criasse manualmente. Isso torna o CloudFormation ainda mais atrativo: você ganha automação, repetibilidade e rastreabilidade sem custo adicional de plataforma.

---

### Q9 – Formato do template
**O AWS CloudFormation aceita templates em quais formatos?**

- A) Apenas JSON
- B) Apenas YAML
- C) **JSON e YAML**
- D) XML e JSON

**Resposta correta: C**

**Justificativa:**  
CloudFormation suporta tanto **JSON** quanto **YAML**. YAML é geralmente preferido para aprendizado e escrita manual porque é mais legível (menos chaves e aspas), suporta comentários (linhas com `#`) e tem sintaxe mais limpa. JSON é preferido quando o template é gerado programaticamente. O CloudFormation valida o formato automaticamente: testa JSON primeiro, e se falhar, testa YAML.

---

### Q10 – Template vs. Stack
**Qual a diferença entre um Template e uma Stack no AWS CloudFormation?**

- A) Templates são pagos; stacks são gratuitas
- B) Stacks são para produção; templates são para desenvolvimento
- C) **Um template é o arquivo de definição (código); uma stack é a instância dos recursos AWS criados a partir desse template**
- D) São sinônimos e significam a mesma coisa

**Resposta correta: C**

**Justificativa:**  
Analogia útil: o template é como uma "receita" ou "planta arquitetônica" — um arquivo reutilizável. A stack é como o "prato pronto" ou "edifício construído" — os recursos AWS reais que foram provisionados. Um único template pode ser usado para criar múltiplas stacks independentes (ex.: uma stack para dev, uma para produção), cada uma com seus próprios recursos físicos.

---

## Conceitos-Chave para Revisão Final

| Conceito | Definição rápida |
|---|---|
| **IaC** | Infraestrutura descrita em código, versionável e repetível |
| **Template** | Arquivo YAML/JSON que descreve a infraestrutura |
| **Stack** | Conjunto de recursos AWS gerenciados como unidade |
| **Parâmetros** | Valores passados pelo usuário ao criar/atualizar a stack |
| **Outputs** | Valores exportados após a criação (ex.: URLs, IDs) |
| **!Ref** | Referencia parâmetro ou retorna ID físico de recurso |
| **!GetAtt** | Obtém atributo específico de um recurso (ex.: DNS, ARN) |
| **!Join** | Concatena strings com um separador |
| **Change Sets** | Prévia das mudanças antes de aplicar uma atualização |
| **Drift Detection** | Detecta modificações manuais fora do CloudFormation |
| **Rollback** | Reversão automática em caso de falha na criação |
| **UserData** | Script executado no primeiro boot da instância EC2 |
| **Quick Starts** | Templates pré-validados pela AWS para soluções populares |
| **Conditions** | Lógica condicional para diferenças entre ambientes |

---

*Respostas elaboradas com base na documentação oficial AWS CloudFormation e no currículo do AWS Academy Cloud Architecting v3.x.*  
*(confirme no seu Canvas) = verifique o gabarito oficial antes da entrega da avaliação.*
