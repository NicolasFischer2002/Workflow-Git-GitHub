# 📘 Workflow — Git/GitHub

---

## 🧭 Sumário

1. [Configuração do Git](#configuracao-do-git)
2. [Configuração do SSH](#configuracao-do-ssh)
3. [Criar projeto local e publicar no GitHub](#criar-projeto-local-e-publicar-no-github)
4. [Clonar um projeto do GitHub](#clonar-um-projeto-do-github)
5. [Criar branch local e publicar no GitHub](#criar-branch-local-e-publicar-no-github)
6. [Fluxo de trabalho nas branches](#fluxo-de-trabalho-nas-branches)
7. [Push vs PR](#push-vs-pr)
8. [Conflitos de merge](#conflitos-de-merge)
9. [Ver diferenças entre arquivos](#ver-diferencas-entre-arquivos)
10. [Resumo rápido](#resumo-rapido)

---

## <a id="configuracao-do-git"></a>⚙️ Configuração do Git

### Verificar instalação

```bash
git --version # verifica se o Git está instalado e mostra a versão
```

### Configuração global da identidade

```bash
git config --global user.name "Seu Nome" # define o nome usado nos commits
git config --global user.email "seu_email@example.com" # define o e-mail usado nos commits
git config --global init.defaultBranch main # define main como branch padrão ao criar repositórios
git config --global core.autocrlf true # ajusta finais de linha no Windows
```

### Conferir configurações

```bash
git config --list # mostra todas as configurações ativas do Git
```

**Boas práticas:**
- configurar `user.name` e `user.email` uma vez por máquina
- usar `main` como branch principal
- manter `core.autocrlf true` no Windows para evitar problemas de CRLF/LF

---

## <a id="configuracao-do-ssh"></a>🔐 Configuração do SSH

### Gerar chave SSH

```bash
ssh-keygen -t ed25519 -C "seu_email@example.com" # gera uma chave SSH moderna
```

- Enter
- Criar uma senha segura

### Iniciar o agente e adicionar a chave

```bash
eval "$(ssh-agent -s)" # inicia o agente SSH na sessão atual
ssh-add ~/.ssh/id_ed25519 # adiciona a chave privada ao agente SSH
```

### Verificações úteis

```bash
ssh-add -l # lista as chaves carregadas no ssh-agent
ls ~/.ssh # mostra os arquivos da pasta .ssh
```

### Copiar a chave pública para o GitHub

```bash
cat ~/.ssh/id_ed25519.pub | clip # copia a chave pública para a área de transferência
```

Depois, no GitHub:
- `Settings` → `SSH and GPG keys`
- `New SSH key`
- cole a chave pública e salve

### Testar conexão

```bash
ssh -T git@github.com # testa a autenticação SSH com o GitHub
```

### Configuração opcional para múltiplas contas

```text
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
```

**Boas práticas:**
- preferir SSH em vez de HTTPS
- usar uma passphrase na chave
- manter aliases separados se houver múltiplas contas

---

## <a id="criar-projeto-local-e-publicar-no-github"></a>🏗️ Criar projeto local e publicar no GitHub

### 1) Criar a pasta do projeto

```bash
mkdir meu-projeto # cria a pasta do projeto
cd meu-projeto # entra na pasta do projeto
```

### 2) Inicializar o repositório

```bash
git init # cria um repositório Git local na pasta atual
```

### 3) Criar arquivos iniciais

```bash
New-Item README.md # cria o arquivo de documentação inicial
New-Item .gitignore # cria o arquivo de exclusão de arquivos desnecessários
```

### 4) Verificar o estado do repositório

```bash
git status # mostra arquivos alterados, staged e não rastreados
```

### 5) Adicionar arquivos

```bash
git add . # adiciona todos os arquivos ao staging
```

### 6) Criar o primeiro commit

```bash
git commit -m "Initial commit" # cria o primeiro snapshot do projeto
```

### 7) Definir a branch principal

```bash
git branch -M main # renomeia a branch atual para main
```

### 8) Criar o repositório no GitHub e enviar (Pode ser necessário fazer login)

```bash
gh repo create meu-projeto --public --source=. --remote=origin --push # cria o repo no GitHub, configura origin e faz push
```

- Necessário ter o CLI do GitHub instalado

**Esse comando substitui:**
- criar o repositório manualmente no site
- `git remote add origin ...`
- `git push -u origin main`

**Boas práticas:**
- criar o repositório remoto vazio
- manter o nome local e remoto alinhados
- usar `--private` quando o projeto não for público

### 9) Fazer o login

```bash
gh auth login
```

- Selecionar opção de login via GitHub
- SSH
- Apontar SSH
- Adicionar o nome da chave SSH definida no GitHub
- Login with a web browser
- Efetuar login e confirmações via browser
- Aguardar alguns segundos

```bash
gh auth status
```

---

## <a id="clonar-um-projeto-do-github"></a>🌀 Clonar um projeto do GitHub

### 1) Entrar na pasta onde os projetos ficam armazenados

```bash
cd ~/projects # entra na pasta onde ficam os projetos
```

### 2) Clonar o repositório

```bash
git clone git@github.com:SEU_USUARIO/nome-do-repo.git # clona o repositório remoto via SSH
cd nome-do-repo # entra na pasta do repositório clonado
```

### 3) Conferir o estado e os remotes

```bash
git status # mostra o estado atual do repositório
git remote -v # mostra as URLs dos remotes configurados
```

**Boas práticas:**
- clonar sempre via SSH
- conferir o `origin` logo após clonar
- trabalhar sempre em branch, nunca diretamente na `main`

---

## <a id="criar-branch-local-e-publicar-no-github"></a>🌿 Criar branch local e publicar no GitHub

### Padrão de nomes de branch

| Tipo | Prefixo | Exemplo |
|---|---|---|
| Feature | `feature/` | `feature/login-api` |
| Bugfix | `bugfix/` | `bugfix/fix-null-user` |
| Hotfix | `hotfix/` | `hotfix/fix-prod-crash` |
| Refactor | `refactor/` | `refactor/user-service` |

### 1) Atualizar a main local

```bash
git checkout main # muda para a branch principal
git pull origin main # atualiza a branch local com a versão remota
```

### 2) Criar a branch

```bash
git checkout -b feature/login-api # cria e já troca para a nova branch
git branch # lista as branches locais e destaca a atual
```

### 3) Publicar a branch no GitHub

```bash
git push -u origin feature/login-api # envia a branch e configura tracking com o remoto
```

Depois disso:

```bash
git push # envia novas alterações para a mesma branch remota
```

**Boas práticas:**
- nomear branches com prefixo + contexto
- usar nomes curtos e objetivos
- evitar branch muito longa ou genérica

---

## <a id="fluxo-de-trabalho-nas-branches"></a>🛠️ Fluxo de trabalho nas branches

### 1) Fazer alterações

```bash
git status # mostra quais arquivos foram alterados
```

### 2) Adicionar arquivos ao staging

```bash
git add . # adiciona todas as alterações
git add LoginService.cs # adiciona apenas um arquivo específico
```

### 3) Criar commits

```bash
git commit -m "feat: add login endpoint" # cria commit de nova funcionalidade
git commit -m "fix: handle null user on login" # cria commit de correção
```

### Padrão de mensagens recomendado

- `feat:` nova funcionalidade
- `fix:` correção de bug
- `refactor:` refatoração
- `chore:` tarefa técnica

### 4) Enviar mudanças para o GitHub

```bash
git push # envia os commits para a branch remota
```

### 5) Criar Pull Request

```bash
gh pr create --base main --head feature/login-api --title "feat: login API" --body "Adds login endpoint" # cria o PR no GitHub
```

### 6) Listar e revisar PRs

```bash
gh pr list # lista PRs abertos
gh pr view # mostra os detalhes do PR atual
```

### 7) Fazer merge do PR

```bash
gh pr merge --merge # faz o merge do PR na main
```

### 8) Limpeza após merge

```bash
git checkout main # volta para a main
git pull origin main # atualiza a main local
git branch -d feature/login-api # remove a branch local já mesclada
git push origin --delete feature/login-api # remove a branch remota
```

**Boas práticas:**
- fazer commits pequenos e objetivos
- manter a branch sincronizada com a `main`
- abrir PR para revisão mesmo em tarefas simples
- apagar a branch após o merge

---

## <a id="push-vs-pr"></a>🔁 Push vs PR

| Ação | Push | Pull Request |
|---|---:|---:|
| Envia código | ✅ Sim | ❌ Não |
| Cria branch no GitHub | ✅ Sim | ❌ Não |
| Integra na `main` | ❌ Não | ✅ Sim, após merge |
| Permite revisão | ❌ Não | ✅ Sim |
| Permite validação de CI/CD | ❌ Não | ✅ Sim |

### Fluxo mental correto

1. Trabalhar localmente
2. Fazer commit
3. Fazer push → envia o código
4. Abrir PR → solicitar revisão e integração
5. Fazer merge → integrar na `main`

**Regra de ouro:** `push` envia; `PR` integra.

---

## <a id="conflitos-de-merge"></a>⚠️ Conflitos de merge

### O que é

Conflito acontece quando o Git não consegue mesclar automaticamente duas alterações.

### Cenários comuns
- duas pessoas alteraram a mesma linha
- a branch ficou desatualizada
- mudanças incompatíveis no mesmo arquivo

### Onde ocorre
- ao fazer `git pull`
- ao fazer `git push`
- ao criar ou concluir um PR

### Como resolver

#### 1) Ver o estado do repositório

```bash
git status # mostra arquivos em conflito e o estado atual
```

#### 2) Atualizar as referências remotas

```bash
git fetch origin # baixa as referências mais recentes do remoto sem alterar a branch local
```

#### 3) Trazer a main para a branch

```bash
git merge origin/main # mescla a main atual na branch atual
```

#### 4) Resolver o arquivo manualmente

O Git marca o conflito assim:

```text
<<<<<<< HEAD
sua alteração local
=======
alteração vinda do remoto
>>>>>>> origin/main
```

Remova os marcadores, escolha a versão correta e salve o arquivo.

#### 5) Marcar como resolvido

```bash
git add nome-do-arquivo # marca o arquivo como resolvido
git add . # marca todos os arquivos resolvidos
```

#### 6) Finalizar o merge

```bash
git commit # finaliza o merge após a resolução
```

#### 7) Enviar novamente

```bash
git push # envia a branch atualizada
```

### Cancelar o merge, se necessário

```bash
git merge --abort # cancela o merge em andamento e volta ao estado anterior
```

**Boas práticas:**
- resolver conflito localmente
- entender a intenção funcional antes de escolher o código
- testar após a resolução
- evitar branch muito desatualizada

---

## <a id="ver-diferencas-entre-arquivos"></a>🔍 Ver diferenças entre arquivos

### Diferenças no working tree

```bash
git diff # mostra diferenças entre arquivos alterados e o último commit
```

### Diferenças já adicionadas ao staging

```bash
git diff --staged # mostra o que vai entrar no próximo commit
```

### Diferença de um arquivo específico

```bash
git diff nome-do-arquivo # mostra alterações apenas de um arquivo
```

### Diferença entre branches

```bash
git diff main # compara a branch atual com a main
```

### Resumo das mudanças

```bash
git diff --stat # mostra um resumo das alterações por arquivo
git diff --name-only # lista apenas os nomes dos arquivos alterados
```

**Boas práticas:**
- revisar o diff antes do commit
- revisar o diff antes do PR
- usar diff para entender conflitos

---

## <a id="resumo-rapido"></a>🧩 Resumo rápido

### Configuração do Git

```bash
git --version # verifica se o Git está instalado
git config --global user.name "Seu Nome" # define o nome dos commits
git config --global user.email "seu_email@example.com" # define o e-mail dos commits
git config --global init.defaultBranch main # define main como branch padrão
git config --global core.autocrlf true # ajusta finais de linha no Windows
git config --list # mostra as configurações atuais
```

### Configuração do SSH

```bash
ssh-keygen -t ed25519 -C "seu_email@example.com" # gera a chave SSH
eval "$(ssh-agent -s)" # inicia o agente SSH
ssh-add ~/.ssh/id_ed25519 # adiciona a chave ao agente
cat ~/.ssh/id_ed25519.pub | clip # copia a chave pública
ssh -T git@github.com # testa a conexão com o GitHub
```

### Projeto local e publicação

```bash
mkdir meu-projeto # cria a pasta
cd meu-projeto # entra na pasta
git init # inicia o repositório local
touch README.md # cria README
touch .gitignore # cria .gitignore
git add . # adiciona arquivos
git commit -m "Initial commit" # cria o primeiro commit
git branch -M main # define a branch principal
gh repo create meu-projeto --public --source=. --remote=origin --push # cria e publica o repositório
```

### Clonagem

```bash
git clone git@github.com:SEU_USUARIO/nome-do-repo.git # clona o repositório
cd nome-do-repo # entra no repositório
git remote -v # mostra os remotes
```

### Branch + trabalho

```bash
git checkout main # vai para a main
git pull origin main # atualiza a main
git checkout -b feature/login-api # cria a branch
git add . # adiciona alterações
git commit -m "feat: add login endpoint" # cria o commit
git push -u origin feature/login-api # publica a branch
gh pr create --base main --head feature/login-api --title "feat: login API" --body "Adds login endpoint" # abre o PR
gh pr merge --merge # faz o merge do PR
git branch -d feature/login-api # remove a branch local
git push origin --delete feature/login-api # remove a branch remota
```

### Conflitos e diferenças

```bash
git status # mostra o estado atual
git fetch origin # atualiza referências remotas
git merge origin/main # traz a main para a branch
git add . # marca resolução
git commit # finaliza o merge
git push # envia as alterações
git diff # mostra diferenças
git diff --staged # mostra diferenças já preparadas
```
