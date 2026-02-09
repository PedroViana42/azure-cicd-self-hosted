# Segurança e Boas Práticas

Este documento descreve as práticas de segurança adotadas
na implementação da solução.

---

## Autenticação

- Uso de PAT com escopo mínimo
- Expiração controlada do token
- Tokens nunca versionados

---

## Rede

- Comunicação outbound via HTTPS
- Nenhuma porta inbound liberada
- Servidor isolado da internet pública

---

## Variáveis Sensíveis

- Uso de Variable Groups no Azure DevOps
- Variáveis marcadas como secret
- Arquivos .env não versionados
