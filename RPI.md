Denna sida samlar länkar med info om Raspberry PI (RPI).

**Officiell webbplats:** https://www.raspberrypi.org/
<br>
Där finns all information om RPI, bl a tutorials samt olika projekt man kan göra. Där finns även de images som behövs för att installera ett OS på din RPI.

<br>
RPI på Github -> [RPI Github repo](https://github.com/raspberrypi)

## Resurser för att komma igång
Nedan är några resurser för att komma igång med RPI. Allt från installation av systemet, till guider för att få igång sin WiFi-dongel.
### Användbara länkar  
+ [elinux.org](http://elinux.org/RPi_Tutorials) - wiki med guider, howto's etc för i princip allt som rör RPI. Allt från installation av Raspian till diverse projekt.
+ [pimylifeup](http://pimylifeup.com/) - Tutorials och HowTo's för att komma igång med RPI. Många olika guider för olika ändamål med RPI.
+ [rpi spy](http://www.raspberrypi-spy.co.uk/) - diverse, allt från hårdvara till howtos.
+ [the pi hut](http://thepihut.com/blogs/raspberry-pi-tutorials) - diverse, se ovan
+ [theraspberrypiguy](http://www.theraspberrypiguy.com/tutorials/) - diverse tutorials (video) med exempelvis WiFi, Minecraft server etc
+ [sparkfun](https://learn.sparkfun.com/tutorials/tags/raspberry-pi) - diverse komma igång tutorials samt projekt
+ [treehugger](http://www.treehugger.com/gadgets/raspberry-pi-youtube.html) - några tutorials, bl a hur man kommer igång med WiFi.
+ [Learning Raspberry PI - Packt Pub](https://www.packtpub.com/hardware-and-creative/learning-raspberry-pi?utm_source=Sentori&utm_medium=Email&utm_campaign=DotD+18th+November+2015) - en bok för att komma igång.

### Ansluta till eduroam med WiFi
För att ansluta till eduroam via WiFi från din RPi krävs lite konfiguration. Följande guide gäller uppkoppling mot eduroam på BTH (Blekinge tekniska högskola).

1. Se till att din WiFi dongel fungerar med drivrutin etc.
2. Ta reda på namnet på ditt nätverkskort (dongel). Vanligen: wlan0
3. Ladda ner certifikatet för att få ansluta till BTHs nätverk och spara det på lämplig plats.

    `sudo wget -O /etc/ssl/certs/AddTrust-External-CA-Root.cer http://https://raw.githubusercontent.com/dite-bth/hackday/master/resources/AddTrust-External-CA-Root.cer`

4. Redigera filen /etc/wpa_supplicant/wpa_supplicant.conf med en texteditor (exemplet nedan använder vim). Tänk på att du måste göra detta med "super user"-rättigheter (sudo)

    `sudo vi /etc/wpa_supplicant/wpa_supplicant.conf`

4. Skriv följande i filen

      `network={`  
      `ssid="eduroam"`  
      `key_mgmt=WPA-EAP`  
      `pairwise=CCMP`  
      `group=CCMP TKIP`  
      `eap=PEAP`  
      `ca_cert="/etc/ssl/certs/AddTrust-External-CA-Root.cer"`  
      `identity="ditt användarnamn"`  
      `subject_match="radius.bth.se"`  
      `phase2="auth=MSCHAPV2"`  
      `password="ditt lösenord"`  
      `}`

5. Redigera filen /etc/networks/interfaces och skriv in följande i filen (om det inte redan står).

    `auto wlan0`  
    `allow-hotplug wlan0`  
    `iface wlan0 inet manual`  
    `wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf`

6. Boota om din RPi för att kolla så att allt funkar. Med kommandot ifconfig kan du kolla om ditt nätverkskort har fått en IP-adress av DHCP-servern. Leta efter "wlan0" (eller vad ditt nätverkskort heter) i outputen.

    `sudo ifconfig`