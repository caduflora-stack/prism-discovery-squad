# Prism — Squad de 9 Agentes IA pra Discovery de Produto
**Metodologia universal pra Product Managers · v1 · maio 2026**

> Esse manual ensina como **comprimir meses de discovery de produto em dias** usando um Squad de 9 agentes IA dentro do Claude.ai. Você sai com **PRD completo pronto pra Eng+Design começarem, opcionalmente com Tese executiva pro sponsor + Plano de validação**. Funciona pra qualquer nicho onde existe um PM Sênior precisando definir produto com rigor.

---

## 📋 Resumo Executivo (leia primeiro — vai te tranquilizar)

### O que esse manual é

Um **passo-a-passo replicável** pra qualquer PM Sênior comprimir **discovery completo de produto** (estratégia + análise competitiva + voz do usuário + síntese + PRD + validação) em 15-30 horas de trabalho — substituindo 195-350 horas de pesquisa manual sênior.

### Quanto tempo economiza

| Trabalho | Manual (PM senior) | Com Prism | Redução |
|---|---|---|---|
| Strategic Scan (estratégia + competidores + cross-nicho) | ~60-110h | ~3-6h | 90%+ |
| User Deep Dive (reviews + NPS + suporte + comunidades) | ~55-90h | ~3-5h | 90%+ |
| Synthesis (cruzamento + oportunidades + hipóteses) | ~20-40h | ~1-2h | 90%+ |
| Definition (PRD + Tese executiva) | ~45-80h | ~3-5h | 90%+ |
| Validation Plan (hipóteses + experimentos + métricas) | ~15-30h | ~1-2h | 90%+ |
| **TOTAL** | **195-350h (2-3 PMs em 1-2 meses)** | **15-30h (1 PM em 1-2 semanas)** | **~90%** |

> O uooow factor: trabalho de **squad humano grande em meses** comprimido em **PM solo em dias**.

### O que você sai com

3 entregáveis principais:

1. **PRD completo** — documento padrão Scale-up (Contexto → Problema → Persona → Solução → Escopo → Métricas → Riscos → Roadmap de Validação → Open Questions). Pronto pra Eng+Design arrancarem.
2. **Tese Executiva** (opcional) — Pirâmide pra board/sponsors decidirem Go/No-Go. 3-5 páginas.
3. **Plano de Validação** — hipóteses + experimentos + critérios de sucesso pra testar ANTES de full build.

E os intermediários (alimentam o Synthesizer):
- Strategic Scan (estratégia + concorrentes + padrões cross-nicho)
- User Deep Dive (reviews + comunidades + NPS + suporte)
- Discovery Synthesis (peça crítica que conecta tudo)

### Por que funciona

PM Sênior gasta 60-70% do tempo em **discovery** — não em definir produto, em ENTENDER o suficiente pra definir. Esse tempo se divide em pesquisa de mercado, leitura de reviews, mapeamento de concorrentes, conversas internas, leitura de NPS, análise de funil. **Tudo isso é trabalho de síntese de informação textual** — exatamente o que LLMs fazem bem.

O Prism orquestra 9 agentes especializados, cada um com prompt enriquecido, lendo do mesmo Knowledge base no Claude.ai. Output de um vira input do próximo. Modular — PM escolhe quais rodar conforme o discovery.

### Você NÃO precisa

- ❌ Saber programar (zero código)
- ❌ Equipe (PM solo executa)
- ❌ Budget de mídia ou ferramentas pagas além do Claude
- ❌ Conhecimento técnico avançado de IA
- ❌ Já ter feito discovery rigoroso antes

### Você PRECISA

- ✅ **Claude.ai Pro ou Team** (~US$ 20/mês) — Projects + Knowledge são essenciais
- ✅ ~15-30h nas próximas 1-2 semanas
- ✅ **Discovery brief escrito** — você sabe o problema que quer entender e tem hipótese inicial
- ✅ Acesso a dados internos da empresa (analytics, NPS, suporte) — opcional mas potente
- ✅ Linha pra apresentar PRD pra Eng+Design+sponsor depois

### Atalho de 5 minutos

Se você só tem 5 min agora: leia **Resumo Executivo** (esta seção) + **Parte 1.3 Os 9 Agentes** + abre `templates/00-discovery-brief.md`. Em 1h você arranca a Fase 0.

---

## 🗺️ Índice navegável

- [Parte 1 — Antes de começar](#parte-1--antes-de-começar)
- [Parte 2 — Fase 0 · Discovery Brief](#parte-2--fase-0--discovery-brief)
- [Parte 3 — Fase 1 · Strategic Scan](#parte-3--fase-1--strategic-scan)
- [Parte 4 — Fase 2 · User Deep Dive](#parte-4--fase-2--user-deep-dive)
- [Parte 5 — Fase 3 · Cross-Synthesis](#parte-5--fase-3--cross-synthesis)
- [Parte 6 — Fase 4 · Definition (PRD + Tese)](#parte-6--fase-4--definition)
- [Parte 7 — Fase 5 · Validation Plan](#parte-7--fase-5--validation-plan)
- [Parte 8 — Apresentação e execução](#parte-8--apresentação-e-execução)
- [Apêndices](#apêndices)

---

# Parte 1 — Antes de começar

## 1.1 Pré-requisitos

### Conta Claude.ai (obrigatório)

Plano **Pro** ou superior. Free Tier não tem Projects + Knowledge.

- Pro: US$ 20/mês — suficiente pra 1 PM
- Team: US$ 30/usuário/mês — se time inteiro vai adotar

Setup: https://claude.ai → Settings → Billing → Upgrade. Ativa Web Search.

### Editor de texto

VS Code recomendado (gratuito). Notepad/Notion/Google Docs também servem.

### Pasta de trabalho local

`[seu-discovery]/` no seu computador. Vai virar repositório.

### Acesso a dados (opcional mas potente)

| Dado | Onde geralmente está | Pra qual agente |
|---|---|---|
| Reviews públicos (App Store, Play Store, G2, Capterra) | Você puxa via WebSearch | User Voice |
| NPS / pesquisas internas | Planilhas / Mixpanel / Amplitude | User Voice |
| Tickets de suporte | Zendesk / Intercom / Help Scout | User Voice |
| Analytics de produto | Mixpanel / Amplitude / GA | Behavior Analyst |
| Pesquisas de mercado pagas (G2, Crunchbase, SimilarWeb) | PDFs ou prints | Strategist / Competitor Mapper |

PM exporta o que tem em CSV/PDF/MD e sobe no Knowledge do projeto.

### O que NÃO precisa

- API Anthropic
- Terminal / código
- Python, Node, qualquer linguagem
- Ferramentas pagas além do Claude

## 1.2 Conceitos-chave

### 🧠 Claude Projects + Knowledge

Project = workspace persistente onde você cria múltiplos chats sobre o mesmo discovery. Knowledge = pasta de arquivos que **todos os chats do projeto leem como contexto**.

Você sobe documentos uma vez e qualquer chat novo já sabe deles. **Não cola contexto repetidamente.**

### 🧠 Prompt enriquecido

Prompt comum: "me ajude com X" → várias trocas pra chegar onde quer.

Prompt enriquecido: **contexto + papel + regras + formato de saída + referências ao Knowledge** num bloco só. Claude lê, faz check inicial, arranca direto.

Esse manual te dá **9 prompts enriquecidos prontos** + 1 template de discovery brief que VOCÊ preenche.

### 🧠 Squad modular

Você opera 9 "agentes" diferentes (não software separado — são prompts diferentes que viram personas dentro do Claude). Cada um tem papel claro. **Você escolhe quais rodar conforme o discovery.**

Discovery de feature pequena? Pula Strategic Scan inteiro.
Discovery de produto novo? Roda tudo.
Análise competitiva pura? Só Competitor Mapper + Synthesizer + Decision Framer.

### 🧠 PRD vs Tese Executiva vs Validation Plan

| Documento | Destino | Tamanho | Quando usar |
|---|---|---|---|
| **PRD** | Eng + Design pra executar | 5-10 pgs | Sempre que vai construir |
| **Tese Executiva** | Sponsor / Board pra aprovar | 3-5 pgs | Quando precisa de aval pra investir recursos |
| **Validation Plan** | Você + Eng + Design | 2-3 pgs | Antes de full build, pra validar hipóteses arriscadas |

## 1.3 Os 9 Agentes do Prism

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  FASE 0 — Briefing                                           │
│  └── PM preenche discovery-brief.md (template)               │
│                              ↓                               │
│  FASE 1 — Strategic Scan  (3 agentes em paralelo)            │
│  ├── A1 Strategist         — estratégia da empresa           │
│  ├── A2 Competitor Mapper  — diretos + indiretos + cross     │
│  └── A3 Pattern Hunter     — padrões análogos cross-nicho    │
│                              ↓                               │
│  FASE 2 — User Deep Dive  (2 agentes em paralelo)            │
│  ├── A4 User Voice         — reviews + comunidades + NPS     │
│  └── A5 Behavior Analyst   — métricas internas (opcional)    │
│                              ↓                               │
│  FASE 3 — Cross-Synthesis                                    │
│  └── A6 Synthesizer        — cruza tudo, gera oportunidades  │
│                              ↓                               │
│  FASE 4 — Definition  (1 obrigatório + 1 opcional)           │
│  ├── A7 PRD Drafter        — PRD completo                    │
│  └── A8 Decision Framer    — Tese Pirâmide (opcional)        │
│                              ↓                               │
│  FASE 5 — Validation Plan                                    │
│  └── A9 Hypothesis Architect — hipóteses + experimentos      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Cada agente é um chat novo dentro do projeto Claude.** Input vem do Knowledge. Output vira novo arquivo no Knowledge pra próximo agente.

---

# Parte 2 — Fase 0 · Discovery Brief

> ⏱️ ~1-2h · Crítico fazer bem feito.

## 2.1 Por que importa

Discovery Brief é o que **alimenta TODOS os agentes seguintes**. Brief vago = saída vaga. Brief específico + com hipótese clara = saída cirúrgica.

Você não usa IA nesta fase — você **escreve em texto puro** o que sabe + o que assume + o que precisa descobrir.

## 2.2 Template Discovery Brief

Crie arquivo `discovery-brief.md` na pasta local com a estrutura:

```markdown
# Discovery Brief — [Nome do projeto/feature/produto]

## 1. Empresa (1 parágrafo)
[Nome] é [setor], [produto principal], [estágio: early/scale-up/enterprise],
[base de clientes], [diferencial central em 1 frase].

## 2. Problema a entender
[Em 1 parágrafo, descreve o problema OU oportunidade que você está
investigando. Tem que ser concreto, não genérico.]

❌ Ruim: "Melhorar engajamento dos usuários"
✅ Bom: "Usuários free não convertem pra paid mesmo após 30 dias
        de uso ativo. Hipótese: paywall mostra valor errado pro
        perfil que mais usa."

## 3. Hipótese inicial (palpite educado)
[O que você acha que é a solução, em 2-3 frases. Pode estar errado —
o discovery vai testar.]

## 4. Persona alvo deste discovery
[Quem você está discoverando PRA. Se a empresa atende várias personas,
escolhe 1-2 pra este discovery.]

- **Quem é:** [...]
- **Onde se encontra:** [...]
- **O que valoriza:** [...]
- **Vocabulário típico:** [...]
- **Como mensuramos sucesso pra ela:** [...]

## 5. Restrições conhecidas
- **Tempo:** [quando precisa estar em produção?]
- **Time disponível:** [PM solo? Designer dedicado? Eng com X sprints?]
- **Técnico:** [stack permitido, integrações obrigatórias]
- **Regulatório/Compliance:** [se aplicável]
- **Budget:** [se relevante]

## 6. Escopo
**IN (vai estar neste discovery):**
- [...]
- [...]

**OUT (não vai estar):**
- [...]
- [...]

**UNKNOWN (precisa descobrir se entra ou não):**
- [...]

## 7. Sucesso esperado deste discovery
Como vou saber que valeu a pena?
- [Métrica 1 de sucesso do discovery, não do produto]
- [Métrica 2]

Ex: "Sucesso = PRD aprovado em comitê de produto em até 3 semanas
com 2 alternativas de solução comparadas e Tese Executiva preparada
pro board."

## 8. Inputs externos disponíveis (pra IA usar)
Marque o que você TEM e vai subir no Knowledge:

- [ ] Reviews de App Store / Play Store
- [ ] Pesquisas G2 / Capterra (se B2B)
- [ ] NPS interno últimos 6 meses
- [ ] Tickets de suporte (top categorias)
- [ ] Analytics de produto (CSV exportado)
- [ ] Pesquisa qualitativa anterior (entrevistas)
- [ ] Benchmark de concorrentes existente
- [ ] Pesquisa de mercado paga (G2/Forrester/Gartner)
- [ ] Outros: [...]

## 9. Documentos da empresa pra contexto
- [ ] Estratégia / OKRs do trimestre
- [ ] Positioning statement / Tese da empresa
- [ ] Roadmap atual de produto
- [ ] Apresentação institucional / Pitch deck

## 10. Decisores e stakeholders
- **Sponsor deste discovery:** [nome + cargo + o que valoriza]
- **Tech Lead que vai implementar:** [nome + viés]
- **Designer parceiro:** [nome se tiver]
- **Comitê de produto que aprova:** [composição]
```

## 2.3 Setup do projeto Claude.ai

1. **https://claude.ai** → login
2. Sidebar → **+ New Project**
3. **Nome:** "Discovery — [seu projeto]"
4. **Custom Instructions** do projeto:
   ```
   Você faz parte do Squad Prism de discovery de produto.
   Sempre que precisar de contexto do discovery (problema, hipótese,
   restrições, persona, escopo), lê do arquivo `discovery-brief.md`
   no Knowledge.

   Sempre que precisar de contexto da empresa (estratégia, positioning,
   roadmap), lê dos arquivos institucionais que estiverem no Knowledge
   (estrategia.md, positioning.md, etc).

   Linguagem direta, evidência sempre antes de afirmação, NUNCA invente.
   Quando dado faltar, marca explicitamente e sugere onde buscar.
   ```
5. **Knowledge** → sobe:
   - `discovery-brief.md` (deste passo)
   - Documentos institucionais que você tem (estratégia, OKRs, positioning, roadmap)
   - Dados internos que tem (CSVs de NPS, analytics, etc)

### Teste final

Chat novo no projeto:
```
"Lê o discovery-brief.md e me resume em 5 bullets:
problema, hipótese, persona, escopo, sucesso esperado."
```

Se Claude responder corretamente: tá pronto pra Fase 1.

---

# Parte 3 — Fase 1 · Strategic Scan

> ⏱️ ~3-6h · 3 agentes em paralelo (pode rodar simultaneamente em chats separados).

## 3.1 Visão

Strategic Scan responde: **"o que o mundo externo está dizendo sobre este problema/espaço, e como minha empresa se posiciona nisso?"**

3 agentes:
1. **Strategist** — lê a estratégia da empresa, identifica gaps relativos ao discovery
2. **Competitor Mapper** — mapeia concorrentes diretos, indiretos e cross-nicho
3. **Pattern Hunter** — busca padrões de feature análogos em nichos distintos

Roda em **paralelo** — abre 3 chats novos no projeto, cola cada prompt, deixa rodar.

## 3.2 Agente 1 — Strategist

**Pra que serve:** identifica como o discovery se conecta (ou não) com a estratégia atual da empresa. Aponta gaps e tensões.

**Template completo:** `templates/01-strategist.md`

**Lê do Knowledge:** discovery-brief + documentos institucionais (estratégia, OKRs, positioning, roadmap)

**Saída:** `strategic-context.md`

## 3.3 Agente 2 — Competitor Mapper

**Pra que serve:** mapa competitivo cirúrgico. Não tabelinha genérica — análise por feature, pricing, posicionamento, GTM, com lacunas e oportunidades de diferenciação claras.

**Template completo:** `templates/02-competitor-mapper.md`

**Lê do Knowledge:** discovery-brief + strategic-context

**Saída:** `competitive-landscape.md`

**Fontes:** WebSearch (sites concorrentes, posts, reviews) + CSVs do Crunchbase/G2 se PM subir

## 3.4 Agente 3 — Pattern Hunter

**Pra que serve:** sai do confinamento do seu nicho. Identifica como problemas análogos foram resolvidos em outros mercados.

Exemplos:
- PM de fintech estudando "carteira" pode aprender com SaaS B2B estudando "workspace"
- PM de edtech estudando "engajamento" pode aprender com fitness apps estudando "habit loops"
- PM de marketplace estudando "trust" pode aprender com classified ads estudando "verified seller"

**Template completo:** `templates/03-pattern-hunter.md`

**Lê do Knowledge:** discovery-brief

**Saída:** `cross-nicho-patterns.md`

## 3.5 Consolidação da Fase 1

Após os 3 agentes rodarem, **salva os 3 outputs como arquivos separados** e sobe no Knowledge. Eles vão ser lidos pelo Synthesizer na Fase 3.

Não precisa fazer mais síntese aqui — o Synthesizer faz isso depois cruzando com Fase 2.

---

# Parte 4 — Fase 2 · User Deep Dive

> ⏱️ ~3-5h · 2 agentes em paralelo (Behavior Analyst é opcional).

## 4.1 Visão

User Deep Dive responde: **"o que o usuário REAL está dizendo, fazendo e precisando?"**

2 agentes:
1. **User Voice** — extrai voz pública do usuário (reviews, comunidades, NPS, suporte)
2. **Behavior Analyst** (opcional) — analisa dados internos de comportamento

## 4.2 Agente 4 — User Voice

**Pra que serve:** dor real do usuário em palavras do usuário. Não opinião do PM nem do designer — texto real de quem usa (ou usou) o produto/categoria.

**Template completo:** `templates/04-user-voice.md`

**Fontes:** reviews públicos (App Store, Play Store, G2, Capterra), comunidades (Reddit, Discord, Telegram), NPS interno se PM subir, tickets de suporte top se PM subir.

**Lê do Knowledge:** discovery-brief + opcionalmente dados internos (nps.csv, tickets-top.md)

**Saída:** `user-voice.md`

## 4.3 Agente 5 — Behavior Analyst (opcional)

**Pra que serve:** confronta o que o usuário DIZ (User Voice) com o que ele FAZ (analytics).

**Só faz sentido se PM subiu dados internos** no Knowledge — funil de conversão, retenção por coorte, eventos críticos, top features usadas.

**Template completo:** `templates/05-behavior-analyst.md`

**Lê do Knowledge:** discovery-brief + dados internos (analytics.csv, funnel.csv, retention.csv)

**Saída:** `behavior-analysis.md`

## 4.4 Quando pular Behavior Analyst

- Você não tem analytics interno (empresa muito early stage)
- O discovery é sobre produto que ainda não existe
- Dados internos têm baixa qualidade (tracking quebrado)

Nesses casos, **só User Voice basta**. O Synthesizer adianta na Fase 3 sem Behavior Analyst.

---

# Parte 5 — Fase 3 · Cross-Synthesis

> ⏱️ ~1-2h · 1 agente. Peça mais crítica do Prism.

## 5.1 Visão

Synthesizer responde: **"cruzando tudo que descobri (estratégia, competidores, padrões cross-nicho, voz do usuário, comportamento), quais são as oportunidades reais e quais hipóteses precisam ser validadas?"**

É o agente que **transforma 5 dossiês em insight acionável**. Sem isso, você tem montanha de pesquisa solta. Com isso, você tem **3-5 oportunidades priorizadas + hipóteses claras** que alimentam PRD e Validation Plan.

## 5.2 Agente 6 — Synthesizer

**Template completo:** `templates/06-synthesizer.md`

**Lê do Knowledge:**
- discovery-brief.md
- strategic-context.md (Agente 1)
- competitive-landscape.md (Agente 2)
- cross-nicho-patterns.md (Agente 3)
- user-voice.md (Agente 4)
- behavior-analysis.md (Agente 5, se houver)

**Saída:** `discovery-synthesis.md` em 6 seções:

1. **Diagnóstico cross** — o que aparece em ≥3 fontes (convergências fortes)
2. **3-5 oportunidades de produto priorizadas** — com evidência cruzada
3. **3 hipóteses críticas** — o que precisa ser testado antes de full build
4. **Anti-padrões** — o que NÃO fazer (rejeição cross-fontes)
5. **Tensões estratégicas** — onde a oportunidade conflita com estratégia atual ou recurso
6. **Resumo executivo Pirâmide** — pra alimentar PRD + Tese

> ⭐ Esse é o **arquivo mais valioso** do Prism. Alimenta PRD + Tese + Validation Plan.

---

# Parte 6 — Fase 4 · Definition

> ⏱️ ~3-5h · 1 agente obrigatório + 1 opcional.

## 6.1 Agente 7 — PRD Drafter (obrigatório)

**Pra que serve:** gera PRD completo no padrão Scale-up — pronto pra Eng + Design começarem.

**Template completo:** `templates/07-prd-drafter.md`

**Lê do Knowledge:**
- discovery-synthesis.md ⭐
- discovery-brief.md
- strategic-context.md
- user-voice.md

**Saída:** `prd.md` em 10 seções:

1. Contexto (1 parágrafo)
2. Problema (com evidência da voz do usuário)
3. Persona / usuário alvo
4. Solução proposta + 1-2 alternativas consideradas
5. Escopo (in / out / unknown)
6. Métricas de sucesso (input / output / outcome)
7. Riscos + mitigações
8. Dependências
9. Roadmap de validação (resumo do que vem no Agente 9)
10. Open questions (o que ainda precisa de decisão antes de codar)

## 6.2 Agente 8 — Decision Framer (opcional)

**Pra que serve:** transforma PRD em **Tese Executiva em Pirâmide** pra board/sponsors. PRD é pra construir. Tese é pra aprovar investimento.

**Quando rodar:** discovery requer aprovação de comitê/board pra investir recursos (sprints, hire, budget).

**Quando pular:** PM já tem mandato pra executar — vai direto pra PRD.

**Template completo:** `templates/08-decision-framer.md`

**Lê do Knowledge:** prd.md + discovery-synthesis.md

**Saída:** `tese-executiva.md` em 6 blocos Pirâmide:

1. Contexto (3 linhas)
2. Dado (matriz + 3 números-chave)
3. 3 opções (Status Quo / Solução A / Solução B)
4. Recomendação (1 frase + 2-3 argumentos)
5. O que está em jogo (impacto direto + indireto + custo de não fazer)
6. O que peço de volta (3 pedidos concretos)

---

# Parte 7 — Fase 5 · Validation Plan

> ⏱️ ~1-2h · 1 agente.

## 7.1 Por que existe

PRD aprovado não é garantia. Hipóteses centrais precisam ser **testadas antes de full build**. O Validation Plan diz **o que testar, como testar, com qual critério de sucesso, quanto custa**.

## 7.2 Agente 9 — Hypothesis Architect

**Template completo:** `templates/09-hypothesis-architect.md`

**Lê do Knowledge:** prd.md + discovery-synthesis.md

**Saída:** `validation-plan.md` com:

Para cada **hipótese crítica** (vem da Seção 3 do Synthesizer):

- **Tipo:** desirability / viability / feasibility (Strategyzer)
- **Hipótese explícita:** "Acreditamos que [X] porque [Y]"
- **Experimento sugerido:** [protótipo / wizard of oz / fake door / pesquisa / A/B / etc]
- **Critério de sucesso:** [número ou comportamento que valida/refuta]
- **Custo estimado:** [tempo de PM + Designer + Eng]
- **Tempo total:** [dias]
- **Riscos do experimento:** [...]

Output usável imediatamente em planning. Você sai com **3-5 experimentos claros + cronograma**.

---

# Parte 8 — Apresentação e execução

## 8.1 Apresentar PRD pro time

**Mesa formal de 1h:**

1. Tese Executiva (se rodou Agente 8) — 5 min de contexto
2. PRD — 15 min navegando seção por seção
3. Validation Plan — 10 min cronograma de experimentos
4. Q&A — 30 min

**Async (pra time distribuído):**

1. Manda os 3 docs via Slack 24-48h antes
2. Cria thread por seção pra dúvidas
3. Reunião só pra decisões controversas

## 8.2 Cadência depois do PRD aprovado

- **Daily:** PM acompanha experimentos do Validation Plan rodando
- **Weekly:** PM revisa hipóteses validadas/refutadas — atualiza PRD
- **Mensal:** PM apresenta resultado de Validation pro sponsor

## 8.3 Quando o discovery termina

Discovery termina quando:
- Todas as hipóteses críticas estão validadas OU refutadas com confiança
- PRD está estável (não muda mais sem novo dado)
- Time tem clareza de o que construir, na ordem, com qual ROI esperado

Aí entra em **build mode**. Prism só roda de novo se aparecer nova frente de discovery.

---

# Apêndices

## Apêndice A — Glossário

- **Discovery** — fase de entender problema/oportunidade ANTES de definir solução
- **Definition** — fase de escrever PRD/spec depois do discovery
- **Strategic Scan** — análise de estratégia + competidores + padrões cross-nicho
- **User Deep Dive** — análise de voz do usuário + comportamento
- **Synthesizer** — agente que cruza tudo e gera oportunidades priorizadas
- **PRD** — Product Requirements Document
- **Tese Executiva** — Pirâmide pra board decidir Go/No-Go
- **Validation Plan** — hipóteses + experimentos + critérios de sucesso
- **Hipótese (Strategyzer):** desirability (usuário quer?) / viability (negócio fecha?) / feasibility (a gente consegue construir?)
- **Pattern Hunter** — busca features análogas em nichos distintos
- **Pirâmide (Minto)** — formato Contexto → Dado → Opções → Recomendação → O que está em jogo → O que peço

## Apêndice B — FAQ tranquilizador

**P: E se Claude inventar dado?**
R: Todos os prompts proíbem inventar. Sempre verifica números/citações antes de levar pra decisores.

**P: E se a empresa não tem documentação interna estruturada?**
R: Foca em discovery-brief detalhado + dados públicos. Prism funciona mesmo sem estratégia formal escrita — o Strategist trabalha com o que tem.

**P: Quanto custa de Claude.ai por mês?**
R: Pro é US$20/mês. 1 mês é suficiente pra 1 discovery completo (Fases 0-5).

**P: Posso adaptar pra B2C ou DTC?**
R: Sim. Templates usam placeholders. PRD pode virar BRD (Business Requirements) sem grande adaptação.

**P: E se Eng não topar usar PRD gerado por IA?**
R: O PRD é só rascunho — PM revisa, valida com Tech Lead, faz refinamentos antes de apresentar. Trate como first draft, não como entrega final.

**P: Posso pular fases?**
R: Sim. Discovery de feature pequena pode pular Strategic Scan. Análise competitiva pura pode pular User Deep Dive. O Synthesizer adapta ao que tem.

**P: Funciona em inglês?**
R: Sim. Templates fáceis de traduzir.

**P: E se o discovery não tem hipótese clara no início?**
R: Comece pelo User Voice — extrai padrões da audiência, depois formula hipótese, aí roda Strategic Scan.

## Apêndice C — Troubleshooting

| Problema | Solução |
|---|---|
| PRD genérico | Discovery-brief estava vago. Refaz brief mais específico e roda Synthesizer + PRD de novo. |
| User Voice superficial | Subiu pouco dado público. Roda WebSearch mais agressiva ou cola transcripts brutos. |
| Synthesizer encontra "muita coisa" sem priorizar | Adiciona em Custom Instructions: "Priorize sinal forte > disperso. Cite ≥3 fontes por oportunidade." |
| Eng questiona viabilidade técnica do PRD | Re-roda PRD Drafter com restrições técnicas adicionadas ao brief. |
| Tese Executiva vaga | Pede refinamento focado: "Reescreve Bloco 4 com 3 argumentos defensáveis numericamente." |
| Decisões em Open Questions ficam abertas | É feature, não bug. Open Questions são pra resolver com sponsor antes de codar. |

## Apêndice D — Checklist por fase

### Fase 0
- [ ] `discovery-brief.md` escrito com todas as 10 seções
- [ ] Documentos institucionais subidos no Knowledge (se houver)
- [ ] Dados internos subidos (se houver)
- [ ] Projeto Claude criado com Custom Instructions
- [ ] Teste inicial OK

### Fase 1
- [ ] `strategic-context.md` salvo (output Agente 1)
- [ ] `competitive-landscape.md` salvo (output Agente 2)
- [ ] `cross-nicho-patterns.md` salvo (output Agente 3)
- [ ] Os 3 subidos no Knowledge

### Fase 2
- [ ] `user-voice.md` salvo (output Agente 4)
- [ ] `behavior-analysis.md` salvo (output Agente 5, se rodou)
- [ ] Subidos no Knowledge

### Fase 3
- [ ] `discovery-synthesis.md` salvo (output Agente 6) ⭐
- [ ] Subido no Knowledge

### Fase 4
- [ ] `prd.md` salvo (output Agente 7)
- [ ] `tese-executiva.md` salvo (output Agente 8, se rodou)
- [ ] Subidos no Knowledge

### Fase 5
- [ ] `validation-plan.md` salvo (output Agente 9)
- [ ] Subido no Knowledge
- [ ] Cronograma de experimentos definido

### Apresentação
- [ ] PRD apresentado pro time (sync ou async)
- [ ] Tese apresentada pro sponsor (se rodou)
- [ ] Validation Plan tem owner + datas

---

## 🏁 Fechamento

Prism comprime **2-3 meses de discovery senior em 1-2 semanas de execução solo**. Funciona porque a maior parte do tempo de PM em discovery é **síntese de informação textual** — exatamente o que LLMs fazem bem.

**O que esse manual te dá:**
- Vantagem de velocidade vs times que ainda fazem discovery 100% manual
- PRD defensável com evidência cruzada cross-fontes
- Tese executiva pronta pra board
- Plano de validação pra reduzir risco de full build
- Método replicável pra time inteiro adotar

**O que esse manual NÃO te dá:**
- Substituto pra conversas qualitativas com usuários reais (faça também)
- Garantia de produto bom (PRD é só ponto de partida)
- Substituto pra Tech Lead validando viabilidade
- Decisão de negócio (PRD informa, sponsor decide)

**Próximo passo depois deste manual:**

Se você completou Fase 5 — parabéns, você tem PRD + Tese + Validation Plan prontos. Apresenta, executa experimentos, mede, itera. Quando aparecer novo discovery, abre projeto novo no Claude e roda Prism de novo.

---

**Versão 1 · maio 2026**
**Construído originalmente em colaboração com Claude (Anthropic), testado primeiro em casos da Trix Investimentos.**

Dúvidas, refinamentos, casos específicos: itera com Claude usando o `manual.md` como Knowledge.
