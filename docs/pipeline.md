# Pipeline CI/CD com Azure DevOps

Este documento descreve a estrutura e o funcionamento do pipeline de CI/CD
utilizado neste projeto.

---

## Arquivo de Pipeline

O pipeline é definido no arquivo:
- azure-pipelines.yml

---

## Estratégia

O pipeline é configurado para executar exclusivamente no
Self-Hosted Agent, garantindo que todas as etapas ocorram
dentro da infraestrutura local.

---

## Etapas do Pipeline

- Seleção do agente correto
- Instalação do Node.js
- Instalação de dependências
- Build da aplicação
- Parada da aplicação em execução
- Deploy dos arquivos
- Inicialização da aplicação

---

## Benefícios

- Controle total do ambiente
- Build consistente
- Deploy automatizado
