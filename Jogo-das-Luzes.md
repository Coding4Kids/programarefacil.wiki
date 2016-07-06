![LEDs](https://media.giphy.com/media/Q8RUoV1EqCmPu/giphy.gif)  
  
Objetivos
● A p l i c a r o s c o n h e c i m e n t o s d e e l e t r ó n i c a e S c r a t c h p a r a i m p l e m e n t a r o Jogo de Luzes
Material
● 1 Raspberry Pi
● 1 Breadboard
● 5LEDs
● 5 Resistências
● 6 Jumper wires (fios de ligação)
● Sensor de pressão (opcional)
● Programa Scratch GIO 4 A - Montar a B readboard
Agora que já sabes montar um circuito simples, que tal irmos mais além? Para o Jogo das Luzes vais ter que montar o circuito esquematizado na Figura 1. Lembra-te de verificar as posições corretas dos pinos do esquema de pinos da Figura 2.
1. Monta o circuito como mostra Figura 1.
2. Chama o monitor para verificar as ligações, e liga o
RPi.
    “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 27
 
  Figura 1: Esquema do circuito do Jogo de Luzes.
Figura 2: P osição dos pinos GPIO. B - Criar a ação piscar
Para programares o jogo, vais usar o S cracth GPIO 4. 
Vamos começar por criar a ação piscar: uma ação piscar faz com que o LED seja acendido, fique aceso durante 0.05 segundos e depois se apague. Cada um dos LED deverá ter a sua ação.
3. Insere o controlo ‘ QuandoreceberaaçãoX’, e cria uma nova ação, sendo ‘X’ o nome da ação (ex: “x1, x2, ...”).
4. Anunciaação pin11high.
5. Insereumtempodeesperade0.05.
  “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 28
 
 6. Anunciaação pin11low.
7. Repete os pontos 1 a 6 para os restantes pinos (pin12, pin13, pin15 e pin16), mudando o nome da ação para cada um dos pinos (ex: x11, x12,...)
8. Insere um controlo que ao pressionar a letra ‘T’, do teclado, executa as ações que definiste anteriormente todas ao mesmo tempo (anúncio sem espera):
a. Control > ‘ Whentkeypressed’ 
b. Control > ‘ broadcastX’ (ex: x1, x2, ...)
C - Fazer os LED piscar em sequência
Os LEDs devem piscar em sequência, da esquerda para a direita. Para isso vais usar as ações do ponto anterior.
9. Começapordefiniraletra‘G’doteclado,comoaletraqueiniciao jogo:
Control  > ‘ Whengkeypressed’ 10.Adiciona o bloco sempre:
Control > ‘ forever’ 
11. Dentro do ciclo ‘sempre’, repete o seguinte 5 vezes (uma por cada
LED):
a. Anuncia ação “x_” e espera. O valor será o nome das ações criadas na primeira parte (ex: x1, x2, ...):
Control > ’ broadcastXandwait’  D - Parar quando clicar em espaço
Quando se clica na tecla espaço, o jogo deverá parar.
12.Insere um controlo que recebe a tecla espaço.
13.Adiciona o bloco ‘ stopall’ q ue está no separador C ontrol.
 “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 29
 
 E - Verificar se ganhou o jogo, ou não
Para verificar se ganhámos o jogo, temos que verificar que após parar LED aceso é o 3o. Para isso é preciso fazer alterações nas ações piscar para definir o LED que estamos a acender.
14.Cria a variável ‘LedAtual’:
V ariables > ‘ makevariable’ 
15. Em cada uma das ações piscar (x1, x2, etc..) define a variável ‘LedAtual’ com o número do LED correspondente. Por exemplo, na ação do pin11, define ‘LedAtual’ como 11. Para isso, insere este a instrução seguinte antes do ‘ pinXXhigh’ :
Variables > ‘ setLedAtualtoX’ 
F - Mostrar mensagem ‘Ganhou’ ou ‘Perdeu’
Ao parar, se o LED for o correto deverá aparecer a mensagem ‘Ganhou’. Caso contrário deverá aparecer a mensagem ‘Perdeu’. Faz as mudanças no bloco que está a parar o jogo para que as mensagens apareçam (‘ Whenspacekeypressed’ ).
16.Verificar se ‘LedAtual’ é igual a 13
a. Control> ‘ if__else__’ 
b. Dentro do bloco ‘ ifAQUIelse__’ , adicionar:
O perators > ‘ _=_’ 
17. Se for igual, ‘ if_AQUIelse’ , mostra a mensagem ‘Ganhou’ e
repita 5 vezes o seguinte:
a. ExecuteaaçãodoLED13(anuncieeespere) b. Espere1segundo
18. Se for diferente, ‘i f _ else AQUI’ , mostra a mensagem ‘Perdeu’. G -Apagar os LED e terminar
Como medida de segurança, ao parar o jogo, todos os LED devem ser desligados.
19.Para cada um dos LED, execute (anuncie) a ação ‘ pinXXlow’ no bloco anterior.
 “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 30
 
H - Adicionar um botão (opcional)
Introduz um sensor de pressão (botão) para parar o jogo, em vez da tecla de espaço.
20. Introduz a seguinte alteração ao teu circuito:
Figura 3: Esquema do circuito do Jogo de Luzes com adição do botão.
21. No programa, adiciona um controlo que recebe a letra ‘G’ do
teclado
22. Define um ciclo (‘ forever’ ) e dentro dele:
a. Verifica se valor do sensor, ‘pin26’ (‘ pin26sensor value” ) é igual a 0.
b. Repeteospassos15ao17
Desafio
Para melhorar o jogo, podemos adicionar as seguintes funcionalidades:
● Quando se ganha ou perde, é emitido um som distinto.
● O tempo que cada LED fica aceso e o tempo do intervalo entre o piscar deles vai diminuindo gradualmente com o tempo (ou então definir nível de dificuldade). Para esta funcionalidade deverás definir uma variável com os respetivos tempos, que será usada pelas ações.
● Coloca os LED a piscar em várias direções.