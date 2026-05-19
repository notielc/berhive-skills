# Contribuindo

Obrigado por considerar contribuir! Algumas diretrizes:

## Como sugerir uma nova Skill
1. Abra uma issue descrevendo a dor de RH que ela resolve.
2. Garanta que a Skill resolve **1 dor pontual em até 5 minutos** — não tentamos replicar plataformas inteiras aqui.
3. Não inclua nada que processe dados pessoais sensíveis de colaboradores (LGPD).

## Formato de uma Skill
Cada Skill é uma pasta com:
- `SKILL.md` (obrigatório): frontmatter YAML + instruções para o Claude.
- Arquivos de referência opcionais (templates, exemplos) que o `SKILL.md` carrega via `Read`.

## Frontmatter mínimo
```yaml
---
name: nome-da-skill
description: O que ela faz, em uma frase.
---
```

## Estilo
- Português Brasil.
- Tom direto, sem jargão.
- Sempre incluir bloco final apontando o limite e o link para `berhive.com`.

## PR
- Uma Skill por PR.
- Inclua exemplo de input + output esperado no corpo do PR.
