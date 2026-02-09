# Instalação do Azure DevOps Self-Hosted Agent (Windows Server)

Este documento descreve o processo de instalação e configuração de um
Self-Hosted Agent do Azure DevOps em um servidor Windows Server localizado
em ambiente On-Premise.

---

## Pré-requisitos

- Windows Server 2019 ou superior
- PowerShell com privilégios administrativos
- Conta ativa no Azure DevOps
- Personal Access Token (PAT)

---

## Geração do Personal Access Token

O token deve possuir o escopo:
- Agent Pools: Read & Manage

Recomenda-se definir validade curta por questões de segurança.

---

## Instalação do Agente

O agente deve ser instalado em um diretório dedicado no servidor.
Após o download e extração do pacote, o processo de configuração é iniciado
por meio do assistente interativo.

---

## Configuração

Durante a configuração do agente, são informados:
- URL da organização no Azure DevOps
- Método de autenticação (PAT)
- Pool de agentes
- Nome do agente

---

## Execução como Serviço

Para garantir disponibilidade contínua, o agente é configurado
para executar como um serviço do Windows, iniciando automaticamente
em caso de reinicialização do servidor.

---

## Validação

A validação é feita no Azure DevOps, verificando se o agente
aparece como **Online** no pool configurado.
