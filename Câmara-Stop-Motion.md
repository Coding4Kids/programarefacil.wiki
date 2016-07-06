Objetivos
● Criar um video de s top motion com recurso a linguagen P ython e câmera de RPi
Material
● 1 Raspberry Pi
● 1 Câmera de RPi
● Linguagem P ython
A - Conetar a câmera (antes de ligar o RPi)
1. Identifica a porta da câmera (junto à porta de e thernet) levanta a patilha no topo
2. Posiciona a fita de ligação na porta da câmera no RPi com o lado azul virado para a porta e thernet. Enquanto seguras na fita pressiona a patilha para baixo.
3. LigaoRPi.
    Figura 1: Ilustração da ligação da câmera.
“Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 37
 
 B - Testar a câmera
1. Abreumterminaleescreveoseguintecomando: rapspistill ­o image1.jpg
2. Ajustaacâmeraparaapontarparatiouparaumobjeto.Deverásver uma imagem no ecrâ por uns segundos, se a imagem estiver invertida, não tem mal.
3. Escreveoseguintecomando: ls
Abre o explorador de ficheiros, faz um duplo clique na i mage1.jpg para pré-visualizar.
C - Tirar uma fotografia com Python
1. Noterminalexecutaocomando,paraabriroeditordeP ython:  sudo idle3 &
2. SelecionaF ile> NewWindownomenudoeditordeP ython.
3. Copiaocódigoseguinteparaajaneladeedição:
import picamera
from time import sleep
with picamera.PiCamera() as camera: camera.start_preview()
sleep(3) camera.capture('/home/pi/image2.jpg') camera.stop_preview()
4. Seleciona F ile > S ave n o menu do editor de P ython e guarda como ‘animation.py’
5. Pressiona‘F5’paracorreroscript
6. Sem fechar a janela de P ython, volta ao explorador de ficheiros e verás a nova imagem (image2.jpg), faz duplo clique para ver a imagem
7. Se a imagem ficar invertida, podes reposicionar a câmera ou dizer ao P ython p ara a inverter de novo, adicionando apenas as seguintes linhas:
import picamera
from time import sleep
with picamera.PiCamera() as camera:
               “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 38
 
  camera.vflip = True
camera.hflip = True camera.start_preview()
sleep(3) camera.capture('/home/pi/image2.jpg') camera.stop_preview()
8. Correnovamenteoficheiro(F5)eaimage2.jpgseráreescritocoma nova imagem.
D - Ligar um botão por Hardware
1. Usa a b readboard e os p inos d o RPi para ligar como demonstrado na figura
Figura 2:  Esquema de montagem do botão.
2. Importa o módulo de GPIO no topo do script, define o pin 17 GPIO e modifica o s leep para usar G PIO.wait_for_edge, do seguinte modo:
import picamera
f r o m  t i m e i  m p o r t  s l e e p f r o m  R P i i  m p o r t  G P I O
button =  1 7 GPIO. setmode( G PIO. B CM) 
GPIO. setup( b utton, GPIO. IN, GPIO. P UD_UP) 
with picamera .P iCamera( ) a s camera:  camera. start_preview( ) GPIO. wait_for_edge (b utton, GPIO. F ALLING) 
                  “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 39
 
  camera. capture (' /home/pi/image3.jpg' ) camera. stop_preview( )
3. Guardaecorreoscript.
4. Assim que a pré-visualização começar, pressiona o buttão conetado
ao RPi para capturar a imagem
5. Voltaaoexploradordeficheirosedeverásveraimagem(image3.jpg).
E - Animação S top Motion
Agora vamos começar a nossa animação!
1. IMPORTANTE: Deves criar uma nova pasta para armazenar as imagens, para tal executa no terminal:
mkdir animation
2. Modifica o teu código e adiciona um ciclo para continuar a tirar fotografias sempre que o botão é pressionado.
import picamera from RPi import GPIO
button = 17
GPIO.setmode(GPIO.BCM) GPIO.setup(button, GPIO.IN, GPIO.PUD_UP)
with picamera.PiCamera() as camera: camera.start_preview()
frame = 1
while True:
GPIO.wait_for_edge(button, GPIO.FALLING)
camera.capture('/home/pi/animation/frame%03d.jpg' % frame)
frame += 1 camera.stop_preview()
3. Agoradefineoteuelementoaseranimado(porexemploumLEGO)
4. IMPORTANTE: Desta vez não corras o programa do IDLE pois é impossível terminar o ciclo, como tal vai ao terminal e executa o comando:
sudo python3 animation.py
5. Pressiona o botão para capturar a primeira f rame, depois manipula o teu objeto para capturar a imagem seguinte.
                    “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 40
 
6. Assim que capturares todas as animações que pretendes, pressiona ‘CTRL+C’ para terminar o programa.
7. Abre a pasta a nimation n o explorador de ficheiros para ver a tua coleção de imagens.
F - Processar o Vídeo
1. Para processar o vídeo, começa por retornar ao terminal e insere o seguinte comando:
avconv ­r 10 ­qscale 2 ­i animation/%03d.jpg animation.mp4
2. Podes ajustar a taxa de frames (frame rate) se editares o comando -r 10 (10 frames/segundo) para outro valor.
3. O processamento da animação demora aproximadamente 2minutos por cada frame. Assim que terminar podes visualizar o vídeo com o seguinte comando:
omxplayer animation.mp4
4. Podes também alterar o nome do vídeo para evitar reescrever o mesmo ficheiro, para isso altera ‘animation.mp4’ para ‘otheranimation.mp4’
E agora?
● Queres partilhar o vídeo? Podes fazer upload para o Youtube! ● Podes fazer um vídeo t ime-lapse. 
● Podes partilhas as fotos para outra rede social.