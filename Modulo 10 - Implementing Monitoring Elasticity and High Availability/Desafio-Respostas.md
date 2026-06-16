# Módulo 10 – Desafio: Respostas (6 perguntas do lab)

> As 6 perguntas exatas que aparecem em **AWS Details → Access the multiple choice questions**.
> Responda com base no **estado inicial** do ambiente (antes de criar os recursos do desafio).

---

### Pergunta 1 — Quais portas estão abertas no grupo de segurança CafeSG?
✅ **Port 80**

❌ Ports 80 and 443 (*não há HTTPS configurado no app da cafeteria neste lab.*)
❌ Ports 80, 443, and 3899 (*3899 não corresponde a nenhuma regra; valor inventado.*)
❌ Ports 22, 80, and 443 (*a administração é feita via Session Manager, sem SSH na porta 22.*)

A aplicação da cafeteria é um site **HTTP**, servido na **porta 80**. O acesso administrativo é por **Session Manager** (não precisa de SSH/22), e o app não usa HTTPS/443. Confira em **EC2 → Security Groups → CafeSG → Inbound rules**. `[confirme no seu Canvas]`

---

### Pergunta 2 — É possível conectar da internet às instâncias na Public Subnet 1?
✅ **Yes - If the instance has a public IP address, and the security group and network ACL allow it**

❌ No - The public subnet has no internet gateway (*a sub-rede pública tem rota `0.0.0.0/0` para o Internet Gateway.*)
❌ No - The public subnet has no NAT gateway configured for it (*sub-rede pública usa Internet Gateway, não NAT; NAT é para sub-redes privadas.*)
❌ No - The network ACL prevents any inbound traffic (*a NACL da sub-rede pública permite o tráfego de entrada.*)

A **Public Subnet 1** tem rota para o **Internet Gateway**. Para a conexão de entrada funcionar, são necessários os três fatores: **IP público** na instância, **security group** liberando a porta e **network ACL** permitindo o tráfego.

---

### Pergunta 3 — Uma instância na Private Subnet 1 deve conseguir alcançar a internet?
✅ **Yes**

A **Private Subnet 1** tem rota `0.0.0.0/0 → NAT Gateway`, permitindo que a instância **inicie conexões de saída** (baixar atualizações, pacotes etc.) **sem** ter IP público. A internet **não** consegue iniciar conexões de entrada para ela.

---

### Pergunta 4 — Uma instância na Private Subnet 2 deve conseguir alcançar a internet?
✅ **Yes**

Para alta disponibilidade, as instâncias **das duas AZs** precisam de saída para a internet de forma independente. Por isso a resposta é **Yes** ("should" = estado desejado). ⚠️ No início do lab a Private Subnet 2 normalmente **ainda não tem** um NAT Gateway próprio na AZ 2 — é exatamente o que você corrige na **Tarefa 2** (criar o `Cafe-NAT-AZ2` e atualizar a route table).

---

### Pergunta 5 — É possível conectar à instância CafeWebAppServer pela internet?
✅ **Yes**

No estado inicial, o **CafeWebAppServer** está em uma **sub-rede pública**, com **IP público** e o **CafeSG** liberando a **porta 80**. Logo, é acessível pela internet em `http://IP-PÚBLICO/cafe`. (Depois do desafio, as instâncias passam a ficar em sub-redes privadas atrás do ALB.)

---

### Pergunta 6 — Qual é o nome da imagem de máquina da Amazon (AMI)?
✅ **Cafe WebServer Image**

❌ Amazon Linux (*é o SO base, não o nome da AMI criada para o lab.*)
❌ WebServerAMI (*nome inventado.*)
❌ My Amazing Image (*nome inventado.*)

Durante a configuração do lab, a AWS já criou essa AMI a partir do CafeWebAppServer. É ela que você seleciona em **My AMIs** ao montar o **Launch Template** (Tarefa 3). Confira em **EC2 → Images → AMIs**, filtrando por `Cafe`.

---

*Confirme o enunciado exato no AWS Details antes de enviar; a ordem das opções pode variar.*
