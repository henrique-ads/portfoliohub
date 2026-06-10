# 🤝 Guia de Contribuição — PortfolioHUB

Obrigado por querer contribuir com o PortfolioHUB! Este guia explica como participar do projeto de forma organizada e eficiente.

---

## Como Contribuir

### 1. Fork e Clone

```bash
# Faça fork via GitHub UI, depois clone:
git clone https://github.com/SEU_USUARIO/portfoliohub.git
cd portfoliohub
```

### 2. Crie uma Branch

Sempre crie uma branch a partir de `main` com um nome descritivo:

```bash
git checkout -b feature/nome-da-funcionalidade
# ou
git checkout -b fix/descricao-do-bug
```

### 3. Faça suas Alterações

Siga as convenções de commit abaixo e mantenha as mudanças focadas.

### 4. Abra um Pull Request

- Preencha o template de Pull Request completamente
- Referencie a Issue relacionada com `Closes #numero`
- Aguarde a revisão de pelo menos 1 colaborador

---

## Convenção de Commits

Seguimos o padrão **Conventional Commits**:

```
tipo(escopo): descrição curta

feat: nova funcionalidade
fix: correção de bug
docs: mudança na documentação
style: formatação, sem mudança de lógica
refactor: refatoração de código
test: adição ou correção de testes
chore: tarefas de manutenção
```

**Exemplos:**
```bash
git commit -m "feat: adicionar listagem de repositórios GitHub"
git commit -m "fix: corrigir link quebrado no README"
git commit -m "docs: atualizar guia de instalação"
```

---

## Fluxo de Branches

```
main            → produção (protegida)
  └── develop   → desenvolvimento ativo
        └── feature/xxx  → novas funcionalidades
        └── fix/xxx      → correções
```

---

## Regras de Colaboração

- ✅ Descreva claramente o que sua contribuição faz
- ✅ Teste suas alterações antes de abrir o PR
- ✅ Mantenha PRs pequenos e focados
- ✅ Responda feedbacks de revisão em até 48h
- ❌ Não faça push direto para `main`
- ❌ Não inclua credenciais ou dados sensíveis
- ❌ Não altere arquivos de configuração sem discussão prévia

---

## Abrindo Issues

Use os templates disponíveis para:
- 🐛 **Bug Report** — reportar um problema encontrado
- ✨ **Feature Request** — sugerir uma nova funcionalidade

---

*Guia elaborado com apoio do Google Gemini para garantir boas práticas de colaboração.*
