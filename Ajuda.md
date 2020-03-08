Ajuda sobre tópicos como:

# GitHub

## Fazendo Fork de respositórios remotos

Ao fazer um _fork_, cria-se uma cópia do código fonte do projeto **Negociações** na sua conta. Você pode modificar esta cópia à vontade sem afetar o código fonte original.

Quando quiser integrar suas modificações ao código original, basta fazer um _Pull Request_. Para saber mais sobre este processo, procure por este item na nossa Wiki. No momento, vamos apenas nos concentrar em fazer o _fork_ do repositório.

Para fazer o _fork_, você deve primeiro logar na sua conta do Github e em seguida acessar o repositório de Negociações em http://github.com/danvitoriano/negociacoes. Na página do repositório, clique no botão "**_Fork_**" localizado no canto superior direito da página:

![Botão Fork Github](https://github-images.s3.amazonaws.com/help/bootcamp/Bootcamp-Fork.png)

Na tela que se abrirá, selecione a sua conta do GitHub para iniciar o _fork_ do repositório. A cópia pode levar alguns minutos para completar. Enquanto isso, deverá ser exibida uma imagem semelhante a esta:

![Forkando respositório Github](https://i.imgur.com/oo7Ph9g.png)

Assim que o _fork_ do repositório tiver sido concluído, você será redirecionado automaticamente para a cópia do repositório na sua conta do GtiHub. Você pode confirmar que a cópia foi feita corretamenta verificando o status do repositório no canto superior esquerdo da página. O status conterá a mensagem: "_forked from danvitoriano/negociacoes_".

Pronto! Você já tem a sua própria versão do código fonte de Negociações.

> Fonte: [Univali](https://github.com/UNIVALI-LITE/Portugol-Studio/wiki/Fazendo-um-Fork-do-reposit%C3%B3rio)


***


# Git

## Versionamento de código

### Benefícios do controle de versão

Os sistemas de controle de versão são uma categoria de ferramentas de software que ajudam uma equipe de software a gerenciar alterações no código fonte ao longo do tempo. O software de controle de versão controla todas as modificações no código em um tipo especial de banco de dados. Se um erro for cometido, os desenvolvedores podem voltar no tempo e comparar versões anteriores do código para ajudar a corrigir o erro e minimizar a interrupção para todos os membros da equipe.

Mais informações em [Atlassian - O que é versionamento de controle](https://www.atlassian.com/git/tutorials/what-is-version-control)

### O que é Git

De longe, o sistema de controle de versão moderno mais usado no mundo hoje é o Git. O Git é um projeto de código aberto maduro, mantido ativamente, originalmente desenvolvido em 2005 por Linus Torvalds, o famoso criador do kernel do sistema operacional Linux. Git e Github são coisas diferentes. Git é o software instalado na máquina responsável por controlar o versionamento do seu código. O Github é um repositório remoto online capaz de armazenar seu código versionar.

Alternativas ao Git: SVN, Tortoise. Alternativas ao Github: Bitbucket, Gitlab.

## Instalando o Git

A instalação depende do seu sistema operacional. Verifique as opções e instruções no link [Instale o Git](https://www.atlassian.com/git/tutorials/install-git).

## O que é um repositório Git?

Um repositório Git é um armazenamento virtual do seu projeto. Ele permite que você salve versões do seu código, que você pode acessar quando necessário. 

## Clonando um repositório existente: git clone

O comando `git clone` é a maneira mais comum dos usuários obterem um clone de desenvolvimento local de um repositório remoto no Github.

Para clonar o repositório que você forkou no Github, na sua máquina, vá até o terminal de sua preferência e digite o comando:

`git clone https://github.com/seu-nome-de-usuario/negociacoes`

Para acessar o diretório clonado:

`cd negociacoes`

## Configurando repositórios remotos: git remote

Como você atuará em um repositório clonado, você deverá configurar dois repositórios remotos. Esta é a parte onde você deve prestar mais atenção no processo, pois qualquer erro impedirá que você envie seus arquivos para o repositório correto.

O primeiro repositório remoto é chamado de "_origin_", e já deve estar configurado caso você tenha feito o `clone` do seu _fork_ Github. Informe o comando `git remote -v` e verifique se o repositório remoto `origin` aponta para a sua conta e para seu _fork_:

```bash
origin	git@github.com:nome-de-usuario/negociacoes.git (fetch)
origin	git@github.com:nome-de-usuario/negociacoes.git (push)
```

Agora, você deve configurar um repositório remoto que aponte para o repositório original de onde o projeto foi "forkado". O seu repositório forkado se chama "_origin_", e o repositório de onde ele veio, chamará "_upstream_". Com o repositório `upstream` configurado no Git, é possível sincronizar alterações que fazemos em um _fork_ com o repositório original. Isso também permite sincronizar alterações feitas no repositório original com o _fork_.

Para adicionar o repositório remoto remoto `upstream` digite o comando no terminal:

```bash
git remote add upstream https://github.com/danvitoriano/negociacoes.git
```

Agora você tem dois repositórios remotos configurados. Verifique o novo repositório `upstream` especificado para o _fork_:

```bash
$ git remote -v
> origem    https://github.com/nome-usuario/negociacoes.git (fetch)
> origem    https://github.com/nome-usuario/negociacoes.git (push)
> upstream  https://github.com/danvitoriano/negociacoes.git (fetch)
> upstream  https://github.com/danvitoriano/negociacoes.git (push)
```

## Sincronizando o repositório local com o repositório remoto: git pull

O comando `git pull`  é usado para buscar e fazer download de conteúdo de um repositório remoto e atualizar imediatamente o repositório local para corresponder a esse conteúdo.

```bash
git pull origin master
```

IMPORTANTE: Para buscar as atualizações que contribuidores publicam no projeto em http://github.com/danvitoriano/negociacoes, você sempre precisa fazer um `git pull upstream master`. As atualizações serão adicionadas na branch do seu _fork_.

## Exibindo o estado das alterações feitas: git status

O comando `git status` exibe o estado do diretório de trabalho local e a área de temporária. Permite ver quais alterações foram testadas, quais não foram e quais arquivos não estão sendo rastreados pelo Git. A saída de status não mostra nenhuma informação sobre o histórico do projeto confirmado. 

```bash
git status
```

## Verificando as "branches" existentes: git branch

O comando `git branch` permite criar, listar, renomear e excluir "branches". Branches são ramificações (galhos) que representam uma linha independente de desenvolvimento. Quando você deseja adicionar um novo código a um repositório colaborativo, é recomendado criar seu novo código em uma nova "branch". 

Para listar todas branches locais existentes:

```bash
git branch
```

Para listar todas as branchs remotas existentes:

```bash
git branch -a
```

Para alternar entre branches ou criar uma nova branch a partir de uma existente, utilize o `git checkout`.

## Alternando entre diferentes branches: git checkout

"Checkout" é o ato de alternar entre diferentes versões de um repositório. O comando `git checkout` para dois propósitos principais: alternar entre branches e criar uma nova branch a partir de outra.

Para alternar entre branches:

```bash
git checkout nome-da-branch
```

Para criar uma nova branch a partir de outra:

```bash
git checkout -b nova-branch-a-partir-de-outra
```

Se você tem alterações não salvas na sua branch original, ao criar uma nova branch, estas alterações farão parte da nova branch.

## Salvando mudanças no repositório: git add e git commit

Quando você tem um repositório clonado ou inicializado, é possível confirmar as alterações que você faz em arquivos. As etapas exemplificam adicionar e salvar mudanças em um repositório:

- Altere os arquivos necessários
- `git add NomeDoArquivo.js` para adicionar um arquivo ou `git add .` para adicionar todos os arquivos alterados na área de armazenamento temporário do repositório
- Crie uma nova confirmação com uma mensagem descrevendo o trabalho realizado na confirmação:

```bash
git add . 
git commit -m "add Issue #5"
```

Depois de executar estes passos, seu repositório agora terá os arquivos alterados adicionados ao histórico e rastreará futuras atualizações nos arquivos.

## Colaboração de repositório local para repositório remoto: git push

Se você usou o comando `git clone` para inicializar um repositório local, seu repositório já está configurado para colaboração remota. `git clone` configurará automaticamente seu repositório com um controle remoto apontado para o URL do Git do qual você o clonou. Isso significa que, uma vez que você faça alterações em um arquivo e as confirme, poderá fazer `git push` dessas alterações no repositório remoto.

```bash
git push origin issue-5
```

IMPORTANTE: É recomendado, antes de fazer um `git push`, sempre garantir que sua branch local esteja atualizada, buscando a cópia do repositório central com `git pull` antes de enviar as modificações.

## Mesclando uma branch na outra: git merge

O comando `git merge` permite pegar as branches independentes de desenvolvimento criadas por `git branch` ou `git checkout` e integrá-las em uma única branch.

Antes de executar uma mesclagem, há algumas etapas de preparação a serem seguidas para garantir que a mesclagem ocorra sem problemas:

- Verifique se a filial receptora e a filial mesclada estão atualizadas com as últimas alterações remotas. Alterne para a branch a mesclada, a que fornecerá os arquivos para a branch receptora, com `git checkout`. 
- Atualize a branch local com as alterações mais recentes da branch remota com `git pull`.
- Volte novamente para a branch receptora com `git checkout`.
- Agora mescle na branch receptora a branch mesclada:

```bash
git merge branch-a-ser-mesclada
```

### Resolvendo conflitos durante a mesclagem de branches

Ao mesclar uma branch com outra, nem sempre a mesclagem dos arquivos acontece de forma correta. Ao depender do código de cada branch, a mesclagem pode gerar conflitos, o Git não é capaz de fazer a mesclagem automaticamente. 

Exemplo de conflito ao mesclar branches:

```
git merge branch-a-ser-mesclada
Auto-merging index.html
CONFLICT (content): Merge conflict in Negociacao.js
Automatic merge failed; fix conflicts and then commit the result.
```

BOOM 💥. Um conflito aparece. Obrigado Git por nos informar sobre isso!

Resolver conflitos é fácil. Abra os arquivos com conflitos e procure pelas marcações que indicam onde você deve atuar:

```html
<p>
<<<<<<< HEAD
this is some content to mess with
content to append
=======
totally different content to merge later
>>>>>>> branch-a-ser-mesclada
</p>
```

Podemos ver algumas novas adições estranhas ao código

```bash
<<<<<<< HEAD
=======
>>>>>>> branch-a-ser-mesclada
```

Pense nessas novas linhas como "divisores de conflito". A linha `=======` é o "centro" do conflito. Todo o conteúdo entre o centro e a linha `<<<<<<< HEAD` é o conteúdo existente na branch atual para o qual a referência HEAD está apontando (Current change). Como alternativa, todo o conteúdo entre o centro e `>>>>>>> branch-a-ser-mesclada` é o conteúdo presente em nossa branch a ser mesclada (Incoming Change).

Para resolver o conflito, basta remover todos os divisores de conflito. O conteúdo modificado deve se parecer com:

```html
<p>
this is some content to mess with
content to append
totally different content to merge later
</p>
```

Você pode optar por aceitar o código vindo, manter o atual ou mesclar os dois.

Após resolver todos os conflitos, salve os arquivos, e se necessário, salve-os no repositório local e os publique no repositório remoto com a sequência `git add`, `git commit`e `git push`.









## Repositórios compartilhados

## Como abrir uma Pull Request

## Como abrir uma Issue

## Como adicionar uma página na Wiki

## Como revisar o código alheio (Code Review)

## Como mesclar uma Pull Request

## Como fechar uma Issue

# Kanban

## Metodologias ágeis

## To-do: Trello, Pipefy

# Open Source

## Licenças

# Wiki

## Documentação

## Wikipedia
