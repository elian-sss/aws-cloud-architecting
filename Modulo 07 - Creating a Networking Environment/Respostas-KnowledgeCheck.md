# Módulo 07 – Teste de Conhecimento (Knowledge Check)

> Diferente das 6 perguntas do Challenge Lab (ver `Desafio-Respostas.md`).
> ✅ = alternativa correta.

---

### Questão 1 — Qual definição descreve uma nuvem privada virtual (VPC)?
- ❌ Uma extensão de rede on-premises na AWS
- ❌ Um serviço gerenciado que estende a nuvem AWS ao ambiente on-premises *(isso é AWS Outposts)*
- ✅ **Uma rede virtual logicamente isolada que você define na nuvem AWS**
- ❌ Uma rede privada virtual (VPN) na nuvem AWS *(VPN é túnel de conexão, não a rede)*

---

### Questão 2 — Qual componente NÃO tem acesso direto à internet?
- ❌ NAT Gateway em uma sub-rede pública *(usa o IGW diretamente)*
- ❌ EC2 dentro de uma sub-rede pública *(tem IP público + rota p/ IGW)*
- ❌ Interface de endereço IP elástico *(é IP público roteável)*
- ✅ **Instância do EC2 dentro de uma sub-rede privada** *(só alcança a internet via NAT, indiretamente)*

---

### Questão 3 — VPC `172.16.0.0/21` (2.048 endereços), 2 sub-redes, crescer até 254 utilizáveis. Qual esquema segue as boas práticas?
- ❌ A: 172.16.0.0/22 · B: 172.16.4.0/22 *(cabe, mas consome a /21 inteira — desperdício)*
- ✅ **A: 172.16.0.0/23 (512) · B: 172.16.2.0/23 (512)**
- ❌ A: 172.16.0.0/25 · B: 172.16.0.128/25 *(123 utilizáveis — insuficiente)*
- ❌ A: 172.16.0.0/24 · B: 172.16.1.0/24 *(só 251 utilizáveis após as 5 reservas da AWS — não chega a 254)*

**Por quê:** a AWS reserva 5 endereços por subnet. Para 254 utilizáveis precisa de >259 totais → mínimo `/23` (512). O `/23` ainda deixa espaço livre na /21 para crescer.

---

### Questão 4 — EC2 não acessíveis pela internet, mas precisam baixar atualizações. Como iniciar?
- ❌ Com IP elástico, sub-rede com rota para IGW *(IP elástico é público → fica exposta)*
- ❌ Com IP público, sub-rede com rota para IGW *(exposta à internet)*
- ❌ Sem IP público, sub-rede com rota para IGW *(sem IP público o IGW não dá saída à internet)*
- ✅ **Sem endereços IP públicos, em uma sub-rede com rota padrão para um NAT gateway**

---

### Questão 5 — Consultores acessam um EC2 pela internet 3 dias/semana; a instância é parada no resto. Como atribuir o IPv4?
- ✅ **Associar um endereço IP elástico à instância do EC2** *(IP fixo, não muda no stop/start)*
- ❌ Ativar atribuição automática de endereço para a sub-rede *(IP muda a cada reinício)*
- ❌ Ativar atribuição automática de endereço para a instância *(idem)*
- ❌ Atribuir o IP na configuração do SO *(não se define IP público dentro do SO na AWS)*

---

### Questão 6 — Quais configs de SG permitem acesso SSH do IP de origem às instâncias EC2 via bastion? (DUAS)
- ❌ Regra no SG do bastion para permitir tráfego de retorno ao IP de origem *(SG é stateful — retorno é automático)*
- ✅ **Regra no SG da instância EC2 para permitir tráfego do SG do bastion na porta 22**
- ❌ Regra nas instâncias da sub-rede privada para permitir tráfego de retorno ao SG do bastion *(stateful)*
- ❌ Regra no SG do bastion para negar todo tráfego da internet *(SG não tem regra de deny)*
- ✅ **Regra no SG do bastion para permitir tráfego na porta 22 do seu IP de origem**

---

### Questão 7 — Limitar tráfego de entrada/saída a endereços específicos da internet usando NACL. Como configurar?
- ❌ Regras na ACL **padrão** para permitir tráfego permitido *(a padrão já permite tudo → não limita)*
- ❌ Regras na ACL **padrão** para permitir permitido e negar o resto *(continua sendo a padrão)*
- ✅ **Regras na ACL personalizada da sub-rede para permitir o tráfego permitido. Negar qualquer outro tráfego**
- ❌ Regras na ACL personalizada só com allow, sem negar o resto *(descrição incompleta do requisito)*

**Por quê:** a NACL **padrão permite tudo**; é preciso uma **personalizada** (que começa negando tudo) com allowlist dos endereços permitidos.

---

### Questão 8 — Práticas recomendadas para criar uma VPC (TRÊS)
- ✅ **Equiparar o tamanho do CIDR da VPC ao número de hosts necessários para um workload**
- ❌ Dividir o intervalo da VPC uniformemente entre todas as AZs disponíveis
- ❌ Usar o mesmo CIDR para sub-redes em AZs diferentes *(subnets não podem ter CIDR sobreposto)*
- ❌ Usar o mesmo CIDR da rede on-premises *(causa conflito ao conectar VPN/peering)*
- ✅ **Reservar algum espaço de endereços para uso futuro**
- ✅ **Criar uma sub-rede por AZ para cada grupo de hosts com requisitos exclusivos de roteamento**

---

### Questão 9 — Onde é possível entregar os VPC Flow Logs? (TRÊS)
- ✅ **Amazon Kinesis Data Firehose**
- ❌ Amazon OpenSearch Service *(análise, não destino de entrega)*
- ✅ **Amazon CloudWatch (Logs)**
- ❌ Amazon Athena *(consulta, não destino)*
- ❌ Console de Gerenciamento da AWS
- ✅ **Bucket do Amazon S3**

---

### Questão 10 — EC2 deve conectar a um bucket S3 sem custo adicional e sem limites de throughput. Qual componente?
- ❌ Ponto de acesso de Região pública
- ❌ Endpoint de VPC de interface *(PrivateLink: cobra por hora + por GB)*
- ✅ **Endpoint da VPC de gateway** *(grátis, sem limite de throughput; só S3 e DynamoDB)*
- ❌ Endpoint do Gateway Load Balancer *(para appliances de inspeção, não acesso ao S3)*

---

## Gabarito rápido
| # | Resposta |
|---|----------|
| 1 | Rede virtual logicamente isolada que você define na nuvem AWS |
| 2 | EC2 dentro de uma sub-rede privada |
| 3 | A: 172.16.0.0/23 · B: 172.16.2.0/23 |
| 4 | Sem IP público + rota para NAT gateway |
| 5 | Associar um Elastic IP à instância |
| 6 | SG da EC2 libera 22 do SG do bastion **+** SG do bastion libera 22 do seu IP |
| 7 | ACL personalizada: permitir os permitidos e negar o resto |
| 8 | Dimensionar CIDR ao workload **+** reservar espaço futuro **+** 1 subnet por AZ por grupo de roteamento |
| 9 | Kinesis Data Firehose **+** CloudWatch **+** S3 |
| 10 | Endpoint da VPC de gateway |
