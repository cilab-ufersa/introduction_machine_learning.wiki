# 1. O que é Google Colab?
Google Colab é um produto gratuito desenvolvido pelo Google, com o objetivo de permitir que o usuário utilize notebooks **Jupyter** para executar códigos arbitrários pelo seu navegador. 

Ele pode ser fortemente utilizado **individualmente** ou de forma **colaborativa** nas áreas de Inteligência Artificial, Aprendizado de Máquina, estudos relacionados a Dados e muito mais.

## 1.2. O que é Jupyter
Jupyter é um projeto sem fins lucrativos e de código aberto, que visa oferecer suporte na área da Ciência de Dados, Computação Científica, ou projetos que funcionem de forma interativa. Atualmente são suportados mais de 40 linguagens de programação.

Saiba mais: [Jupyter](https://jupyter.org/)


# 2. Como iniciar com o Google Colab
## 2.1 Acesse o site
Acesse o [Google Colab](https://colab.research.google.com/). Ao abrir o website, você será encaminhado para uma tela introdutória, onde você poderá ler mais detalhadamente algumas funcionalidades do próprio Google Colab, bem como exemplos, sugestões de cursos e outros recursos extras do programa.

## 2.2 Crie um novo notebook
No canto superior esquerdo, existe um botão chamado *Arquivo*. Clique sobre essa opção e selecione *Novo Notebook* para iniciar.

Ao criar o novo Notebook, uma tela com apenas uma célula em branco aparecerá na tela. Esse será seu ambiente de trabalho no Google Colab.

##### PS: Caso você já tenha um notebook criado, você pode escolher a opção *Abrir Notebook*, para continuar a edição do seu arquivo. 

# 3. Usando o Google Colab
Antes de começar a usar efetivamente os comandos no Notebook Jupyter, vamos entender o que está em nossa disposição, para facilitar o entendimento.

## 3.1 Célula
Ao criar esse notebook, o primeiro item que você verá em sua tela é um retângulo que se destacará na parte superior de sua tela, e esse retângulo é denominado "**Célula**", que terá uma visualização aproximada a isso:
```

```
Essas células serão os espaços utilizados para escrever os códigos. Caso ela não apareca diretamente em sua tela, você poderá ir no canto superior esquerdo, em um botão escrito "**+ Código**", para gerar uma nova célula.

Você também pode escrever um texto nessa célula, escolhendo a opção **+ Texto**, e você poderá utilizar esta opção para organizar seu código, separando da forma que achar melhor. Os textos não afetarão na execução do código.

## 3.2 Botões

### 3.2.1 Play
Vamos começar com um botão de play:  <img alt="Play Button" align="center" src="https://cdn-icons-png.flaticon.com/512/109/109197.png#gh-light-mode-only" width="30"/>
<img alt="Play Button" align="center" src="https://cdn0.iconfinder.com/data/icons/google-material-design-3-0/48/ic_play_circle_filled_white_48px-512.png#gh-dark-mode-only" width="30"/>
encontrado no canto esquerdo da célula, ele é quem vai permitir você a executar essa célula.

### 3.2.2 Edição de Célula
- Seta para cima e para baixo
<img alt="Arrow Up" align="center" src="https://cdn-icons-png.flaticon.com/512/25/25637.png#gh-light-mode-only" width="30"/>
<img alt="Arrow Up" align="center" src="https://findicons.com/files/icons/2315/default_icon/256/arrow_up_inv.png#gh-dark-mode-only" width="30"/> movem a célula para cima ou para baixo de outras células;
- Link <img alt="Link" align="center" src="https://cdn2.iconfinder.com/data/icons/pittogrammi/142/95-512.png#gh-light-mode-only" width="30"/><img alt="Link" align="center" src="https://icon-library.com/images/permalink-icon/permalink-icon-4.jpg#gh-dark-mode-only" width="20"/> copia o link da célula em específico, para compartilhar com outras pessoas;
- Comentário <img alt="Link" align="center" src="https://cdn-icons-png.flaticon.com/512/2182/2182946.png#gh-light-mode-only" width="30"/><img alt="Link" align="center" src="https://www.citypng.com/public/uploads/small/11641399338qh56i9ymwc2qkcblkvtvcx8o6lqmqlnhq4my6cdn9f9x0pgeenyulzkof90rcqwlzt7ht7nmzxr3pfolexsekfcrdfydirzgv1gi.png#gh-dark-mode-only" width="30"/> adiciona um comentário que pode ser lido pelo seu amigo ou você mesmo, posteriormente;
- Editar <img alt="Link" align="center" src="https://cdn-icons-png.flaticon.com/512/40/40031.png#gh-light-mode-only" width="22"/><img alt="Link" align="center" src="https://ouch-cdn2.icons8.com/R64iX2CSJbhGfafxRpivh9zjJqgcxWeMnmLi-fp7uYI/rs:fit:456:456/wm:1:re:0:0:0.8/wmid:ouch/czM6Ly9pY29uczgu/b3VjaC1wcm9kLmFz/c2V0cy9zdmcvNDMw/L2I4OGM1NzI0LTVi/YzYtNGE1ZC05NGU2/LTA3MzNhOTNiODM2/Ny5zdmc.png#gh-dark-mode-only" width="20"/> edita as configurações da célula;
- Excluir <img alt="Link" align="center" src="https://cdn-icons-png.flaticon.com/512/860/860829.png#gh-light-mode-only" width="22"/><img alt="Link" align="center" src="https://findicons.com/files/icons/1681/siena/256/trash.png#gh-dark-mode-only" width="20"/> deleta a célula selecionada.

### 3.2.3 Novas Células
Para adicionar novas células, temos 3 formas de fazer isso dentro do Google Colab, e elas são:
1. O botão **+ Código** ou **+ Texto** acima do botão de play
2. O botão **+ Código** ou **+ Texto** na célula criada (note que se você posicionar o mouse na parte inferior da célula, você criará uma célula abaixo, e se posicionar o mouse na parte superior, uma célula acima)
3. Indo em **Inserir** no menu superior e selecionando **Célula de Código** ou **Célula de Texto**

## 3.3 Execução
Vamos começar com um comando básico, onde utilizaremos a linguagem de programação **Python** <img alt="Python" align="center" src="https://cdn3.iconfinder.com/data/icons/logos-and-brands-adobe/512/267_Python-512.png" width="25"/>. Para você que quer aprender, utilizaremos 1 (uma) célula para esse exemplo. Comece criando uma célula (caso não tenha nenhuma).

Nessa célula, vamos realizar uma soma e imprimir o valor abaixo dessa célula, então você pode fazer:
```Python
soma = 5 + 5
print(soma)
```
Após clicar no botão <img alt="Play Button" align="center" src="https://cdn-icons-png.flaticon.com/512/109/109197.png#gh-light-mode-only" width="30"/>
<img alt="Play Button" align="center" src="https://cdn0.iconfinder.com/data/icons/google-material-design-3-0/48/ic_play_circle_filled_white_48px-512.png#gh-dark-mode-only" width="30"/>, um resultado aparecerá abaixo da célula contendo o valor **10**, o que significa que o programa funcionou e aquela célula está correta.

Agora vamos nos aprofundar um pouco mais no uso das células. Digamos que queremos fazer o cálculo em uma célula, mas imprimir o resultado em outra célula. Para isso, podemos _criar mais uma célula_ e fazer o seguinte exemplo:

```Python
soma = 5 + 5
```
```Python
print(soma)
```
E com isso, executar as duas células manualmente, ou ir em **Ambiente de Execução** no menu superior e selecionar **Executar tudo**. Você também pode usar o atalho **Ctrl + F9** para realizar a mesma função.


> Sinta-se livre para utilizar quantas células quiser e colocar quantas linhas precisar em cada célula. A organização do seu código partirá do que você está fazendo, então use sua lógica e criatividade.

### 3.4 Adicionando pessoas ao projeto
Para que mais pessoas editem o mesmo arquivo que você, é muito simples. Para isso, você precisará ir no canto superior direito, perto da sua foto de perfil e clicar na opção **Compartilhar**, adicionar uma pessoa ou grupo nessa tela, ou compartilhar o link para que todos possam visualizar/editar e enviar o link ou notificar a pessoa de que ela foi adicionada ao Google Colab.
> Cuidado para não liberar trabalhos importantes para todos que tiverem o link.

Após outras pessoas realizarem alterações e salvarem os respectivos arquivos, todas as pessoas adicionadas ao projeto, receberão a atualização dentro de alguns segundos.

## 3.5 Instalando novas bibliotecas
O próprio Google Colab já conta com as bibliotecas mais famosas pré-instaladas em seu sistema, mas para instalar novas, como o terminal do Google Colab só está disponível para a versão Pro, existe outra maneira de realizar esta função.

Para isso, você precisa simplesmente ir em uma célula e digitar **!pip install nome_da_biblioteca**, como no exemplo:
```Python
!pip install pandas
```
> Nota: Pandas já está instalado no Google Colab, então você receberá a mensagem "Requirement already satisfied" (Requerimento já satisfeito).

## 3.6 Baixando/Salvando o Projeto
Caso queira trocar de IDE, salvar e/ou baixar o arquivo, você poderá ir no menu **Arquivos** e selecionar a opção que precisar. Note que ao selecionar **"Fazer Download"**, você verá duas opções disponíveis, uma sendo *.ipynb* e outra sendo *.py*.
- .ipynb (IPython Notebook) é a extensão para arquivos utilizados em notebooks Python. Você poderá salvar o arquivo nesta extensão caso vá executá-lo ou editá-lo em outro notebook.
- .py (Python) é a extensão pura do Python, linearmente executável, que não utiliza células para compilar.
___
> Agora que você sabe o basico do Google Colab, sinta-se livre para explorar novos horizontes sozinho ou com seus amigos.
___
# 4. Links importantes
- [Google Colab](https://colab.research.google.com/) <img alt="Play Button" align="center" src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d0/Google_Colaboratory_SVG_Logo.svg/1200px-Google_Colaboratory_SVG_Logo.svg.png" width="30"/>
- [Jupyter](https://jupyter.org/) <img alt="Play Button" align="center" src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Jupyter_logo.svg/1200px-Jupyter_logo.svg.png" width="25"/>
- [Documentação Python](https://docs.python.org/pt-br/3/) <img alt="Python" align="center" src="https://cdn3.iconfinder.com/data/icons/logos-and-brands-adobe/512/267_Python-512.png" width="25"/>