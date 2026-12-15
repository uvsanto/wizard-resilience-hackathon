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


Nota sobre Métricas: O tempo de recuperação RTO < 60 segundos representa uma evidência empírica medida em simulação controlada durante o Game Day, decorrente do chaveamento automático do CloudFront Origin Group diante de falha induzida na origem primária — não devendo ser interpretado como SLA contratual absoluto.  🔍 Transparência Técnica: Infraestrutura Ativa vs. RoadmapPara manter rigor de engenharia entre o código auditado no repositório e a visão de evolução do produto, os componentes estão claramente delimitados:CamadaImplementado no Terraform AtivoIsolado em terraform/disabled/ ou Evolução FuturaBorda & EntregaCloudFront com Origin Group (failover automático em HTTP 5xx), OAC estrito, AWS WAFv2 (regras gerenciadas + rate-based limiting).Roteamento DNS multirregional avançado via Amazon Route 53 com health checks customizados.ArmazenamentoBuckets S3 privados (Public Access Block, versionamento, criptografia SSE) em sa-east-1 (Primário) e us-east-1 (DR).Replicação automatizada cross-region nativa (S3 CRR) via IAM replication role.Ingestão & ComputeAPI Gateway HTTP API + Lambdas Python 3.12 (Producer e Worker desacoplados).Orquestração de fluxos complexos via AWS Step Functions para enriquecimento de CRM.Mensageria & DadosAmazon SQS Standard com Dead-Letter Queue (DLQ) e Amazon DynamoDB On-Demand com Point-in-Time Recovery (PITR).DynamoDB Global Tables para replicação ativa-ativa multirregional de escrita.Segurança & FinOpsAmazon GuardDuty, IAM Least Privilege, CloudWatch Alarms + SNS, Cost Anomaly Detection e tagging padronizado.AWS Budgets (limite de referência de US$ 10) e experimentos automatizados via AWS FIS (isolados em terraform/disabled/).  e 📊 Matriz de Pilares, Critérios do Júri & ConformidadeA arquitetura superou o mínimo de 2 pilares exigidos pelo edital, cobrindo 4 pilares centrais de engenharia e 3 frentes complementares de governança e operação:Dimensão / CritérioPesoImplementação na ArquiteturaConformidade & EvidênciaStatusResiliência Comprovada40%CloudFront Origin Group (sa-east-1 → us-east-1), ingestão assíncrona via SQS + DLQ e DynamoDB On-Demand com PITR.RTO < 60 s medido em Game Day; RPO ≈ 0 para leads enfileirados; AWS Well-Architected (Reliability).✅ AtivoPostura de Segurança25%AWS WAFv2 na borda, bloqueio de acesso direto aos buckets via OAC, IAM Least Privilege, GuardDuty e TLS/SSE.Zero exposição pública de origins; sanitização de .tfstate e segredos no Git; NIST CSF e LGPD.✅ AtivoReprodutibilidade & FinOps20%IaC 100% declarativo em Terraform, modelo serverless pay-per-use, Cost Anomaly Detection e tags (Team, Project, Event).Modelagem FinOps para 1M, 10M e 50M visitas/mês; AWS Well-Architected (Cost Optimization).✅ AtivoPerformance & Experiência15%Cache global nas edge locations do CloudFront (HTTP/2 e HTTP/3, compressão Brotli/Gzip) e API HTTP de baixa latência.Resposta rápida sob picos sazonais sem degradação da jornada; AWS Well-Architected (Performance).✅ AtivoObservabilidade & SREContínuoLogs estruturados, métricas e alarmes no Amazon CloudWatch integrados a notificações no Amazon SNS.Runbooks de resposta a incidentes e validação prática em Game Day.✅ Ativ

