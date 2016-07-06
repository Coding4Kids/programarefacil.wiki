Objetivos
● Conhecer a ferramente de programação por blocos S cratch e compreender as suas funcionalidades
● Identificar e entender a interação com hardware disponibilizada pela ferramenta
Material
● 1 Raspberry Pi
● Programa S cratch
O R aspberry Pi pode ser programado com uma linguagem muito simples, o S cratch. Para abrires o S cratch segue: 
Menu > P rogramming > S cratch
Em alternativa, se o ícone correspondente estiver no ambiente de trabalho, basta fazeres duplo clique sobre o mesmo. Isto irá abrir a aplicação que serve para criar programas de computador!
Após fazeres o passo anterior deverás ver um ecrã semelhante à imagem seguinte:
Figura 1:
Ambiente de trabalho do Scratch. 
    “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015
programarefacil.com - 19
 
 Esta janela divide-se em quatro áreas principais:
1. Palete – contém oito tipos de blocos de instruções que usarás para dar instruções ao programa.
2. Área de código ( S cript Area) – é nesta área que criarás o teu programa. As instruções do programa vão ser criadas arrastando blocos da P alete p ara aqui! Esta área tem três separadores na parte superior:
a. Scripts: ondecolocasosblocosdeinstruçõesdoprograma; b. Costumes: ondedefinesasimagensparacadapersonagem; c. Sounds: ondeconfigurasossonsdoprograma;
3. Janeladevisualização (S tage) –mostraocenáriodoteuprograma.
4. Lista de Personagens ( S prite List) – mostra a lista de personagens existentes. Aqui podes adicionar novas personagens ou retirar alguma já existente. Cada programa criado precisa de ter personagens, chamadas s prite. Quando inicias o S cratch, nesta área já se encontra um personagem, o gato cor-de-laranja (ver Figura 1).
Atividade 1 – Personagem a andar
A. Vamos começar por criar um programa que fará a nossa personagem andar e mudar de cor, enquanto toca uma música de fundo.
Começa por criar um novo programa: File> N ew
Se surgir uma janela, seleciona ‘N o’ .
Todos os blocos de instruções que vais usar para criar o teu programa estão contidos na P alete, mas em separadores diferentes. Vais selecionar blocos de instruções e arrastá-los para a S cript Area. 
1. No separador C ontrol, seleciona o bloco de instruções ‘ When GreenFlagclicked’ , e arrastá-o para a S cript Area. 
2. NoseparadorC ontrol, selecionaobloco‘ repeat10’ earrásta-o para debaixo do bloco de instruções que escolheste no ponto 1.
3. No separador M otion, e scolhe o bloco ‘ move10steps’ e arrásta-o para dentro do bloco ‘r epeat10’ .
4. Vamosmudaracordopersonagem:noseparadorL ookse scolhe o bloco ‘ changecoloreffectby25’ e arrásta-o para dentro do bloco ‘ repeat10’ .
5. Vamos adicionar uma música de fundo: no separador S ound escolher o bloco ‘ playdrumXfor0.2beats’ .
 “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 20
 
 B. C.
6. Testa o teu programa e vê como ficou: carrega no botão com a bandeira verde na janela de visualização.
Tenta compreender o que cada bloco faz, e altera alguns dos valores e a ordem dos blocos para veres o que muda no programa.
Vamos agora mudar a imagem de fundo:
1. Na S prite List seleciona o ícone com o nome ‘Stage’ que se encontra do lado esquerdo
2. Na S cript Area, no separador B ackgrounds, c lica em I mport para criares um novo fundo. Escolhe uma imagem que te agrade!
 “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 21
 
 Atividade 2 – Contar os números
A. Por a personagem a contar números a partir do 1. Cria um novo programa:
File> N ew
Se surgir uma janelam seleciona ‘N o’ .
1. NaP alete, noseparadorC ontrol,s elecionaoblocodeinstruções ‘ When GreenFlagclicked’ .
2. No separador V ariables, clica no botão ‘ Makeavariable’ e introduz C ontador como nome da variável. Esta variável vai funcionar como o contador dos números.
3. NoseparadorV ariable,s elecionaobloco‘ setcountertoX’ , arrásta-o para dentro do bloco selecionado no ponto anterior, e altera o valor ‘X ’ para ‘1’.
4. No separador C ontrol, s eleciona o bloco ‘ forever’ e arrásta-o para dentro do bloco selecionado no ponto anterior.
5. Dentrodonovobloco‘ forever’ :
arrásta-o para dentro do bloco ‘ sayhello!..’ .
c) Por fim, ainda no separador V ariables, seleciona e arrasta o
bloco “ changecontadorby1” . 6. Testaoteuprograma.
B. Põe o personagem a contar apenas números impares.
C. Põe o personagem a contar apenas números pares.
D. Adiciona agora o som do gato a miar quando disser o número (dica: u s a o s e p a r a d o r S  o u n d )  .
escolhe o bloco ‘ say Hello! for 2 b) No separador V ariables, escolhe o bloco ‘ contador’ e
a) No separador L ooks, secs’ e arrásta-o:
 “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 22
 
 Atividade 3 – Fala com a personagem
A. Dizer o nome ao personagem. Cria um novo programa:
B.
File> N ew
Se surgir uma janelam seleciona ‘N o’ .
1. No separador C ontrol, e scolhe o bloco de instruções “ When GreenFlagclicked” e arrásta-o para a S cript Area.
2. No separador S ensing c lica no botão “ askXandwait” e introduz “C omo te chamas?” no valor de ‘X’.
3. EmL ooks,selecionaea rrastaobloco“s ayHello!forYsecs” .
4. No separador O perators, seleciona e arrasta o bloco “ join Y Z” para dentro do bloco anterior: “ sayHello!” . No valor de ‘Y’, escreve “Olá, “, e no valor de ‘Z ‘ coloca o bloco ‘ answer’ que encontras no separador S ensing. 
5. Repeteopasso2,perguntandoagora“Quantosanostens?”.
6. Arrasta o bloco ‘ if __else’ , que se encontra no separador
Control. 
7. Adiciona dentro da condição do bloco ‘ ifAQUIelse__’ , o
bloco ‘ _>_’ que se encontra no separador O perators. 
8. No lado esquerdo do bloco ‘ _>_’ anterior, insere o bloco
‘ answer’ , e no lado direito insere o valor 17.
9. Dentro do bloco ‘ if__AQUIelse__’ põe o bloco ‘ sayX for2secs’ , sendo X = “Já és muito velho para a Universidade Júnior”.
10.Dentro do bloco ‘ if__elseAQUI’ insere o bloco ‘ sayXfor 2secs” , sendo X = “Ainda podes ir para a Universidade Júnior”.
11.Testa o teu programa.
Adiciona agora outras perguntas ao programa.
 “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 23
 
 Atividade 4 - Breakdance
A. Vamos agora criar um programa que ponha a nossa personagem a dançar.
Cria um novo programa: File> N ew
Se surgir uma janelam seleciona ‘N o’ .
1. Na S prite List clica no ícone para criares um novo personagem. Vão aparecer várias imagens já existentes, escolhe a imagem “Breakdancer 1”.
2. No separador C ontrol a rrasta bloco de instruções ‘ WhenGreen Flagclicked’ para a S cript Area.
3. No separador C ontrol, seleciona e arrasta o bloco ‘f orever’,  colocando debaixo do bloco escolhido no ponto anterior.
4. NoseparadorL ooks, escolheobloco‘ nextcostume’ earrásta-o para dentro do bloco ‘ forever’ .
5. No separador C ontrols, seleciona e arrásta o bloco ‘ wait1 secs’ . 
6. Muda agora na S cript Area para o separador C ostumes e carrega n o b o t ã o I  m p o r t .   E s c o l h e a i m a g e m “ B r e a k d a n c e r 2 ” .
7. Repete o passo 6, adicionando as imagens “Breakdancer 3” e “Breakdancer 4”.
8. Na S cript Area, no separador S ounds, carrega no botão I mport e escolhe o som “Hip Hop”.
9. Ainda no separador S ounds, escolhe o bloco ‘ playsoundX until done’ e c o l o c a - o d e n t r o d o b l o c o c r i a d o n o p o n t o a n t e r i o r .
10.Testa agora o teu programa.
B. Muda o cenário de fundo e adiciona novas animações ao
personagem.
 “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 24
 
Atividade 5 - Move a personagem
A. Vamos por nossa personagem a mexer, consoante a tecla que pressionamos.
Cria um novo programa: File> N ew
Se surgir uma janelam seleciona ‘N o’ .
1. No separador C ontrol a rrasta o bloco de instruções ‘ Whenspace keypressed’ para a S cript Area, e muda o “space” para “up arrow”.
2. NoseparadorM otiona rrastaobloco‘ pointindirectionX’  e coloca-o debaixo do bloco escolhido no ponto anterior. Define o valor de ‘X’ como 0.
3. Seleciona agora o bloco ‘ moveXsteps’ . Define o valor de ‘X’ como 10.
4. Selecionaobloco‘ ifonedge,bounce’ .
5. Porfim,adicionaobloco‘ pointindirectionX’ .
6. Repete os passos 1 a 5 mais três vezes, para adicionares as instruções para se mover para a esquerda, direita e para baixo.
Altera os parâmetros conforme a direção (ex: para mover esquerda:
“left arrow”, “point in direction= -90 (left)”, )
7. Testaoteuprograma.
B. Adiciona uma animação ao personagem (dica: usa o bloco ‘ next
costume’ ).

  
Exemplos de Jogos em Scratch
Nos links em baixo podes encontrar outros exemplos. Diverte-te a explorar!
S u p e r M a r i o G a l a x y :  J o g o d o S u p e r - M á r i o à v o l t a d o m u n d o . http://scratch.mit.edu/projects/Dolfus555/162167
Wipeout:  Jogo baseado no concurso de TV “Wipeout”. http://scratch.mit.edu/projects/awesomestickdude/1149306
S o r t i n g H a t :  j o g o d e e s c o l h a d e e q u i p a d a s a g a H a r r y P o t t e r . http://scratch.mit.edu/projects/10727966/
Airport: jogo para aterrar os aviões nas pistas de um aeroporto http://scratch.mit.edu/projects/10260081/
Palavras Difíceis:  jogo em português para adivinhar palavras http://scratch.mit.edu/projects/10699396/
Park19:  jogo de retirar um carro de um estacionamento http://scratch.mit.edu/projects/3311003/
Piano:  simulador para tocar quatro instrumentos musicais. http://kids.sapo.pt/scratch/projects/guilhermeeh/667
Bingo:  jogo do Bingo com bandeiras de países. http://kids.sapo.pt/scratch/projects/ffred/1950