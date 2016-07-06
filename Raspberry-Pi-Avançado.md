![OSs](https://media.giphy.com/media/SOisEGGHImmTC/giphy.gif)  
![NOOBS](https://media.giphy.com/media/tx3oinVFfN4EU/giphy.gif)  
  
Como instalar o Sistema Operativo?
Versão 3.0
New Out Of Box Software
De modo a facilitar a vida de utilizadores com menos conhecimentos, existe no site do Raspberry Pi uma imagem de fácil instalação. Esta solução, chamada N OOBS (New Out Of Box Software), traz vários sistemas operativos, bem como software e drivers. Para ter o RPi pronto a ligar em pouco tempo, basta seguir os seguintes passos:
1. OprimeiropassoéformatarocartãoSD.Precisasdeterumleitorde cartões para executar este passo. Podes usar a aplicação ‘S D Formatter’ , disponível tanto para Windows como para Mac OS. (h ttps://www.sdcard.org/downloads/formatter_4/) . Insere o cartão no leitor e segue as instruções do programa
2. Depois de formatado o cartão, faz download do N OOBS e
   descomprime os ficheiros para (h ttp://downloads.raspberrypi.org/noobs) 
o teu computador
 3. CopiaosficheirosparaocartãoSD
4. Monta o teu RPi. Tira o cartão SD do teu computador e insere-o no
ranhura respetiva do RPi
5. Comocartãoinserido,ligaoRPiàcorrente
6. Aoarrancar,selecionaoR aspbian( podesescolheroutroS O, masos p a s s o s d o s g u i õ e s u s a m t o d o s o R  a s p b i a n )  
7. Clicaem‘I nstallOS’ ( ou‘RestaurarImagem’,emPT);
8. Quandoapareceramensagemdeaviso,clicaem‘sim’;
9. Se quiseres que o RPi inicie a interface gráfica sempre que arranca, segue os seguintes passos:
a. Clica na seta para baixo do teclado até ‘ Enablebootto desktop’ , e clica em ‘Enter’;
b. Clicaem‘Enter’no‘Yes’;
 “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 5
 
 10.Com seta para a direita vai até ‘Finish’ e clica em ‘Enter’; 11.Clica em ‘Enter’ outra vez.
Se for necessário fazer l ogin, o U ser e P ass p or defeito são: ‘pi’ e ‘raspberry’, respetivamente.
Mudar a linguagem do teclado
Por defeito, o SO do Raspberry Pi não vem com o teclado definido para Portugal. Isto faz com que várias teclas estejam fora do sítio. Para corrigir esta situação, segue os seguintes passos:
1. AbreoL XTerminal. 
2. Escreve:
sudo nano /etc/default/keyboard
3. Com as setas vai até onde diz X KBLAYOUT="gb" e muda para XKBLAYOUT="pt";
4. Guarda as alterações: clica ‘CTRL’ +‘X’ e escreve ‘Y’ seguido de ‘Enter’
5. ReiniciaoRPi: sudo reboot
             “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 6
 
  Raspberry Pi
Como aceder ao RPi? Versão 3.0
Ligando um monitor
Como o R aspberry Pi só têm uma porta H DMI e uma de V ídeo Compósito, para o ligar a um monitor ou a uma televisão é necessário que tenham estas entradas. Também é possível ligar a portas V GA ou DVI, mas precisas de usar um adaptador.
E s t a é a f o r m a m a i s f á c i l d e a c e d e r a o R  P i .   B a s t a l i g a r o s c a b o s a o monitor, e ligar o R Pi. 
A partir de outro computador, por VNC
Se por alguma razão não quiseres ligar o RPi diretamente ao monitor, podes acedê-lo a partir de outro computador. Para isso precisas de instalar um s ervidor de VNC no RPi e um p rograma de acesso a VNC no teu computador. O problema desta solução é que precisas de ligar o RPi a um monitor para fazer a instalação (só a primeira vez) e verificar os dados de acesso (o IP do teu RPi).
Para saberes como instalar o servidor VNC consulta o guião “C omo configurar o VNC?” . Depois de instalado, podes aceder ao Pi seguindo os próximos passos:
1. LigaoRPiàcorrenteeesperaqueinicie
2. Se quando instalaste o servidor n ão ativaste a opção de iniciar
automaticamente: 
a. AbreoL XTerminal
b. IniciaoservidorVNC:
wget http://goo.gl/MbfUEp ­O isx11.sh
3. ObtémoIPdoteuRPi: ip add show
                     “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 7
 
 O endereço IP do teu RPi aparece como na figura seguinte (caso a c o n e x ã o s e j a v i a w  i r e l e s s )  :
4. TerminasessãonoPi:M enu>Shutdown> L ogout
5. No computador de onde queres aceder (tem que estar ligado à mesma rede do RPi), instala no C hrome a extensão V NC Viewer for Google Chrome (ou outra equivalente). Se a extensão não estiver instalada no teu computador, pede ajuda a um monitor.
6. Inicia a extensão V NC Viewer for Google Chrome (o u equivalente) a partir das Apps d as Chrome
7. IntroduzoendereçodoRPi.Oendereçocompletoparaacederaoteu RPi é o endereço IP, seguido de ‘N’ que apareceu quando se iniciou o servidor VNC no passo 2. Se configuraste o VNC para iniciar automaticamenteo ‘N’éno0.(porex:192.168.1.90:0).Apasswordé junior.
  “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 8
 
  Raspberry Pi
Como configurar o VNC? Versão 3.0
Instalar servidor de VNC
Para poderes aceder ao RPi a partir de outro computador, é necessário instalar um servidor de VNC.
1. AbreoL XTerminal
2. Fazu pdatep aragarantiresqueestásausaraúltimaversão.
sudo apt­get update
3. InstalaopacoteT ightVNC: 
sudo apt­get install tightvncserver
4. Se aparecer alerta: " after this operation, XXX KB of additional disk space will be used. Do you want to continue[Y/n]? " Reponde sim: escreve ‘Y’ e clica em ‘Enter’
5. Iniciaoservidor: tightvncserver
6. Surgirá uma instrução para definires a palavra passe (p assword) . Escolhe uma p assword, e screve-a e clica em ‘Enter’
7. Ser-te-á pedido para confirmar a p assword que escolheste. Volta a escrever a p assword e clica em ‘Enter’
8. Surgirá o alerta “W ouldouliketoenteraview­only password? ” . Responde não: escreve ‘N’ e clica em ‘Enter’
                   “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 9
 
 Como configurar o servidor iniciar automaticamente com o RPi
1. AbreoL XTerminal
2. Autentica-tenoRPIcomoadministrador:
sudo su
3. Navegaparaadiretoria: cd /etc/init.d/
4. Abreoeditorn anoe criaumficheirocomonome‘vncboot’: nano /etc/init.d/vncboot
5. No editor n ano q ue abriu, escreve o seguinte texto:
                      ### BEGIN INIT INFO
# Provides: vncboot
# Required­Start: $remote_fs $syslog
# Required­Stop: $remote_fs $syslog
# Default­Start: 2 3 4 5
# Default­Stop: 0 1 6
# Short­Description: Start VNC Server at boot time # Description: Start VNC Server at boot time.
### END INIT INFO
#! /bin/sh
# /etc/init.d/vncboot
USER=pi HOME=/home/pi
export USER HOME
case "$1" in start)
echo "Starting VNC Server"
 #Insert your favoured settings for a VNC session
su ­ pi ­c "/usr/bin/tightvncserver :1 ­geometry 1280x800 ­depth 16 ­pixelformat rgb565"
                     “Programar é fácil!”, U.Porto Jr, FEUP, Julho de 2015 programarefacil.com - 10
 
 ;;
 stop)
echo "Stopping VNC Server" /usr/bin/tightvncserver ­kill :1 ;;
*)
echo "Usage: /etc/init.d/vncboot {start|stop}" exit 1
;;
esac exit 0
         
6. Guarda o ficheiro. Clica em ‘CTRl’ + X’, escreve Y’ e clica ‘Enter’ 7. Tornaoficheiroquecriasteumexecutável.NoL Xterminal, escreve:
chmod 755 /etc/init.d/vncboot
8. Habilita o arranque sequencial baseado em dependência: update­rc.d /etc/init.d/vncboot defaults
9. Se a ação anterior ocorreu com sucesso, verás “u pdate­rc.d: using dependency based boot sequencing” 
10. Caso o que vejas for “ update­rc.d:error:unabletoread /etc/init.d//etc/init.d/vncboot” , escreve a instrução seguinte:
update­rc.d vncboot defaults
11.Reinicia o RPi: reboot
 