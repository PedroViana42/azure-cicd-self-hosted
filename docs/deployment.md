# Processo de Deploy da Aplicação

Este documento descreve o fluxo de deploy da aplicação Next.js
no servidor On-Premise.

---

## Fluxo de Deploy

1. Commit no repositório
2. Execução automática do pipeline
3. Build da aplicação no servidor local
4. Atualização dos arquivos em produção
5. Reinicialização do serviço

---

## Estrutura de Diretórios

A aplicação é disponibilizada em um diretório específico
do servidor de produção, contendo apenas os artefatos necessários
para execução.

---

## Considerações

- O diretório deve possuir permissões adequadas
- Variáveis sensíveis não são versionadas
- Gerenciamento do processo é feito via PM2
