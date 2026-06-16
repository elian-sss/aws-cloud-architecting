# Módulo 08 – Respostas: Connecting Networks

> O Módulo 08 tem apenas **laboratório guiado** (sem Challenge Lab).
> Este arquivo guarda as respostas do **Teste de Conhecimento (Knowledge Check)** do módulo.
>
> **Aviso:** as perguntas variam entre turmas/versões do curso. Itens marcados com
> `[confirme no seu Canvas]` são especialmente sujeitos a variação. ✅ = alternativa correta.

---

### Questão 1 — Qual é a maneira mais simples de conectar 100 nuvens privadas virtuais (VPCs) em conjunto?
- ❌ Conectar cada VPC a todas as outras VPCs usando o peering de VPC *(full mesh: 100×99/2 = 4.950 conexões para gerenciar — inviável)*
- ❌ Encadear as VPCs usando o peering de VPC *(o peering **não é transitivo**: A↔B e B↔C não dá A↔C)*
- ❌ Criar uma rede hub-and-spoke usando o AWS VPN CloudHub *(CloudHub é para conectar sites/VPNs on-premises, não para interligar muitas VPCs)*
- ✅ **Conectar as VPCs ao AWS Transit Gateway** *(hub central de roteamento: cada VPC se conecta uma vez ao Transit Gateway e fala com todas as outras — escala para milhares de VPCs)*

**Por quê:** o **AWS Transit Gateway** funciona como um roteador central (hub-and-spoke). Cada VPC
faz **uma** anexação (attachment) ao Transit Gateway e passa a alcançar todas as demais, eliminando
a explosão de conexões do peering full mesh e a falta de roteamento transitivo do peering encadeado.

---

### Questão 2 — Uma empresa precisa que o tráfego flua entre uma conta da AWS em uma Região para outra conta em uma Região diferente. O que configurar entre os gateways de trânsito de cada Região?
- ✅ **Anexo de peering do gateway de trânsito** *(Transit Gateway peering attachment — liga dois Transit Gateways, mesmo em Regiões/contas diferentes, com tráfego inter-regional pela backbone da AWS)*
- ❌ AWS Site-to-Site VPN *(conecta a AWS a redes on-premises via túnel IPsec, não dois Transit Gateways entre si)*
- ❌ AWS PrivateLink *(expõe um serviço/endpoint específico, não interliga redes inteiras entre Regiões)*
- ❌ AWS Direct Connect *(link físico dedicado entre on-premises e a AWS, não entre duas Regiões da AWS)*

**Por quê:** para interligar **dois Transit Gateways** (em Regiões e/ou contas diferentes) cria-se um
**Transit Gateway peering attachment**. O tráfego trafega criptografado pela rede global da AWS, sem
sair para a internet, e cada lado adiciona rotas apontando para o attachment de peering.

---

### Questão 3 — VPC A (CIDR 10.1.0.0/16) e VPC B (CIDR 10.2.0.0/16), mesma conta AWS. Maneira mais simples de conectar as duas para rotear todo o tráfego entre elas?
- ❌ AWS Direct Connect *(link físico dedicado entre on-premises e a AWS — não é para ligar duas VPCs)*
- ❌ AWS Site-to-Site VPN *(túnel IPsec para redes on-premises, exagero/desnecessário entre duas VPCs)*
- ✅ **Peering de VPC** *(conexão direta 1:1 entre duas VPCs; como os CIDRs **não se sobrepõem**, basta criar o peering e adicionar as rotas — opção mais simples para apenas duas VPCs)*
- ❌ Endpoints da VPC *(dão acesso privado a serviços AWS/PrivateLink, não interligam duas VPCs inteiras)*

**Por quê:** para **apenas duas** VPCs com CIDRs **não sobrepostos** na mesma conta, o **VPC peering**
é o jeito mais simples: cria-se a conexão de peering e, em cada VPC, adiciona-se uma rota apontando
para o CIDR da outra. (Para muitas VPCs, o Transit Gateway passa a ser melhor — ver Questão 1.)

---

### Questão 4 — Sistemas numa sub-rede segura precisam acessar um bucket S3. Quais soluções impedem o tráfego de passar pela internet? (Selecione DUAS)
- ❌ Usar o endereço IP privado do Amazon S3 *(o S3 não expõe um "IP privado" para você usar)*
- ✅ **Criar um endpoint da VPC de gateway para o Amazon S3** *(Gateway VPC endpoint: rota na route table mantém o tráfego ao S3 dentro da rede da AWS, sem internet — é grátis)*
- ✅ **Usar endpoints da VPC de interface** *(Interface VPC endpoint / PrivateLink: cria uma ENI com IP privado na sub-rede; também acessa o S3 sem sair para a internet)*
- ❌ Criar uma conexão de peering de VPC com o Amazon S3 *(não existe peering com o S3 — peering é entre VPCs)*
- ❌ Usar um endereço IP privado para o sistema *(o sistema ter IP privado não impede a saída para a internet via NAT/IGW)*

**Por quê:** os **VPC endpoints** (de **gateway** ou de **interface/PrivateLink**) levam o tráfego até
o S3 pela rede interna da AWS, sem passar pela internet pública. O endpoint **de gateway** é o
clássico para S3/DynamoDB (rota na tabela de rotas, sem custo); o **de interface** usa uma ENI com
IP privado na sub-rede.

---

### Questão 5 — VPCs A, B e C (CIDRs não sobrepostos). A↔B e B↔C têm peering, mas A não fala com C. Maneira mais simples e econômica de permitir a comunicação completa entre A e C?
- ❌ Adicionar rotas a B e permitir o tráfego entre A e C através de B *(o peering **não é transitivo** — passar por B não funciona, mesmo com rotas)*
- ✅ **Adicionar uma conexão de peering entre A e C e rotear o tráfego por essa conexão de peering** *(peering direto A↔C resolve; para apenas mais um par é o mais simples e barato — peering não tem custo por hora)*
- ❌ Criar endpoints da VPC em A e C para hosts individuais *(endpoints são para serviços AWS/PrivateLink, não para comunicação geral entre VPCs)*
- ❌ Vincular as três VPCs por meio de uma VPC de trânsito e rotear tudo por ela *(funciona, mas o Transit Gateway tem custo por hora + por GB e é exagero para só 3 VPCs)*

**Por quê:** como o **VPC peering não é transitivo**, A só alcança C com um peering **direto**. Para
um número pequeno de VPCs, criar o peering A↔C é a opção mais simples e **mais econômica** (sem
cobrança por hora). O Transit Gateway só compensa quando há muitas VPCs a interligar.

---

### Questão 6 — Data center secundário temporário (com internet) precisa de conexão segura com a VPC o mais rápido possível; será movido de novo em duas semanas. Qual opção atende?
- ✅ **AWS Site-to-Site VPN** *(túnel IPsec criptografado sobre a internet; configura em minutos/horas — ideal para algo temporário e urgente)*
- ❌ Endpoints da VPC *(acesso privado a serviços AWS/PrivateLink, não conectam um data center on-premises à VPC)*
- ❌ AWS Direct Connect *(link físico dedicado leva **semanas a meses** para provisionar — não serve para algo de 2 semanas e urgente)*
- ❌ Peering de VPC *(é só entre VPCs da AWS, não conecta on-premises)*

**Por quê:** a **AWS Site-to-Site VPN** cria um túnel IPsec **seguro** sobre a **internet** existente e
fica pronta em minutos. É perfeita para uma necessidade **temporária e urgente**. O Direct Connect
daria mais banda/estabilidade, mas o tempo de provisionamento (semanas/meses) o descarta aqui.

---

### Questão 7 — Empresa preocupada com interrupções da internet quer rotear com eficiência o tráfego on-premises para um local da **borda (edge)** da AWS próximo ao gateway do cliente. O que usar?
- ✅ **AWS Global Accelerator** *(envia o tráfego ao **edge location** mais próximo e o leva pela rede global privada da AWS, reduzindo o impacto de congestionamento/quedas da internet pública — base da "VPN acelerada")*
- ❌ AWS Transit Gateway *(hub de roteamento entre VPCs/VPNs; não trata de levar o tráfego a um edge próximo nem de contornar a internet)*
- ❌ AWS VPN CloudHub *(modelo hub-and-spoke para conectar vários sites por VPN entre si, não otimiza o caminho até a borda)*
- ❌ AWS Direct Connect *(link físico dedicado; resolve dependência da internet, mas não é "rotear para um edge location próximo ao gateway do cliente")*

**Por quê:** o **AWS Global Accelerator** usa os **edge locations** da AWS: o tráfego entra pela borda
mais próxima da origem e segue pela **backbone global** da AWS em vez da internet pública, melhorando
desempenho e disponibilidade quando há instabilidade na internet. A menção a "local da borda próximo
ao gateway do cliente" é a pista direta para o Global Accelerator.

---

### Questão 8 — Empresa vai fazer backup de sistemas on-premises na AWS. Qual método de conectividade fornece desempenho mais **consistente**?
- ❌ Endpoints da nuvem privada virtual (VPC) *(acesso privado a serviços AWS, não conexão on-premises → AWS para backup)*
- ✅ **AWS Direct Connect** *(link físico dedicado, com largura de banda e latência **previsíveis e consistentes**, sem variação da internet pública)*
- ❌ Peering de nuvem privada virtual (VPC) *(é só entre VPCs da AWS, não conecta on-premises)*
- ❌ AWS Site-to-Site VPN *(funciona, mas trafega pela internet pública → desempenho variável, menos consistente)*

**Por quê:** o **AWS Direct Connect** é uma conexão **dedicada** entre o on-premises e a AWS, oferecendo
banda e latência **estáveis e previsíveis** — ideal para backups grandes/recorrentes que exigem
desempenho consistente. A VPN é mais barata e rápida de subir, mas depende da internet pública e
sofre variação.

---

### Questão 9 — Empresa tem **um** AWS Direct Connect entre on-premises e a VPC e quer uma conexão de **backup** para alta disponibilidade. Qual método é a solução **mais econômica** para o backup?
- ❌ Outra conexão do AWS Direct Connect pelo mesmo local do Direct Connect *(redundante, mas caro e ainda compartilha o mesmo ponto de falha do local)*
- ❌ Uma conexão do AWS Client VPN sob demanda pela internet *(Client VPN é para **usuários individuais** se conectarem, não para ligar a rede on-premises à VPC)*
- ✅ **Uma conexão do AWS Site-to-Site VPN sob demanda na internet** *(usa a internet existente, custa pouco e assume o tráfego se o Direct Connect cair — backup HA mais barato)*
- ❌ Outra conexão do AWS Direct Connect por um local diferente *(dá a melhor resiliência, mas é a opção **mais cara** — não é "a mais econômica")*

**Por quê:** para um **backup econômico** do Direct Connect, a **Site-to-Site VPN** sobre a internet é o
padrão: baixo custo, rápida de provisionar e entra como rota de contingência se o Direct Connect
falhar. Um segundo Direct Connect aumentaria a disponibilidade, mas a um custo bem maior.

---

### Questão 10 — Conectando uma VPC a vários data centers on-premises por VPN. Qual implementação garante **resiliência** e **largura de banda previsível**?
- ❌ Usar uma topologia de malha de muitos para muitos, como o peering da Amazon VPC *(peering é entre VPCs e não é transitivo; não conecta data centers on-premises)*
- ❌ Estabelecer várias sessões BGP para cada VPC para conectar a várias VPCs em várias Regiões *(trata de interligar VPCs, não resolve banda previsível nem o link com os data centers)*
- ✅ **Implementar o Direct Connect como conexão primária e usar a VPN como conexão secundária de failover em cada data center** *(Direct Connect dá banda **previsível**; a VPN como failover dá **resiliência**)*
- ❌ Implementar o AWS Transit Gateway para conectar cada data center on-premises *(o Transit Gateway agrega/roteia conexões, mas sozinho não garante banda previsível — quem entrega isso é o Direct Connect)*

**Por quê:** o requisito pede **duas** coisas: **banda previsível** (→ **AWS Direct Connect**, link
dedicado) e **resiliência** (→ um caminho de **failover**). A combinação **Direct Connect primário +
Site-to-Site VPN de backup** em cada data center entrega ambas: desempenho consistente no dia a dia e
continuidade caso o Direct Connect falhe.

---

## Gabarito rápido
| # | Resposta |
|---|----------|
| 1 | Conectar as VPCs ao **AWS Transit Gateway** |
| 2 | **Anexo de peering do gateway de trânsito** (Transit Gateway peering attachment) |
| 3 | **Peering de VPC** |
| 4 | **Endpoint da VPC de gateway** para o S3 **+** **endpoints da VPC de interface** |
| 5 | **Peering direto entre A e C** |
| 6 | **AWS Site-to-Site VPN** |
| 7 | **AWS Global Accelerator** |
| 8 | **AWS Direct Connect** |
| 9 | **Site-to-Site VPN sob demanda** na internet |
| 10 | **Direct Connect primário + VPN de failover** em cada data center |
