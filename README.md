# 🎓 Aula de Git & CI/CD - Fatec

Este repositório registra os passos práticos realizados durante a aula de Controle de Versão, cobrindo desde a configuração inicial de identidade até o deploy de arquivos para o GitLab.

## 🛠️ Tecnologias e Ferramentas

  * **Controle de Versão:** Git
  * **Ambiente:** PowerShell (Windows)
  * **Repositório Remoto:** GitLab
  * **Frontend:** HTML, CSS e JavaScript

-----

## 📝 Diário de Bordo (Workflow)

### 1\. Identificação e Primeiro Erro

Ao iniciar o projeto, tentei realizar um commit, mas o Git impediu a ação por falta de identificação do autor (*Author identity unknown*). Isso é comum em máquinas de laboratório ou novas instalações.

**Ação:** Configurei o e-mail e nome localmente para este repositório.

![Texto Alternativo](images/1.png)

> *Legenda: Verificação de status inicial e configuração de `user.email` e `user.name`.*

-----

### 2\. Adição, Commit e Push

Com a identidade resolvida, segui o fluxo padrão para salvar as alterações da página "Olá Professor".

  * **Add:** Adicionei todos os novos arquivos da pasta `GIT/`.
  * **Commit:** Registrei a mudança com uma mensagem clara (`feat: página olá professor...`).
  * **Push:** Enviei os arquivos para o GitLab.

  ![Texto Alternativo](images/2.png)

> *Legenda: Finalização do ciclo de desenvolvimento e envio para a branch main.*

-----

## 📂 Arquivos Gerenciados

Durante a aula, os seguintes arquivos foram versionados:

  * `index.html` e `style.css`: Estrutura e estilo da página.
  * `app.js`: Comportamentos dinâmicos.
  * `.gitignore`: Filtro de arquivos que não devem subir para o servidor.

-----

### 💡 Comandos Principais Utilizados

```bash
# Verificar o que foi alterado
git status

# Configurar quem você é
git config user.email "seu-email@exemplo.com"
git config user.name "Seu Nome"

# Salvar e Enviar
git add .
git commit -m "sua mensagem"
git push origin main
```

-----

**Desenvolvido por:** Felipe Shimizu  
**Curso:** Desenvolvimento de Software Multiplataforma

-----