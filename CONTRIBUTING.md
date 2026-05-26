# Contribuindo com o Prism

Obrigado por considerar contribuir. Pull requests bem-vindos.

## Tipos de contribuição valiosa

### 🌍 Adaptações de idioma
Original em PT-BR. Versões em EN, ES, FR são bem-vindas. Mantém estrutura de pastas e nomes de arquivos em inglês.

Padrão: `manual.en.md` ou pastas separadas (`/en/`, `/es/`).

### 📁 Casos de uso (exemplos)
Aplicou o Prism em um discovery real? Adiciona em `exemplos/`:

```
exemplos/
  └── seu-caso/
      ├── README.md           ← contexto + resultado em 1 página
      ├── discovery-brief.md  ← (anonimize se sensível)
      └── (outros outputs anonimizados)
```

Anonimize dados sensíveis: nomes de clientes, números financeiros confidenciais, code names internos.

### ✨ Melhorias nos prompts dos agentes
Variação que funcionou melhor pro seu caso? Submete com:
- Diff claro (qual agente, qual mudança)
- Explicação do trade-off
- Caso de uso onde a mudança ajudou

### 🤖 Novos agentes
Identificou agente que faria sentido no Squad mas não tem? Submete com:
- Propósito do agente
- Onde entra no fluxo (fase + dependência)
- Template completo seguindo o padrão dos existentes
- Caso real de uso

### 🔌 Variantes pra outras IAs
Original usa Claude.ai (Projects + Knowledge). Variantes:
- GPT-4 / GPT-5 (Custom GPTs)
- Gemini (NotebookLM)
- Mistral
- Combinações híbridas (ex: Strategist no GPT, Synthesizer no Claude)

Cria pasta `variantes/[ia]/`.

### 🐛 Correções de bugs / typos
Manual longo tem typos. PRs pequenos são ótimos.

### 📊 Integrações com fontes de dados
Templates ou scripts pra puxar dados de:
- App Store / Play Store (reviews)
- G2 / Capterra (B2B SaaS)
- Crunchbase (concorrência + funding)
- SimilarWeb / Statista (mercado)
- Reddit (subreddits)

---

## Como submeter

1. Fork do repo
2. Branch nova (`git checkout -b minha-contribuicao`)
3. Faça as alterações
4. Commit com mensagem clara
5. Push pro seu fork
6. PR aqui — explica o que mudou e por quê

---

## O que NÃO entra

- Conteúdo proprietário/confidencial sem anonimização
- Promoção de SaaS específico sem valor metodológico aberto
- Mudanças que tornam Prism menos universal ou mais dependente de ferramenta paga específica
- PRs sem contexto/justificativa

---

## Código de conduta

Respeito sempre. Discussões técnicas são bem-vindas — ataques pessoais não.

Dúvidas: abre Issue antes de gastar tempo escrevendo PR grande.
