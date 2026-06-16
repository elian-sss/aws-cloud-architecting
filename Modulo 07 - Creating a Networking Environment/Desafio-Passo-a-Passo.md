# Módulo 07 – Desafio: Rede VPC da Cafeteria — SÓ OS PASSOS

> A **Lab VPC já existe** na conta. Você **não** cria a VPC.
> CIDRs do lab: Public Subnet `10.0.0.0/24` · Private Subnet `10.0.1.0/24`.

## Iniciar
1. **Start Lab** → espera bolinha **verde** → clica em **AWS** (abre o Console).
2. Confirma a Região no canto superior direito (ex.: `us-east-1`). Usa a AZ que termina em **a**.

---

# DESAFIO 1 — Bastion + NAT

## Tarefa 1 – Subnet pública + Internet Gateway + rota
1. Busca **VPC** → abre.
2. **Subnets** → **Create subnet**:
   - VPC: **Lab VPC**.
   - Nome: `Public Subnet`
   - AZ: a que termina em **a** (ex.: `us-east-1a`).
   - CIDR: `10.0.0.0/24` → **Create subnet**.
3. **Internet gateways** → **Create internet gateway** → Nome `Lab IGW` → **Create**.
   - Depois: **Actions** → **Attach to VPC** → **Lab VPC** → **Attach**.
4. **Route tables** → marca a tabela de rotas da **Lab VPC** (a "main") → aba **Routes** → **Edit routes**:
   - **Add route**: Destino `0.0.0.0/0` → Target **Internet Gateway** → **Lab IGW**.
   - **Save changes**.
   - (Confere na aba **Subnet associations** que a Public Subnet está usando essa tabela; se não, associa.)

## Tarefa 2 – Host bastion (subnet pública)
1. Busca **EC2** → **Instances** → **Launch instances**.
2. Nome: `Bastion Host`.
3. AMI: **Amazon Linux 2023**.
4. Tipo: **t2.micro**.
5. Key pair: **vockey**.
6. **Network settings** → **Edit**:
   - VPC: **Lab VPC**.
   - Subnet: **Public Subnet**.
   - Auto-assign public IP: **Enable**.
   - Security group → **Create** → nome `Bastion Host SG`:
     - Regra de entrada: Tipo **SSH**, Porta **22**, Origem **My IP**.
7. **Launch instance**. Espera **Running** / **2/2 checks**.

## Tarefa 3 – Testar conexão no bastion
1. Topo das instruções: **AWS Details** → **Download PPK** (Windows/PuTTY) ou **Download PEM** (Mac/Linux). Arquivo: `labsuser.*`.
2. Conecta por SSH no IP **público** do bastion:
   - Mac/Linux: `chmod 400 labsuser.pem` depois `ssh -i labsuser.pem ec2-user@<IP-PÚBLICO>`
   - Windows: PuTTY com `labsuser.ppk` (ou `ssh -i labsuser.pem ec2-user@<IP-PÚBLICO>` no PowerShell).
3. Conectou = ok. Pode fechar.

## Tarefa 4 – Subnet privada
1. **VPC** → **Subnets** → **Create subnet**:
   - VPC: **Lab VPC**.
   - Nome: `Private Subnet`
   - AZ: **a mesma** da Public Subnet.
   - CIDR: `10.0.1.0/24` → **Create subnet**.

## Tarefa 5 – NAT Gateway + rota privada
1. **VPC** → **NAT gateways** → **Create NAT gateway**:
   - Nome: `Lab NAT Gateway`
   - Subnet: **Public Subnet**.
   - **Allocate Elastic IP** → **Create NAT gateway**. (Espera ficar **Available**, 1–3 min.)
2. **Route tables** → **Create route table**:
   - Nome: `Private Route Table` · VPC: **Lab VPC** → **Create**.
3. Com ela selecionada → aba **Routes** → **Edit routes** → **Add route**:
   - Destino `0.0.0.0/0` → Target **NAT Gateway** → **Lab NAT Gateway** → **Save changes**.
4. Aba **Subnet associations** → **Edit subnet associations** → marca **Private Subnet** → **Save**.

## Tarefa 6 – Instância privada
1. **EC2** → **Key Pairs** → **Create key pair**: nome `vockey2`, formato `.ppk` (Windows) ou `.pem` (Mac/Linux) → baixa.
2. **Instances** → **Launch instances**:
   - Nome: `Private Instance`.
   - AMI: **Amazon Linux 2023** · Tipo: **t2.micro** · Key pair: **vockey2**.
   - **Network settings** → **Edit**:
     - VPC: **Lab VPC** · Subnet: **Private Subnet** · Auto-assign public IP: **Disable**.
     - Security group → **Create** → nome `Private Instance SG`:
       - Regra de entrada: Tipo **SSH**, Porta **22**, Origem **Custom** → seleciona **Bastion Host SG**.
   - **Launch instance**.

## Tarefa 7 – SSH com agent forwarding (chave fica na sua máquina)
**Windows (PuTTY/Pageant):**
1. Abre o **Pageant** → **Add Key** → adiciona `vockey2.ppk` e `labsuser.ppk`.
2. PuTTY → **Connection > SSH > Auth** → marca **Allow agent forwarding**.
3. **Auth > Credentials** → **Browse** → `labsuser.ppk` → **Open** → conecta no bastion (sem abrir .ppk de novo).

**Mac/Linux (ssh-agent):**
```bash
ssh-add labsuser.pem
ssh-add vockey2.pem
ssh -A ec2-user@<IP-PÚBLICO-DO-BASTION>
```

## Tarefa 8 – Testar SSH bastion → privada + internet
1. Conectado no bastion, pega o **IP privado** da Private Instance (coluna Private IPv4, ex.: `10.0.1.x`).
2. No bastion:
```bash
ssh ec2-user@<IP-PRIVADO-DA-PRIVATE-INSTANCE>
```
3. Dentro da Private Instance, testa saída pra internet (via NAT):
```bash
ping 8.8.8.8
```
(Ctrl+C pra sair. Respondeu = NAT ok.)

---

# DESAFIO 2 — Network ACL

## Tarefa 9 – Criar e configurar a Network ACL
1. **VPC** → **Network ACLs** → (opcional: olha a NACL padrão — permite tudo).
2. **Create network ACL**:
   - Nome: `Lab Network ACL` · VPC: **Lab VPC** → **Create**.
   - (NACL personalizada começa **negando tudo**.)
3. Aba **Inbound rules** → **Edit inbound rules** → **Add new rule**:
   - Nº `100` · Type **All traffic** · Source `0.0.0.0/0` · **Allow** → **Save**.
4. Aba **Outbound rules** → **Edit outbound rules** → **Add new rule**:
   - Nº `100` · Type **All traffic** · Destination `0.0.0.0/0` · **Allow** → **Save**.
5. Aba **Subnet associations** → **Edit** → marca **Private Subnet** → **Save**.

## Tarefa 10 – Testar a Network ACL (negar ICMP)
1. **EC2** → **Launch instances**:
   - Nome: `Test Instance` · AMI **Amazon Linux 2023** · Tipo **t2.micro** · Key pair **vockey**.
   - **Network settings** → **Edit**: VPC **Lab VPC** · Subnet **Public Subnet** · Auto-assign public IP **Enable**.
   - Security group → **Create** → nome `Test SG`:
     - Regra de entrada: Tipo **Todos os ICMP – IPv4** (deixa o resto padrão).
   - **Launch instance**.
2. Anota o **IP privado** da Test Instance.
3. No terminal da **Private Instance**:
```bash
ping <IP-PRIVADO-DA-TEST-INSTANCE>
```
(Deixa rodando — está respondendo.)
4. **VPC** → **Network ACLs** → **Lab Network ACL** → **Inbound rules** → **Edit** → **Add new rule**:
   - Nº `50` (menor que 100, pra ser avaliada **primeiro**).
   - Type **All ICMP – IPv4** · Source `<IP-PRIVADO-DA-TEST-INSTANCE>/32` · **Deny** → **Save**.
5. O `ping` na Private Instance **para de responder**. Tráfego bloqueado = ok.

---

## Perguntas e Enviar
1. Responde as 6 perguntas (ver `Desafio-Respostas.md`).
2. Topo das instruções: **Enviar** → **Sim**. (Pode reenviar quantas vezes quiser.)
3. **End Lab** → **Sim**.

---

## Checklist
- [ ] Public Subnet `10.0.0.0/24` (AZ a, IP público auto) + IGW anexado + rota `0.0.0.0/0 → IGW`
- [ ] Bastion Host (Public Subnet, IP público, SG SSH só do My IP)
- [ ] Private Subnet `10.0.1.0/24` (mesma AZ)
- [ ] NAT Gateway (Public Subnet + Elastic IP) + Private Route Table `0.0.0.0/0 → NAT` associada à Private Subnet
- [ ] Private Instance (Private Subnet, sem IP público, SG SSH só do Bastion Host SG)
- [ ] SSH bastion → privada funciona + `ping 8.8.8.8` responde
- [ ] Lab Network ACL (allow all) associada à Private Subnet
- [ ] Test Instance (Public Subnet, Test SG com All ICMP) + regra Deny ICMP `/32` para a Test Instance corta o ping
