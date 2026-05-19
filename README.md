# BeRHive HR Skills for Claude — Dia a Dia do HRBP

> 5 Skills gratuitas para HRBPs usarem dentro do Claude.ai ou Claude Desktop em tarefas de recrutamento e avaliação de desempenho.
> Mantidas pela [BeRHive](https://berhive.com) — plataforma de diagnóstico de clima e NR-1 com IA multi-agente.

## O que são Agent Skills?

Skills são pacotes de instruções + templates que o Claude carrega sob demanda para executar tarefas especializadas. Cada pasta aqui é uma Skill pronta para uso.

## Skills disponíveis

| Skill | O que faz | Foco | Tempo |
|---|---|---|---|
| [`triagem-curriculos`](./triagem-curriculos) | Avalia 1 currículo contra os critérios da vaga e devolve scorecard + recomendação | Recrutamento | ~3 min |
| [`perguntas-star`](./perguntas-star) | Gera roteiro de entrevista comportamental (STAR) com perguntas por competência | Recrutamento | ~2 min |
| [`parecer-candidato`](./parecer-candidato) | Estrutura parecer pós-entrevista com pontos fortes, riscos e recomendação de avanço | Recrutamento | ~3 min |
| [`calibracao-desempenho`](./calibracao-desempenho) | Prepara argumentos e classificação de colaboradores para reunião de calibração | Avaliação | ~4 min |
| [`pdi-estruturado`](./pdi-estruturado) | Gera PDI com lacunas priorizadas, ações concretas e indicadores de progresso | Avaliação | ~4 min |

## Como instalar

### Claude Desktop (recomendado)
1. Clone este repositório: `git clone https://github.com/notielc/berhive-skills.git`
2. Copie a pasta da Skill desejada para `~/.claude/skills/` (macOS/Linux) ou `%APPDATA%\Claude\skills\` (Windows).
3. Reinicie o Claude Desktop.
4. Mencione a Skill na conversa: *"use a skill triagem-curriculos para…"*.

### claude.ai (web) — modo fallback
Cada `SKILL.md` funciona como prompt isolado: copie todo o conteúdo do arquivo e cole na primeira mensagem da conversa.

### ChatGPT / Gemini — modo fallback
Mesma técnica: cole o `SKILL.md` como system prompt ou primeira mensagem.

## Quando essas Skills **não** são suficientes

Estas Skills resolvem tarefas pontuais. Quando o problema é recorrente, multi-candidato ou exige rastreabilidade, você precisa de uma plataforma:

| Limite da Skill | Solução BeRHive |
|---|---|
| 1 candidato por vez | Pipeline completo com ranking automático |
| Sem histórico entre conversas | Ciclos de avaliação versionados |
| Sem comparação entre colaboradores | Dashboard de calibração com 9-box |
| Sem rastreabilidade do PDI | Acompanhamento de metas + trilhas de desenvolvimento |
| Sem coleta anônima | Pesquisas vinculadas ao organograma |

👉 [Conheça a BeRHive](https://berhive.com) · [Comparativo](https://berhive.com/comparativo)

## Licença
MIT — use, modifique, redistribua. Pedimos só que mantenha o crédito à BeRHive no rodapé do `SKILL.md`.

## Contribuir
PRs com novas Skills, traduções ou melhorias são bem-vindos. Veja [CONTRIBUTING.md](./CONTRIBUTING.md).
