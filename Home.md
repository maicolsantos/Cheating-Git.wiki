
> **Cheating Git**

1. [`init`](/maicol-dg/Cheating-Git/wiki#init)
1. [`create_local`](/maicol-dg/Cheating-Git/wiki#create_local)
1. [`status_git`](/maicol-dg/Cheating-Git/wiki#status_git)
1. [`commit`](/maicol-dg/Cheating-Git/wiki#commit)
1. [`gitignore`](/maicol-dg/Cheating-Git/wiki#gitignore)
1. [`diff`](/maicol-dg/Cheating-Git/wiki#diff)
1. [`log`](/maicol-dg/Cheating-Git/wiki#log)
1. [`gitk`](/maicol-dg/Cheating-Git/wiki#gitk)
1. [`amend`](/maicol-dg/Cheating-Git/wiki#amend)
1. [`reset`](/maicol-dg/Cheating-Git/wiki#reset)
1. [`checkout`](/maicol-dg/Cheating-Git/wiki#checkout)
1. [`rm`](/maicol-dg/Cheating-Git/wiki#rm)
1. [`tag`](/maicol-dg/Cheating-Git/wiki#tag)
1. [`show_tag`](/maicol-dg/Cheating-Git/wiki#show_tag)
1. [`delete_tag`](/maicol-dg/Cheating-Git/wiki#delete_tag)
1. [`branch`](/maicol-dg/Cheating-Git/wiki#branch)
1. [`merge`](/maicol-dg/Cheating-Git/wiki#merge)
1. [`delete_branch`](/maicol-dg/Cheating-Git/wiki#delete_branch)
1. [`init_bare`](/maicol-dg/Cheating-Git/wiki#init_bare)
1. [`clone`](/maicol-dg/Cheating-Git/wiki#clone)
1. [`push`](/maicol-dg/Cheating-Git/wiki#push)
1. [`pull`](/maicol-dg/Cheating-Git/wiki#pull)
1. [`fetch`](/maicol-dg/Cheating-Git/wiki#fetch)
1. [`helpers`](/maicol-dg/Cheating-Git/wiki#helpers)



#### `init`
> **Configurações Iniciais**

```
git config --global user.name "Nome"
git config --global user.email "email@email.com"
```


#### `create_local`
> **Criando Git Local**

Navegue até a pasta onde você pretende criar seu projeto e inicie o Git
```
git init
```


#### `status_git`
> **Verificando Status Git**

```
git status
```


#### `commit`
> **Adicionando todos arquivos para commit**

```
git add .
```


> **Commit arquivos**

```
git commit -m "Mensagem do Commit"
```


> **Adicionar e Commit, ao mesmo tempo**

```
git commit -a -m "Mensagem Commit"
```


#### `gitignore`
> **Ignorando arquivos**

Para ignorar arquivos basta criar um arquivo chamado .gitignore e dentro adicionar os nomes dos aquivos que deseja ignorar, e para pastas acrescentar / ao final do nome
```
.gitignore
humans.txt
_old/
```


#### `diff`
> **Listar alterações de arquivos**

```
git diff
```


#### `log`
> **Listando Commit**

```
git log
```


```
git log --pretty=oneline
```


#### `gitk`
> **Visualizando interface gráfica Git**

```
gitk
```


#### `amend`
> **Atualizando ultimo commit, primeiro adicione o arquivo manualmente**

```
git add .
```


Agora só Commitar
```
git commit --amend -m "Commit a ser editado"
```


#### `reset`
> **Tirar arquivos antes de Commitar**

```
git reset HEAD nome_arquivio.php
```


#### `checkout`
> **Voltando versão do arquivo**

```
git checkout -- nome_arquivo.php
```


#### `rm`
> **Remover arquivos do diretórios**

```
git rm nome_arquivo.php
```


#### `tag`
> **Criando TAG**

```
git tag -a nome_tag -m "Mensagem TAG"
```


> **Listando TAG**

```
git tag
```


> **Criando TAG para um determinado Commit**

Primeiro listamos os commits
```
git log --pretty=oneline
```


Após listar os commits, pegaremos a chave do commit e adicionamos a TAG
```
git tag -a nome_tag chave_commit -m "Mensagem TAG"
```


#### `show_tag`
> **Ver detalhes TAG**

```
git show nome_tag
```


#### `delete_tag`
> **Deletando TAG**

```
git tag -d nome_tag
```


#### `branch`
> **Criando ambiente (branch)**

```
git branch nome_branch
```


> **Listando Branch**

```
git branch
```


> **Usando Branch**

```
git checkout nome_branch
```


#### `merge`
> **Mesclando versões git**

Acesse o branch master e mescle com outro branch
```
git merge nome_branch
```


#### `delete_branch`
> **Deletando Branch**

```
git branch -d nome_branch
```


#### `init_bare`
> **Criando Git Servidor**

Navegue onde você deseja criar seu git server, para ser clonado
```
git init --bare
```

#### `clone`
> **Clonando repositório server**

clonando do servidor
```
git clone file:////caminho/seu/repositorio
```


> **Clonando do servidor (remoto) para seu local**

```
git clone git+ssh://user@192.168.25.100/caminho/server/repositorio nome_pasta_que_sera_criado
```


#### `push`
> **Enviando Clone para o servidor**

```
git push origin master
```

#### `pull`
> **Atualizando alterações, e mesclando arquivos**

```
git pull origin master
```

#### `fetch`
> **Avisando desenvolvedor de alterações, sem mesclar**

```
git fetch origin nome_branch
```

### `helpers`
Open Git Bash and run the command if you want to completely disable SSL verification.

```
git config --global http.sslVerify false
```
Note: This solution opens you to attacks like man-in-the-middle attacks. Therefore turn on verification again as soon as possible:
```
git config --global http.sslVerify true
```

