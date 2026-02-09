# Azure DevOps CI/CD com Self-Hosted Agent (On-Premise)

Pipeline de CI/CD utilizando Azure DevOps para realizar o build e deploy automatizado
de uma aplicação Next.js em um servidor On-Premise, sem necessidade de IP público
ou abertura de portas inbound no firewall corporativo.

---

## Visão Geral

Este projeto apresenta uma solução de CI/CD voltada para ambientes corporativos
com infraestrutura local e restrições de rede, utilizando Azure DevOps e um
Self-Hosted Agent executando dentro da própria infraestrutura.

---

## Objetivo

- Automatizar o processo de deploy
- Integrar Azure DevOps com servidor On-Premise
- Garantir segurança sem exposição pública
- Reduzir erros manuais no processo de entrega

---

## Arquitetura

A solução é composta por:
- Repositório Git
- Azure DevOps Pipelines
- Self-Hosted Agent
- Aplicação Next.js
- Windows Server com IIS / Node Host

---

## Documentação

- 🔧 [Instalação do Self-Hosted Agent](docs/setup-agent.md)
- ⚙️ [Pipeline CI/CD](docs/pipeline.md)
- 🚀 [Processo de Deploy](docs/deployment.md)
- 🛠️ [Troubleshooting](docs/troubleshooting.md)
- 🔐 [Segurança](docs/security.md)

---

