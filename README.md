# AWS Academy Cloud Architecting (Português) [171420] — Passo a passo dos Laboratórios

Material de estudo **original**, em português do Brasil, do curso *AWS Academy Cloud Architecting*,
versão 3.x. O foco é entregar, por módulo, **três coisas**:

1. **Passo a passo dos Challenge Labs (laboratórios desafio)** — tutorial clica-clique já resolvido.
2. **Perguntas e respostas dos Challenge Labs** — as questões do desafio respondidas e justificadas.
3. **Respostas dos Testes de Conhecimento (Knowledge Checks)** — gabarito comentado de cada módulo.

Quando o módulo tem laboratório guiado, o passo a passo dele também entra (`Passo-a-Passo.md`).
Módulos que **só têm lab guiado** (sem Challenge Lab) ficam com o passo a passo guiado e/ou as
respostas do Knowledge Check.

> ⚠️ **Aviso**
> - Este material **não** é uma cópia dos PDFs oficiais da AWS (que são protegidos por direitos
>   autorais e ficam dentro do ambiente Canvas/Vocareum). São tutoriais próprios que cumprem o
>   **mesmo objetivo** de cada laboratório usando o Console da AWS atual.
> - A interface do Console da AWS muda com frequência. Se um botão estiver com nome um pouco
>   diferente, procure pela função equivalente — o fluxo continua o mesmo.
> - As perguntas dos Knowledge Checks variam entre turmas/versões. Itens marcados com
>   `[confirme no seu Canvas]` são especialmente sujeitos a variação — confirme antes de submeter.

## Como usar o ambiente do laboratório (vale para todos os módulos)

Todos os labs rodam no **AWS Academy Learner Lab / Vocareum**:

1. Entre no curso no **AWS Academy** (Canvas) → abra o módulo → clique no laboratório.
2. Clique em **Start Lab** e aguarde o círculo ao lado de "AWS" ficar **verde** 🟢.
3. Clique em **AWS** (bolinha verde) para abrir o **Console da AWS** já autenticado.
4. Sempre confira a **Região** no canto superior direito (geralmente `us-east-1` /
   *Norte da Virgínia*). Use a região indicada no lab.
5. Ao terminar, clique em **End Lab**. Os recursos são apagados quando a sessão expira.

> 💡 No Learner Lab você **não cria usuários IAM nem chaves de longo prazo**; já entra com um
> papel temporário (`voclabs`/`LabRole`). Algumas ações com IAM são limitadas — cada lab avisa.

## Índice dos módulos

| Módulo | Tema | Tem lab guiado? |
|-------|------|----------------|
| 01 | Welcome to AWS Academy Cloud Architecting | — |
| 02 | Introducing Cloud Architecting | — |
| 03 | Securing Access | ✅ |
| 04 | Adding a Storage Layer with Amazon S3 | ✅ |
| 05 | Adding a Compute Layer Using Amazon EC2 | ✅ |
| 06 | Adding a Database Layer | ✅ |
| 07 | Creating a Networking Environment | ✅ |
| 08 | Connecting Networks | ✅ |
| 09 | Securing User, Application, and Data Access | ✅ |
| 10 | Implementing Monitoring, Elasticity, and High Availability | ✅ |
| 11 | Automating Your Architecture | ✅ |
| 12 | Caching Content | ✅ |
| 13 | Building Decoupled Architectures | ✅ |
| 14 | Building Serverless Architectures and Microservices | ✅ |
| 15 | Data Engineering Patterns | (varia) |
| 16 | Planning for Disaster | (varia) |
| 17 | Bridging to Certification | — |

Cada pasta `Modulo XX - ...` pode conter:
- `Passo-a-Passo.md` — tutorial clica-clique do **laboratório guiado**.
- `Respostas.md` — respostas das questões do lab guiado **e a prova do módulo (Knowledge Check)**.
- `Desafio-Passo-a-Passo.md` — tutorial clica-clique do **Challenge Lab (desafio)**, já resolvido.
- `Desafio-Respostas.md` — respostas das questões do **Challenge Lab**.

## Quais módulos têm Challenge Lab (desafio)?

Os Challenge Labs usam o cenário fictício da **cafeteria (Café)**. Têm desafio os módulos:

| Módulo | Challenge Lab (desafio) |
|--------|--------------------------|
| 04 | Creating a Static Website for the Café |
| 05 | Creating a Dynamic Website for the Café |
| 06 | Migrating a Database to Amazon RDS (Café) |
| 07 | Creating a VPC Networking Environment for the Café |
| 10 | Creating a Scalable and Highly Available Environment for the Café |
| 11 | Automating Infrastructure Deployment |
| 14 | Implementing a Serverless Architecture for the Café |

Os demais módulos têm apenas o laboratório guiado (e/ou só conteúdo + Knowledge Check).
