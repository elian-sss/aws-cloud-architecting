# CLAUDE.md — Guia do repositório

Material de estudo **original**, em **português do Brasil**, do curso *AWS Academy Cloud
Architecting* (versão 3.x). O objetivo é dar, por módulo, um material que cubra **três coisas**:

1. **Passo a passo dos Challenge Labs (laboratórios desafio)** — tutorial clica-clique já resolvido.
2. **Perguntas e respostas dos Challenge Labs** — as questões do desafio respondidas e justificadas.
3. **Respostas dos Testes de Conhecimento (Knowledge Checks)** — gabarito comentado de cada módulo.

> Alguns módulos só têm **laboratório guiado** (sem Challenge Lab). Nesses casos o módulo terá
> apenas o passo a passo do lab guiado (quando existir) e/ou as respostas do Knowledge Check.

## Estrutura de cada pasta `Modulo XX - ...`

| Arquivo | Conteúdo |
|---------|----------|
| `Passo-a-Passo.md` | Tutorial clica-clique do **laboratório guiado**. |
| `Respostas.md` | Respostas das questões do lab guiado **e** o **Knowledge Check** do módulo. |
| `Desafio-Passo-a-Passo.md` | Tutorial clica-clique do **Challenge Lab (desafio)**, já resolvido. |
| `Desafio-Respostas.md` | Respostas das questões do **Challenge Lab**. |
| `Respostas-KnowledgeCheck.md` | (quando usado) Knowledge Check em arquivo separado do lab. |

Nem todo módulo tem todos os arquivos. Crie só o que o módulo precisa.

## Convenções de formato (siga o padrão já existente)

- **Idioma:** sempre português do Brasil, tom didático.
- **Múltipla escolha:** marque `✅ **alternativa correta**` e `❌ alternativa errada`. Para as erradas,
  adicione uma justificativa curta em *itálico* entre parênteses explicando por que está errada.
- **Indicação de quantas escolher:** quando a questão pede mais de uma, deixe explícito no enunciado
  (ex.: "(Selecione DUAS)", "(TRÊS)").
- **Por quê:** após questões mais complexas, adicione um parágrafo `**Por quê:**` com o raciocínio.
- **Gabarito rápido:** ao final de um Knowledge Check, inclua uma tabela `| # | Resposta |` resumindo.
- **Separadores:** use `---` entre questões.
- **Aviso de variação:** as perguntas mudam entre turmas/versões. Para respostas sujeitas a variação,
  marque `[confirme no seu Canvas]` e mantenha um aviso no topo do arquivo.

## Fluxo quando o usuário manda perguntas de um Knowledge Check

1. Identifique o módulo (ex.: "Módulo 08 - Connecting Networks").
2. Responda **cada questão** em PT-BR, com justificativa, seguindo as convenções acima.
3. **Armazene** as respostas no `Respostas.md` (ou `Respostas-KnowledgeCheck.md`) da pasta do módulo,
   criando a pasta/arquivo se ainda não existir.
4. Inclua o **gabarito rápido** no final.
5. Atualize o índice do `README.md` se o módulo passar a ter um arquivo novo.

## Avisos importantes

- Este material **não** copia os PDFs oficiais da AWS (protegidos por direitos autorais, ficam no
  Canvas/Vocareum). São tutoriais próprios que cumprem o mesmo objetivo usando o Console atual.
- Os labs rodam no **AWS Academy Learner Lab / Vocareum** (papel temporário `voclabs`/`LabRole`;
  sem usuários IAM nem chaves de longo prazo).
- A interface do Console muda com frequência — descreva pela **função**, não só pelo nome do botão.
