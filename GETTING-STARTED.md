# Getting Started — Prism em 5 minutos

> Leia este arquivo se você nunca usou o Prism. Vai te dar o primeiro passo concreto.

---

## ⏱️ Antes de começar (60 segundos)

### O que você está prestes a fazer

**Comprimir 2-3 meses de discovery de produto em 1-2 semanas usando um Squad de 9 agentes IA dentro do Claude.ai.**

Você sai com **PRD pronto pra Eng + Design começarem** (opcionalmente com Tese executiva pro sponsor + Validation Plan).

### Tempo total

~15-30h de trabalho ao longo de **1-2 semanas**.

### Você NÃO precisa

- Saber programar
- Equipe (PM solo executa)
- Budget de mídia ou ferramentas caras
- Já ter feito discovery rigoroso antes

### Você PRECISA

- **Claude.ai Pro** (~US$ 20/mês)
- ~15-30h nas próximas 1-2 semanas
- Saber o problema que quer entender + hipótese inicial
- Acesso a dados internos (opcional mas potente)
- Linha pra apresentar PRD depois

---

## 🚦 Passo 1 — Setup técnico (15 min, uma vez)

### 1.1 Conta Claude.ai Pro
1. https://claude.ai
2. Crie conta (Google ou email)
3. Settings → Billing → Upgrade pra **Pro**
4. Settings → Profile → Ativa **Web Search**

### 1.2 Pasta de trabalho local
Cria pasta `[nome-do-discovery]/` no seu computador. Vai virar repositório.

### 1.3 Editor
VS Code recomendado (gratuito). Notepad/Notion/Google Docs também servem pra Markdown.

---

## 📚 Passo 2 — Leitura mínima (30 min)

Em ordem:

1. **Resumo Executivo do manual** ([manual.md](manual.md), 5 min)
2. **Parte 1 — Antes de começar** ([manual.md#parte-1](manual.md), 10 min)
3. **Parte 2 — Fase 0 (Discovery Brief)** ([manual.md#parte-2](manual.md), 15 min)

Pronto. Pode arrancar.

---

## 🚀 Passo 3 — Executar Fase 0 (1-2h)

Fase 0 é **preparação do brief de discovery** — você não usa IA ainda.

### Tarefas

- [ ] Abre [templates/00-discovery-brief.md](templates/00-discovery-brief.md)
- [ ] Copia template e preenche `discovery-brief.md` na sua pasta local
- [ ] Sobe documentos institucionais da empresa no Knowledge (se tiver)
- [ ] Sobe dados internos relevantes (NPS.csv, top-tickets.md, analytics.csv) se tiver
- [ ] Cria projeto Claude.ai "Discovery — [seu projeto]"
- [ ] Configura Custom Instructions do projeto (template no manual)
- [ ] Sobe `discovery-brief.md` no Knowledge
- [ ] Testa (chat novo perguntando "resume o brief em 5 bullets")

Detalhes em [manual.md — Parte 2](manual.md#parte-2--fase-0--discovery-brief).

---

## ⚡ Passo 4 — Executar Fases 1-5 com templates

Padrão pra todos os 9 agentes:

```
1. Abre template em templates/
2. Substitui placeholders se houver ([SUA EMPRESA] etc)
3. Copia bloco de prompt
4. Chat NOVO dentro do projeto Claude.ai
5. Cola e envia
6. Salva output como arquivo .md
7. Sobe output no Knowledge do projeto
8. Próximo template
```

### Ordem completa

| # | Template | Saída | Tempo | Fase |
|---|---|---|---|---|
| 00 | [Discovery Brief](templates/00-discovery-brief.md) | discovery-brief.md (você preenche) | 1-2h | Fase 0 |
| 01 | [Strategist](templates/01-strategist.md) | strategic-context.md | ~30 min | Fase 1 |
| 02 | [Competitor Mapper](templates/02-competitor-mapper.md) | competitive-landscape.md | ~60 min | Fase 1 |
| 03 | [Pattern Hunter](templates/03-pattern-hunter.md) | cross-nicho-patterns.md | ~45 min | Fase 1 |
| 04 | [User Voice](templates/04-user-voice.md) | user-voice.md | ~60-90 min | Fase 2 |
| 05 | [Behavior Analyst](templates/05-behavior-analyst.md) (opcional) | behavior-analysis.md | ~30 min | Fase 2 |
| 06 | [Synthesizer](templates/06-synthesizer.md) ⭐ | discovery-synthesis.md | ~30-60 min | Fase 3 |
| 07 | [PRD Drafter](templates/07-prd-drafter.md) ⭐ | prd.md | ~45-60 min | Fase 4 |
| 08 | [Decision Framer](templates/08-decision-framer.md) (opcional) | tese-executiva.md | ~30 min | Fase 4 |
| 09 | [Hypothesis Architect](templates/09-hypothesis-architect.md) | validation-plan.md | ~30-45 min | Fase 5 |

**Total estimado:** 7-12h de execução real com IA + 1-2h preparando briefs intermediários + 4-8h coletando/revisando outputs.

---

## 🎯 Passo 5 — Apresentar e executar

Com `prd.md`, `tese-executiva.md` (se rodou) e `validation-plan.md` prontos:

1. **Mesa formal com Eng + Design** (1h) — apresenta PRD seção por seção, alinha cronograma
2. **Sponsor / Board** (se aplicável) — apresenta Tese Executiva em Pirâmide pra aprovar
3. **Arranque experimentos** do Validation Plan na sprint seguinte
4. **Status semanal** de hipóteses validadas/refutadas

Detalhes em [manual.md — Parte 8](manual.md#parte-8--apresentação-e-execução).

---

## 🆘 Travou?

### "Claude não acha o arquivo no Knowledge"
Verifica nome exato. Reupload se necessário.

### "PRD ficou genérico"
Discovery brief estava vago. Refaz brief mais específico → roda Synthesizer + PRD de novo.

### "User Voice ficou superficial"
Subiu pouco dado público. Roda WebSearch mais agressiva ou cola transcripts brutos no chat.

Mais troubleshooting em [manual.md — Apêndice C](manual.md#apêndice-c--troubleshooting).

---

## ❓ FAQ rápido

**Posso pular fases?** Sim. Discovery de feature pequena pode pular Strategic Scan. Análise competitiva pura pode pular User Deep Dive.

**Funciona pra B2B?** Sim. Manual cita exemplos.

**Funciona pra B2C / DTC?** Sim. PRD vira BRD sem grande mudança.

**E se a empresa não tem documentação estruturada?** Foca em discovery brief detalhado + dados públicos.

**E se Eng não topar PRD gerado por IA?** É first draft. Refina com Tech Lead antes de apresentar formalmente.

Mais em [manual.md — Apêndice B](manual.md#apêndice-b--faq-tranquilizador).

---

## 🚀 Quando começar?

**Agora.** Setup técnico em 15 min, Fase 0 hoje à noite, Fase 1 amanhã. Em 1-2 semanas você tem PRD pronto.

A metodologia compensa o trabalho em 1 discovery: tempo economizado vs trabalho manual sênior paga 10x o custo do Claude Pro.

**Boa execução. Volta aqui e adiciona seu caso em `exemplos/` pra ajudar a próxima pessoa.**
