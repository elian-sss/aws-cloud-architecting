# Módulo 16 — Planning for Disaster
## AWS Academy Cloud Architecting v3.x

---

> **AVISO IMPORTANTE — SEM LAB GUIADO OFICIAL**
>
> Após pesquisa nas fontes disponíveis (Quizlet, Scribd, YouTube "Module 16 Knowledge
> Check Answers - Planning for Disaster", e repositórios públicos relacionados ao ACA
> v3.x / curso 88421), **não foram encontradas evidências de um laboratório guiado
> (Guided Lab) oficial para o Módulo 16**. O módulo é composto por conteúdo em
> vídeo/slides + Knowledge Check (sem sessão de lab no Vocareum).
>
> Em vez do passo a passo de um lab oficial, este documento traz um
> **Mini-tutorial Prático Recomendado** original que ilustra as estratégias centrais
> do módulo: criar um AMI (snapshot de instância EC2), simular uma falha e restaurar
> a partir do backup — representando a estratégia **Backup & Restore** — e criar um
> **Plano de Backup automatizado com AWS Backup**.

---

## Objetivo

Ao final deste mini-tutorial você será capaz de:

- Criar uma instância EC2 com dados de aplicação simulados.
- Gerar uma AMI (Amazon Machine Image) — snapshot completo da instância — representando um ponto de recuperação (RPO).
- Simular uma falha (terminar a instância original).
- Restaurar a instância a partir da AMI, demonstrando o padrão Backup & Restore.
- Criar um vault e plano de backup automatizado no **AWS Backup**.
- Compreender a diferença prática entre RTO e RPO.

---

## Visão Geral das Estratégias de DR (Módulo 16)

O módulo apresenta 4 estratégias de recuperação de desastres, da mais barata/lenta à mais cara/rápida:

```
CUSTO / COMPLEXIDADE
     ^
     |  [4] Multi-Site Active/Active    ← RPO ≈ 0, RTO ≈ 0 (mais caro)
     |  [3] Warm Standby               ← RPO baixo, RTO minutos
     |  [2] Pilot Light                ← RPO horas, RTO ~10 min
     |  [1] Backup & Restore           ← RPO horas, RTO horas (mais barato)
     |
     +-----------------------------------------> VELOCIDADE DE RECUPERAÇÃO
```

Este mini-tutorial pratica a estratégia **[1] Backup & Restore** + a automação com **AWS Backup**.

**Serviços utilizados:** Amazon EC2, Amazon AMI, Amazon S3, AWS Backup
**Tempo estimado:** 45–60 minutos
**Custo no Learner Lab:** mínimo (instâncias t2.micro / t3.micro estão no free tier; AWS Backup não tem custo adicional pela criação do plano)

---

## Pré-requisitos

- Sessão ativa no AWS Academy Learner Lab (Vocareum).
- Região recomendada: **us-east-1 (N. Virginia)**.
- Permissões: a `LabRole` do Learner Lab já possui as permissões necessárias para EC2 e AWS Backup.

---

## Iniciar o Lab

1. Acesse **AWS Academy** > **Módulos** > **Módulo 16**.
2. Clique em **Learner Lab** > **Start Lab**.
3. Aguarde o indicador ficar **verde** (●).
4. Clique em **AWS** para abrir o Console AWS.
5. Confirme a região **us-east-1** no canto superior direito.

---

## Tarefa 1 — Criar a Instância EC2 "de Produção"

Vamos simular uma instância de aplicação que contém dados importantes.

### 1.1 — Lançar a instância EC2

1. No Console AWS, pesquise por **EC2** e clique em **EC2**.
2. No painel lateral, clique em **Instâncias** > **Instâncias**.
3. Clique em **Executar instâncias** (botão laranja).
4. Preencha as configurações:
   - **Nome:** `servidor-producao`
   - **AMI:** selecione **Amazon Linux 2023 AMI** (64 bits, x86) — a primeira da lista "Free tier eligible".
   - **Tipo de instância:** `t2.micro` (Free tier).
   - **Par de chaves:** selecione **Continuar sem um par de chaves** (não precisamos de SSH neste tutorial).
   - **Configurações de rede:** deixe as configurações padrão (VPC e subnet padrão).
   - **Configurar armazenamento:** deixe o padrão (8 GiB gp3).
5. Expanda **Detalhes avançados** > **Dados do usuário**.
6. Cole o script abaixo no campo "Dados do usuário" (ele simula dados de aplicação sendo criados):

```bash
#!/bin/bash
yum update -y
echo "=== SERVIDOR DE PRODUCAO ===" > /var/tmp/dados_aplicacao.txt
echo "Data de deploy: $(date)" >> /var/tmp/dados_aplicacao.txt
echo "Versao: 2.1.0" >> /var/tmp/dados_aplicacao.txt
echo "Registros importados: 15.847" >> /var/tmp/dados_aplicacao.txt
echo "Status: OPERACIONAL" >> /var/tmp/dados_aplicacao.txt
```

7. Clique em **Executar instância**.
8. Clique em **Ver todas as instâncias**.
9. Aguarde o **Estado** mudar para `Em execução` e as **Verificações de status** mostrarem `2/2 verificações aprovadas` (pode levar 2–3 minutos).

---

## Tarefa 2 — Criar uma AMI (Ponto de Recuperação / Backup)

A AMI representa um **snapshot completo** do servidor — sistema operacional, configurações, dados no volume EBS. Criar uma AMI é o ato de fazer backup na estratégia Backup & Restore.

### 2.1 — Criar a AMI a partir da instância em execução

1. Na lista de instâncias, **marque o checkbox** ao lado de `servidor-producao`.
2. No menu **Ações** (canto superior direito), clique em **Imagem e modelos** > **Criar imagem**.
3. Preencha os campos:
   - **Nome da imagem:** `backup-servidor-producao-v1`
   - **Descrição:** `Backup criado em 2026-06-13 - versao 2.1.0 - pre-incidente`
   - **Sem reinicialização:** deixe **desmarcado** (permitir reinicialização garante um snapshot consistente dos dados do disco).
4. Em **Volumes da instância**, confirme que o volume `/dev/xvda` de 8 GiB está listado.
5. Clique em **Criar imagem**.
6. Anote o **ID da AMI** mostrado (formato `ami-0xxxxxxxxxxxxxxxxx`) — você usará na Tarefa 4.

### 2.2 — Monitorar a criação da AMI

1. No painel lateral do EC2, clique em **Imagens** > **AMIs**.
2. Localize sua AMI `backup-servidor-producao-v1`.
3. O **Status** inicial será `pending`. Aguarde mudar para `available` (2–5 minutos).

> **Conceito:** Neste momento você definiu o seu **RPO** (Recovery Point Objective).
> Se um desastre ocorrer agora, você perderá apenas os dados criados **após** este snapshot.
> O RPO desta estratégia é o intervalo entre backups consecutivos.

---

## Tarefa 3 — Simular um Desastre (Terminar a Instância)

Vamos simular uma falha catastrófica — um servidor comprometido, corrompido ou destruído.

### 3.1 — Encerrar (terminar) a instância de produção

1. No painel lateral, clique em **Instâncias** > **Instâncias**.
2. **Marque o checkbox** ao lado de `servidor-producao`.
3. Clique em **Estado da instância** > **Encerrar instância**.
4. Na janela de confirmação, leia o aviso: *"Esta ação é permanente e não pode ser desfeita."*
5. Clique em **Encerrar**.
6. O estado da instância mudará para `Encerrando` e depois `Encerrado`.

> **Simulação:** O servidor de produção foi destruído. Todos os dados na instância
> original se perderam. O único ponto de recuperação é a AMI que criamos.
> O cronômetro do **RTO** (Recovery Time Objective) começa agora.

---

## Tarefa 4 — Restaurar a Partir do Backup (AMI)

### 4.1 — Lançar nova instância a partir da AMI

1. No painel lateral, clique em **Imagens** > **AMIs**.
2. Confirme que sua AMI está com status `available`.
3. **Marque o checkbox** ao lado de `backup-servidor-producao-v1`.
4. Clique em **Executar instância a partir da AMI** (botão no canto superior direito).
5. Preencha as configurações (como na Tarefa 1):
   - **Nome:** `servidor-restaurado-DR`
   - **Tipo de instância:** `t2.micro`
   - **Par de chaves:** Continuar sem um par de chaves
   - **Configurações de rede:** padrão
6. Clique em **Executar instância**.
7. Clique em **Ver todas as instâncias**.
8. Aguarde `servidor-restaurado-DR` ficar com estado `Em execução`.

### 4.2 — Confirmar a restauração bem-sucedida

A instância restaurada é uma cópia exata do backup. Para verificar:

1. Na lista de instâncias, clique no ID de `servidor-restaurado-DR`.
2. Role para baixo até **AMI ID** — você verá o ID da sua AMI de backup (confirmando a origem).
3. Observe que o sistema retomou a partir do mesmo estado salvo no backup.

> **Conclusão da simulação:**
> - O **RPO** foi o momento em que criamos a AMI (perda de dados = zero neste caso, pois simulamos logo após).
> - O **RTO** foi o tempo total desde o "desastre" (Tarefa 3) até a instância ficar em execução (Tarefa 4) — tipicamente 5–10 minutos neste exemplo. Em ambientes reais com AMIs maiores, pode levar mais tempo.

---

## Tarefa 5 — Automatizar Backups com AWS Backup

Na prática, backups manuais são propensos a erros. O **AWS Backup** centraliza e automatiza backups de EC2, RDS, EFS, DynamoDB, S3 e outros serviços com políticas (planos) configuráveis.

### 5.1 — Acessar o AWS Backup

1. Na barra de pesquisa do Console, pesquise por **Backup** e clique em **AWS Backup**.
2. No painel lateral, clique em **Vaults de backup** (cofres).

### 5.2 — Criar um Vault de backup

O vault é o local seguro onde os backups são armazenados.

1. Clique em **Criar vault de backup**.
2. Preencha:
   - **Nome do vault:** `cofre-dr-producao`
   - **Criptografia:** selecione a chave padrão `aws/backup` (KMS gerenciada pela AWS).
3. Clique em **Criar vault de backup**.

### 5.3 — Criar um Plano de Backup

1. No painel lateral, clique em **Planos de backup**.
2. Clique em **Criar plano de backup**.
3. Selecione **Criar um novo plano** (não usar template).
4. **Nome do plano:** `plano-diario-producao`
5. Clique em **Adicionar regra de backup**:
   - **Nome da regra:** `backup-diario-22h`
   - **Vault de backup:** selecione `cofre-dr-producao`
   - **Frequência:** **Todos os dias**
   - **Horário de início:** `22:00 UTC` (19h Brasília)
   - **Janela de início:** 1 hora
   - **Período de retenção:** `30 dias`
   - **Cópia para outra região:** deixe desativado (opcional — em produção real, marque e selecione outra região para resiliência geográfica)
6. Clique em **Salvar regra**.
7. Clique em **Criar plano**.

### 5.4 — Atribuir recursos ao plano

Após criar o plano, você precisa dizer ao AWS Backup quais recursos ele deve proteger.

1. Na tela do plano `plano-diario-producao`, clique em **Atribuir recursos**.
2. **Nome da atribuição:** `instancias-ec2-producao`
3. **Função do IAM:** selecione `LabRole` (ou deixe a opção padrão do AWS Backup).
4. Em **Seleção de recursos**:
   - **Incluir tipos de recursos específicos:** clique em **Adicionar tipo de recurso** > selecione **EC2**.
   - Em **Incluir recursos específicos:** selecione **Incluir todos** (ou filtre por tag se preferir).
5. Clique em **Atribuir recursos**.
6. O plano agora protege automaticamente todas as instâncias EC2 da conta com backups diários às 22h UTC.

### 5.5 — Verificar o plano criado

1. No painel lateral, clique em **Painel** (Dashboard) do AWS Backup.
2. Observe os painéis:
   - **Recursos protegidos:** mostrará as instâncias EC2 cobertas pelo plano.
   - **Trabalhos de backup:** aqui aparecerão os trabalhos quando executados no horário agendado.
   - **Trabalhos de restauração:** aqui aparecerão restaurações iniciadas.

> **Conceito:** Com o AWS Backup, você implementa de forma centralizada o controle do
> RPO (a cada 24h, RPO máximo = 24h) e pode dimensionar o RTO com base no tamanho das
> AMIs geradas. Nenhum script manual ou cron job é necessário.

---

## Tarefa 6 (Opcional) — Executar um Backup Sob Demanda

Você pode disparar um backup imediato fora do agendamento para testar.

1. No AWS Backup, clique em **Trabalhos de backup** > **Criar trabalho de backup sob demanda**.
2. Preencha:
   - **Tipo de recurso:** EC2
   - **ID do recurso:** selecione a instância `servidor-restaurado-DR`
   - **Vault de backup:** `cofre-dr-producao`
   - **Retenção:** `7 dias`
3. Clique em **Criar trabalho de backup sob demanda**.
4. Acompanhe o status do trabalho — deve mudar de `Em execução` para `Concluído` em poucos minutos.

---

## Encerrar o Lab

1. Encerre as instâncias EC2 criadas para evitar consumo de créditos:
   - Vá em **EC2 > Instâncias**, selecione `servidor-restaurado-DR` e clique em **Estado da instância > Encerrar instância**.
2. (Opcional) Delete a AMI:
   - **EC2 > AMIs**, selecione `backup-servidor-producao-v1` > **Ações > Cancelar registro**.
   - Vá em **EC2 > Snapshots**, delete o snapshot associado.
3. No painel do Vocareum, clique em **End Lab** > **Yes**.

---

## Resumo

| Tarefa | O que foi praticado | Conceito de DR |
|---|---|---|
| Tarefa 1 | Criar instância EC2 de produção | Ambiente de origem |
| Tarefa 2 | Criar AMI da instância | Definir RPO / fazer backup |
| Tarefa 3 | Encerrar instância (simular desastre) | Evento de falha catastrófica |
| Tarefa 4 | Restaurar nova instância da AMI | Estratégia Backup & Restore / medir RTO |
| Tarefa 5 | Criar plano de backup no AWS Backup | Automação de DR / governança de backup |
| Tarefa 6 | Backup sob demanda | Teste de integridade do plano |

**Relação RTO x RPO no contexto deste tutorial:**
- **RPO:** tempo desde o último backup até o desastre = quanto de dado foi perdido.
- **RTO:** tempo desde o desastre até a restauração estar online = quanto tempo o sistema ficou indisponível.

Na estratégia **Backup & Restore**, ambos são tipicamente medidos em **horas** — é a estratégia mais barata, porém com maior impacto nos negócios.

---

## Comparativo das 4 Estratégias de DR (para fixar)

| Estratégia | RTO | RPO | Custo relativo | Infraestrutura em standby |
|---|---|---|---|---|
| Backup & Restore | Horas | Horas | Muito baixo | Nenhuma |
| Pilot Light | ~10 minutos | Horas | Baixo | Serviços core mínimos (ex.: BD rodando) |
| Warm Standby | Minutos | Minutos | Médio | Ambiente completo em escala reduzida |
| Multi-Site Active/Active | Segundos/Zero | Segundos/Zero | Alto | Ambiente completo em produção em 2+ regiões |

---

## Solução de Problemas

| Problema | Causa provável | Solução |
|---|---|---|
| AMI permanece em `pending` por mais de 10 minutos | Volume EBS grande ou problema de snapshots | Verifique em EC2 > Snapshots se o snapshot subjacente está sendo criado; aguarde |
| Instância restaurada não inicia | AMI em estado `deregistered` ou problema de permissão | Verifique se a AMI está `available`; tente lançar de EC2 > AMIs > Executar instância |
| AWS Backup retorna erro de permissão | Role IAM sem política `AWSBackupFullAccess` | Na atribuição de recursos, use `LabRole` que já possui as permissões necessárias |
| Plano de backup não aparece em Recursos Protegidos | Atribuição não concluída | Verifique se clicou em "Atribuir recursos" e se a tag/tipo de recurso foi selecionado corretamente |
| Trabalho de backup falha com "ResourceNotFoundException" | Instância foi encerrada antes do backup | Use `servidor-restaurado-DR` ou crie uma nova instância antes de disparar o backup |
