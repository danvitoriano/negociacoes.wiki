# Contribuindo
Para contribuir com o projeto open source é muito fácil. Siga os passos seguintes e melhore a nossa aplicação de código compartilhado. 

## Sobre o projeto
Todo o progresso feito em sala de aula com os Hands-On de A até G foram separados em branches. Porém, para esta avaliação, promovemos algumas alterações nas branches para facilitar nosso desenvolvimento. 

O conteúdo inicial dos Hands-On estava na branch `master` e o conteúdo final estava na branch `modules`. Movemos o conteúdo inicial da branch `master` para uma nova branch chamada `client`. O conteúdo final que estava na branch `modules` foi mesclado para a branch `master`, ou seja, agora, a branch `master` possui o conteúdo final do Hands-On e é a partir dela que iniciaremos as branches do nosso projeto _open source_. Veja mais sobre **Criando uma branch para a minha Issue** adiante. 

## Escolhendo uma Issue
O primeiro passo é escolher uma _Issue_ aberta e atribuí-la para você ou seu grupo. 

A _Issue_ descreve uma necessidade de incrementação “_enhanhecement_” ou correção “_bug_” do código. 
Você pode apenas escolher _Issues_ que não tenham donos, isto é, _Issues_ onde o campo _Assigned_ não esteja preenchido com o nome de nenhum usuário ou que ninguém tenha deixado um comentário demonstrando interesse em assumí-la.

Vá até a aba **Issues** no Github do nosso projeto e escolha uma dentre as Issues abertas não assumidas por alguém. 

Para assumir uma _Issue_, deixe um comentário manifestando interesse ao usuário dono do repositório, isto é, a pessoa que tem permissão de escrita. Informe também o nome e RM de outras pessoas parte do seu grupo, caso haja, marcando no comentário o usuário através do @. Para grupos de pessoas, é necessário que cada um dos usuários deixe um comentário também demonstrando interesse.

Após a manifestação de interesse no comentário, a pessoa proprietária do repositório com permissão de escrita, fará a atribuição inserindo o seu nome de usuário no Github (e dos integrantes do seu grupo) no campo **Assigned**. A partir deste momento, esta Issue é de sua responsabilidade, e ninguém mais pode assumí-la. 

**Importante**: evite trabalho individual. Não há _issues_ para todos da classe, por isso é recomendado que você organize uma dupla, trio ou um grupo de até quatro pessoas. Ao assumir uma _Issue_, é **obrigatório** informar em um comentário da _Issue_ o **nome** e **RM** de todas as pessoas responsáveis pela _Issue_. Só assim sua nota será computada. 

### Compartilhando seu progresso

Compartilhe o progresso do seu trabalho com comentários direto da _Issue_. Toda a discussão entre as pessoas do seu grupo e ocasionalmente, comentários de contribuidores de outras _Issues_ devem ser adicionados na _Issue_ para que todos possam acompanhar, discutir e ajudar publicamente. Isso é fundamental para um projeto _open source_. 

## O quadro de Projeto

Ao assumir uma _Issue_, você precisa ir até a aba **Projects**, escolher o nosso **Projeto Open Source** e mover a _Issue_ atribuída a você da coluna **To Do** para a coluna **In Progress**. Isso indica aos contribuidores do projeto que você já está trabalhando na _Issue_ que assumiu. 

## Criando uma branch para minha Issue

Como dito anteriormente, o código inicial do nosso projeto open source agora está na branch `master`. Ela será o repositório central onde todo o conteúdo pronto e revisado pelos contribuidores do projeto permanecerá. 

Ao assumir uma _Issue_ dando _Assigned_ para os usuários do seu grupo, e a colocando em _In Progress_ na aba _Projects_, o próximo passo é criar uma branch a partir da `master` com o nome da sua _Issue_. Todo o código que vai solucionar o problema da sua _Issue_ ficará na branch de mesmo nome, para que ao final você abra uma _Pull Request_ para a `master`, com a finalidade de mesclarmos os códigos e a nossa aplicação _open source_ receba sua contribuição de forma definitiva na `master`. 

> Para saber mais sobre **Branches**, **Merge**, **Pull Request** e outros tópicos relacionados ao Git e Github, consulte o item [Ajuda](https://github.com/danvitoriano/negociacoes/wiki/Ajuda) da nossa Wiki.

### Passos para criar branch da sua Issue

1. SEMPRE crie uma branch a partir da `master`. 
2. Sempre sincronize sua branch `master` local com as atualizações mais recentes do repositório remoto fazendo `git pull origin master`. 
3. Crie a branch para sua _Issue_ com o comando `git checkout -b issue-numero`, ou seja, o nome da sua branch deve ser o numero da sua Issue no Github.
4. Pronto, você já está na branch da sua issue e já pode resolver seu código. Lembre sempre de publicar suas atualizações e salvá-las no repositório remoto com a sequência de comandos: `git add .`, `git commit -m "Descrição do que está sendo salvo" e "git push origin issue-numero".

> Para saber mais sobre **Checkout**, **Add**, **Commit**, **Push** e outros tópicos relacionados ao Git e Github, consulte o item [Ajuda](https://github.com/danvitoriano/negociacoes/wiki/Ajuda) da nossa Wiki.

## Pull Request: enviando sua branch para a master

Ao finalizar as alterações e adições no código da sua branch que resolverá a issue que você assumiu, é preciso abrir uma Requisição de Atualização, chamada popularmente de "Pull Request". Este processo submete o código de uma branch para ser mesclado na branch `master`, a branch que reflete o código mais atualizado, correto e aprovado por todos os contribuidores, isto é, o código que deve estar em produção e ser exibido ao usuário final.

Este processo pode ser feito por comandos via terminal, mas é mais fácil fazer este processo pelo site do Github. 

### Passos para abrir sua Pull Request

1. Acesse o repositório do projeto e altere para a branch correspondente à sua issue
2. Clique no botão **_New Pull Request_**
3. Agora é preciso comparar as duas versões: a sua branch com a master
4. Caso apareça a mensagem **_Can't automatically merge_**, é preciso voltar ao terminal, buscar as atualizações mais recentes da `master` com `git pull origin master` e mesclar as atualizações com a sua branch com `git merge master`, desde que você já esteja na sua branch. Caso haja, resolva os conflitos, salve as alterações e publique novamente no repositório do Gihtub com `git push origin issue-numero`. Repita os passos anteriores até que seja possível a mesclagem automática.
5. Caso apareça a mensagem **_Able to merge_**, sua _Pull Request_ está pronta para ser mesclada automaticamente, isto é, não há conflitos, e os contribuidores poderão revisar seu código após a abertura da solicitação.
6. Verifique a comparação entre os dois códigos através da diferenciação do que você está adicionando ou removendo em casa arquivo.
7. No título informe o nome e número da sua _issue_. Descreva resumidamente as alterações que sua _Pull Request_ propõe para solucionar a _issue_ e informe o número da _issue_ na descrição usando o código markdown `#` + o número da _issue_ para que a sua _Pull Request_ seja linkada com a aba _Projects_ e posso aparecer com disponível para revisão.
8. Após a descrição e revisão, clique no botão **_Create pull request_**.

> Para saber mais sobre **Pull Request** e outros tópicos relacionados ao Git e Github, consulte o item [Ajuda](https://github.com/danvitoriano/negociacoes/wiki/Ajuda) da nossa Wiki.

## Code Review: código revisado por outros contribuidores

Quando uma _Pull Request_ está aberta, todos podem contribuir com a sua revisão. Basta adicionar comentários apontando erros, pontos de atenção, sugestões ou validando o código, aprovando a liberação para mesclagem.

## Mesclando uma branch para a master

Se a proposta de alteração do código da `master` for aprovada pelos contribuidores e pela pessoa com permissão de escrita no repositório, sua branch será mesclada com a `master`, ou seja, sua _Pull Request_ será aprovada. Automaticamente ela será listada como **_Merged_**. Após este processo, você pode apagar sua branch, pois o código já está na branch principal, disponível para que todos atualizem seus repositórios locais, além de publicá-la em produção.