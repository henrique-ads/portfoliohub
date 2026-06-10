# 🔒 Política de Segurança — PortfolioHUB

## Versões Suportadas

| Versão | Suporte de Segurança |
|--------|----------------------|
| 1.0.x  | ✅ Suportada          |
| < 1.0  | ❌ Sem suporte        |

---

## Reportando uma Vulnerabilidade

Se você encontrou uma vulnerabilidade de segurança no PortfolioHUB, **não abra uma Issue pública**. Em vez disso:

1. Envie um e-mail diretamente para o mantenedor do projeto
2. Descreva a vulnerabilidade com detalhes (tipo, impacto, passos para reproduzir)
3. Aguarde a confirmação em até **72 horas**
4. A correção será aplicada e uma nova versão publicada

---

## Políticas de Segurança Implementadas

### Autenticação
- Autenticação em dois fatores (2FA) obrigatória para todos os colaboradores
- Uso de SSH Keys para operações Git (ao invés de senha)
- Personal Access Tokens com escopo mínimo e data de expiração

### Controle de Acesso
- Princípio do menor privilégio aplicado a todos os perfis
- Branch `main` protegida — nenhum push direto permitido
- Pull Requests exigem pelo menos 1 revisão aprovada antes do merge
- Apenas o Owner pode aprovar mudanças em arquivos de configuração críticos

### Proteção de Dados
- Nenhuma credencial, chave de API ou senha deve ser commitada
- Arquivo `.gitignore` configurado para excluir `.env`, `.env.local`, `*.key`, `*.pem`
- GitHub Secrets utilizado para todas as variáveis sensíveis de ambiente
- Dependabot habilitado para alertas automáticos de vulnerabilidades em dependências

### Auditoria
- Log de acesso e atividades monitorado via GitHub Audit Log
- Revisão periódica de colaboradores e permissões
- Alertas de segurança do GitHub habilitados

---

## Boas Práticas para Colaboradores

```bash
# NUNCA faça isso:
git add .env
git commit -m "add config"  # com credenciais no código

# SEMPRE faça isso:
echo ".env" >> .gitignore
git add .gitignore
# Use variáveis de ambiente ou GitHub Secrets
```

---

*Política definida com apoio do Google Gemini como guia de melhores práticas de segurança.*
