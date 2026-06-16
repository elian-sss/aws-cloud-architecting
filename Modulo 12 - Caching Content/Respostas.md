# Módulo 12 – Respostas do Teste de Conhecimento (Knowledge Check)

> ⚠️ **Aviso:** as perguntas e a ordem das alternativas mudam entre turmas/versões. Confira o enunciado exato no seu Canvas antes de marcar. Itens sujeitos a variação estão sinalizados com `[confirme no seu Canvas]`.

---

## Questão 1 – O que é o armazenamento em cache?

✅ **Uma camada de armazenamento físico de dados de alta velocidade.**

❌ Uma rede global para distribuição de conteúdo. (*isso descreve uma **CDN** — ex.: Amazon CloudFront — não o conceito de cache em si.*)

❌ Um banco de dados em memória. (*um banco em memória pode ser **usado** como cache (ex.: Redis), mas não é a definição de armazenamento em cache.*)

❌ Uma maneira de armazenar senhas. (*sem relação; isso seria um cofre de segredos, como o Secrets Manager.*)

**Por quê:** **cache** é uma **camada de armazenamento de dados de alta velocidade** que guarda um **subconjunto** dos dados (geralmente os mais acessados), para que requisições futuras sejam atendidas muito mais rápido do que buscando na fonte original (banco, disco etc.). O objetivo é **reduzir a latência** e aliviar a carga sobre o backend.

---

## Questão 2 – Qual tipo de dados você deve armazenar em cache?

✅ **Dados estáticos que são acessados com frequência.**

❌ Dados especializados necessários para um subconjunto de usuários. (*acesso raro/nichado: pouco ganho e desperdício de memória.*)

❌ Conteúdo da web gerado dinamicamente. (*muda a cada requisição; o cache serviria conteúdo desatualizado.*)

❌ Dados que é possível recuperar rapidamente por meio de consultas simples. (*se já são rápidos de obter, o cache acrescenta pouco.*)

**Por quê:** o cache é mais eficaz com dados **lidos com frequência** e que **mudam pouco** (estáticos ou quase estáticos): o mesmo dado é servido muitas vezes da camada rápida, **reduzindo latência** e **carga no backend**. Dados dinâmicos ou raramente acessados não compensam o custo do cache.

---

## Questão 3 – [pendente — confirme no seu Canvas]

> Questão ainda não enviada. Mande o enunciado para completar o gabarito.

---

## Questão 4 – Quais tipos de conteúdo de uma página web podem ser cacheados em um cache de borda? (Selecione DUAS)

✅ **Objetos da web, como hiperlinks.**
✅ **Arquivos de vídeo, como uma demonstração de produto.**

❌ Dados gerados pelo usuário, como termos de pesquisa inseridos. (*conteúdo dinâmico e específico do usuário.*)

❌ Carrinho de compras com o item de um usuário. (*específico de cada usuário e muda constantemente.*)

❌ Conteúdo gerado dinamicamente, como o nome de um usuário. (*dinâmico e personalizado.*)

**Por quê:** um **cache de borda** (ex.: **Amazon CloudFront**) armazena **conteúdo estático** igual para muitos usuários — **objetos web** (HTML estático, imagens, hiperlinks, CSS/JS) e **arquivos de mídia** (vídeos). Esses itens mudam pouco e são muito requisitados, então cacheá-los perto do usuário reduz latência. Conteúdo **dinâmico/personalizado** (carrinho, nome do usuário, termos de busca) é diferente por requisição e não deve ser cacheado.

---

## Questão 5 – O que o Amazon CloudFront permite?

✅ **Armazenamento de conteúdo em cache regional e multicamadas.**

❌ Criação automática de um valor de vida útil (TTL). (*o TTL é **configurado por você**; o CloudFront não o cria automaticamente.*)

❌ Armazenamento em cache bidirecional entre usuários e um host de origem. (*o cache serve no sentido origem → usuário; não é "bidirecional".*)

❌ Processamento transacional com um banco de dados em memória. (*isso é o **Amazon ElastiCache** (Redis/Memcached), não o CloudFront.*)

**Por quê:** o **CloudFront** é uma **CDN** com cache em **múltiplas camadas**: as **edge locations** (próximas ao usuário) e os **Regional Edge Caches** (camada regional intermediária, maior, entre as edges e a origem). Esse caching **regional e multicamadas** aumenta a taxa de acerto (cache hit) e reduz idas até a origem.

---

## Questão 6 – Como o Amazon CloudFront usa locais da borda (edge locations)?

✅ **Ele armazena em cache conteúdo acessado com frequência nos locais da borda e entrega esse conteúdo usando o local da borda com a menor latência para cada cliente.**

❌ Armazena em cache TODO o conteúdo de uma distribuição de origem e entrega pelo local mais rápido. (*cacheia só o **subconjunto acessado com frequência**, não tudo.*)

❌ Armazena dados regionais em locais de borda regionais e entrega por esses locais regionais. (*descrição incorreta do roteamento; o cliente é atendido pela edge de menor latência.*)

❌ Entrega pelo local da borda que exige o menor número de saltos de rede. (*o critério é a **menor latência**, não a contagem de saltos.*)

**Por quê:** o **CloudFront** cacheia o **conteúdo mais requisitado** nas **edge locations** e direciona cada usuário para o **ponto de presença de menor latência** (tempo de resposta), servindo o conteúdo o mais perto/rápido possível de cada cliente.

---

## Questão 7 – Maneira eficiente de fornecer conteúdo de vídeo sob demanda?

✅ **Usar o Amazon S3 para armazenar o conteúdo e o Amazon CloudFront para entregá-lo.**

❌ Iniciar uma instância EC2 para hospedar e entregar o vídeo. (*EC2 não escala bem para mídia, fica caro e sem alcance global de baixa latência.*)

❌ Usar só o Amazon S3 para armazenar e entregar. (*armazena bem, mas entregar direto a usuários distantes tem mais latência/custo que via CDN.*)

❌ EC2 para hospedar + CloudFront para entregar. (*usar EC2 como origem de mídia é desnecessário e caro; o S3 é a origem ideal.*)

**Por quê:** o eficiente é separar **armazenamento** de **distribuição**: o **S3** guarda os vídeos (durável, escalável, barato) e o **CloudFront** (CDN) os entrega das **edge locations** com **baixa latência**, cacheando perto dos espectadores. S3 + CloudFront é o padrão recomendado para mídia.

---

## Questão 8 – Qual função o CloudFront desempenha para proteger contra ataques DDoS?

✅ **Roteia o tráfego por locais da borda.**

❌ Executa inspeção profunda de pacotes (DPI) para detectar ataques. (*o CloudFront não faz DPI.*)

❌ Restringe o tráfego por área geográfica. (*o geo restriction controla **acesso a conteúdo** por país, não é proteção DDoS.*)

❌ Controla o tráfego pelos endereços IP de origem das solicitações. (*filtragem por IP/regras é função do **AWS WAF**.*)

**Por quê:** ao **rotear o tráfego pela rede globalmente distribuída de edge locations**, o CloudFront **absorve e dispersa** grandes volumes de tráfego de ataque em muitos pontos de presença, evitando concentração na origem. Essa distribuição na borda (com integração ao **AWS Shield**) ajuda a mitigar DDoS.

---

## Questão 9 – Como uma aplicação pode usar o ElastiCache para melhorar o desempenho de leitura? (Selecione DUAS)

✅ **Ler os dados do ElastiCache primeiro e gravar no ElastiCache quando houver uma ausência no cache (cache miss).** → *Lazy Loading (cache-aside).*
✅ **Gravar dados no ElastiCache sempre que a aplicação gravar no banco de dados.** → *Write-Through.*

❌ Replicar o banco no ElastiCache e direcionar leituras ao cache e gravações ao banco. (*o cache guarda um subconjunto, não uma réplica completa.*)

❌ Direcionar todas as leituras ao banco e configurá-lo para ler do ElastiCache no cache miss. (*invertido: o objetivo é ler do cache primeiro.*)

❌ Ler do banco primeiro e gravar os dados mais lidos no ElastiCache. (*ler sempre do banco primeiro anula o ganho do cache.*)

**Por quê:** as duas estratégias clássicas para acelerar leituras com o **ElastiCache** são:
- **Lazy Loading (cache-aside):** consulta o **cache primeiro**; no **cache miss**, busca no banco e **grava no cache** para as próximas leituras.
- **Write-Through:** **toda gravação** no banco também **atualiza o cache**, mantendo-o fresco para as leituras seguintes.

Cada uma tem trade-offs (lazy pode servir dado velho; write-through grava mais) e costumam ser combinadas com um TTL.

---

## Questão 10 – Qual estratégia de cache usar quando os dados precisam ser atualizados em tempo real?

✅ **Gravação simultânea (Write-Through).**

❌ Vida útil (TTL). (*o dado expira só após um tempo; até lá pode ficar desatualizado.*)

❌ Carregamento lento (Lazy Loading). (*só atualiza no cache miss; pode servir dados velhos entre as cargas.*)

❌ Cabeçalhos de controle de cache. (*controlam cache em CDN/navegador; não garantem dado sempre atualizado.*)

**Por quê:** para dados **sempre atualizados (tempo real)**, o **Write-Through** grava no **cache no mesmo momento** da gravação no banco, mantendo o cache **sincronizado** com a fonte. As leituras seguintes sempre encontram o valor mais recente — ao contrário do TTL e do lazy loading, que podem entregar dados desatualizados.

---

## Gabarito rápido

| # | Resposta |
|---|----------|
| 1 | Uma camada de armazenamento físico de dados de alta velocidade. |
| 2 | Dados estáticos que são acessados com frequência. |
| 3 | _(pendente)_ |
| 4 | Objetos da web (hiperlinks) + arquivos de vídeo. |
| 5 | Armazenamento em cache regional e multicamadas. |
| 6 | Cacheia conteúdo frequente e entrega pelo edge de menor latência. |
| 7 | Amazon S3 para armazenar + Amazon CloudFront para entregar. |
| 8 | Roteia o tráfego por locais da borda. |
| 9 | Lazy Loading (ler do cache, gravar no miss) + Write-Through (gravar no cache a cada gravação no banco). |
| 10 | Gravação simultânea (Write-Through). |
