# Módulo 07 – Desafio: Respostas (6 perguntas do lab)

> As 6 perguntas exatas que aparecem em **AWS Details → Access the multiple choice questions**.

---

### Pergunta 1 — Qual é o propósito do gateway da internet (IGW) na sub-rede pública?
Conectar a VPC à internet de forma **bidirecional**. Ele dá o alvo da rota `0.0.0.0/0` na tabela de rotas pública e faz o **NAT 1:1** entre os IPs privados das instâncias com IP público e seus IPs públicos. Na prática, é o que permite o **host bastion** receber e responder conexões SSH vindas da internet.

---

### Pergunta 2 — O que permite que a instância na sub-rede privada se conecte à internet para baixar atualizações?
O **NAT Gateway**, que fica na **sub-rede pública** com um **Elastic IP**, somado à rota `0.0.0.0/0 → NAT Gateway` na **Private Route Table** associada à sub-rede privada. Assim a instância privada **inicia conexões de saída** (ex.: patches) sem ter IP público. O fluxo é: Private Instance → NAT Gateway → Internet Gateway → Internet.

---

### Pergunta 3 — A instância na sub-rede privada pode ser acessada diretamente da internet?
**Não.** Ela não tem IP público e a sub-rede privada não tem rota para o Internet Gateway. O NAT Gateway só permite tráfego de **saída** (a internet não consegue iniciar conexões de entrada). O único acesso administrativo é via **host bastion** (SSH), usando a rota `local` interna da VPC.

---

### Pergunta 4 — Por que usar dois pares de chaves diferentes para o host bastion e a instância privada?
Por **segurança / menor privilégio**. Com chaves separadas e **SSH agent forwarding** (`ssh -A` / Pageant), a chave da instância privada (`vockey2`) **nunca é copiada para o bastion** — que está exposto à internet. Ela permanece na sua máquina local, que apenas assina o desafio de autenticação. Se a chave do bastion for comprometida, ela não dá acesso à instância privada, e vice-versa.

---

### Pergunta 5 — O host bastion consegue dar `ping` e obter resposta da instância na sub-rede privada?
**Não, por padrão.** O `Private Instance SG` só permite **SSH (porta 22)** vindo do `Bastion Host SG`; o **ICMP não está liberado**, então o echo request do ping é descartado. Para o ping funcionar seria preciso **adicionar uma regra de entrada** no `Private Instance SG` permitindo **All ICMP – IPv4** com origem no `Bastion Host SG`. Como os Security Groups são **stateful**, só essa regra de entrada já bastaria (a resposta volta automaticamente).

---

### Pergunta 6 — Quais regras de SG permitem que a instância privada receba o tráfego de retorno depois de dar `ping` na instância de teste?
**Nenhuma regra de entrada adicional** é necessária na instância privada, porque os **Security Groups são stateful**. Quando a Private Instance **inicia** o ping (saída, permitido pela regra de saída padrão *All traffic → 0.0.0.0/0*), o SG **libera automaticamente o tráfego de retorno** (echo reply) com base no estado da conexão. Do lado da Test Instance, é o `Test SG` que precisa da regra de entrada **All ICMP – IPv4** para receber o echo request — e o retorno dela também é liberado pelo estado.

---

*Confirme o enunciado exato no AWS Details antes de enviar; a ordem das opções pode variar.*
