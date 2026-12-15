<div align="center">

# 🧙‍♂️ WIZARD RESILIENCE AWS

### Arquitetura Multi-Region · Segurança na Borda · Continuidade de Serviço

**Wizard Cloud Hackathon 2026 · Escola da Nuvem × AWS × Wizard (Pearson)**
**Time 02 — Codex · Trilha 2: Resiliência & Segurança**

### 🥇 1º lugar na Trilha 2 — Grande Final em 08/09/2026, Casa Pompéia (São Paulo)

![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![Python](https://img.shields.io/badge/Lambda-Python%203.12-3776AB?logo=python&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Resili%C3%AAncia%20%7C%20Seguran%C3%A7a%20%7C%20DR-success)
![License](https://img.shields.io/badge/License-MIT-green)

**Uma vitrine digital projetada para continuar disponível mesmo diante de falhas de infraestrutura e tráfego abusivo.**

![Arquitetura](architecture-light.png)

**[🇧🇷 Português](#-sobre-o-projeto) · [🇺🇸 English summary](#-english-summary)**

</div>

---

## 📌 Navegação

[Sobre](#-sobre-o-projeto) · [Desafio](#-contexto-do-desafio) · [Objetivos](#-objetivos-e-estratégia) · [Arquitetura](#️-visão-arquitetural) · [Pilares](#️-pilares-da-solução) · [Segurança](#-segurança) · [Resiliência e DR](#-resiliência-e-recuperação-de-desastres) · [Game Day](#-game-day-e-validações) · [Como rodar](#-como-rodar) · [IaC](#-infraestrutura-como-código) · [FinOps](#-finops-e-governança) · [Well-Architected](#-alinhamento-com-aws-well-architected) · [Observabilidade](#-observabilidade) · [Minha contribuição](#-minha-contribuição) · [Equipe](#-equipe) · [Estrutura](#️-estrutura-do-repositório) · [Limitações](#️-limitações-e-próximos-passos) · [Aprendizados](#-aprendizados) · [Referências](#-referências-técnicas)

---

## 🚀 Sobre o projeto

O **Wizard Resilience AWS** é a solução desenvolvida pela **Equipe Codex (Time 02)** no Wizard Cloud Hackathon 2026, promovido pela Escola da Nuvem em parceria com a AWS e a Wizard (Pearson). A equipe conquistou o **1º lugar na Trilha 2 — Resiliência & Segurança**.

O desafio foi projetar, implementar e demonstrar uma presença digital resiliente para o sistema de captura de leads da Wizard, com foco em disponibilidade, proteção contra tráfego abusivo, recuperação diante de falhas e processamento confiável de solicitações. A solução combina distribuição global de conteúdo, proteção na borda, redundância entre regiões AWS e um fluxo assíncrono para processamento de leads — tudo provisionado com Terraform.

> **Pergunta que orientou o projeto:**
> *Minha vitrine continua no ar quando algo quebra ou quando sofre uma tentativa de abuso?*

**Critérios de avaliação da Trilha 2**

| Critério | Peso |
|---|---|
| Resiliência Comprovada | 40% |
| Postura de Segurança | 25% |
| Reprodutibilidade & Custo | 20% |
| Performance & Experiência | 15% |

> 📎 Este repositório é uma cópia **com histórico preservado** do repositório oficial do time, [`PH536-UI/wizard-hackathon-v2`](https://github.com/PH536-UI/wizard-hackathon-v2), mantida como portfólio. Os commits originais conservam a autoria de quem os fez. Veja [Créditos e transparência](#-créditos-e-transparência).

---

## 🎯 Contexto do desafio

Uma presença digital usada em campanhas de matrícula e rematrícula pode receber picos expressivos de acesso. Sem preparo, uma falha ou sobrecarga prejudica a experiência, interrompe a captação de contatos e gera impacto operacional e financeiro.

Riscos considerados:

- Indisponibilidade do ambiente principal.
- Picos inesperados de tráfego e requisições automatizadas abusivas.
- Exposição indevida de recursos de armazenamento.
- Perda ou interrupção no processamento de leads.
- Dificuldade de comprovar a recuperação em incidentes.

## 🎯 Objetivos e estratégia

| Objetivo | Estratégia arquitetural |
|---|---|
| Entregar conteúdo com baixa latência | Amazon CloudFront + Amazon S3 |
| Reduzir exposição do bucket de origem | S3 Block Public Access + CloudFront OAC |
| Filtrar tráfego abusivo | AWS WAF com regra baseada em taxa |
| Manter o site no ar diante de falha de origem | CloudFront Origin Group com origem secundária |
| Processar solicitações sem acoplamento direto | API Gateway → Lambda → SQS → Lambda |
| Persistir os leads com capacidade de recuperação | DynamoDB on-demand com PITR |
| Detectar possíveis ameaças | Amazon GuardDuty |
| Reproduzir a infraestrutura | Terraform |
| Controlar custos | Cost Anomaly Detection, tags e `PriceClass_100` |
| Demonstrar comportamento em falhas | Scripts de Game Day |

---

## 🏗️ Visão arquitetural

A arquitetura tem dois fluxos principais: **entrega do conteúdo web** e **processamento assíncrono de leads**.

### 1. Entrega do conteúdo e recuperação

```mermaid
flowchart TD
    U([Usuário / Navegador]) --> CF[CloudFront + AWS WAF<br/>rate limit 100 req / 5 min]
    CF --> OG{Origin Group}
    OG -->|OAC| S3P[(S3 primário<br/>sa-east-1)]
    OG -. failover 500/502/503/504 .-> S3D[(S3 DR<br/>us-east-1)]
    CF -. erro 403/500 .-> M[Página de manutenção]
```

### 2. Processamento assíncrono de leads

```mermaid
flowchart LR
    C([Cliente]) --> CFA[CloudFront API + WAF]
    CFA --> API[API Gateway HTTP]
    API --> LP[Lambda producer]
    LP -->|202 Accepted| Q[[SQS]]
    Q -->|batch 10 / janela 5 s| LC[Lambda worker]
    LC --> DDB[(DynamoDB · PITR)]
    Q -. maxReceiveCount 3 .-> DLQ[[DLQ]]
    GD[GuardDuty] -.-> CW[CloudWatch Alarm] -.-> SNS[SNS e-mail]
```

O fluxo assíncrono separa o recebimento da solicitação do processamento. A fila absorve variações de carga e trata falhas transitórias; mensagens que excedem 3 tentativas seguem para a **DLQ**.

Os diagramas completos estão em [`architecture-light.png`](architecture-light.png) e [`architecture-dark.png`](architecture-dark.png).

### 🔄 Fluxos

**Acesso ao site:** usuário → WAF → CloudFront (cache) → origem primária; se a origem retornar um status elegível (500/502/503/504), o Origin Group tenta a origem secundária.

**Captação de leads:** cliente → API Gateway → Lambda producer valida e publica no SQS (resposta `202`) → Lambda worker consome em lote → item gravado no DynamoDB → falhas repetidas vão à DLQ.

---

## 🛡️ Pilares da solução

### 1. Distribuição global e cache
CloudFront distribui o conteúdo estático e reduz a latência; o S3 atua como origem. Separa entrega de armazenamento e integra os controles de segurança na borda.

### 2. Proteção na borda
**AWS WAFv2** em dois escopos — global (na CDN) e regional (na API) — com regra de limitação por taxa de **100 requisições por IP em janela de 5 minutos**. Um alarme de CloudWatch dispara via SNS quando o número de bloqueios passa do limiar configurado.

### 3. Alta disponibilidade e recuperação
Origem primária em `sa-east-1` e secundária em `us-east-1`, ligadas por **CloudFront Origin Group** com failover em 500/502/503/504. Reduz a dependência de uma única origem; a consistência do conteúdo do bucket secundário e o comportamento do cache precisam ser validados à parte (veja [Limitações](#️-limitações-e-próximos-passos)).

### 4. Processamento desacoplado
API Gateway, Lambda (Python 3.12, 256 MB), SQS com DLQ e DynamoDB **PAY_PER_REQUEST** com **Point-in-Time Recovery**. O consumidor processa em lotes de 10 mensagens com janela de 5 s.

### 5. Detecção e governança
**GuardDuty** na camada de detecção, **Cost Anomaly Detection** para custos e **tags padrão** em todos os recursos.

---

## 🔐 Segurança

| Controle | Serviço / recurso | Finalidade |
|---|---|---|
| Filtragem de requisições | AWS WAFv2 (global + regional) | Reduzir tráfego que viole a regra de taxa |
| Entrada única do conteúdo | Amazon CloudFront | Centralizar o acesso público |
| Acesso privado à origem | CloudFront OAC | Permitir leitura pelo CloudFront sem bucket público; `SourceArn` restrito à distribuição |
| Bloqueio de acesso público | S3 Block Public Access | Evitar exposição não intencional |
| Permissões das funções | IAM (`lambda_least_privilege`) | Menor privilégio para as Lambdas |
| Detecção de ameaças | Amazon GuardDuty | Identificar atividade potencialmente maliciosa |
| Alertas | CloudWatch Alarm → SNS | Notificar picos de bloqueio do WAF |

**Princípios aplicados:** reduzir a superfície de exposição, evitar acesso público direto ao bucket, aplicar menor privilégio, não armazenar credenciais no código e manter evidências de configuração e validação.

> A presença de um serviço na arquitetura não prova, por si só, que todos os controles estão plenamente configurados. Por isso o repositório inclui [evidências](evidence/) das validações.

---

## 🌎 Resiliência e recuperação de desastres

| Elemento | Papel |
|---|---|
| Região primária | `sa-east-1` (bucket do site) |
| Região secundária | `us-east-1` (bucket DR) |
| Distribuição | Amazon CloudFront |
| Alternância | CloudFront Origin Group (500/502/503/504) |
| Experiência no erro | Página de manutenção via `custom_error_response` (403/500) |
| Dados | DynamoDB on-demand com PITR |

```mermaid
flowchart TD
    A[Requisição] --> B[CloudFront]
    B --> C{Origem primária responde?}
    C -->|Sim| D[Entrega pela origem primária]
    C -->|Resposta elegível a failover| E[CloudFront tenta a origem DR]
    E --> F{Origem DR disponível?}
    F -->|Sim| G[Entrega pela origem DR]
    F -->|Não| H[Página de contingência]
```

**Considerações técnicas**

- O failover ocorre para os **códigos de status configurados**; não é uma detecção universal de falhas.
- O cache do CloudFront pode influenciar a percepção do teste.
- A origem secundária precisa conter os objetos necessários.
- O RTO real deve ser medido com horário de início, detecção, recuperação e validação. A apresentação do time reportou **RTO inferior a 60 s** — um objetivo/resultado de demonstração, **não um SLA**.

---

## 🧪 Game Day e validações

| Cenário | Script | Resultado esperado |
|---|---|---|
| Falha do bucket primário | [`chaos-s3-failover.sh`](scripts/chaos-s3-failover.sh) | Site continua `200`, servido pelo bucket DR |
| Tráfego abusivo contra a API | [`attack-waf.sh`](scripts/attack-waf.sh) | Excedente bloqueado com `403` pelo WAF |
| Fluxo ponta a ponta | [`demo-final.sh`](scripts/demo-final.sh) | `202 Accepted` → SQS vazio → lead no DynamoDB |
| Demo da equipe | [`demo-equipe.sh`](scripts/demo-equipe.sh) | Validação completa com emulador local |

**Resultados registrados na apresentação** (veja [`PITCH-FINAL-P0.2-OK.txt`](PITCH-FINAL-P0.2-OK.txt) e [`evidence/`](evidence/)): endpoint de saúde respondendo `ok`; bloqueio `403` após a janela do WAF; `HTTP 200` no site após o cenário de failover.

Logs e saídas das validações estão organizados por fase em [`evidence/`](evidence/) (`phase-01` a `phase-04` e `final`). O dossiê do pitch está em [`DOSSIER-RESILIENCIA.md`](DOSSIER-RESILIENCIA.md).

**Cuidados antes de repetir os testes**

- Execute apenas contra recursos **próprios e autorizados**; nunca contra terceiros.
- Confirme região e nomes de recursos antes de remover qualquer objeto.
- Revise custos e limites antes de testes de concorrência.
- Não presuma que os endpoints usados no evento continuam ativos.

---

## ▶️ Como rodar

**Pré-requisitos:** Docker, Terraform ≥ 1.5, AWS CLI, Python 3.12.

```bash
git clone https://github.com/<seu-usuario>/wizard-resilience-hackathon.git
cd wizard-resilience-hackathon

# 1) Emulador AWS local (Floci) — sem custo e sem credenciais reais
docker compose up -d
curl -f http://localhost:4566/_aws/health

# 2) Infraestrutura (emulador local é o padrão)
cd terraform
terraform init
terraform apply

# 3) Demo ponta a ponta
cd .. && ./scripts/demo-equipe.sh
```

**Na AWS real** (gera custos — configure credenciais e revise variáveis antes):

```bash
cd terraform
terraform apply -var='use_local_emulator=false' \
                -var='budget_alert_email=voce@exemplo.com'
# ao terminar:
terraform destroy
```

> ⚠️ Scripts e evidências referenciam o ambiente do evento (nomes de bucket, perfil AWS `wizard`, URLs do CloudFront). Ajuste ao seu ambiente antes de reutilizar.

---

## 🧱 Infraestrutura como código

Todo o ambiente é descrito em **Terraform** (`>= 1.5`, provider `aws >= 5.0`). A variável `use_local_emulator` alterna entre o emulador local e a AWS real.

| Arquivo | Conteúdo |
|---|---|
| `cloudfront.tf`, `edge_resilience.tf` | Distribuições, OAC, Origin Group e failover |
| `s3.tf`, `p0_2_s3_oac_policy.tf` | Buckets (primário, DR, assets), Block Public Access e políticas OAC |
| `waf.tf` | Web ACLs (global e regional) com rate limit |
| `apigateway.tf`, `lambda.tf`, `iam.tf` | API HTTP, funções, event source mapping e IAM |
| `sqs.tf`, `dynamodb.tf` | Fila + DLQ, tabela com PITR |
| `guardduty.tf`, `p1_waf_alarm.tf`, `sns.tf` | Detecção, alarme e notificações |
| `finops.tf` | Cost Anomaly Detection |
| `acm.tf`, `fis.tf` | Certificado/DNS opcionais e base para experimentos FIS |

**Boas práticas adotadas neste repositório**

- `*.tfstate*`, `*.tfvars` e `*.tfplan` **nunca** vão para o Git (veja o [`.gitignore`](.gitignore)).
- Nenhuma credencial no código; o emulador local usa credenciais fictícias.
- Revisar o `terraform plan` antes do `apply` e destruir o ambiente após os testes.

---

## 💰 FinOps e governança

- **Tags padrão** via `default_tags`: `Team`, `Project` e `Event`.
- **`PriceClass_100`** no CloudFront e DynamoDB **on-demand** como decisões de custo do cenário.
- **Cost Anomaly Detection** por serviço, com alerta diário por e-mail.
- Variáveis `budget_limit_usd` (padrão US$ 10) e `budget_alert_email` para o teto do evento.
- Teardown completo com `terraform destroy`.

Uma arquitetura Multi-Region exige análise de custo por região e serviço: replicação, transferência de dados, requisições, logs, WAF e tráfego de saída entram na estimativa.

---

## 🧭 Alinhamento com AWS Well-Architected

| Pilar | Aplicação no projeto |
|---|---|
| Excelência operacional | Infra versionada, scripts de Game Day, evidências e documentação |
| Segurança | WAF, OAC, Block Public Access, IAM de menor privilégio, GuardDuty |
| Confiabilidade | Origin Group, fila + DLQ, DynamoDB com PITR |
| Eficiência de performance | CloudFront com cache e serviços gerenciados/serverless |
| Otimização de custos | `PriceClass_100`, on-demand, Cost Anomaly Detection, tags |
| Sustentabilidade | Serviços gerenciados que escalam conforme a demanda |

O projeto se apoia nos princípios do framework, mas **não** é uma avaliação formal completa nem certificação de conformidade.

---

## 📊 Observabilidade

**Implementado:** alarme de CloudWatch sobre bloqueios do WAF, notificação por SNS, GuardDuty e alertas de anomalia de custo.

**Evolução recomendada:** métricas de cache do CloudFront, logs do WAF, profundidade e idade de mensagens no SQS, erros/duração/throttling das Lambdas, métricas do DynamoDB, identificadores de correlação ponta a ponta, painel operacional e runbooks.

> Rastreamento distribuído e monitoramento completo **não** foram implementados no escopo do evento.

---

## 👨‍💻 Minha contribuição

### Vagner Tomaz dos Santos — QA, Documentação e Validação Técnica

Atuei na **coordenação de QA**, na **liderança da documentação** e na **facilitação das simulações de banca** do Time 02. Minha frente foi revisar, validar e testar sob pressão as entregas do time — conferindo o estado real do repositório e dos recursos AWS em vez de aceitar status reportados.

- Validação do repositório e dos recursos reais contra o que era relatado pelo time.
- Análise dos fluxos CloudFront/S3, WAF/OAC e API Gateway → Lambda → SQS → DynamoDB.
- Revisão de segurança e de riscos antes do pitch, incluindo o alerta sobre arquivos de *state* do Terraform versionados.
- Documentação consolidada com tabelas, diagramas e registro transparente de lacunas conhecidas, em vez de afirmações absolutas.
- Simulações de banca com perguntas técnicas para preparar a defesa.
- Interpretação e organização das evidências usadas na apresentação.

A implementação foi feita em equipe; este repositório **não reivindica autoria exclusiva** dos componentes ou do código.

---

## 🤝 Equipe

**Time 02 — Codex · Trilha 2 — Resiliência & Segurança**

| Integrante | Atuação |
|---|---|
| **Priscilla** | Liderança da equipe |
| **Paulo Henrique (Ph)** — [@PH536-UI](https://github.com/PH536-UI) | Repositório oficial e aplicação das mudanças de Terraform |
| **Lucas Araujo** | Diagramas de arquitetura |
| **Vagner Tomaz** | QA, documentação e simulações de banca |
| **Rosinha** | Time Codex |
| **Thamy Geek** | Time Codex |

**Mentoria:** Josilene · **Coordenação:** Anabel

**Repositório coletivo:** https://github.com/PH536-UI/wizard-hackathon-v2

---

## 🗂️ Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── architecture-light.png / architecture-dark.png
├── docker-compose.yml          # Emulador AWS local (Floci)
├── terraform/                  # IaC completa
│   └── disabled/               # Recursos alternativos fora do apply padrão (Budgets, FIS, GuardDuty)
├── lambda/
│   ├── handler.py              # Producer (API → SQS)
│   └── worker/handler.py       # Consumer (SQS → DynamoDB)
├── scripts/                    # Game Day, ataque ao WAF, demos e deploy
├── evidence/                   # Evidências por fase de validação
├── DOSSIER-RESILIENCIA.md      # Dossiê do pitch
├── COMO_RODAR_REMOTO.md        # Guia de execução remota (Discord + tmate)
└── PITCH-FINAL-P0.2-OK.txt     # Saída do pitch
```

---

## ⚠️ Limitações e próximos passos

Transparência faz parte da engenharia. Pontos em aberto:

- **Replicação do bucket DR:** não há configuração de replicação entre os buckets no Terraform; o conteúdo do bucket DR é publicado separadamente.
- **GuardDuty:** o detector não pôde ser removido na conta do evento por uma *Service Control Policy* da organização (tratado com `terraform state rm`).
- **Budgets e experimento FIS** ficaram em `terraform/disabled/` por restrições do ambiente do evento.
- **Escala:** a validação foi em escala de demonstração, sem teste de carga de produção.
- **RTO/RPO:** o RTO < 60 s é resultado reportado; falta metodologia repetível com timestamps. O RPO depende da estratégia de replicação.

**Roadmap**

- [ ] Replicação S3 entre regiões em Terraform e verificação de consistência do bucket DR.
- [ ] Medir RTO/RPO com metodologia repetível e registrar timestamps.
- [ ] Idempotência no consumidor e alarmes de DLQ/idade da fila.
- [ ] Logs do WAF, painel operacional e runbooks.
- [ ] Backend remoto do Terraform (S3 + locking) e pipeline de CI com `terraform validate`.
- [ ] Revisão adicional de IAM e de criptografia em repouso.

---

## 🧠 Aprendizados

Resiliência não é apenas duplicar recursos ou usar mais de uma região. Uma arquitetura resiliente precisa responder: como a falha é detectada, quem assume, o que acontece com solicitações em andamento, como evitar perda ou duplicidade de dados, como **provar** a recuperação, quanto tempo levou e quanto custa manter essa capacidade.

Também ficaram lições práticas:

- **Verifique antes de confiar:** inspecionar o estado real do repositório e da AWS revelou problemas críticos antes do pitch.
- **Linguagem defensável:** com lacunas abertas, evitar absolutos ("elimina totalmente") e preferir intenção arquitetural com mitigação.
- **Higiene de segurança:** `.tfstate` no Git expõe identificadores e exige reescrita do histórico — não basta apagar o arquivo.
- **Evidência vale mais que diagrama.**

---

## 🔒 Nota de segurança

Arquivos `.tfstate` e e-mails pessoais haviam sido versionados no repositório original. Antes desta publicação, **todo o histórico** foi reescrito com `git filter-repo` para remover esses arquivos e mascarar o ID da conta AWS, e-mails e identificadores internos. Nenhuma credencial, chave privada ou dado sensível deve ser incluído neste repositório.

---

## 📚 Referências técnicas

- [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) · [Origin Groups](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html) · [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [API Gateway](https://docs.aws.amazon.com/apigateway/) · [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) · [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) · [AWS CAF](https://aws.amazon.com/cloud-adoption-framework/)
- [Terraform](https://developer.hashicorp.com/terraform/docs)

---

## 📜 Créditos e transparência

- O trabalho original e o histórico coletivo pertencem ao **Time 02 — Codex**; os commits mantêm a autoria original.
- Este repositório é um portfólio com visão consolidada da arquitetura e da minha participação.
- Resultados de demonstração são tratados como **resultados reportados**, não como garantias de SLA.
- Scripts e evidências devem ser conferidos com o repositório oficial antes de serem reproduzidos ou republicados.

---

## 🇺🇸 English summary

Serverless AWS architecture for Wizard's lead-capture system, built by **Team Codex (Time 02)** for **Track 2 — Resilience & Security** of the Wizard Cloud Hackathon 2026 (Escola da Nuvem × AWS × Wizard/Pearson). **🥇 1st place** at the Grand Final, 09/08/2026, São Paulo.

- **Static site resilience:** CloudFront Origin Group fails over from the primary S3 bucket (`sa-east-1`) to a DR bucket (`us-east-1`) on 500/502/503/504.
- **Async ingestion:** API Gateway → Lambda → SQS (DLQ after 3 receives) → Lambda → DynamoDB (PITR).
- **Security:** S3 Block Public Access + CloudFront OAC, WAFv2 (global + regional, 100 req/IP per 5 min), least-privilege IAM, GuardDuty, CloudWatch alarm → SNS.
- **Cost:** `PriceClass_100`, on-demand DynamoDB, Cost Anomaly Detection, uniform tagging.
- **Reproducible:** 100% Terraform; `use_local_emulator` toggles between a local emulator and real AWS.

**My role (Vagner Tomaz dos Santos):** QA coordination, documentation lead and jury-simulation facilitator — I validated teammates' work against the live repository and AWS resources and documented known gaps candidly.

```bash
docker compose up -d
cd terraform && terraform init && terraform apply
cd .. && ./scripts/demo-equipe.sh
```

---

<div align="center">

**WIZARD RESILIENCE AWS**

*Projetar para falhar. Preparar para recuperar. Validar com evidências.*

Licença [MIT](LICENSE) · Equipe Codex · Wizard Cloud Hackathon 2026

</div>
