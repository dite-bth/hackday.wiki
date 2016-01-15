#För att komma igång och koppla ihop din RPi# (med RetroPie installerat på)

+ Installera RetroPie på ditt minneskort. På en PC förslagsvis använd <a href="http://sourceforge.net/projects/win32diskimager/files/latest/download">Win32DiskImager</a>  
för att skriva distron till ditt minneskort.


+ För att kunna använda våra GPIO kontroller i Retropie så måste vi först lägga till "**Adafruit-retrogame**" som kopplar ihop GPIO pinsen med tangentbord (dvs 'mappar' tangenter och annat, t ex joysticks, till kommandon).
Instruktioner på hur man gör det finns i länken nedan. I princip står allt där;
[retro-gaming-with-rpi-buttons](https://learn.adafruit.com/retro-gaming-with-raspberry-pi/buttons)  
I guiden ovan, så finns en länk till ett GitHub repo från vilket vi behöver hämta filer till vår Pi.  
Github-repot är: 
[adafruit-retrogame](https://github.com/adafruit/Adafruit-Retrogame) 

+ Klona repot (ladda ner som zip) till en vanlig dator och sen lägg över de filer som behövs till ett USB (om du inte gör det direkt på din Pi).  
Det är nu det roliga börjar - du behöver mappa dina joysticks och knappar enligt instruktionerna som finns på länken ovan (retro-gaming-with-rpi-buttons). 

+ Filerna behöver läggas på din RPI, om du inte lagt dem där från början behöver du flytta över dem med ett USB-minne eller på annat sätt.  
För instruktioner om hur man mountar ett USB på en RPi följ guiden i länken nedan;  
[mount-usb-rpi](http://www.raspberrypi-spy.co.uk/2014/05/how-to-mount-a-usb-flash-disk-on-the-raspberry-pi/)