# Prism · Squad de 9 Agentes IA pra Discovery de Produto

> Comprimir **2-3 meses de discovery senior em 1-2 semanas de execução solo**. Pra Product Managers que sabem que 60-70% do tempo vai em pesquisa de mercado, análise competitiva, leitura de NPS e síntese — exatamente o que LLMs fazem bem.

![Status](https://img.shields.io/badge/status-v1-green) ![License](https://img.shields.io/badge/license-MIT-blue) ![Idioma](https://img.shields.io/badge/idioma-pt--br-yellow) ![Tempo](https://img.shields.io/badge/tempo-15--30h-orange) ![Pra quem](https://img.shields.io/badge/pra-PM%20S%C3%AAnior%20Scale--up-purple)

---

## 🎯 Pra quem é

- **PMs Sêniores em scale-ups** (50-500 pessoas) fazendo 2-3 discoveries por trimestre
- **GPMs / Heads de Produto** que precisam apresentar tese pro board
- **Founders técnicos** cumprindo papel de PM em early stage
- **Times de produto** querendo padronizar método de discovery

---

## 💡 O que essa metodologia entrega

Em ~15-30 horas (vs 195-350h manuais), você sai com **3 entregáveis principais**:

| Entregável | Pra quem | Quando | Tamanho |
|---|---|---|---|
| **PRD completo** | Eng + Design | Vai executar | 5-10 páginas |
| **Tese Executiva** (opcional) | Sponsor / Board | Aprovar Go/No-Go | 3-5 páginas |
| **Validation Plan** | PM + Eng + Design | Antes de full build | 2-3 páginas |

Mais 5 dossiês intermediários (Strategic Scan + User Deep Dive + Discovery Synthesis) que alimentam os 3 principais.

---

## 🔧 Como funciona

```
FASE 0 — Discovery Brief (PM preenche, define escopo)
   ↓
FASE 1 — STRATEGIC SCAN (3 agentes em paralelo)
   ├── A1 Strategist — estratégia da empresa
   ├── A2 Competitor Mapper — diretos + indiretos + cross-nicho
   └── A3 Pattern Hunter — features análogas em outros nichos
   ↓
FASE 2 — USER DEEP DIVE (2 agentes em paralelo)
   ├── A4 User Voice — reviews + comunidades + NPS + suporte
   └── A5 Behavior Analyst — métricas internas (opcional)
   ↓
FASE 3 — CROSS-SYNTHESIS (peça crítica)
   └── A6 Synthesizer — cruza tudo, gera oportunidades priorizadas
   ↓
FASE 4 — DEFINITION
   ├── A7 PRD Drafter — PRD completo (obrigatório)
   └── A8 Decision Framer — Tese Pirâmide (opcional)
   ↓
FASE 5 — VALIDATION PLAN
   └── A9 Hypothesis Architect — hipóteses + experimentos + métricas
```

**Cada agente é um chat dentro do projeto Claude.ai. Input vem do Knowledge. Output vira novo arquivo no Knowledge.**

---

## ⏱️ Reduções concretas de tempo

| Trabalho típico de PM | Manual | Com Prism | Redução |
|---|---|---|---|
| Strategic Scan completo | 60-110h | 3-6h | ~90% |
| User Deep Dive | 55-90h | 3-5h | ~90% |
| Synthesis | 20-40h | 1-2h | ~90% |
| PRD + Tese Executiva | 45-80h | 3-5h | ~90% |
| Validation Plan | 15-30h | 1-2h | ~90% |
| **TOTAL** | **195-350h** | **15-30h** | **~90%** |

Trabalho de **2-3 PMs sêniores em 1-2 meses** comprimido em **1 PM sênior em 1-2 semanas**.

---

## 📦 Estrutura do repositório

```
.
├── README.md                  ← este arquivo
├── manual.md                  ← MANUAL COMPLETO
├── GETTING-STARTED.md         ← quickstart de 5 min
├── PUBLISH-TO-GITHUB.md       ← como subir o repo (pra forkers)
├── CONTRIBUTING.md            ← como contribuir
├── LICENSE                    ← MIT
├── linkedin-light.html        ← versão 1-página pra divulgar
│
├── templates/                 ← 9 prompts prontos pra copiar
│   ├── 00-discovery-brief.md  (template PM preenche)
│   ├── 01-strategist.md
│   ├── 02-competitor-mapper.md
│   ├── 03-pattern-hunter.md
│   ├── 04-user-voice.md
│   ├── 05-behavior-analyst.md (opcional)
│   ├── 06-synthesizer.md      ⭐
│   ├── 07-prd-drafter.md      ⭐
│   ├── 08-decision-framer.md  (opcional)
│   └── 09-hypothesis-architect.md
│
└── exemplos/                  ← casos reais aplicando Prism
```

---

## 🚀 Começar agora (5 min)

1. **Leia** [GETTING-STARTED.md](GETTING-STARTED.md) — quickstart
2. **Confira pré-requisitos:** Claude.ai Pro (US$ 20/mês) + ~15-30h nas próximas 1-2 semanas + discovery brief escrito
3. **Mergulhe** no [manual.md](manual.md) — começa pelo Resumo Executivo (~5 min)
4. **Execute** Fase 0 (preencher brief) → Fase 1 → Fase 2 → Fase 3 → Fase 4 → Fase 5

---

## ❓ Perguntas rápidas

**É grátis?** A metodologia, sim. Você paga só Claude.ai Pro (US$ 20/mês) — 1 mês cobre 1 discovery completo.

**Preciso saber programar?** Não. Zero código.

**Funciona pra B2B?** Sim. Os exemplos no manual incluem SaaS B2B (CRM, ferramentas dev).

**Funciona pra B2C / DTC?** Sim. PRD pode virar BRD sem grande adaptação.

**Posso pular fases?** Sim. Discovery de feature pequena pode pular Strategic Scan. Análise competitiva pura pode pular User Deep Dive. Synthesizer adapta ao que tem.

**E se Eng não topar PRD gerado por IA?** PRD é first draft. PM revisa com Tech Lead antes de apresentar.

**Quanto tempo realmente leva?** 15-30h de trabalho ao longo de 1-2 semanas.

Mais perguntas: [Apêndice B do manual](manual.md#apêndice-b--faq-tranquilizador).

---

## 🌟 Origem

O Prism foi destilado de prática real de discovery em produtos da [Trix Investimentos](https://www.trixinvestimentos.com.br) — fintech brasileira de FIIs — e abstraído pra metodologia universal aplicável a qualquer nicho.

(Mais casos serão adicionados em `exemplos/` conforme PMs executarem.)

---

## 🤝 Contribuir

Pull requests bem-vindos. Veja [CONTRIBUTING.md](CONTRIBUTING.md). Tipos valiosos:

- Versões em inglês / espanhol
- Casos de uso em nichos diferentes (`exemplos/`)
- Melhorias nos prompts dos agentes
- Novos agentes (com justificativa)
- Variantes pra outras IAs (GPT-5, Gemini)
- Integrações com fontes de dados (App Store, G2, Crunchbase)

---

## 📜 Licença

[MIT](LICENSE). Use, adapte, comercialize, ensine.

---

## 👤 Autor

**Cadu Flora** — Head de Produto & Design @ Trix Investimentos
[LinkedIn](https://www.linkedin.com/in/caduflora) · [Trix](https://www.trixinvestimentos.com.br)

Construído originalmente em colaboração com Claude (Anthropic) em maio/2026.

---

## 🗺️ Roadmap

- [x] **v1 (mai/2026):** Manual + 9 templates + GETTING-STARTED + GitHub-ready
- [ ] **v1.1:** Versão em inglês
- [ ] **v1.2:** Casos de uso em `exemplos/` (PRD real de feature, análise competitiva, etc)
- [ ] **v2:** Variantes pra GPT-5 / Gemini
- [ ] **v2.1:** Integrações com fontes de dados (scripts auxiliares)
- [ ] **v2.2:** Vídeo-roteiro de demo end-to-end

---

## 🔗 Projetos relacionados

- **[Squad de Aquisição Comunitária](https://github.com/caduflora-stack/squad-aquisicao-comunitaria)** — metodologia irmã, foco em aquisição via parceria barter (sem mídia paga)

---

**Bora comprimir discovery em horas em vez de meses.**
