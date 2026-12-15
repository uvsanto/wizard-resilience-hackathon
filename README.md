# 🛡️ Wizard Resilience AWS — Arquitetura Resiliente & Disaster Recovery

> Projeto desenvolvido em equipe (**Grupo CODEX**) para o **Wizard Cloud Hackathon 2026** (Trilha 2: Resiliência & Segurança), com foco em continuidade operacional, absorção de picos de tráfego e recuperação de desastres na AWS.

Projeto desenvolvido em equipe para o Wizard Cloud Hackathon 2026, com foco em resiliência e continuidade operacional na AWS. A arquitetura aborda entrega na borda com Amazon CloudFront e Origin Group, armazenamento multi-região com Amazon S3, mitigação de tráfego abusivo com AWS WAF, ingestão e processamento desacoplados via Amazon API Gateway, Amazon SQS (com DLQ) e AWS Lambda, além de persistência em Amazon DynamoDB com Point-in-Time Recovery (PITR). O trabalho também contempla estratégias de failover e Disaster Recovery, testes de resiliência e análise de RTO/RPO, diferenciando evidências obtidas em ambiente de validação de premissas para produção.
---

                               ┌─────────────────────┐
                               │      Usuários       │
                               │ Web / Mobile / API  │
                               └──────────┬──────────┘
                                          │
                                          ▼
                          ┌─────────────────────────────┐
                          │      Amazon CloudFront      │
                          │   CDN + Edge Locations      │
                          └──────────┬──────────────────┘
                                     │
                      ┌──────────────┴──────────────┐
                      │                             │
                      ▼                             ▼
            ┌─────────────────┐          ┌─────────────────┐
            │   Origin Primária│ Failover │ Origin Secundária│
            │   (Região A)     │─────────►│   (Região B)     │
            └────────┬─────────┘          └────────┬─────────┘
                     │                             │
                     ▼                             ▼
             ┌──────────────────────────────────────────┐
             │        Amazon S3 Multi-Region            │
             │ Replicação entre Regiões (CRR/SRR)       │
             └──────────────────────────────────────────┘

─────────────────────────────────────────────────────────────────

                   Camada de Proteção e Entrada

                     ┌────────────────────┐
                     │      AWS WAF       │
                     │ Rate Limit / ACL   │
                     └─────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Amazon API Gateway  │
                    └─────────┬───────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │     Amazon SQS      │
                    │  Fila Principal     │
                    └─────────┬───────────┘
                              │
                    ┌─────────▼─────────┐
                    │    AWS Lambda     │
                    │ Processamento     │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │ Amazon DynamoDB     │
                    │    PITR Ativado     │
                    └─────────────────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │ Backup / Restore │
                     │ Point in Time    │
                     └──────────────────┘

─────────────────────────────────────────────────────────────────

                     Tratamento de Falhas

                    ┌──────────────────────┐
                    │      AWS Lambda      │
                    │ Processamento Falhou │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      SQS DLQ         │
                    │ Dead Letter Queue    │
                    └──────────────────────┘

     Fluxo Operacional Completo
1. Consumo de Conteúdo Estático
Usuário
   │
   ▼
CloudFront
   │
   ├─ Cache Hit
   │      ▼
   │   Entrega imediata
   │
   └─ Cache Miss
          ▼
  Origin Group
     │
     ├─ S3 Região Primária
     │
     └─ Falha
            ▼
       S3 Região Secundária

Objetivo
Baixa latência global.
Alta disponibilidade.
Failover automático entre regiões.

2. Ingestão e Processamento Assíncrono
   Cliente
   │
   ▼
AWS WAF
   │
   ▼
API Gateway
   │
   ▼
SQS
   │
   ▼
Lambda
   │
   ▼
DynamoDB

   Objetivo
Absorver picos de requisições.
Desacoplar produtores e consumidores.
Evitar indisponibilidade em períodos de alta demanda.

3. Fluxo de Recuperação de Falha
Mensagem na SQS
      │
      ▼
    Lambda
      │
   Erro?
      │
 ┌────┴────┐
 │   Não   │
 ▼         │
Sucesso    │
            │
            ▼
      Nova Tentativa
            │
       Limite Atingido
            │
            ▼
          DLQ
Objetivo
Garantir rastreabilidade.
Evitar perda de mensagens.
Possibilitar reprocessamento controlado.
4. Disaster Recovery
Indisponibilidade Região A
            │
            ▼
      CloudFront
            │
            ▼
       Origin Group
            │
            ▼
     Região B Assume
 
            +
 
DynamoDB PITR
            │
            ▼

 Recuperação para
 ponto específico
 no tempo
Objetivo
Minimizar impacto operacional.
Recuperação rápida de serviços.
Preservação de dados críticos.
Visão de Resiliência por Serviço
Serviço	Função de Resiliência
CloudFront	Distribuição global e cache
Origin Group	Failover automático
S3 Multi-Region	Alta durabilidade e disponibilidade
AWS WAF	Proteção contra tráfego abusivo
API Gateway	Entrada segura e escalável
SQS	Desacoplamento de carga
DLQ	Tratamento de falhas
Lambda	Processamento serverless resiliente
DynamoDB	Persistência altamente disponível
PITR	Recuperação pontual dos dados
               
Fluxo executivo
Usuário
   ↓
CloudFront
   ↓
Origin Group
   ↓
S3 Multi-Region

OU

Usuário
   ↓
WAF
   ↓
API Gateway
   ↓
SQS
   ↓
Lambda
   ↓
DynamoDB (PITR)

Falhas
   ↓
DLQ

Desastres
   ↓
Failover Regional
   ↓
Recuperação dos Dados



## 📌 Visão Geral

Em campanhas promocionais e eventos de alta demanda, aplicações web ficam expostas a picos repentinos de acesso, tráfego abusivo e falhas regionais. Este projeto implementa uma arquitetura desacoplada e resiliente na AWS para manter a vitrine estática disponível e garantir a captação assíncrona de leads mesmo sob estresse ou indisponibilidade parcial.

**Principais conceitos trabalhados:**
- **Amazon CloudFront + Origin Group** para distribuição global e *failover* automático de origem
- **Amazon S3 em estratégia Multi-Region** (`sa-east-1` primário e `us-east-1` DR) com bloqueio de acesso público e OAC
- **AWS WAFv2** para mitigação de tráfego malicioso e *rate limiting* na borda
- **Amazon API Gateway + Amazon SQS (com DLQ) + AWS Lambda** para ingestão e processamento assíncrono desacoplado
- **Amazon DynamoDB** (*on-demand* com *Point-in-Time Recovery* — PITR) para persistência resiliente
- **Estratégias de Failover, Disaster Recovery, FinOps e IaC (Terraform)**
- **Testes de resiliência e análise de RTO/RPO** baseados em evidências reais de validação

- Transparência Técnica: Infraestrutura Ativa vs. RoadmapPara manter rigor de engenharia entre o código auditado no repositório e a visão de evolução do produto, os componentes estão claramente delimitados:CamadaImplementado no Terraform AtivoIsolado em terraform/disabled/ ou Evolução FuturaBorda & EntregaCloudFront com Origin Group (failover automático em HTTP 5xx), OAC estrito, AWS WAFv2 (regras gerenciadas + rate-based limiting).Roteamento DNS multirregional avançado via Amazon Route 53 com health checks customizados.ArmazenamentoBuckets S3 privados (Public Access Block, versionamento, criptografia SSE) em sa-east-1 (Primário) e us-east-1 (DR).Replicação automatizada cross-region nativa (S3 CRR) via IAM replication role.Ingestão & ComputeAPI Gateway HTTP API + Lambdas Python 3.12 (Producer e Worker desacoplados).Orquestração de fluxos complexos via AWS Step Functions para enriquecimento de CRM.Mensageria & DadosAmazon SQS Standard com Dead-Letter Queue (DLQ) e Amazon DynamoDB On-Demand com Point-in-Time Recovery (PITR).DynamoDB Global Tables para replicação ativa-ativa multirregional de escrita.Segurança & FinOpsAmazon GuardDuty, IAM Least Privilege, CloudWatch Alarms + SNS, Cost Anomaly Detection e tagging padronizado.AWS Budgets (limite de referência de US$ 10) e experimentos automatizados via AWS FIS (isolados em terraform/disabled/).

---

## 🧭 Como Penso Arquitetura

Antes de escolher qualquer serviço gerenciado, o processo de análise busca responder às decisões técnicas na seguinte ordem:

```text
Requisito de negócio
        ↓
Risco / ameaça / ponto de falha
        ↓
Requisitos não funcionais (disponibilidade, latência, RPO/RTO)
        ↓
Arquitetura e trade-offs
        ↓
Segurança + Resiliência + Observabilidade
        ↓
Custo e operação (FinOps)
        ↓
Implementação / IaC (Terraform)
        ↓
Teste e evidência

Aplicação desse raciocínio neste projeto
Negócio & Risco: Evitar perda de leads e indisponibilidade da página durante campanhas de pico ou falhas de origem.

Trade-off de Persistência: Optou-se por ingestão assíncrona via fila (SQS + DLQ) para absorver rajadas sem derrubar o backend, aceitando consistência eventual no processamento em troca de alta disponibilidade na recepção.

Trade-off de DR e Custo: Utilizou-se Origin Group no CloudFront com buckets S3 em sa-east-1 e us-east-1 e capacidade on-demand no DynamoDB para equilibrar resiliência e custo variável em cenário de campanha.

🏗️ Arquitetura e Fluxo da Aplicação
1. Fluxo de Entrega Web (Vitrine / Landing Page)
O usuário acessa a aplicação via Amazon CloudFront.

O AWS WAFv2 filtra requisições abusivas e aplica rate limiting antes de atingir a origem.

O CloudFront consulta o Origin Group:

Origem Primária: Bucket Amazon S3 em sa-east-1 (protegido via Origin Access Control — OAC).

Origem Secundária (DR): Bucket Amazon S3 em us-east-1, acionado automaticamente em respostas de erro configuradas (500, 502, 503, 504).

2. Fluxo Assíncrono de Captação de Leads
O formulário envia a requisição POST para o Amazon API Gateway.

Uma AWS Lambda (Python 3.12) valida o payload e publica a mensagem na fila Amazon SQS.

Falhas persistentes de processamento são isoladas em uma Dead-Letter Queue (DLQ) para reprocessamento seguro sem perda de dados.

Uma segunda AWS Lambda (Worker) consome a fila em lotes e grava os registros no Amazon DynamoDB (on-demand com PITR habilitado).

🔐 Segurança, Governança e FinOps
Controles de Segurança Aplicados
Proteção de Borda: AWS WAFv2 com regras gerenciadas e controle de taxa (rate limit).

Acesso Restrito ao Storage: Buckets S3 privados com acesso exclusivo via CloudFront OAC (Block Public Access ativo).

Princípio do Menor Privilégio: Políticas IAM restritas por função (publicação na fila, consumo da fila e escrita na tabela).

Proteção de Dados: Criptografia em trânsito (HTTPS/TLS) e em repouso, além de PITR no DynamoDB.

Escopo Implementado vs. Evoluções Futuras
Para manter total transparência técnica entre o ambiente validado no hackathon e uma evolução para produção:

Ativo no stack principal: CloudFront com Origin Group, S3 Multi-Region, WAFv2, API Gateway, Lambda (Python 3.12), SQS + DLQ, DynamoDB (on-demand + PITR), tags de governança (Team, Project, Event) e detecção de anomalias de custo.

Em terraform/disabled/ (referência / próximos passos): Recursos como AWS Budgets (alerta de referência de US$ 10) e experimentos de injeção de falhas (AWS Fault Injection Service — FIS), mantidos desabilitados no stack padrão de demonstração.

Premissas de Custo e Métricas: Custos observados referem-se à janela de testes; projeções de campanha são indicativas conforme volume de tráfego e transferência. Da mesma forma, o RTO < 60 s reflete o comportamento medido durante a simulação controlada de failover (não constituindo SLA contratual).

# Inicializar provedores e módulos
terraform init

# Validar plano de execução
terraform plan

# Provisionar infraestrutura
terraform apply

# Destruir recursos após testes (evitar custos residuais)
terraform destroy
,
📊 Matriz de Pilares, Critérios do Júri & ConformidadeA arquitetura superou o mínimo de 2 pilares exigidos pelo edital, cobrindo 4 pilares centrais de engenharia e 3 frentes complementares de governança e operação:Dimensão / CritérioPesoImplementação na ArquiteturaConformidade & EvidênciaStatusResiliência Comprovada40%CloudFront Origin Group (sa-east-1 → us-east-1), ingestão assíncrona via SQS + DLQ e DynamoDB On-Demand com PITR.RTO < 60 s medido em Game Day; RPO ≈ 0 para leads enfileirados; AWS Well-Architected (Reliability).✅ AtivoPostura de Segurança25%AWS WAFv2 na borda, bloqueio de acesso direto aos buckets via OAC, IAM Least Privilege, GuardDuty e TLS/SSE.Zero exposição pública de origins; sanitização de .tfstate e segredos no Git; NIST CSF e LGPD.✅ AtivoReprodutibilidade & FinOps20%IaC 100% declarativo em Terraform, modelo serverless pay-per-use, Cost Anomaly Detection e tags (Team, Project, Event).Modelagem FinOps para 1M, 10M e 50M visitas/mês; AWS Well-Architected (Cost Optimization).✅ AtivoPerformance & Experiência15%Cache global nas edge locations do CloudFront (HTTP/2 e HTTP/3, compressão Brotli/Gzip) e API HTTP de baixa latência.Resposta rápida sob picos sazonais sem degradação da jornada; AWS Well-Architected (Performance).✅ AtivoObservabilidade & SREContínuoLogs estruturados, métricas e alarmes no Amazon CloudWatch integrados a notificações no Amazon SNS.Runbooks de resposta a incidentes e validação prática em Game Day.✅ Ativo


Nota sobre Métricas: O tempo de recuperação RTO < 60 segundos representa uma evidência empírica medida em simulação controlada durante o Game Day, decorrente do chaveamento automático do CloudFront Origin Group diante de falha induzida na origem primária — não devendo ser interpretado como SLA contratual absoluto.  🔍 Transparência Técnica: Infraestrutura Ativa vs. RoadmapPara manter rigor de engenharia entre o código auditado no repositório e a visão de evolução do produto, os componentes estão claramente delimitados:CamadaImplementado no Terraform AtivoIsolado em terraform/disabled/ ou Evolução FuturaBorda & EntregaCloudFront com Origin Group (failover automático em HTTP 5xx), OAC estrito, AWS WAFv2 (regras gerenciadas + rate-based limiting).Roteamento DNS multirregional avançado via Amazon Route 53 com health checks customizados.ArmazenamentoBuckets S3 privados (Public Access Block, versionamento, criptografia SSE) em sa-east-1 (Primário) e us-east-1 (DR).Replicação automatizada cross-region nativa (S3 CRR) via IAM replication role.Ingestão & ComputeAPI Gateway HTTP API + Lambdas Python 3.12 (Producer e Worker desacoplados).Orquestração de fluxos complexos via AWS Step Functions para enriquecimento de CRM.Mensageria & DadosAmazon SQS Standard com Dead-Letter Queue (DLQ) e Amazon DynamoDB On-Demand com Point-in-Time Recovery (PITR).DynamoDB Global Tables para replicação ativa-ativa multirregional de escrita.Segurança & FinOpsAmazon GuardDuty, IAM Least Privilege, CloudWatch Alarms + SNS, Cost Anomaly Detection e tagging padronizado.AWS Budgets (limite de referência de US$ 10) e experimentos automatizados via AWS FIS (isolados em terraform/disabled/).  e 📊 Matriz de Pilares, Critérios do Júri & ConformidadeA arquitetura superou o mínimo de 2 pilares exigidos pelo edital, cobrindo 4 pilares centrais de engenharia e 3 frentes complementares de governança e operação:Dimensão / CritérioPesoImplementação na ArquiteturaConformidade & EvidênciaStatusResiliência Comprovada40%CloudFront Origin Group (sa-east-1 → us-east-1), ingestão assíncrona via SQS + DLQ e DynamoDB On-Demand com PITR.RTO < 60 s medido em Game Day; RPO ≈ 0 para leads enfileirados; AWS Well-Architected (Reliability).✅ AtivoPostura de Segurança25%AWS WAFv2 na borda, bloqueio de acesso direto aos buckets via OAC, IAM Least Privilege, GuardDuty e TLS/SSE.Zero exposição pública de origins; sanitização de .tfstate e segredos no Git; NIST CSF e LGPD.✅ AtivoReprodutibilidade & FinOps20%IaC 100% declarativo em Terraform, modelo serverless pay-per-use, Cost Anomaly Detection e tags (Team, Project, Event).Modelagem FinOps para 1M, 10M e 50M visitas/mês; AWS Well-Architected (Cost Optimization).✅ AtivoPerformance & Experiência15%Cache global nas edge locations do CloudFront (HTTP/2 e HTTP/3, compressão Brotli/Gzip) e API HTTP de baixa latência.Resposta rápida sob picos sazonais sem degradação da jornada; AWS Well-Architected (Performance).✅ AtivoObservabilidade & SREContínuoLogs estruturados, métricas e alarmes no Amazon CloudWatch integrados a notificações no Amazon SNS.Runbooks de resposta a incidentes e validação prática em Game Day.✅ Ativo

✅ Checklist de Engenharia & Conformidade
[x] Segurança de Borda: AWS WAFv2 ativo com proteção contra injeção, bots e controle de taxa por IP.

[x] Isolamento de Storage: Buckets S3 com Block Public Access ativado e leitura restrita exclusivamente ao CloudFront via OAC.

[x] Continuidade de Negócio: Origin Group configurado para failover automático entre sa-east-1 e us-east-1.

[x] Resiliência de Dados: Fila SQS acoplada a DLQ (retenção de 14 dias) e DynamoDB com PITR habilitado.

[x] Governança & FinOps: Tags obrigatórias aplicadas em todos os recursos e detecção de anomalias de custo ativa.

[x] Higiene de Repositório: Histórico Git auditado e livre de credenciais, chaves de API ou arquivos .tfstate.

📁 Estrutura do Repositório
Plaintext
wizard-resilience-aws/
├── docs/                  # Diagramas arquiteturais (.drawio/.png), dossiê técnico e runbooks de Game Day
├── src/
│   ├── frontend/          # Landing page estática otimizada para entrega em edge
│   └── lambdas/           # Funções Python 3.12 (producer e worker de processamento de leads)
├── terraform/
│   ├── main.tf            # Recursos ativos (CloudFront, WAFv2, S3, API GW, Lambda, SQS, DynamoDB, GuardDuty)
│   ├── variables.tf       # Parametrização de regiões, ambientes e tags corporativas
│   ├── outputs.tf         # Endpoints e identificadores de distribuição
│   └── disabled/          # Módulos de evolução futura (AWS Budgets e AWS FIS)
└── README.md              # Documentação principal do projeto
🚀 Como Reproduzir a Infraestrutura
Pré-requisitos
Terraform >= 1.6.0

AWS CLI configurado com credenciais e permissões adequadas nas regiões sa-east-1 e us-east-1

Passo a Passo
Bash
# 1. Clone o repositório
git clone [https://github.com/uvsanto/wizard-resilience-aws.git](https://github.com/uvsanto/wizard-resilience-aws.git)
cd wizard-resilience-aws/terraform

# 2. Inicialize os providers e módulos
terraform init

# 3. Valide o plano de execução
terraform plan -out=tfplan

# 4. Aplique a infraestrutura
terraform apply tfplan
⚠️ Limpeza de Recursos: Após os testes de laboratório, execute terraform destroy para remover todos os recursos provisionados e evitar cobranças recorrentes.

👥 Equipe & Reconhecimentos
Grupo CODEX — Equipe vencedora da Trilha 2 (Resiliência & Segurança) no Wizard Cloud Hackathon 2026.

Vagner Tomaz dos Santos — Coordenação de QA, liderança da documentação técnica, auditoria do código Terraform e facilitação das simulações de banca e Game Day.

Apoio Institucional: Escola da Nuvem, Amazon Web Services (AWS) e Wizard by Pearson.

wizard-resilience-aws/
├── docs/                  # Diagramas arquiteturais (.drawio/.png), dossiê técnico e runbooks de Game Day
├── src/
│   ├── frontend/          # Landing page estática otimizada para entrega em edge
│   └── lambdas/           # Funções Python 3.12 (producer e worker de processamento de leads)
├── terraform/
│   ├── main.tf            # Recursos ativos (CloudFront, WAFv2, S3, API GW, Lambda, SQS, DynamoDB, GuardDuty)
│   ├── variables.tf       # Parametrização de regiões, ambientes e tags corporativas
│   ├── outputs.tf         # Endpoints e identificadores de distribuição
│   └── disabled/          # Módulos de evolução futura (AWS Budgets e AWS FIS)
└── README.md              # Documentação principal do projeto

🚀 Como Reproduzir a Infraestrutura
Pré-requisitos
Terraform >= 1.6.0

AWS CLI configurado com credenciais e permissões adequadas nas regiões sa-east-1 e us-east-1

Passo a Passo
Bash
# 1. Clone o repositório
git clone [https://github.com/uvsanto/wizard-resilience-aws.git](https://github.com/uvsanto/wizard-resilience-aws.git)
cd wizard-resilience-aws/terraform

# 2. Inicialize os providers e módulos
terraform init

# 3. Valide o plano de execução
terraform plan -out=tfplan


# 4. Aplique a infraestrutura
terraform apply tfplan

# 🛡️ Wizard Resilience AWS — Arquitetura Resiliente & Disaster Recovery

> Projeto desenvolvido em equipe (**Grupo CODEX**) para o **Wizard Cloud Hackathon 2026** (Trilha 2: Resiliência & Segurança), com foco em continuidade operacional, absorção de picos de tráfego e recuperação de desastres na AWS.

Projeto desenvolvido em equipe para o Wizard Cloud Hackathon 2026, com foco em resiliência e continuidade operacional na AWS. A arquitetura aborda entrega na borda com Amazon CloudFront e Origin Group, armazenamento multi-região com Amazon S3, mitigação de tráfego abusivo com AWS WAF, ingestão e processamento desacoplados via Amazon API Gateway, Amazon SQS (com DLQ) e AWS Lambda, além de persistência em Amazon DynamoDB com Point-in-Time Recovery (PITR). O trabalho também contempla estratégias de failover e Disaster Recovery, testes de resiliência e análise de RTO/RPO, diferenciando evidências obtidas em ambiente de validação de premissas para produção.
---

## 📌 Visão Geral

Em campanhas promocionais e eventos de alta demanda, aplicações web ficam expostas a picos repentinos de acesso, tráfego abusivo e falhas regionais. Este projeto implementa uma arquitetura desacoplada e resiliente na AWS para manter a vitrine estática disponível e garantir a captação assíncrona de leads mesmo sob estresse ou indisponibilidade parcial.

**Principais conceitos trabalhados:**
- **Amazon CloudFront + Origin Group** para distribuição global e *failover* automático de origem
- **Amazon S3 em estratégia Multi-Region** (`sa-east-1` primário e `us-east-1` DR) com bloqueio de acesso público e OAC
- **AWS WAFv2** para mitigação de tráfego malicioso e *rate limiting* na borda
- **Amazon API Gateway + Amazon SQS (com DLQ) + AWS Lambda** para ingestão e processamento assíncrono desacoplado
- **Amazon DynamoDB** (*on-demand* com *Point-in-Time Recovery* — PITR) para persistência resiliente
- **Estratégias de Failover, Disaster Recovery, FinOps e IaC (Terraform)**
- **Testes de resiliência e análise de RTO/RPO** baseados em evidências reais de validação

- Transparência Técnica: Infraestrutura Ativa vs. RoadmapPara manter rigor de engenharia entre o código auditado no repositório e a visão de evolução do produto, os componentes estão claramente delimitados:CamadaImplementado no Terraform AtivoIsolado em terraform/disabled/ ou Evolução FuturaBorda & EntregaCloudFront com Origin Group (failover automático em HTTP 5xx), OAC estrito, AWS WAFv2 (regras gerenciadas + rate-based limiting).Roteamento DNS multirregional avançado via Amazon Route 53 com health checks customizados.ArmazenamentoBuckets S3 privados (Public Access Block, versionamento, criptografia SSE) em sa-east-1 (Primário) e us-east-1 (DR).Replicação automatizada cross-region nativa (S3 CRR) via IAM replication role.Ingestão & ComputeAPI Gateway HTTP API + Lambdas Python 3.12 (Producer e Worker desacoplados).Orquestração de fluxos complexos via AWS Step Functions para enriquecimento de CRM.Mensageria & DadosAmazon SQS Standard com Dead-Letter Queue (DLQ) e Amazon DynamoDB On-Demand com Point-in-Time Recovery (PITR).DynamoDB Global Tables para replicação ativa-ativa multirregional de escrita.Segurança & FinOpsAmazon GuardDuty, IAM Least Privilege, CloudWatch Alarms + SNS, Cost Anomaly Detection e tagging padronizado.AWS Budgets (limite de referência de US$ 10) e experimentos automatizados via AWS FIS (isolados em terraform/disabled/).

---
RTO (Recovery Time Objective): tempo máximo esperado para restabelecimento do serviço após um incidente.

RPO (Recovery Point Objective): quantidade máxima aceitável de dados que podem ser perdidos.

Na solução proposta:

Front-end distribuído por CloudFront com failover via Origin Group apresenta RTO inferior a 5 minutos e RPO próximo de zero, devido à replicação do conteúdo no Amazon S3.
Camada de processamento desacoplada por API Gateway, SQS e Lambda reduz impactos operacionais e facilita recuperação.
Persistência em DynamoDB com PITR permite recuperação granular dos dados, visando RTO inferior a 15 minutos e RPO limitado ao último ponto recuperável disponível.
Os valores devem ser tratados como objetivos e evidências obtidas em ambiente de validação, não como garantias de produção, respeitando as premissas do desafio.


## 🧭 Como a  Arquitetura foi pensada

Antes de escolher qualquer serviço gerenciado, o processo de análise busca responder às decisões técnicas na seguinte ordem:

```text
Requisito de negócio
        ↓
Risco / ameaça / ponto de falha
        ↓
Requisitos não funcionais (disponibilidade, latência, RPO/RTO)
        ↓
Arquitetura e trade-offs
        ↓
Segurança + Resiliência + Observabilidade
        ↓
Custo e operação (FinOps)
        ↓
Implementação / IaC (Terraform)
        ↓
Teste e evidência

Aplicação desse raciocínio neste projeto
Negócio & Risco: Evitar perda de leads e indisponibilidade da página durante campanhas de pico ou falhas de origem.

Trade-off de Persistência: Optou-se por ingestão assíncrona via fila (SQS + DLQ) para absorver rajadas sem derrubar o backend, aceitando consistência eventual no processamento em troca de alta disponibilidade na recepção.

Trade-off de DR e Custo: Utilizou-se Origin Group no CloudFront com buckets S3 em sa-east-1 e us-east-1 e capacidade on-demand no DynamoDB para equilibrar resiliência e custo variável em cenário de campanha.

🏗️ Arquitetura e Fluxo da Aplicação
1. Fluxo de Entrega Web (Vitrine / Landing Page)
O usuário acessa a aplicação via Amazon CloudFront.

O AWS WAFv2 filtra requisições abusivas e aplica rate limiting antes de atingir a origem.

O CloudFront consulta o Origin Group:

Origem Primária: Bucket Amazon S3 em sa-east-1 (protegido via Origin Access Control — OAC).

Origem Secundária (DR): Bucket Amazon S3 em us-east-1, acionado automaticamente em respostas de erro configuradas (500, 502, 503, 504).

2. Fluxo Assíncrono de Captação de Leads
O formulário envia a requisição POST para o Amazon API Gateway.

Uma AWS Lambda (Python 3.12) valida o payload e publica a mensagem na fila Amazon SQS.

Falhas persistentes de processamento são isoladas em uma Dead-Letter Queue (DLQ) para reprocessamento seguro sem perda de dados.

Uma segunda AWS Lambda (Worker) consome a fila em lotes e grava os registros no Amazon DynamoDB (on-demand com PITR habilitado).

🔐 Segurança, Governança e FinOps
Controles de Segurança Aplicados
Proteção de Borda: AWS WAFv2 com regras gerenciadas e controle de taxa (rate limit).

Acesso Restrito ao Storage: Buckets S3 privados com acesso exclusivo via CloudFront OAC (Block Public Access ativo).

Princípio do Menor Privilégio: Políticas IAM restritas por função (publicação na fila, consumo da fila e escrita na tabela).

Proteção de Dados: Criptografia em trânsito (HTTPS/TLS) e em repouso, além de PITR no DynamoDB.

Escopo Implementado vs. Evoluções Futuras
Para manter total transparência técnica entre o ambiente validado no hackathon e uma evolução para produção:

Ativo no stack principal: CloudFront com Origin Group, S3 Multi-Region, WAFv2, API Gateway, Lambda (Python 3.12), SQS + DLQ, DynamoDB (on-demand + PITR), tags de governança (Team, Project, Event) e detecção de anomalias de custo.

Em terraform/disabled/ (referência / próximos passos): Recursos como AWS Budgets (alerta de referência de US$ 10) e experimentos de injeção de falhas (AWS Fault Injection Service — FIS), mantidos desabilitados no stack padrão de demonstração.

Premissas de Custo e Métricas: Custos observados referem-se à janela de testes; projeções de campanha são indicativas conforme volume de tráfego e transferência. Da mesma forma, o RTO < 60 s reflete o comportamento medido durante a simulação controlada de failover (não constituindo SLA contratual).

# Inicializar provedores e módulos
terraform init

# Validar plano de execução
terraform plan

# Provisionar infraestrutura
terraform apply

# Destruir recursos após testes (evitar custos residuais)
terraform destroy
,
📊 Matriz de Pilares, Critérios do Júri & ConformidadeA arquitetura superou o mínimo de 2 pilares exigidos pelo edital, cobrindo 4 pilares centrais de engenharia e 3 frentes complementares de governança e operação:Dimensão / CritérioPesoImplementação na ArquiteturaConformidade & EvidênciaStatusResiliência Comprovada40%CloudFront Origin Group (sa-east-1 → us-east-1), ingestão assíncrona via SQS + DLQ e DynamoDB On-Demand com PITR.RTO < 60 s medido em Game Day; RPO ≈ 0 para leads enfileirados; AWS Well-Architected (Reliability).✅ AtivoPostura de Segurança25%AWS WAFv2 na borda, bloqueio de acesso direto aos buckets via OAC, IAM Least Privilege, GuardDuty e TLS/SSE.Zero exposição pública de origins; sanitização de .tfstate e segredos no Git; NIST CSF e LGPD.✅ AtivoReprodutibilidade & FinOps20%IaC 100% declarativo em Terraform, modelo serverless pay-per-use, Cost Anomaly Detection e tags (Team, Project, Event).Modelagem FinOps para 1M, 10M e 50M visitas/mês; AWS Well-Architected (Cost Optimization).✅ AtivoPerformance & Experiência15%Cache global nas edge locations do CloudFront (HTTP/2 e HTTP/3, compressão Brotli/Gzip) e API HTTP de baixa latência.Resposta rápida sob picos sazonais sem degradação da jornada; AWS Well-Architected (Performance).✅ AtivoObservabilidade & SREContínuoLogs estruturados, métricas e alarmes no Amazon CloudWatch integrados a notificações no Amazon SNS.Runbooks de resposta a incidentes e validação prática em Game Day.✅ Ativo


Nota sobre Métricas: O tempo de recuperação RTO < 60 segundos representa uma evidência empírica medida em simulação controlada durante o Game Day, decorrente do chaveamento automático do CloudFront Origin Group diante de falha induzida na origem primária — não devendo ser interpretado como SLA contratual absoluto.  🔍 Transparência Técnica: Infraestrutura Ativa vs. RoadmapPara manter rigor de engenharia entre o código auditado no repositório e a visão de evolução do produto, os componentes estão claramente delimitados:CamadaImplementado no Terraform AtivoIsolado em terraform/disabled/ ou Evolução FuturaBorda & EntregaCloudFront com Origin Group (failover automático em HTTP 5xx), OAC estrito, AWS WAFv2 (regras gerenciadas + rate-based limiting).Roteamento DNS multirregional avançado via Amazon Route 53 com health checks customizados.ArmazenamentoBuckets S3 privados (Public Access Block, versionamento, criptografia SSE) em sa-east-1 (Primário) e us-east-1 (DR).Replicação automatizada cross-region nativa (S3 CRR) via IAM replication role.Ingestão & ComputeAPI Gateway HTTP API + Lambdas Python 3.12 (Producer e Worker desacoplados).Orquestração de fluxos complexos via AWS Step Functions para enriquecimento de CRM.Mensageria & DadosAmazon SQS Standard com Dead-Letter Queue (DLQ) e Amazon DynamoDB On-Demand com Point-in-Time Recovery (PITR).DynamoDB Global Tables para replicação ativa-ativa multirregional de escrita.Segurança & FinOpsAmazon GuardDuty, IAM Least Privilege, CloudWatch Alarms + SNS, Cost Anomaly Detection e tagging padronizado.AWS Budgets (limite de referência de US$ 10) e experimentos automatizados via AWS FIS (isolados em terraform/disabled/).  e 📊 Matriz de Pilares, Critérios do Júri & ConformidadeA arquitetura superou o mínimo de 2 pilares exigidos pelo edital, cobrindo 4 pilares centrais de engenharia e 3 frentes complementares de governança e operação:Dimensão / CritérioPesoImplementação na ArquiteturaConformidade & EvidênciaStatusResiliência Comprovada40%CloudFront Origin Group (sa-east-1 → us-east-1), ingestão assíncrona via SQS + DLQ e DynamoDB On-Demand com PITR.RTO < 60 s medido em Game Day; RPO ≈ 0 para leads enfileirados; AWS Well-Architected (Reliability).✅ AtivoPostura de Segurança25%AWS WAFv2 na borda, bloqueio de acesso direto aos buckets via OAC, IAM Least Privilege, GuardDuty e TLS/SSE.Zero exposição pública de origins; sanitização de .tfstate e segredos no Git; NIST CSF e LGPD.✅ AtivoReprodutibilidade & FinOps20%IaC 100% declarativo em Terraform, modelo serverless pay-per-use, Cost Anomaly Detection e tags (Team, Project, Event).Modelagem FinOps para 1M, 10M e 50M visitas/mês; AWS Well-Architected (Cost Optimization).✅ AtivoPerformance & Experiência15%Cache global nas edge locations do CloudFront (HTTP/2 e HTTP/3, compressão Brotli/Gzip) e API HTTP de baixa latência.Resposta rápida sob picos sazonais sem degradação da jornada; AWS Well-Architected (Performance).✅ AtivoObservabilidade & SREContínuoLogs estruturados, métricas e alarmes no Amazon CloudWatch integrados a notificações no Amazon SNS.Runbooks de resposta a incidentes e validação prática em Game Day.✅ Ativo

✅ Checklist de Engenharia & Conformidade
[x] Segurança de Borda: AWS WAFv2 ativo com proteção contra injeção, bots e controle de taxa por IP.

[x] Isolamento de Storage: Buckets S3 com Block Public Access ativado e leitura restrita exclusivamente ao CloudFront via OAC.

[x] Continuidade de Negócio: Origin Group configurado para failover automático entre sa-east-1 e us-east-1.

[x] Resiliência de Dados: Fila SQS acoplada a DLQ (retenção de 14 dias) e DynamoDB com PITR habilitado.

[x] Governança & FinOps: Tags obrigatórias aplicadas em todos os recursos e detecção de anomalias de custo ativa.

[x] Higiene de Repositório: Histórico Git auditado e livre de credenciais, chaves de API ou arquivos .tfstate.

📁 Estrutura do Repositório
Plaintext
wizard-resilience-aws/
├── docs/                  # Diagramas arquiteturais (.drawio/.png), dossiê técnico e runbooks de Game Day
├── src/
│   ├── frontend/          # Landing page estática otimizada para entrega em edge
│   └── lambdas/           # Funções Python 3.12 (producer e worker de processamento de leads)
├── terraform/
│   ├── main.tf            # Recursos ativos (CloudFront, WAFv2, S3, API GW, Lambda, SQS, DynamoDB, GuardDuty)
│   ├── variables.tf       # Parametrização de regiões, ambientes e tags corporativas
│   ├── outputs.tf         # Endpoints e identificadores de distribuição
│   └── disabled/          # Módulos de evolução futura (AWS Budgets e AWS FIS)
└── README.md              # Documentação principal do projeto
🚀 Como Reproduzir a Infraestrutura
Pré-requisitos
Terraform >= 1.6.0

AWS CLI configurado com credenciais e permissões adequadas nas regiões sa-east-1 e us-east-1

Passo a Passo
Bash
# 1. Clone o repositório
git clone [https://github.com/uvsanto/wizard-resilience-aws.git](https://github.com/uvsanto/wizard-resilience-aws.git)
cd wizard-resilience-aws/terraform

# 2. Inicialize os providers e módulos
terraform init

# 3. Valide o plano de execução
terraform plan -out=tfplan

# 4. Aplique a infraestrutura
terraform apply tfplan
⚠️ Limpeza de Recursos: Após os testes de laboratório, execute terraform destroy para remover todos os recursos provisionados e evitar cobranças recorrentes.

👥 Equipe & Reconhecimentos
Grupo CODEX — Equipe vencedora da Trilha 2 (Resiliência & Segurança) no Wizard Cloud Hackathon 2026.

Vagner Tomaz dos Santos — Coordenação de QA, liderança da documentação técnica, auditoria do código Terraform e facilitação das simulações de banca e Game Day.

Apoio Institucional: Escola da Nuvem, Amazon Web Services (AWS) e Wizard by Pearson.

wizard-resilience-aws/
├── docs/                  # Diagramas arquiteturais (.drawio/.png), dossiê técnico e runbooks de Game Day
├── src/
│   ├── frontend/          # Landing page estática otimizada para entrega em edge
│   └── lambdas/           # Funções Python 3.12 (producer e worker de processamento de leads)
├── terraform/
│   ├── main.tf            # Recursos ativos (CloudFront, WAFv2, S3, API GW, Lambda, SQS, DynamoDB, GuardDuty)
│   ├── variables.tf       # Parametrização de regiões, ambientes e tags corporativas
│   ├── outputs.tf         # Endpoints e identificadores de distribuição
│   └── disabled/          # Módulos de evolução futura (AWS Budgets e AWS FIS)
└── README.md              # Documentação principal do projeto

🚀 Como Reproduzir a Infraestrutura
Pré-requisitos
Terraform >= 1.6.0

AWS CLI configurado com credenciais e permissões adequadas nas regiões sa-east-1 e us-east-1

Passo a Passo
Bash
# 1. Clone o repositório
git clone [https://github.com/uvsanto/wizard-resilience-aws.git](https://github.com/uvsanto/wizard-resilience-aws.git)
cd wizard-resilience-aws/terraform

# 2. Inicialize os providers e módulos
terraform init

# 3. Valide o plano de execução
terraform plan -out=tfplan

# 4. Aplique a infraestrutura
terraform apply tfplan


Conferência e higiene antes do commit
Antes de adicionar o README.md, garanta que não há arquivos de estado do Terraform (terraform.tfstate, terraform.tfstate.backup), planos locais (tfplan), segredos ou arquivos temporários soltos na árvore:

resiliência e continuidade operacional-validado em laboratório (PoC)

Nota:
Premissas de Produção

Os valores de RTO e RPO apresentados foram estimados a partir de testes em ambiente de validação de premissas (PoC). O atingimento desses objetivos em produção depende da implementação de práticas operacionais complementares, incluindo:

Monitoramento e observabilidade contínuos;
Testes recorrentes de failover e Disaster Recovery;
Automação operacional e runbooks atualizados;
Replicação efetivamente configurada entre regiões;
Controles de segurança e governança;
Capacidade adequada dos serviços para a carga produtiva.

Nota de Governança
Importante: Os resultados demonstrados representam evidências obtidas em ambiente controlado de validação técnica. Em ambiente produtivo, os indicadores de continuidade operacional devem ser formalmente medidos, monitorados e revisados periodicamente de acordo com os requisitos de negócio e acordos de nível de serviço (SLAs).

Controles de Segurança Detalhados para Explicar na Apresentação
Camada	Controle	Objetivo
Borda	AWS WAF	Bloqueio de bots, ataques web e rate limit
Borda	AWS Shield Standard	Mitigação automática contra DDoS
Acesso	IAM Least Privilege	Acesso mínimo necessário
Dados	AWS KMS	Criptografia em repouso
API	API Gateway Authorizer	Autenticação e autorização
Segredos	Secrets Manager	Armazenamento seguro de credenciais
Auditoria	CloudTrail	Rastreabilidade das ações
Conformidade	AWS Config	Detecção de desvios de configuração
Detecção	GuardDuty	Identificação de ameaças
Governança	Security Hub	Centralização de alertas de segurança
Monitoramento	CloudWatch Alarms	Resposta rápida a incidentes
S3	Block Public Access	Prevenção de exposição indevida
DynamoDB	PITR	Recuperação contra exclusões acidentais
SQS	DLQ	Preservação de mensagens com erro
Nota de Segurança para Produção

Premissas para ambiente produtivo

Criptografia habilitada em trânsito (TLS 1.2+) e em repouso (AWS KMS).
Políticas IAM baseadas no princípio de menor privilégio.
Buckets S3 com Block Public Access habilitado.
Logs de auditoria centralizados via CloudTrail e CloudWatch.
Monitoramento contínuo por GuardDuty e Security Hub.
Segredos e credenciais armazenados exclusivamente no Secrets Manager.
Testes recorrentes de recuperação de desastre, failover e restauração de backups.
Revisões periódicas de segurança, conformidade e resiliência operacional.

Controles de Rede
Segmentação
Subnets públicas apenas para componentes expostos.
Processamento executando em subnets privadas.
Ausência de acesso direto da Internet para workloads internos.
Security Groups

Permitem apenas fluxos necessários:

Origem	Destino	Porta
API Gateway	Lambda	HTTPS
Lambda	DynamoDB Endpoint	HTTPS
Lambda	SQS Endpoint	HTTPS
Lambda	Secrets Manager Endpoint	HTTPS
Network ACLs
Camada adicional de filtragem.
Bloqueio explícito de tráfego não autorizado.
Controle entre subnets.
VPC Endpoints

Evitam tráfego para internet pública ao acessar:

Amazon S3
DynamoDB
SQS
Secrets Manager
CloudWatch

Benefícios:

Menor superfície de ataque.
Menor dependência de NAT Gateway.
Menor latência.
Tráfego restrito à rede AWS.

Produção (Premissas de Rede)
✓ Multi-AZ habilitado
✓ Subnets privadas para workloads
✓ Security Groups restritivos
✓ Network ACLs aplicadas
✓ VPC Endpoints para serviços críticos
✓ Criptografia TLS 1.2+
✓ Logs de Fluxo (VPC Flow Logs)
✓ Monitoramento via GuardDuty
✓ Sem acesso SSH/RDP direto
✓ Bastion Host ou Session Manager (quando necessário)

Arquitetura Enterprise
AWS Organizations
 ├─ Security Account
 ├─ Shared Services Account
 ├─ Production Account
 └─ DR Account

Premissa de Produção

• S3 Gateway Endpoint (caso workloads estejam em VPC)
• DynamoDB Gateway Endpoint
• SQS Interface Endpoint
• Secrets Manager Interface Endpoint
• CloudWatch Logs Interface Endpoint
• Todos opcionais e utilizados apenas quando workloads
  executam em sub-redes privadas.

Alta Disponibilidade
Alta Disponibilidade (HA) → evitar indisponibilidade.
Disaster Recovery (DR) → recuperar após indisponibilidade.

Alta Disponibilidade (HA)

• CloudFront distribuído globalmente através de Edge Locations.
• Origin Group configurado com failover automático entre regiões.
• Amazon S3 projetado para alta durabilidade e disponibilidade.
• Amazon API Gateway operando de forma regional e gerenciada.
• Amazon SQS desacoplando produtores e consumidores.
• AWS Lambda escalando automaticamente para múltiplas execuções concorrentes.
• Amazon DynamoDB distribuído e altamente disponível na região.
• Eliminação de pontos únicos de falha (Single Point of Failure).

Alta Disponibilidade: A solução foi projetada para minimizar interrupções operacionais por meio de componentes gerenciados e distribuídos da AWS. O uso de CloudFront com Origin Group, replicação de conteúdo em múltiplas regiões, processamento desacoplado com SQS e computação serverless via Lambda reduz pontos únicos de falha e permite escalabilidade automática diante de variações de carga.

Disaster Recovery: Em cenários de falha regional ou perda de dados, mecanismos como replicação multi-região no Amazon S3, failover automático e recuperação do DynamoDB via Point-in-Time Recovery (PITR) suportam os objetivos definidos de RTO e RPO, validados em ambiente de testes.

Importante:

Alta Disponibilidade não substitui Disaster Recovery.

A arquitetura implementa ambos os conceitos:

HA:
• Tolerância a falhas
• Continuidade do serviço
• Escalabilidade automática

DR:
• Recuperação após desastre
• Recuperação de dados
• Failover regional
• Atendimento aos objetivos de RTO e RPO



Bash
# Verificar status e arquivos modificados/não rastreados
git status

# Conferir se há arquivos de estado ou plano local
git ls-files | grep -E "tfstate|tfplan|\.env"
Se você usou terraform plan -out=tfplan durante os testes, remova o arquivo local com rm -f tfplan e certifique-se de que .gitignore ignora *.tfstate*, .terraform/ e tfplan.

Bash
# Adicionar o README atualizado
git add README.md

# Fazer o commit com mensagem clara e descritiva
git commit -m "docs(readme): padrao final da arquitetura, dr e equipe codex"

# Enviar para o branch principal no GitHub
git push origin main






