# Template 00 — Discovery Brief
**Fase 0 · Você preenche — NÃO é prompt de IA**

Este é o documento mais importante do Prism. Alimenta TODOS os 9 agentes seguintes. Brief vago = saídas vagas. Brief específico + hipótese clara = saída cirúrgica.

---

## Como usar

1. Copia o template abaixo
2. Salva como `discovery-brief.md` na sua pasta local
3. Preenche cada seção com cuidado (~1-2h)
4. Sobe no Knowledge do projeto Claude.ai
5. Próximo passo: agentes 01-09 leem dele

---

## Template (copia e preenche)

```markdown
# Discovery Brief — [Nome do projeto / feature / produto]

## 1. Empresa (1 parágrafo)
[Nome] é [setor/categoria], [produto principal], [estágio: early /
scale-up / enterprise], [base de clientes], [diferencial central
em 1 frase].

Exemplo: "Trix Investimentos é fintech BR de FIIs, app a partir
de R$150, scale-up com ~2.000 clientes, diferencial: carteira
pré-montada por persona OKIAR pra investidor iniciante-intermediário."

## 2. Problema a entender
[1 parágrafo concreto. NÃO genérico.]

❌ Ruim: "Melhorar engajamento dos usuários"
✅ Bom: "Usuários free não convertem pra paid mesmo após 30 dias de
        uso ativo. Hipótese: paywall mostra valor errado pro perfil
        que mais usa."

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
- **Técnico:** [stack permitido, integrações obrigatórias, débito técnico]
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
Como vou saber que valeu a pena? [sucesso do discovery, não do produto]

- [Métrica 1]
- [Métrica 2]

Exemplo: "Sucesso = PRD aprovado em comitê de produto em até 3 semanas
com 2 alternativas de solução comparadas e Tese Executiva preparada
pro board."

## 8. Inputs externos disponíveis
Marque o que VOCÊ TEM e vai subir no Knowledge:

- [ ] Reviews de App Store / Play Store
- [ ] Pesquisas G2 / Capterra (se B2B SaaS)
- [ ] NPS interno últimos 6 meses
- [ ] Tickets de suporte (top categorias)
- [ ] Analytics de produto (CSV exportado de Mixpanel/Amplitude/GA)
- [ ] Pesquisa qualitativa anterior (entrevistas)
- [ ] Benchmark de concorrentes existente
- [ ] Pesquisa de mercado paga (G2 / Forrester / Gartner / IDC)
- [ ] Crunchbase dados de funding/headcount
- [ ] SimilarWeb tráfego de concorrentes
- [ ] Outros: [...]

## 9. Documentos da empresa pra contexto (sobe no Knowledge se tiver)

- [ ] Estratégia / OKRs do trimestre
- [ ] Positioning statement / Tese da empresa
- [ ] Roadmap atual de produto
- [ ] Apresentação institucional / Pitch deck
- [ ] Brand guidelines / Tom de voz
- [ ] Comunicação ao mercado (releases, blog corporativo)
- [ ] Códigos / classificações internas (ex: personas proprietárias)

## 10. Decisores e stakeholders

- **Sponsor deste discovery:** [nome + cargo + o que valoriza]
- **Tech Lead que vai implementar:** [nome + viés técnico conhecido]
- **Designer parceiro:** [nome se tiver]
- **Comitê de produto que aprova:** [composição]
- **Áreas afetadas:** [Mkt? Vendas? Atendimento? Compliance?]

## 11. Decisão necessária ao final do discovery
[Que decisão concreta precisa sair do discovery?]

Exemplos:
- "Go/No-Go pra construir feature X"
- "Escolher entre solução A vs B"
- "Aprovar investimento de N sprints"
- "Definir GTM da feature já decidida"
- "Validar se mercado pede produto novo"

## 12. Anti-objetivos (o que NÃO é o discovery)
[O que você NÃO está investigando — pra alinhar expectativa do sponsor]

Exemplo: "Não é redesign do app inteiro. Não é definição de pricing."
```

---

## ✅ Checklist antes de avançar pra Fase 1

- [ ] Todas as 12 seções preenchidas (mesmo que algumas estejam vazias intencionalmente)
- [ ] Problema descrito em frase concreta (NÃO genérico)
- [ ] Hipótese inicial explícita (mesmo que você ache que vai mudar)
- [ ] Persona definida com vocabulário
- [ ] Sucesso do discovery mensurável
- [ ] Documentos institucionais subidos no Knowledge (os que tem)
- [ ] Dados internos subidos (os que tem)
- [ ] Decisão final clara (o que precisa sair do discovery)

---

## 💡 Dica de qualidade

Antes de avançar, **lê seu próprio brief em voz alta**. Se sentir alguma seção vaga, refaz. O brief vai ser referenciado dezenas de vezes pelos 9 agentes — vale gastar 1h extra aqui pra economizar 10h de retrabalho depois.

Se possível: **mostra o brief pra 1 colega senior** e pede pra ele/ela apontar o que está confuso. 30 min de revisão externa salva horas.

---

## Próximo passo

Template **01 — Strategist** em chat NOVO no projeto.
