# Módulo 10 – Respostas do Teste de Conhecimento (Knowledge Check)

> ⚠️ **Aviso:** as perguntas e a ordem das alternativas mudam entre turmas/versões. Confira o enunciado exato no seu Canvas antes de marcar. Itens sujeitos a variação estão sinalizados com `[confirme no seu Canvas]`.

---

## Questão 1 – Qual declaração sobre o Amazon EC2 Auto Scaling está correta?

✅ **Ele pode iniciar instâncias do Amazon EC2 em várias Zonas de Disponibilidade.**

❌ Ele exige que o cliente use apenas instâncias reservadas. (*falso — o Auto Scaling funciona com instâncias sob demanda, reservadas ou spot; não exige nenhum tipo específico.*)

❌ Ele pode iniciar instâncias do Amazon EC2, mas os clientes devem terminar as instâncias quando não precisarem mais delas. (*falso — o próprio Auto Scaling termina instâncias automaticamente no scale-in; não exige ação manual.*)

⚠️ Ele pode iniciar novas instâncias do Amazon EC2 com base em uma programação. (*esta também é uma afirmação verdadeira — é o **scheduled scaling**. Se a sua versão da prova marcar esta como certa, ela também está correta. Mesmo assim, a resposta esperada neste Knowledge Check é a das várias Zonas de Disponibilidade.*) `[confirme no seu Canvas]`

**Por quê:** distribuir instâncias em **várias Zonas de Disponibilidade** é a função central do EC2 Auto Scaling para garantir **alta disponibilidade** — se uma AZ falhar, as instâncias nas outras AZs continuam atendendo. As opções de instâncias reservadas e de terminação manual são falsas. A opção de "programação" descreve o *scheduled scaling*, que é real, mas a alternativa canônica deste módulo é a das múltiplas AZs.

---

## Questão 2 – Aumento de demanda nos fins de semana: qual tipo de scaling é o MAIS adequado?

✅ **Programado (Scheduled scaling).**

❌ Dinâmico. (*reage à demanda em tempo real por métricas como CPU; não antecipa um pico cujo horário já é conhecido.*)

❌ Previsto (Predictive). (*usa Machine Learning para prever padrões — funciona, mas é mais do que o necessário quando o horário do pico já é fixo e conhecido.*)

❌ Manual. (*exige intervenção humana a cada vez; impraticável para um evento recorrente.*)

**Por quê:** o pico ocorre num horário **conhecido e recorrente** (todo fim de semana). O *scheduled scaling* permite agendar a alteração de capacidade (Desired/Min/Max) para começar antes do pico previsto e reduzir depois. Como o padrão é previsível por calendário, é a opção mais adequada.

---

## Questão 3 – Manter a CPU média em 50%: qual tipo de scaling com base na utilização da CPU?

✅ **Scaling com monitoramento de alvo (Target Tracking Scaling).**

❌ Scaling manual. (*ajuste de capacidade feito à mão; não mantém uma métrica automaticamente.*)

❌ Scaling simples. (*adiciona/remove uma quantidade fixa quando um alarme dispara, com cooldown; não persegue um valor-alvo.*)

❌ Scaling em etapas (Step). (*adiciona/remove quantidades diferentes por faixa de alarme; bom para controle granular, não para manter uma métrica fixa.*)

**Por quê:** para **manter uma métrica em um valor específico** (CPU média = 50%), usa-se o *target tracking*. Define-se a métrica e o valor-alvo, e o Auto Scaling ajusta o número de instâncias automaticamente para manter a métrica perto do alvo — funciona como um termostato.

---

## Questão 4 – Como escalar verticalmente um banco de dados do Amazon RDS?

✅ **Alterando a classe ou o tamanho da instância.**

❌ Fragmentando o banco de dados (sharding). (*é escala horizontal: distribui dados em vários bancos, não aumenta o poder de uma única instância.*)

❌ Criando nós dedicados de leitura e gravação. (*padrão de distribuição/escala horizontal, não vertical.*)

❌ Adicionando réplicas de leitura. (*escala horizontal de leitura: distribui consultas em cópias, não aumenta a capacidade da instância principal.*)

**Por quê:** escalar **verticalmente** = dar **mais recursos (CPU/memória) à mesma instância**. No RDS, isso é feito mudando a **classe/tamanho da instância** (ex.: `db.t3.medium` → `db.m5.large`). As demais opções são escala **horizontal** (distribuir carga em mais nós/cópias).

---

## Questão 5 – Como escalar horizontalmente um banco de dados do Amazon Aurora?

✅ **Adicionando instâncias de réplica do Aurora por meio do auto scaling do Aurora.**

❌ Criando uma política de scaling. (*sozinha não escala nada; é o gatilho, mas a escala horizontal vem da adição de réplicas.*)

❌ Alterando o tipo de instância. (*isso é escala **vertical** — mais recursos na mesma instância, não horizontal.*)

❌ Criando alarmes do Amazon CloudWatch. (*alarmes só monitoram/disparam ações; não adicionam capacidade por si só.*)

**Por quê:** escalar **horizontalmente** = adicionar **mais nós**. No Aurora, isso é feito **adicionando réplicas (Aurora Replicas)**; o **Aurora Auto Scaling** ajusta automaticamente o número de réplicas conforme a carga de leitura, distribuindo as consultas entre vários nós.

---

## Questão 6 – Como o Amazon DynamoDB executa o auto scaling?

✅ **Ele ajusta a capacidade de transferência provisionada em resposta aos padrões de tráfego.**

❌ Ele adiciona réplicas de leitura em resposta ao aumento da demanda de leitura. (*comportamento de bancos relacionais (RDS/Aurora); não é como o DynamoDB escala.*)

❌ Ele adiciona e remove instâncias de banco de dados em resposta a alterações no tráfego. (*o DynamoDB é serverless; o cliente não gerencia instâncias.*)

❌ Ele altera o tipo de instância em resposta a alterações na carga de processamento. (*não existe "tipo de instância" no DynamoDB.*)

**Por quê:** o DynamoDB é **serverless** e trabalha com **capacidade provisionada** (RCU/WCU). O **DynamoDB Auto Scaling** aumenta/reduz automaticamente a **capacidade de transferência (throughput) provisionada** conforme o tráfego, mantendo a utilização perto de um alvo. Não há instâncias nem réplicas para o cliente gerenciar.

---

## Questão 7 – Aplicação com protocolo personalizado na porta TCP 42000: melhor balanceador?

✅ **Network Load Balancer (NLB).**

❌ Application Load Balancer. (*opera na camada 7 (HTTP/HTTPS); não é ideal para protocolo TCP personalizado.*)

❌ Gateway Load Balancer. (*serve para appliances de rede — firewalls, IDS/IPS — na camada 3; não para tráfego de aplicação cliente.*)

❌ Classic Load Balancer. (*geração legada; a AWS não recomenda para novas arquiteturas.*)

**Por quê:** a aplicação usa um **protocolo personalizado sobre TCP (porta 42000)**, não HTTP. O **NLB** opera na **camada 4 (transporte)** e balanceia **TCP/UDP/TLS** com altíssimo desempenho — ideal para protocolos personalizados. O ALB só entende camada 7.

---

## Questão 8 – Site altamente disponível com scripts server-side (HTML dinâmico): maior HA pelo menor custo/complexidade?

✅ **Auto Scaling Group de instâncias EC2 atrás de um Application Load Balancer, com o DNS apontando para o balanceador de carga.**

❌ Segundo servidor web em outra Região + Route 53 com roteamento de failover (DR). (*funciona, mas multi-Região adiciona muito mais custo e complexidade que o necessário.*)

❌ Auto Scaling + Network Load Balancer + Route 53 por latência. (*NLB é camada 4, não ideal para HTML dinâmico/HTTP; roteamento por latência pressupõe múltiplas Regiões → mais complexo.*)

❌ Amazon S3 hospeda o site, DNS aponta para o bucket. (*S3 só serve conteúdo **estático**; não executa scripts do lado do servidor.*)

**Por quê:** para **HA com menor custo/complexidade** numa aplicação **dinâmica**, a combinação **ASG + ALB** (DNS → ALB) entrega alta disponibilidade e elasticidade em uma única Região, distribuindo o tráfego HTTP entre instâncias em várias AZs — a mesma arquitetura do desafio da cafeteria. É mais simples e barata que soluções multi-Região.

---

## Questão 9 – Usuários por localização (Região A / Região B) com redirecionamento por falha: qual solução?

✅ **Usar o roteamento por geolocalização com registros de failover no Amazon Route 53.**

❌ Roteamento por geoproximidade + Network Load Balancer anexado às duas Regiões. (*NLB é regional e não faz failover entre Regiões; geoproximidade sozinha não cobre o redirecionamento por falha.*)

❌ Roteamento baseado em latência no Route 53 + alarmes do CloudWatch. (*latência roteia pelo menor tempo de resposta, não pela localização; alarmes não fazem o failover de DNS sozinhos.*)

❌ Application Load Balancer + alarmes do CloudWatch. (*ALB é regional; não direciona tráfego entre Regiões.*)

**Por quê:** há dois requisitos — (1) **direcionar por localização** (local A → Região A, local B → Região B) e (2) **redirecionar para a outra Região quando uma falhar**. O **roteamento por geolocalização** atende ao primeiro e os **registros de failover** (com health checks do Route 53) ao segundo: se a aplicação na Região A fica não íntegra, o tráfego do local A vai para a Região B. As demais opções usam recursos regionais (ALB/NLB) ou critério errado (latência).

---

## Questão 10 – Manter conta no nível gratuito e evitar custos inesperados com o MENOR esforço?

✅ **Criar um alarme do Amazon CloudWatch para enviar e-mail quando a fatura exceder USD 0.**

❌ Criar uma métrica do CloudWatch para monitorar a fatura e limitá-la a USD 0. (*uma métrica apenas mede; não "limita" nem bloqueia gastos.*)

❌ Fazer login no Console todo mês e verificar o painel de faturamento. (*manual e recorrente — o maior esforço, e o custo pode ser percebido tarde demais.*)

❌ Criar uma SCP para restringir serviços fora do nível gratuito. (*exige AWS Organizations e é complexa de manter; muito esforço para uma conta pessoal.*)

**Por quê:** o objetivo é evitar custos inesperados com o **menor esforço**. Um **billing alarm do CloudWatch** é configurado uma vez e dispara um **e-mail automático** ao ultrapassar o limite. É proativo, automático e simples — sem checagem manual nem estrutura de governança.

---

## Gabarito rápido

| # | Resposta |
|---|----------|
| 1 | Ele pode iniciar instâncias do Amazon EC2 em várias Zonas de Disponibilidade. |
| 2 | Programado (Scheduled scaling). |
| 3 | Scaling com monitoramento de alvo (Target Tracking). |
| 4 | Alterando a classe ou o tamanho da instância. |
| 5 | Adicionando instâncias de réplica do Aurora via Aurora Auto Scaling. |
| 6 | Ele ajusta a capacidade de transferência provisionada conforme o tráfego. |
| 7 | Network Load Balancer. |
| 8 | Auto Scaling Group de EC2 atrás de um Application Load Balancer (DNS → ALB). |
| 9 | Roteamento por geolocalização com registros de failover no Route 53. |
| 10 | Alarme do CloudWatch que envia e-mail quando a fatura exceder USD 0. |
