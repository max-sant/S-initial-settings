# Configurando o ambiente

- [Atualização do Sistema](#atualização-do-sistema)
- [Git](#git)
  - [Inicializando o Git em um projeto](#inicializando-o-git-em-um-projeto)
  - [Criar um novo repositório no GitHub](#criar-um-novo-repositório-no-github)
  - [Criação de chave SSH para utilização do github](#criação-de-chave-ssh-para-utilização-do-github)
  - [Clonar repositório do GitHub](#clonar-repositório-do-github)
  - [Guia de Comandos Git para Uso Cotidiano](#guia-de-comandos-git-para-uso-cotidiano)
  - [Automação de commits](#automação-de-commits)
  - [Boas Práticas de Commits Estruturados (Conventional Commits)](#boas-práticas-de-commits-estruturados-conventional-commits)
- [Comandos terminal](#comandos-terminal)
- [Docker](#docker)
  - [Instalação do Docker (Windows, Linux e macOS)](#instalação-do-docker-windows-linux-e-macos)
  - [Comandos Docker que serão usados frequentemente](#comandos-docker-que-serão-usados-frequentemente)

### Atualização do Sistema

~~~bash
# Código Bash

sudo apt update
sudo apt upgrade
~~~

## Git

### Sobre

O Git é um sistema de controle de versão distribuído, o que significa que cada usuário tem uma cópia completa do repositório de código em seu próprio computador. Ele foi criado por Linus Torvalds em 2005, o mesmo criador do kernel do Linux, para ajudar no desenvolvimento do Linux.

A necessidade surgiu quando os desenvolvedores do kernel Linux não estavam satisfeitos com as opções de controle de versão disponíveis na época. O principal problema era que outros sistemas de controle de versão centralizados não conseguiram lidar bem com o volume e a complexidade do desenvolvimento do kernel do Linux, que envolvia uma grande quantidade de ramificações e contribuições de desenvolvedores em todo o mundo.

Assim, Linus Torvalds desenvolveu o Git como uma solução distribuída e eficiente para esses desafios específicos. Ele permite que os desenvolvedores trabalhem de forma independente em suas próprias cópias locais do repositório, enquanto ainda podem colaborar e sincronizar suas alterações com outros desenvolvedores de forma eficiente. Desde então, o Git se tornou o sistema de controle de versão padrão para uma ampla variedade de projetos de software, devido à sua robustez, velocidade e flexibilidade.

Na prática, o Git funciona seguindo alguns conceitos-chave:

1. Repositório: O Git gerencia um repositório, que é basicamente um diretório onde seus arquivos e histórico de alterações são armazenados.
2. Snapshot: Em vez de armazenar apenas as alterações feitas em cada arquivo, o Git armazena instantâneos (snapshots) de todo o sistema de arquivos em determinados pontos no tempo. Isso significa que ele captura o estado completo do projeto a cada commit.
3. Commits: Um commit é uma alteração no seu projeto. Cada commit no Git é como uma foto do seu código em um determinado momento. Cada commit tem um hash único que o identifica.
4. Branches (ramificações): O Git permite que você crie ramificações do seu código. Isso é útil para desenvolver novos recursos ou corrigir bugs sem afetar o código principal. As ramificações no Git são leves e rápidas de criar.
5. Merging (fundir): Depois de trabalhar em uma ramificação e estar satisfeito com as alterações, você pode fundir (merge) essa ramificação de volta à ramificação principal (geralmente a master ou main).
6. Remoto: Além do seu repositório local, você pode ter um repositório remoto, como no GitHub, GitLab ou Bitbucket. Isso permite colaboração e compartilhamento de código com outras pessoas.

O fluxo de trabalho típico com o Git envolve:

- Clonar um repositório: Criar uma cópia local de um repositório remoto.
- Fazer alterações nos arquivos.
- Adicionar as alterações ao índice (staging area).
- Confirmar (commit) as alterações no repositório local.
- Enviar (push) as alterações para um repositório remoto.
- Atualizar (pull) seu repositório local com as alterações de um repositório remoto.
- Gerenciar ramificações para desenvolvimento de recursos separados.
- Fundir (merge) ramificações quando as alterações estiverem prontas.

### Instalação

Para instalar o Git no Windows e no Linux, siga estas instruções:

No Windows:

1. Baixe o instalador do Git para Windows no site oficial: [Git for Windows](https://gitforwindows.org/).
2. Execute o instalador baixado e siga as instruções do assistente de instalação.
3. Durante a instalação, você pode optar por usar as configurações padrão ou personalizá-las de acordo com suas preferências.
4. Após a conclusão da instalação, abra o prompt de comando (cmd) e verifique se o Git foi instalado corretamente executando o comando `git --version`.

No Linux:

1. A maioria das distribuições Linux já vem com o Git pré-instalado. No entanto, se não estiver instalado ou se você quiser garantir que tenha a versão mais recente, você pode instalar usando o gerenciador de pacotes da sua distribuição.
    - Para sistemas baseados em Debian (como Ubuntu, Debian), você pode usar o apt:

    ~~~bash
    sudo apt update
    sudo apt install git
    ~~~

    - Para sistemas baseados em Red Hat (como Fedora, CentOS), você pode usar o dnf ou yum:

    ~~~bash
    sudo dnf install git   
    # (ou)
    sudo yum install git
    ~~~

    - Para sistemas baseados em Arch Linux, use o pacman:

    ~~~bash
    sudo pacman -Sy git
    ~~~

    - Para outras distribuições, consulte a documentação específica da distribuição.

2. Após a instalação, você pode verificar se o Git foi instalado corretamente executando o comando `git --version` no terminal.

### Inicializando o Git em um projeto

Para inicializar o Git em um projeto, você precisa seguir os passos abaixo:

1 - Certifique-se de ter o Git instalado

Antes de começar, verifique se o Git está instalado no seu sistema. Se não estiver instalado, você pode baixá-lo e instalá-lo a partir do site oficial do Git.

2 - Crie um novo diretório do projeto

~~~bash
# Código Bash

mkdir meu-projeto
cd meu-projeto
~~~

3 - Inicialize um repositório Git

Execute o comando `git init` para iniciar um novo repositório Git no diretório do seu projeto:

~~~bash
# Código Bash

git init
~~~

Isso criará um subdiretório oculto chamado `.git` no seu diretório do projeto, onde o Git armazenará metadados e configurações relacionadas ao repositório.

4 - Configure o nome e o endereço de email do usuário

Execute o seguinte comando para configurar o seu nome de usuário no Git. Substitua "Seu Nome" pelo seu próprio nome:

~~~bash
# Código Bash

git config --global user.name "Seu Nome"
~~~

Execute o seguinte comando para configurar o seu endereço de e-mail no Git. Substitua `"seu@email.com"` pelo seu próprio endereço de e-mail:

~~~bash
# Código Bash

git config --global user.email "seu@email.com"
~~~

Certifique-se de usar o mesmo e-mail que você usa para suas plataformas de hospedagem de repositório, como GitHub ou GitLab.

5 - Adicione arquivos ao repositório

Antes de poder fazer o primeiro commit, você precisa adicionar arquivos ao controle de versão. Você pode adicionar todos os arquivos do diretório atual usando:

~~~bash
# Código Bash

git add .
~~~

Ou adicionar arquivos específicos usando:

~~~bash
# Código Bash

git add nome-do-arquivo
~~~

6 - Faça o primeiro commit

Agora, você está pronto para fazer o primeiro commit. Execute o comando `git commit -m "Mensagem do commit"` para confirmar as alterações adicionadas com uma mensagem descritiva:

~~~bash
# Código Bash

git commit -m "Inicializando o repositório Git"
~~~

7 - Conecte o repositório local a um repositório remoto (opcional)

Se você planeja armazenar seu código em um repositório remoto, como GitHub, GitLab ou Bitbucket, você precisará conectar seu repositório local a um repositório remoto. Siga as instruções fornecidas pelo serviço de hospedagem de repositórios para criar um novo repositório remoto.

### Criar um novo repositório no GitHub

1- Faça login na sua conta GitHub:

- Acesse GitHub e faça login na sua conta.

2- Vá para a página principal do GitHub:

- Clique no ícone "+" no canto superior direito da página e selecione "New repository" (Novo repositório).

3- Preencha as informações do repositório:

- Escolha um nome para o seu repositório.
- Adicione uma descrição opcional.
- Escolha a visibilidade do repositório (público ou privado).
- Inicialize este repositório com um README, um arquivo .gitignore ou uma licença, se desejar.
- Clique em "Create repository" (Criar repositório).

### Criação de chave SSH para utilização do github

Para salvar suas alteraçõe no repositório é necessario realizar uma configuração de chave SSH.

1 - Gerar chave SSH moderna  e iniciar o `ssh agent`

Gere uma chave `ed25519` (mais segura e padrão atual no GitHub) ou garanta que sua chave RSA seja carregada na sessão do terminal:

~~~bash
# Gera a chave SSH (pressione Enter para aceitar o caminho padrão ~/.ssh/id_ed25519)
ssh-keygen -t ed25519 -f ~/.ssh/nome-da-chave_ed25519 -C "seu@email.com"

# Inicia o ssh-agent e adiciona a chave privada
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
~~~

*Verificação*: O comando `ssh-add -l` deve exibir a impressão digital (*fingerprint*) da sua chave carregada (`ED25519` ou `RSA`).

2 - Adicionar a chave pública (`.pub`) ao GitHub e testar a conexão

Exiba o conteúdo da chave pública e cadastre-a em **GitHub -> Settings -> SSH and GPG keys -> New SSH key**:

~~~bash
cat ~/.ssh/nome-da-chave_ed25519.pub
~~~

Em seguida, teste a autenticação SSH com o GitHub antes de fazer o push:

~~~bash
ssh -T git@github.com
~~~

*Verificação*: O GitHub deve responder algo como `Hi seu-usuario! You've successfully authenticated, but GitHub does not provide shell access.` (sem pedir senha da conta GitHub).

3 - Garantir que o remoto `origin` usa SSH (`git@github.com:...`)

Dentro da pasta do seu projeto local, confira e ajuste a URL do remoto para o formato SSH:

~~~bash
# Verifica a URL atual
git remote -v

# Se estiver em HTTPS (ou incorreta), atualiza para SSH
git remote set-url origin git@github.com:seu-usuario/seu-repositorio.git

# Confirma a alteração
git remote -v
~~~

*Verificação*: g`it remote -v` deve mostrar `git@github.com:seu-usuario/seu-repositorio.git` em `fetch` e `push`.

4 - Enviar a branch `main` (e resolver conflito de histórico, se houver)

Renomeie a *branch* para `main` e envie o primeiro commit:

~~~bash
git branch -M main
git push -u origin main
~~~

Se o Git rejeitar o *push* porque o repositório remoto no GitHub já contém um `README.md` ou *commit* inicial:

~~~bash
# Integra o histórico remoto ao histórico local
git pull origin main --allow-unrelated-histories --no-rebase

# Envia novamente para o GitHub
git push -u origin main
~~~

*Verificação*: O terminal exibirá o envio dos objetos e `To github.com:seu-usuario/seu-repositorio.git` com `main -> main`, sem solicitar usuário e senha do GitHub.

### Clonar repositório do GitHub

Clonar significa baixar uma cópia completa do projeto (arquivos e histórico de versões) para o seu computador, já vinculada ao repositório remoto.

1 - Acessando o github

1. Acesse a página do repositório no GitHub pelo navegador.
2. Clique no botão verde **<> Code**.
3. Copie a URL exibida na aba **HTTPS** (ou **SSH**, caso já tenha chaves configuradas).
4. Abra o terminal, navegue até a pasta onde você guarda seus projetos e execute o comando `git clone`:

~~~bash
# Navegue até sua pasta de estudos/projetos (exemplo)
cd ~/Documentos/nome-do-diretorio

# Baixe o projeto substituindo pela URL copiada
git clone https://github.com/usuario/nome-do-repositorio.git
~~~

*Verificação*: Ao final do download, o terminal exibirá a mensagem done. e uma nova pasta com o nome do repositório será criada no diretório atual.

Acesse a pasta e verifique o vínculo

Entre na pasta recém-criada e confira se a conexão com o GitHub (origin) está ativa e em qual ramificação (branch) você está:

2 - Acesse a pasta e verifique o vínculo

Entre na pasta recém-criada e confira se a conexão com o GitHub (`origin`) está ativa e em qual ramificação (*branch*) você está:

~~~bash
# Entre na pasta do projeto
cd nome-do-repositorio

# Verifique o status do repositório e a branch atual
git status

# Confirme o endereço remoto vinculado
git remote -v
~~~

*Verificação*: O comando git remote -v deve listar duas linhas apontando para a URL do seu repositório no GitHub (fetch e push).

3 - Abra o projeto no VS Code

Com o comando code já adicionado ao PATH na etapa anterior, abra o diretório inteiro do projeto diretamente pelo terminal:

~~~bash
# O ponto (.) indica o diretório atual
code .
~~~

*Verificação*: O Visual Studio Code abrirá exibindo a árvore de arquivos do repositório na barra lateral esquerda (Explorer) e o nome da branch atual (geralmente `main` ou `master`) no canto inferior esquerdo da janela.

### Guia de Comandos Git para Uso Cotidiano

1. Inicialização e Clonagem

Iniciar um repositório local do zero:

~~~bash
git init
~~~

Clonar um repositório remoto existente:

~~~bash
git clone git@github.com:usuario/repositorio.git
~~~

2. Configuração e Inspeção de Ambiente

Definir nome e e-mail globais:

~~~bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
~~~

Listar todas as configurações ativas:

~~~bash
git config --list
~~~

3. Gerenciamento de Repositórios Remotos (`remote`)

Verificar remotos configurados e suas URLs:

~~~bash
git remote -v
~~~

Adicionar um novo repositório remoto:

~~~bash
git remote add origin git@github.com:usuario/repositorio.git
~~~

Alterar URL remota (HTTPS para SSH ou vice-versa):

~~~bash
git remote set-url origin git@github.com:usuario/repositorio.git
git remote set-url origin https://github.com/usuario/repositorio.git
~~~

Renomear ou remover um remoto:

~~~bash
git remote rename origin novo-nome
git remote remove novo-nome
~~~

4. Ciclo Diário (Modificação, Registro e Envio)

Verificar estado atual dos arquivos (modificados, novos, preparados):

~~~bash
git status
~~~

Adicionar alterações à área de preparação (staging area):

~~~bash
git add arquivo.py    # Arquivo específico
git add .             # Todos os arquivos modificados/novos
~~~

Registrar alterações no histórico local (*commit*):

~~~bash
git commit -m "Descrição clara e objetiva da alteração"
~~~

Enviar commits locais para o repositório remoto:

~~~bash
git push -u origin main   # Primeiro envio (vincula a branch local à remota)
git push                  # Envios seguintes
~~~

5. Sincronização com o Repositório Remoto

Baixar atualizações do remoto sem alterar seus arquivos locais:

~~~bash
git fetch
~~~

Mesclar alterações baixadas (ou de outra branch) na branch atual:

~~~bash
git merge origin/main
~~~

Baixar e mesclar alterações automaticamente (`fetch` + `merge`):

~~~bash
git pull
~~~

6. Ramificações (Branches)

Listar branches locais (a ativa aparece com `*`):

~~~bash
git branch
~~~

Criar e mudar imediatamente para uma nova branch:

~~~bash
git switch -c feat/nome-da-tarefa
~~~

Renomear a branch atual:

~~~bash
git branch -M main
~~~

Excluir uma branch local já mesclada:

~~~bash
git branch -d feat/nome-da-tarefa
~~~

7. Histórico e Comparação

Visualizar histórico resumido de commits e ramificações:

~~~bash
git log --oneline --graph -n 10
~~~

Comparar alterações linha a linha antes do git add:

~~~bash
git diff
~~~

Comparar alterações já adicionadas à staging area:

~~~bash
git diff --staged
~~~

8. Desfazer Alterações e Trabalho Temporário

Guardar alterações não commitadas temporariamente e recuperá-las depois:

~~~bash
git stash
git stash pop
~~~

Descartar alterações locais não commitadas em um arquivo:

~~~bash
git restore arquivo.py
~~~

Remover um arquivo da staging area (desfazer git add) sem perder o código:

~~~bash
git restore --staged arquivo.py
~~~

Desfazer o último commit mantendo os arquivos prontos para novo commit:

~~~bash
git reset --soft HEAD~1
~~~

### Automação de commits

Salve o script abaixo com a extensão .`sh` (por exemplo, `filename.sh`) e dê permissão de execução com o comando `chmod +x filename.sh`. Depois, para executá-lo, basta rodar `./filename.sh` no terminal.

Opção 1: Automação de Commit Local

~~~bash
#!/bin/bash

# Encerra a execução do script imediatamente caso qualquer comando retorne erro
set -e

# 1. Validação do diretório: verifica se a pasta atual pertence a um repositório Git
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
    echo "Erro: este diretório não é um repositório Git."
    exit 1
fi

# 2. Verificação de alterações: checa se existem arquivos novos, modificados ou removidos.
# A opção --porcelain retorna uma saída limpa e padronizada ideal para scripts.
if [ -z "$(git status --porcelain)" ]; then
    echo "Não há mudanças para commit."
    exit 0
fi

# 3. Revisão visual: exibe um resumo curto dos arquivos que serão incluídos no commit
echo "Alterações detectadas:"
git status -s
echo ""

# 4. Captura da mensagem: solicita a descrição do commit ao usuário.
# O parâmetro -r impede que barras invertidas (\) sejam interpretadas como caracteres de escape.
read -r -p "Digite a mensagem do commit: " commit_message

# 5. Validação da mensagem: impede a criação de commits sem descrição
if [ -z "$commit_message" ]; then
    echo "Erro: a mensagem do commit não pode ficar vazia."
    exit 1
fi

# 6. Área de preparação (Staging): adiciona todas as alterações rastreadas e novos arquivos
git add .

# 7. Registro no histórico local: grava o commit com a mensagem informada
git commit -m "$commit_message"

# 8. Confirmação: só é exibida se o comando anterior (git commit) for concluído sem erros
echo "Commit realizado com sucesso!"
~~~

Opção 2: Automação de Commit com Push Opcional

~~~bash
#!/bin/bash

# Encerra a execução do script imediatamente caso qualquer comando retorne erro
set -e

# 1. Validação do diretório: confirma se o comando está rodando dentro de um repositório Git
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
    echo "Erro: este diretório não é um repositório Git."
    exit 1
fi

# 2. Verificação de alterações: interrompe o fluxo caso o diretório de trabalho esteja limpo
if [ -z "$(git status --porcelain)" ]; then
    echo "Não há mudanças para commit."
    exit 0
fi

# 3. Revisão visual: lista de forma resumida os arquivos modificados antes de adicioná-los
echo "Alterações detectadas:"
git status -s
echo ""

# 4. Captura da mensagem: lê a descrição digitada pelo usuário sem alterar caracteres especiais (-r)
read -r -p "Digite a mensagem do commit: " commit_message

# 5. Validação da mensagem: garante que o texto não esteja vazio antes de prosseguir
if [ -z "$commit_message" ]; then
    echo "Erro: a mensagem do commit não pode ficar vazia."
    exit 1
fi

# 6. Área de preparação (Staging): prepara todos os arquivos alterados/criados para o commit
git add .

# 7. Registro no histórico local: efetiva o commit no repositório da máquina
git commit -m "$commit_message"
echo "Commit realizado com sucesso!"

# 8. Confirmação de envio remoto: pergunta ao usuário se deseja enviar o commit para o GitHub
read -r -p "Deseja realizar o push? (s/N): " resposta

# 9. Execução condicional do push: aceita tanto 's' minúsculo quanto 'S' maiúsculo;
# qualquer outra tecla (ou Enter vazio) mantém o commit apenas localmente.
case "$resposta" in
    [sS])
        # Envia os commits locais para o repositório remoto configurado
        git push
        echo "Push realizado com sucesso!"
        ;;
    *)
        echo "Push ignorado. Alterações mantidas apenas no repositório local."
        ;;
esac
~~~

Resumo dos recursos adicionados para consulta rápida

- `set -e`: Garante que, se o `git commit` ou o `git push` falhar, o script pare na hora e não exiba uma mensagem falsa de sucesso.
- `git rev-parse --is-inside-work-tree`: Evita erros confusos caso o script seja acionado fora de uma pasta versionada pelo Git.
- `git status -s` antes do `git add .`: Permite conferir rapidamente se algum arquivo indesejado (como dados pesados ou arquivos temporários) está prestes a ser incluído.
- c`ase "$resposta" in [sS])`: Torna a confirmação flexível para maiúsculas e minúsculas, assumindo "Não" como padrão seguro caso você apenas pressione `Enter`.

### Boas Práticas de Commits Estruturados (*Conventional Commits*)

Adotar um padrão para escrever mensagens de *commit* torna o histórico do repositório legível, facilita a revisão posterior dos seus estudos e permite identificar rapidamente o propósito de cada alteração sem precisar abrir os arquivos modificados.

O padrão mais utilizado na indústria é o **Conventional Commits**, que estrutura a mensagem da seguinte forma:

```text
<tipo>[escopo opcional]: <descrição curta no imperativo>

[corpo opcional detalhando o motivo e o contexto da mudança]

```

#### Principais Prefixos (`<tipo>`)

| Prefixo | Finalidade | Exemplo prático (Desenvolvimento e Dados) |
| --- | --- | --- |
| **`feat:`** | Adiciona uma nova funcionalidade, análise, script ou modelo. | `feat: adiciona script de limpeza da base de vendas` |
| **`fix:`** | Corrige um erro, falha de lógica ou bug no código/pipeline. | `fix: corrige tratamento de valores nulos na coluna data` |
| **`docs:`** | Cria ou altera apenas documentação, anotações, comentários ou `README`. | `docs: atualiza guia de comandos git e git flow` |
| **`refactor:`** | Reestrutura o código para melhorar legibilidade ou organização sem alterar seu comportamento. | `refactor: separa funções de extração e transformação em módulos` |
| **`perf:`** | Melhora o desempenho ou otimiza o tempo de execução/memória de uma rotina. | `perf: substitui loop por operação vetorizada com pandas` |
| **`test:`** | Adiciona ou ajusta testes automatizados ou validações de integridade de dados. | `test: adiciona testes unitários para validação de schema` |
| **`style:`** | Ajusta formatação, indentação, espaços ou linting sem alterar a lógica. | `style: aplica formatação pep8 nos scripts de ingestão` |
| **`chore:`** | Tarefas de manutenção, atualização de dependências, `.gitignore` ou configurações auxiliares. | `chore: adiciona pasta de dados brutos ao gitignore` |
| **`ci:`** | Altera arquivos e scripts de integração/entrega contínua (ex.: GitHub Actions). | `ci: configura workflow de execução automática dos testes` |
| **`build:`** | Altera configurações de build, empacotamento, Docker ou gerenciamento de ambiente (`requirements.txt`). | `build: atualiza versões das bibliotecas no requirements.txt` |

---

#### Uso de Escopo Opcional (`<tipo>(escopo):`)

Quando o projeto cresce, adicionar um **escopo** entre parênteses ajuda a localizar imediatamente qual módulo ou etapa do fluxo de dados foi afetado:

```bash
git commit -m "feat(etl): implementa leitura incremental de arquivos csv"
git commit -m "fix(sql): ajusta junção na consulta de faturamento mensal"
git commit -m "docs(git): adiciona tabela de prefixos de commit"

```

---

#### Regras de Ouro para Escrever Boas Mensagens

1. **Use o verbo no imperativo:** escreva como uma ordem ou ação direta (`adiciona`, `corrige`, `remove`, `atualiza`) em vez do passado (`adicionou`, `corrigido`) ou gerúndio (`adicionando`).
2. **Mantenha a primeira linha curta:** limite o título do *commit* a cerca de **50 a 72 caracteres** para evitar cortes na visualização do terminal e do GitHub.
3. **Um propósito por *commit* (*commits* atômicos):** evite misturar correção de bug, criação de nova análise e alteração de documentação no mesmo *commit*; divida em *commits* menores e independentes.
4. **Não termine o título com ponto final:** títulos de *commit* funcionam como cabeçalhos, não como parágrafos.
5. **Use o corpo da mensagem quando o "porquê" importar:** se a mudança envolver uma decisão técnica não óbvia (ex.: escolha de um método estatístico ou contorno de falha em uma base), pule uma linha após o título e explique o motivo:

```bash
git commit -m "fix(eda): remove registros duplicados por id_cliente" -m "A base de origem exporta múltiplas linhas para clientes com atualização cadastral no mesmo dia."

```



## Comandos terminal

Se você usa MacOS

- O macOs roda sobre Darwin OS (kernel XNU), que é um sistema UNIX-like. Então, todos os comandos abaixo também funcionam normalmente no MacOS. Recomendo
utilizar o gerenciador de pacotes homebrew caso necessário instalar algo.

Se quiser o mesmo terminal que eu (ZSH com Oh My ZSH), utilize este vídeo para configurar [https://youtu.be/bs1-Wxb_KIc](https://youtu.be/bs1-Wxb_KIc)

Se você usa Windows

- No Windows é possível utilizar o wsl2 e instalar uma versão do linux para acompanhar. Eu fiz alguns vídeos para você usar o Linux no Windows.

Primeiro, siga este vídeo para ativar o WSL2 [https://youtu.be/05YN8F8ajBc](https://youtu.be/05YN8F8ajBc); depois, configure seu terminal com ZSH com este outro vídeo [https://youtu.be/y-w-gamp4U0](https://youtu.be/y-w-gamp4U0).  

GUI vs CLI

- GUI - Graphical User Interface  
- CLI - Command Line Interface  

### Comandos mais básicos e muito usados

Privilégios do usuário

- `sudo` - Permite executar programas c/ privilégios de outro usuário - por padrão,
  como o root). `sudo` significa "substitute user do" (usuário substituto faça)  
  
Vídeo sobre su, sudo e sudoers. Nesse vídeo eu detalho mais sobre o comando su, sudo e o arquivo sudoers: [https://youtu.be/aTbEhjvlmxg](https://youtu.be/aTbEhjvlmxg)

Navegação

- `pwd` - print working directory (mostra o caminho do diretório atual)  
- `ls` - lista tudo no diretório atual  
  - `-a` - inclui entradas que o nome começa com ponto (arquivos ou diretórios ocultos)  
  - `-l` - lista em formato longo  
  - `-h` - com -l, é um sufixo de tamanho para facilitar a leitura
  - `-@` - mostra atributos estendidos

Vídeo sobre permissões no Linux. Isso vai te ajudar a entender melhor como o sistema de Usuários, grupos e permissões no Linux (Ubuntu):[https://youtu.be/S2h92LNcEz8](https://youtu.be/S2h92LNcEz8)

Mais comandos:

- `cd` - change directory
  - `.` - diretório atual
  - `..` - diretório acima
  - `/` - o diretório root ou a separação de diretórios
  - `~` - home (cd sem nada vai para a home)
  - `-` menos - volta para o diretório que anterior  
- `tree` - mostra a árvore do diretório atual  
  - `-d` - diretórios  
  - `-a` - mostra arquivos ocultos  
- `cat` - concatena e/ou mostra o conteúdo de um arquivo  
  - `-n` - enumera as linhas
- `tail` - lista as últimas linhas do arquivo  
  - `-NÚMERO` - mostra a quantidade de linhas que for adicionado em `NÚMERO`.
  - `-f` - continua assistindo o arquivo em busca de novos dados.  
- `wc` - conta linhas, palavras e caracteres
  - `-l` - linhas
  - `-m` - caracteres
  - `-w` - palavras

Manipulando arquivos e diretórios

- `cp` - copia arquivos ou diretórios  
  - `-R` - copia o diretório em modo recursivo  
  **Obs.:** Segundo o `man` (manual) do `cp`, se tiver uma barra (/) no final do diretório original, `cp` pode copiar apenas o conteúdo do diretório e não o diretório em si (eu não vi isso ocorrer em testes).
- `mv` - move arquivos ou diretórios (com mv você pode renomear arquivos ou diretórios)  
- `mkdir` - cria um diretório (use aspas ou barra invertida para separar caracteres inválidos)  
  - `-p` - cria uma estrutura inteira sem gerar erros  
  Obs.: você pode usar chaves para criar múltiplos sub-diretórios.
- `rm` - apaga arquivos e diretórios  
  - `-R` - modo recursivo para diretórios  
  - `-f` - modo forçado e silencioso  
- `touch` - muda os tempos de acesso e modificação de um arquivo. Grande parte dos casos, usamos este comando para criar um arquivo vazio.  

Alguns símbolos e operadores úteis

- `;` - permite executar vários comandos na mesma linha. Roda todos os comandos, mesmo se ocorrer algum erro.
- `&&` - permite executar vários comandos na mesma linha. Se o comando anterior não gerar nenhum erro, continua a corrente de comandos, do contrário, para no momento que ocorrer um erro.  
- `||` - permite executar vários comandos na mesma linha. Ele funciona de maneira oposta ao anterior, ou seja, se ocorrer algum erro no comando anterior, executa o próximo comando, do contrário, para no primeiro comando que **NÃO** gerar um erro.  
- `|` - Joga a saída (output) de um comando para a entrada (input) de outro.
- `>` - Joga a saída de um comando e redireciona para um arquivo. Apaga o arquivo todo e substitui seu conteúdo.
- `>>` - Joga a saída de um comando e redireciona para um arquivo. Não apaga o que estiver no arquivo, apenas adiciona o novo conteúdo na última linha.
- `&` - Joga para o background. Veja `jobs` e `fg` para complementar

Background e Foreground

- `jobs` - mostra trabalhos em execução  
- `fg %n` - leva o que estiver em background para o foreground  
- `bg %n` - continua um job em background  
- `kill %n` - mata um job

Outros comandos

- `nano` - editor de textos
- `file` - mostra o tipo do arquivo  
- `history` - histórico de comandos já digitados  
- `pkill` - mata processos
- `whoami` - mostra seu usuário
- `hostname` - mostra o nome do seu computador
- `uname` - mostra dados sobre o sistema
- `ps aux` - mostra todos os processos rodando no sistema no momento da execução

## Docker

### Instalação do Docker (Windows, Linux e macOS)

O Docker permite empacotar aplicações, dependências e ambientes completos em contêineres isolados e reproduzíveis. No Linux, o motor do Docker roda nativamente no *kernel*; no Windows e no macOS, o Docker Desktop utiliza virtualização para executar o ambiente Linux subjacente.

---

#### 1. Linux (Ubuntu / Debian)

A forma recomendada em distribuições baseadas em Debian/Ubuntu é instalar diretamente do repositório oficial do Docker para obter versões atualizadas e suporte completo ao Docker Engine e ao plugin Compose.

1. **Remova pacotes conflitantes ou versões antigas (se existirem):**
```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt remove -y "$pkg" 2>/dev/null || true
done

```

2. **Configure o repositório oficial do Docker:**
```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

```

3. **Instale o Docker Engine, CLI, `containerd` e plugins oficiais:**
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

```

4. **Permita rodar comandos `docker` sem `sudo` (opcional, mas prático no dia a dia):**
```bash
sudo usermod -aG docker "$USER"
newgrp docker

```

5. **Verifique a instalação:**
```bash
docker --version
docker compose version
docker run hello-world

```

---

#### 2. Windows (Windows 10 / Windows 11)

No Windows, o uso mais comum para desenvolvimento e estudos é o **Docker Desktop**, apoiado pelo WSL 2 (Windows Subsystem for Linux).

1. **Habilite o WSL 2 e a plataforma de máquina virtual (abra o PowerShell como Administrador):**
```powershell
wsl --install

```

Se o WSL já estiver instalado e você precisar apenas garantir a versão 2 e atualizar o *kernel*:
```powershell
wsl --set-default-version 2
wsl --update

```

Reinicie o computador caso o instalador solicite.
2. **Baixe e instale o Docker Desktop:**
* Acesse o site oficial do Docker (`docker.com`) e baixe o **Docker Desktop for Windows**.
* Execute o instalador `.exe` e confirme a opção de usar **WSL 2** (quando exibida).
* Conclua a instalação e reinicie o Windows, se solicitado.

3. **Inicialize e valide no terminal (PowerShell, CMD ou terminal WSL):**
* Abra o **Docker Desktop** pelo menu iniciar e aguarde o status indicar que o motor está em execução (*Engine running*).
* Teste no terminal:
```bash
docker --version
docker compose version
docker run hello-world

```

---

#### 3. macOS (Apple Silicon M1/M2/M3/M4+ e Intel)

No macOS, o **Docker Desktop** gerencia a máquina virtual Linux necessária para executar contêineres.

1. **Verifique os pré-requisitos do sistema:**
* Confirme uma versão recente do macOS suportada pelo Docker Desktop.
* Identifique se o seu Mac usa chip **Apple Silicon** ou **Intel** (a escolha do instalador depende da arquitetura).


2. **Instale o Docker Desktop:**
* **Via instalador oficial:** baixe o pacote correspondente à arquitetura do seu Mac em `docker.com`, abra o `.dmg` e arraste o ícone do **Docker** para a pasta **Applications**.
* **Via Homebrew (opcional):**
```bash
brew install --cask docker

```

3. **Inicie o aplicativo e teste no terminal:**
* Abra o **Docker** em *Applications* e aceite os termos iniciais para o *daemon* iniciar.
* No terminal, execute:
```bash
docker --version
docker compose version
docker run hello-world

```

---

#### Resumo de verificação pós-instalação (todos os sistemas)

| Comando | O que valida |
| --- | --- |
| `docker --version` | Confirma que o cliente CLI do Docker está instalado e acessível no `PATH`. |
| `docker compose version` | Confirma que o plugin `docker compose` está disponível para orquestrar serviços. |
| `docker run hello-world` | Baixa a imagem de teste, cria um contêiner e valida o funcionamento completo do *daemon*. |

### Comandos Docker que serão usados frequentemente

```bash

# Ver containers ativos
docker ps

# Ver todos os containers
docker ps -a

# verificar volumes
docker volume ls

# subir ambiente em docker-compose.yml
docker compose up -d

# parar ambiente em docker-compose
docekr compose down

# parar ambiente e excluir volume
docker compose down -v

# Ver logs
docker logs meu-postgres

# Entrar no container
docker exec -it meu-postgres bash

# Parar container
docker stop meu-postgres

# Iniciar novamente
docker start meu-postgres

# Remover container
docker rm meu-postgres

# Entrar no projeto
cd estudos-sql

# Ver status
docker compose ps

# Ver logs
docker compose logs -f

# Entrar no banco
docker compose exec postgres psql -U admin -d estudos_sql

# Alterar docker-compose.yml

# Aplicar mudanças
docker compose up -d

# Encerrar ambiente
docker compose down
```

Quando você usa **Docker Compose**, o Compose cria e gerencia containers, redes e volumes como um conjunto (um "projeto"). Existem alguns comandos específicos que facilitam muito a administração.

#### Ver os projetos Compose em execução

```bash
docker compose ls
```

Exemplo:

```text
NAME          STATUS
estudos-sql   running(1)
wordpress     running(2)
```

---

#### Ver os containers criados pelo Compose

```bash
docker compose ps
```

Execute esse comando dentro da pasta onde está o `docker-compose.yml`.

Exemplo:

```text
NAME                 IMAGE       STATE
postgres-estudos     postgres    running
```

Para ver todos os containers do Docker (não apenas Compose):

```bash
docker ps -a
```

---

#### Descobrir a configuração do Compose

Dentro do diretório do projeto:

```bash
docker compose config
```

Isso mostra o YAML já processado pelo Compose.

---

#### Ver logs

Todos os serviços:

```bash
docker compose logs
```

Acompanhando em tempo real:

```bash
docker compose logs -f
```

Apenas o PostgreSQL:

```bash
docker compose logs postgres
```

---

#### Entrar em um container

Primeiro descubra o nome:

```bash
docker compose ps
```

Depois:

```bash
docker compose exec postgres bash
```

ou diretamente no PostgreSQL:

```bash
docker compose exec postgres psql -U admin -d estudos_sql
```

---

#### Reiniciar serviços

Todo o projeto:

```bash
docker compose restart
```

Apenas um serviço:

```bash
docker compose restart postgres
```

---

#### Parar e iniciar

Parar:

```bash
docker compose stop
```

Iniciar novamente:

```bash
docker compose start
```

---

#### Recriar após modificar o docker-compose.yml

Suponha que você alterou portas, variáveis de ambiente ou adicionou serviços.

```bash
docker compose up -d
```

O Compose detectará as mudanças e recriará o que for necessário.

Se quiser forçar:

```bash
docker compose up -d --force-recreate
```

---

#### Inspecionar detalhes de um container

Primeiro veja o nome:

```bash
docker ps
```

Depois:

```bash
docker inspect postgres-estudos
```

Isso mostra:

* IP interno
* volumes montados
* portas
* variáveis de ambiente
* rede

---

#### Ver volumes

```bash
docker volume ls
```

Inspecionar:

```bash
docker volume inspect postgres_data
```

---

#### Ver redes

```bash
docker network ls
```

Inspecionar:

```bash
docker network inspect nome_da_rede
```

O Compose normalmente cria uma rede própria para o projeto.

---

#### Remover tudo do projeto

Parar e remover containers e rede:

```bash
docker compose down
```

Remover também os volumes (cuidado: apaga os dados do PostgreSQL):

```bash
docker compose down -v
```

---