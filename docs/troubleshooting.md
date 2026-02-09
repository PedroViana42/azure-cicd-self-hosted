# Troubleshooting

Este documento reúne problemas comuns encontrados durante
a configuração e execução do pipeline.

---

## Agente Offline

Possíveis causas:
- Serviço parado
- Token expirado

Soluções:
- Reiniciar o serviço
- Reconfigurar o agente com novo token

---

## Erros de Permissão

Possíveis causas:
- Usuário do serviço sem acesso ao diretório de deploy

Soluções:
- Ajustar permissões NTFS
- Utilizar usuário dedicado

---

## Falhas no Build

Possíveis causas:
- Versão incorreta do Node.js
- Dependências inconsistentes

Soluções:
- Validar versão do Node
- Reinstalar dependências
