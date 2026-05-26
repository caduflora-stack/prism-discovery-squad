# Como publicar o Prism no GitHub

> Guia passo-a-passo pra subir esta pasta como repositório público. ~10 minutos.

---

## Pré-requisitos

- [ ] Conta GitHub (https://github.com/signup)
- [ ] Git instalado (`git --version` no terminal)
- [ ] Editor de texto pra ajustes finais

---

## Etapa 1 — Ajustes finais (5 min)

### 1.1 Personaliza README.md
Ajusta:
- Link do seu LinkedIn no rodapé
- Adiciona menção a casos onde já testou (Trix etc) se quiser
- Confere nome do repositório

### 1.2 Confere arquivos sensíveis
NÃO deve subir:
- ❌ `discovery-brief.md` específico
- ❌ `contexto-empresa.md` específico
- ❌ Outputs de PRD/synthesis específicos
- ❌ Pasta `dados-internos/` com analytics

`.gitignore` já filtra isso. Confere com `git status` antes de commitar.

### 1.3 (Opcional) Move pra pasta com nome do repo
```powershell
Move-Item "C:\Users\CarlosFloraTRX\prism" "C:\Users\CarlosFloraTRX\prism-discovery-squad"
cd "C:\Users\CarlosFloraTRX\prism-discovery-squad"
```

---

## Etapa 2 — Criar repo no GitHub (2 min)

1. https://github.com/new
2. **Repository name:** `prism-discovery-squad` (ou nome escolhido)
3. **Description:** "Squad de 9 agentes IA pra discovery de produto. Reduz meses de pesquisa a dias."
4. **Public** ✅
5. **NÃO marca** "Add README/.gitignore/license" — já temos
6. Create repository
7. Anota a URL

---

## Etapa 3 — Configurar Git local (1 min, primeira vez)

```powershell
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

---

## Etapa 4 — Subir conteúdo (3 min)

```powershell
cd "C:\Users\CarlosFloraTRX\prism"   # ou nome da pasta

git init
git add .
git status   # confere o que vai subir
git commit -m "v1 — Prism, Squad de 9 agentes IA pra Discovery de Produto"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/prism-discovery-squad.git
git push -u origin main
```

Primeira vez: GitHub pede Personal Access Token (não senha). Gera em https://github.com/settings/tokens com escopo `repo`.

---

## Etapa 5 — Verificar (1 min)

1. Acessa o repo no GitHub
2. Confere README.md renderizado
3. Verifica que arquivos confidenciais NÃO subiram
4. Clica em alguns templates pra ver formatação

---

## Etapa 6 — Promover

- **Tags do GitHub:** `discovery`, `product-management`, `ai-agents`, `claude`, `prd`, `pm-tools`, `brazilian-pt`
- **Compartilha no LinkedIn:** usa `linkedin-light.html` exportado como PDF/imagem
- **Pinned no perfil pessoal:** Settings → Pinned repositories

---

## Mover pra conta pessoal depois

Se subiu de conta corporativa:
1. Settings do repo → Danger Zone → **Transfer ownership**
2. Aceita no email da conta pessoal
3. URL nova: `github.com/SEU-USUARIO-PESSOAL/prism-discovery-squad`

---

## 🆘 Travou?

- **Permission denied:** configura Personal Access Token
- **Remote already exists:** `git remote remove origin` e refaz
- **Rejected non-fast-forward:** `git pull origin main --rebase && git push`

---

**Pronto.** Em ~10 min o Prism vira repositório público, descobrível, linkável.
