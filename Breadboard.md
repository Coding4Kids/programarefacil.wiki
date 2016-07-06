O R aspberry Pi pode ser ligado a componentes externos, tais como lâmpadas, sensores, motores, etc., e pode ser programado em várias linguagens, desde linguagens simples e introdutórias, como o Scratch, até linguagens profissionais, como o Python.
Objetivos
● Compreender princípios básicos de eletrónica e montar um sistema eletrónico simples, com recurso a uma Breadboard, LEDs e resistências
● Explorar como o RPi pode alimentar e controlar um sistema eletrónico externo com recurso aos pinos GPIO e a linha de comandos (S hell) do RPi
● Utilizar a linguagem de programação introdutória Scratch para controlar o sistema eletrónico
Material
● 1 Raspberry Pi
● 1 B readboard
● 1 LED (Díodo Emissor de Luz) ● 1 Resistência 1KΩ
● 2 Jumper wires (fios de ligação)
Figura 1: Material a usar na montagem do circuito. “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 13
     
  Figura 2: Número dos pinos por disposição física.
Figura 3: Esquema de montagem do circuito na b readboard.
   Figura 4. E xemplo de montagem do circuito da Figura 3.
“Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 14
 
 A – Montar o Circuito
1. GarantequeoRPiestádesligadodacorrente.
2. Liga o terminal fêmea (ver Figura 1) de um J umper wire ao p ino 6 do
RPi (verifica a posição do pino na Figura 2).
O pino 6 é um pino de terra (g round) , o que significa que tem voltagem 0 e funciona como o pino negativo de uma bateria.
3. Liga o terminal fêmea de um J umper Wire ao p ino 1 d o RPi (verifica a posição do pino na Figura 2).
O pino 1 fornece energia ao circuito eléctrico (3.3 V), e funciona como o pino positivo de uma bateria. É este pino que permite que o LED acenda.
4. MontaocircuitoeléctricoconformeoesquemadaFigura4.
Se o LED tiver uma “perna” mais comprida que a outra, essa perna é o ânodo do LED (pino negativo) e deverá ser ligada num ponto da breadboard q ue fique na coluna do fio ligado ao p ino 1 do RPi.
Isto acontece porque na b readboard esses dois pontos estão unidos por um fio eléctrico e assim o circuito fica fechado, permitindo que a eletricidade passe.
5. Chama o monitor para verificar as ligações e trazer as fontes de alimentação para ligar o RPi. Na Figura 4 tens um exemplo de montagem do circuito.
É muito importante que as ligações estejam todas bem feitas, uma vez que o RPi é um aparelho muito sensível, e uma ligação a um pino errado pode queimá-lo!
6. LigaoRPiàfontedealimentação.OLEDvaiacender!
PARABÉNS! C onseguiste usar o RPi para fornecer energia a um LED. Mas só isto não chega pois não? Agora vamos ligar o RPi não só para dar energia ao LED mas também para controlares quando o ligar e desligar.
  “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 15
 
 B – Utilizar a S hell para ligar e desligar o LED
 Figura 5: Posição dos pinos GPIO.
1. GarantequeoRPiestádesligadodacorrente.
2. No circuito que montaste, desliga o terminal fêmea do J umper Wire que está ligado ao p ino 1 do RPi e liga-o ao pino G PIO 18 (verifica a posição do pino na Figura 5 - bola amarela 18).
Existe uma diferença entre estes dois pinos. O p ino 1 que utilizámos
na atividade anterior está sempre “ligado”, ou seja, não é possível deixar de fornecer energia ao circuito. O pino G PIO 18 tem dois estados possíveis: leitura e escrita. Neste caso, é o modo de escrita que nos interessa.
3. Chamaomonitorparaverificarasligações.
4. Liga o RPi a um ecrã. Nesta atividade vamos ligar-nos ao RPi por VNC, usando um computador convencional e seguindo o protocolo ‘C omo aceder ao RPi?’ . O teu monitor vai-te ajudar neste passo!
5. Liga o RPi à corrente. Por esta altura, se tudo estiver correto, deverá aparecer imagem no monitor
6. Quando estiver a ser mostrado o ambiente gráfico, abre a linha de comandos: M enu >  A ccessories >  L XTerminal ou clica no i con semelhante a um ecrã na barra e tarefas.
Agora que vais ter que inserir instruções para controlar o RPi, se
tiveres alguma dúvida ou aparecer algum erro, o melhor é chamar um dos monitores para ajudar.
7. DefineoGPIOno18paramododeescrita(ouo ut).E screveaseguinte instrução na consola que abriste:
gpio ­g mode 18 out
8. Se não foi exibido nenhum alerta de erro, podes passar à próxima instrução. Liga o GPIO no 18:
gpio –g write 18 1
             “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 16
 
 Acabaste de informar o RPi que deve passar energia ao circuito (daí o no 1 no final das instrução). Assim, o LED irá acender (se estava desligado).
9. Para desligar o LED, vamos deixar de lhe passar energia. Como? Desliga o GPIO no 18:
gpio –g write 18 0
Figura 6: Linha de comandos LXTerminal. 
C – Utiliza um programa em S cratch para controlar o LED
Agora que já percebes um pouco do modo de funcionamento dos pinos G PIO do RPi e que te lançaste de cabeça no mundo da eletrónica, está na hora de molhares os pés no mar da programação.
1. Caso ainda não o tenhas feito, fecha a consola, que não vai ser precisa para esta fase do projecto
2. Nocircuitocriado,desligaoterminalfêmeadoJ umperWirequeestá ligado ao pino GPIO 18 do RPi e liga-o ao pino G PIO 17( verifica a posição do pino na Figura 5 - bola amarela 17).
3. Noambientedetrabalho,fazduplocliquesobreoícone ScratchGPIO
4. NoS cratchGPIO, abreoprogramacomonomeb link11:
File> O pen> M y Projects> b link11
Caso este programa não apareça, chama um dos
monitores para te ajudar.
5. Corre o programa: clica na bandeirinha verde no canto
superior direito do S cratch GPIO. 
“Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 17
         
Desafio:
● Conta o tempo que o LED demora a ligar e a desligar e olha para o código (as peças amarelas).
● Consegues explicar o que está a acontecer?
● Tenta alterar o código para pores as luzes a piscar mais
rapidamente.