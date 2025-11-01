# AWS-DIO-DESAFIO-04
## CloundFormation

# Infraestrutura Automatizada com AWS CloudFormation

Esse repositório contém templates, scripts, anotações e insights para implementar uma 
**infraestrutura automatizada** na AWS usando **AWS CloudFormation (YAML)**. 
O objetivo é entregar um repositório organizado que permita criar, atualizar, monitorar e apagar uma Stack que inclui um **Security Group liberando a porta 80**, um **IAM Role**, e uma **EC2**.

## Estrutura do repositório

cloudformation-repo/
├── README.md
├── templates/
│   ├── web-stack.yaml         # Template CloudFormation principal
│   └── parameters.json        # Exemplo de parâmetros para deploy
├── scripts/
│   ├── deploy.sh              # Script de deploy via AWS CLI
│   ├── update.sh              # Script para atualizar Stack
│   └── destroy.sh             # Script para remover a Stack
├── ci/
│   └── github-actions.yaml    # Workflow de CI para validar e aplicar template
├── docs/
│   ├── MONITORING.md         # Como monitorar eventos e integrações (CloudWatch/SNS)
│   ├── SECURITY.md           # Considerações de segurança e melhores práticas
│   ├── COSTS.md              # Dicas para estimativa e controle de custos
│   └── NOTES.md              # Insights e decisões de arquitetura
└── LICENSE

Exemplo de template YAML que cria:

* VPC e Subnet públicas (simples)
* Security Group liberando porta 80
* IAM Role para EC2 com política S3 read-only (exemplo)
* EC2 Instance associada ao Security Group e Role
* Outputs com o Public IP

Exemplo de arquivo de parâmetros para deploy via CLI:

```json
[
  {"ParameterKey":"KeyName","ParameterValue":"minha-chave-ssh"},
  {"ParameterKey":"InstanceType","ParameterValue":"t3.micro"}
]
```
**Como monitorar eventos de Stack**

* Console: CloudFormation → Stacks → Events — lista cronológica de eventos por recurso.
* CLI: `aws cloudformation describe-stack-events --stack-name web-stack`
* Para alertas automáticos, crie um **CloudWatch Event Rule** (EventBridge) que filtre eventos de CloudFormation e envie para uma **SNS Topic** ou **Lambda**.

Exemplo rápido de comando para ver eventos em tempo real (polling):

```bash
aws cloudformation describe-stack-events --stack-name web-stack --output table
```
## Insights e notas (`docs/NOTES.md`)

* **Drift Detection**: execute `aws cloudformation detect-stack-drift --stack-name web-stack` e `describe-stack-drift-detections` para verificar alterações manuais.
* **Rollbacks**: quando um recurso falha a criação, CloudFormation faz rollback por padrão. Em situações de debug, use `--disable-rollback` no `create-stack` para inspecionar recursos criados.
* **Reutilização**: separe recursos comuns (VPC, IAM) em Stacks próprias e use **StackSets** ou **Nested Stacks** para reaproveitamento.
* **Observability**: conecte instâncias EC2 a CloudWatch Agent para métricas e logs, e configure alarmes para CPU, erro de aplicativo e status de saúde.





