# **O que é o GitHub?**
## _GitHub é uma plataforma de hospedagem de código para controle de versão e colaboração. Permite que você e outras pessoas trabalhem juntas em projetos de qualquer lugar._

### Este tutorial ensina os conceitos básicos do GitHub, como repositórios , ramificações , confirmações e solicitações de recebimento . Você criará seu próprio repositório Hello World e aprenderá o fluxo de trabalho Pull Request do GitHub, uma maneira popular de criar e revisar códigos.

Nenhuma codificação necessária
Para concluir este tutorial, você precisa de uma conta GitHub.com e acesso à Internet. Você não precisa saber como codificar, usar a linha de comando ou instalar o Git (o software de controle de versão do GitHub é baseado).

Dica: abra este guia em uma janela (ou guia) separada do navegador para que você possa vê-lo enquanto conclui as etapas do tutorial.


Etapa 1. Crie um Repositório
Um repositório é geralmente usado para organizar um único projeto. Os repositórios podem conter pastas e arquivos, imagens, vídeos, planilhas e conjuntos de dados - tudo o que seu projeto precisar. Recomendamos incluir um arquivo LEIA - ME ou um arquivo com informações sobre o seu projeto. O GitHub facilita a adição de um ao mesmo tempo em que você cria seu novo repositório. Ele também oferece outras opções comuns, como um arquivo de licença.

Seu hello-worldrepositório pode ser um local onde você armazena idéias, recursos ou até compartilha e discute coisas com outras pessoas.

Para criar um novo repositório
No canto superior direito, ao lado do seu avatar ou identicon, clique em e, em seguida, selecione Novo repositório .
Nomeie seu repositório hello-world.
Escreva uma breve descrição.
Selecione Inicializar este repositório com um README .
new-repo-form

Clique em Criar repositório .


Etapa 2. Crie uma ramificação
Ramificação é a maneira de trabalhar em diferentes versões de um repositório ao mesmo tempo.

Por padrão, seu repositório possui um ramo chamado masterque é considerado o ramo definitivo. Usamos ramificações para experimentar e fazer edições antes de enviá-las master.

Quando você cria uma ramificação fora da masterramificação, está fazendo uma cópia, ou instantâneo, mastercomo era naquele momento. Se alguém fez alterações na masterramificação enquanto você trabalhava nela, você pode obter essas atualizações.

Este diagrama mostra:

O masterramo
Um novo ramo chamado feature(porque estamos fazendo 'trabalho de recursos' nesse ramo)
A jornada que featureleva antes de ser mescladamaster
um ramo

Você já salvou versões diferentes de um arquivo? Algo como:

story.txt
story-joe-edit.txt
story-joe-edit-reviewed.txt
As ramificações atingem objetivos semelhantes nos repositórios do GitHub.

Aqui no GitHub, nossos desenvolvedores, escritores e designers usam ramificações para manter as correções de bugs e o trabalho de recursos separados da nossa masterramificação (produção). Quando uma mudança está pronta, eles mesclam sua ramificação master.

Para criar uma nova ramificação
Vá para o seu novo repositório hello-world.
Clique no menu suspenso na parte superior da lista de arquivos que diz branch: master .
Digite um nome de filial,, readme-editsna nova caixa de texto da filial.
Selecione a caixa azul Criar ramo ou pressione “Enter” no teclado.
gif de ramo

Agora você tem dois ramos, mastere readme-edits. Eles parecem exatamente iguais, mas não por muito tempo! Em seguida, adicionaremos nossas alterações ao novo ramo.


Etapa 3. Faça e confirme alterações
Bravo! Agora, você está na visualização de código de sua readme-editsramificação, que é uma cópia de master. Vamos fazer algumas edições.

No GitHub, as alterações salvas são chamadas de confirmações . Cada confirmação tem uma mensagem de confirmação associada , que é uma descrição que explica por que uma alteração específica foi feita. As mensagens de confirmação capturam o histórico de suas alterações, para que outros colaboradores possam entender o que você fez e por quê.

Fazer e confirmar alterações
Clique no README.mdarquivo
Clique no  ícone de lápis no canto superior direito da visualização do arquivo para editar.
No editor, escreva um pouco sobre você.
Escreva uma mensagem de confirmação que descreva suas alterações.
Clique no botão Confirmar alterações .
comprometer

Essas alterações serão feitas apenas no arquivo LEIA-ME no seu readme-editsramo, portanto, agora esse ramo contém conteúdo diferente master.


Etapa 4. Abra uma solicitação de recebimento
Edições agradáveis! Agora que você possui alterações em uma ramificação master, é possível abrir uma solicitação de recebimento .

Os pedidos de solicitação são o coração da colaboração no GitHub. Ao abrir uma solicitação de recebimento , você está propondo suas alterações e solicitando que alguém revise e receba sua contribuição e as junte à ramificação. As solicitações de recebimento mostram diferenças, ou diferenças, do conteúdo de ambos os ramos. As alterações, adições e subtrações são mostradas em verde e vermelho.

Assim que você efetua um commit, é possível abrir uma solicitação pull e iniciar uma discussão, mesmo antes de o código terminar.

Ao usar o sistema @ menção do GitHub em sua mensagem de solicitação de recebimento, você pode solicitar feedback de pessoas ou equipes específicas, estejam elas no final do corredor ou a 10 fusos horários.

Você pode até abrir solicitações pull em seu próprio repositório e mesclá-las você mesmo. É uma ótima maneira de aprender o fluxo do GitHub antes de trabalhar em projetos maiores.

Abra uma solicitação pull para alterações no README
Clique na imagem para ver uma versão maior

Degrau	Captura de tela
Clique no  Guia Solicitação de recebimento e, na página Solicitação de recebimento, clique no botão verde Novo pedido de recebimento.	pr-tab
Na caixa Comparações de exemplos , selecione a ramificação criada readme-editspara comparar com master(o original).	ramo
Examine suas alterações nas diferenças na página Comparar, verifique se elas são o que você deseja enviar.	diff
Quando estiver convencido de que essas são as alterações que você deseja enviar, clique no grande botão verde Criar solicitação de recebimento.	criar puxar
Atribua um título à sua solicitação e escreva uma breve descrição de suas alterações.	pr-form
Quando terminar sua mensagem, clique em Criar solicitação de recebimento !

Dica : você pode usar emoji e arrastar e soltar imagens e gifs em comentários e solicitações de recebimento.


Etapa 5. Mesclar sua solicitação de recebimento
Nesta etapa final, é hora de reunir suas alterações - mesclando sua readme-editsramificação à masterramificação.

Clique no botão verde de solicitação de mesclagem para mesclar as alterações master.
Clique em Confirmar mesclagem .
Vá em frente e exclua a ramificação, já que suas alterações foram incorporadas, com o botão Excluir ramificação na caixa roxa.
fundir excluir

Comemoro!
Ao concluir este tutorial, você aprendeu a criar um projeto e fazer uma solicitação pull no GitHub!

Aqui está o que você realizou neste tutorial:

Criou um repositório de código aberto
Iniciou e gerenciou uma nova filial
Alterou um arquivo e confirmou essas alterações no GitHub
Abriu e mesclou uma solicitação de recebimento
Dê uma olhada no seu perfil do GitHub e você verá seus novos quadrados de contribuição !

Para saber mais sobre o poder das solicitações de recebimento, recomendamos a leitura do Guia de fluxo do GitHub . Você também pode visitar o GitHub Explore e se envolver em um projeto de código aberto.
