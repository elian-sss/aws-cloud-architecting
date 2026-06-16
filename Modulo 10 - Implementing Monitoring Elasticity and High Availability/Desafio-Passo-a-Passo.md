# Módulo 10 – Desafio: Ambiente Escalável e de Alta Disponibilidade da Cafeteria — SÓ OS PASSOS

> A **Lab VPC já existe** com 2 sub-redes públicas e 2 privadas em **duas AZs**. A instância **CafeWebAppServer** e a **AMI "Cafe WebServer Image"** já existem.
> Você cria: **NAT Gateway na AZ 2** → **Launch Template** → **Auto Scaling Group** → **Load Balancer** → testa.

## Iniciar
1. **Start Lab** → espera bolinha **verde** → clica em **AWS** (abre o Console).
2. Confirma a Região no canto superior direito (ex.: `us-east-1`). **Não troque de região.**

---

## Tarefa 1 – Inspecionar o ambiente
1. Busca **VPC** → olha **Your VPCs**, **Subnets** (2 públicas + 2 privadas), **Route tables**, **Security Groups** (**CafeSG**).
2. Busca **EC2** → **Instances** → vê o **CafeWebAppServer**.
3. Responde as 6 perguntas de inspeção (ver `Desafio-Respostas.md` → Parte 1A).

---

## Tarefa 2 – NAT Gateway na 2ª AZ
1. **VPC** → **NAT gateways** → **Create NAT gateway**:
   - Nome: `Cafe-NAT-AZ2`
   - Subnet: **Public Subnet 2** (a pública da AZ 2).
   - **Allocate Elastic IP** → **Create NAT gateway**. (Espera **Available**, 1–2 min.)
2. **VPC** → **Subnets** → **Private Subnet 2** → aba **Route table** → clica no nome da tabela de rotas.
3. Aba **Routes** → **Edit routes**:
   - Rota `0.0.0.0/0` → Target **NAT Gateway** → **Cafe-NAT-AZ2** → **Save changes**.

---

## Tarefa 3 – Launch Template
1. **EC2** → **Launch Templates** → **Create launch template**.
2. Nome: `Cafe-LT`.
3. **Application and OS Images** → **My AMIs** → digita `Cafe` → seleciona **Cafe WebServer Image**.
4. Tipo: digita `t2` → **t2.micro**.
5. Key pair → **Create new key pair** → nome `cafe-key` → baixa o arquivo → seleciona ele.
6. **Network settings** → Security groups → digita `CafeSG` → seleciona **CafeSG**. *(Não escolha subnet aqui.)*
7. **Resource tags** → **Add tag**: Key `Name` · Value `webserver` · Resource type **Instances**.
8. **Advanced details** → **IAM instance profile** → **CafeRole**.
9. **Create launch template**.

---

## Tarefa 4 – Auto Scaling Group (sem load balancer ainda)
1. **EC2** → **Auto Scaling Groups** → **Create Auto Scaling group**.
2. **Passo 1:** Nome `Cafe-ASG` · Launch template **Cafe-LT** → **Next**.
3. **Passo 2:** VPC **Lab VPC** · Subnets → marca **Private Subnet 1** e **Private Subnet 2** → **Next**.
4. **Passo 3:** ignora o load balancer (cria na Tarefa 5) → **Next**.
5. **Passo 4 – Group size:**
   - Desired `2` · Minimum `2` · Maximum `6`.
   - **Target tracking scaling policy**:
     - Metric: **Average CPU utilization**
     - Target value: `25`
     - Instance warmup: `60`
6. **Next** até o fim → **Create Auto Scaling group**.
7. Confere em **EC2 → Instances**: 2 instâncias **webserver** sobem (uma por AZ).

---

## Tarefa 5 – Application Load Balancer
1. **EC2** → **Load Balancers** → **Create load balancer** → **Application Load Balancer** → **Create**.
2. Nome: `Cafe-ALB` · Scheme: **Internet-facing**.
3. **Network mapping**: VPC **Lab VPC** → marca as **duas AZs onde estão as sub-redes públicas** (as mesmas AZs usadas no resto do lab) e, no dropdown de cada uma, seleciona **Public Subnet 1** e **Public Subnet 2**. *(A AZ é consequência da sub-rede — não marque uma terceira AZ. Para ver quais são: VPC → Subnets → coluna Availability Zone.)*
4. **Security groups** → **create a new security group** (abre nova aba):
   - Nome `Cafe-ALB-SG` · VPC **Lab VPC**.
   - Inbound: **HTTP** · porta `80` · Source **Anywhere-IPv4** (`0.0.0.0/0`) → **Create**.
   - Volta na aba do ALB → remove o SG padrão e seleciona **Cafe-ALB-SG** (refresh se preciso).
5. **Listeners and routing** → HTTP : 80 → **Create target group** (abre nova aba):
   - Target type **Instances** · Nome `Cafe-TG` · Protocol **HTTP** · Port `80` · VPC **Lab VPC**.
   - Health check path: `/cafe`.
   - **Next** → **não registra nenhum alvo** → **Create target group**.
   - Volta na aba do ALB → no Default action seleciona **Cafe-TG** (refresh se preciso).
6. **Create load balancer**. Espera **State: active** (2–3 min). Anota o **DNS name**.
7. Liga o ALB ao ASG: **EC2 → Auto Scaling Groups → Cafe-ASG → Details → Edit** (seção Load balancing) → **Cafe-TG** → **Update**.

---

## Tarefa 6 – Testar balanceamento e auto scaling
### 6.1 – Sem carga
1. Navegador: `http://<DNS-DO-ALB>/cafe` → a página da cafeteria carrega.
   - *Não carregou?* Confere: rota do NAT na Private Subnet 2 · IAM CafeRole no template · ALB nas subnets públicas · ASG nas privadas · SGs liberam HTTP.

### 6.2 – Com carga (stress)
1. **EC2 → Instances** → seleciona uma **webserver** → **Connect** → **Session Manager** → **Connect**.
2. No terminal:
```bash
sudo amazon-linux-extras install epel
sudo yum install stress -y
stress --cpu 1 --timeout 600
```
3. Observa **EC2 → Instances**: o ASG sobe novas instâncias **webserver** (scale-out). Depois do teste, a quantidade volta para 2 (scale-in).

---

## Perguntas e Enviar
1. Responde as 6 perguntas de inspeção (ver `Desafio-Respostas.md`).
2. Topo das instruções: **Enviar** → **Sim**. (Pode reenviar quantas vezes quiser.)
3. **End Lab** → **Sim**.

---

## Checklist
- [ ] NAT Gateway `Cafe-NAT-AZ2` na **Public Subnet 2** + rota `0.0.0.0/0 → NAT` na **Private Subnet 2**
- [ ] Launch Template `Cafe-LT` (AMI Cafe WebServer Image, t2.micro, CafeSG, tag Name=webserver, IAM CafeRole)
- [ ] Auto Scaling Group `Cafe-ASG` nas **Private Subnet 1 e 2** (desired 2 / min 2 / max 6, CPU alvo 25%)
- [ ] Application Load Balancer `Cafe-ALB` (internet-facing, subnets públicas, SG HTTP de qualquer lugar)
- [ ] Target Group `Cafe-TG` (health check `/cafe`) ligado ao ASG
- [ ] `http://<DNS-do-ALB>/cafe` abre a cafeteria
- [ ] Stress test sobe novas instâncias (scale-out) e depois reduz (scale-in)
