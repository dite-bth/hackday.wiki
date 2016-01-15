Rekommenderat är att använda sig av RetroPie (se nedan).


Några guider för installation av emulatorer:  
+ [RetroPie](http://blog.petrockblock.com/) - emulator för gamla spel på RPI
+ [RetroPie Github](https://github.com/retropie/RetroPie-Setup) - RetroPie på Github. Här finns emulatorn samt instruktioner för installation
+ [Emulation Station](http://emulationstation.org/index.html) - emulatorer för alla OS (emulator för RPI länkas till RetroPie)
+ [pimylifeup](http://pimylifeup.com/raspberry-pi-emulator/) - sätt upp emulator på RPI (ink video)
+ [lifehacker](http://lifehacker.com/how-to-turn-your-raspberry-pi-into-a-retro-game-console-498561192) - gör en retro konsol av RPI


Nedan listas ett antal emulatorer för diverse plattorformar.
Mer info finns på [raspberrypi.org/forums](https://www.raspberrypi.org/forums/viewtopic.php?t=54357). Dessa är s.k 'PRE COMPILED BINARIES', vilket innebär att de kan installeras direkt utan kompilering.  

**Fceux - Nintendo Famicom/NES**  
Andrey (Unreal Speccy Portable, Atari800) has ported an optimised version of Fceux. All criteria considered it is currently the best emulator for the system on the Raspberry Pi. 
Download Link - https://www.dropbox.com/s/uu751ibdqmvq0co/fceux.zip

**PiFBA - Arcade**  
Pudding has ported an optimised version of Final Burn Alpha. All criteria considered it is currently the best emulator for Neo-Geo Titles and the only one available for Capcom CPSII games on the Raspberry Pi. It will also run 'Danmaku' (Bullet Hell Shooters) like DoDonPachi, with 2 Players, minimal slowdown/frame skip, on a Pi1!

Homepage - https://code.google.com/p/pifba/

**MAME4ALL-Pi - Arcade**  
Pudding has ported an optimised version of MAME4ALL. All criteria considered it is currently the best version of MAME on the Raspberry Pi. 
Homepage - https://code.google.com/p/mame4all-pi/

**PiSNES - Nintendo Super Famicom/SNES**  
Pudding has ported an optimised version of Snes9x. All criteria considered it is currently the best emulator for the system on the Raspberry Pi. 
Homepage - http://code.google.com/p/pisnes/

**PiMENU - Emulator Front End**  
Pudding has produced a simple to use/intergrate Front End for his emulators (PiFBA, PiMAME4ALL and PiSNES), others can also be integrated. 
Homepage - https://code.google.com/p/mame4all-pi/

**GpSP - Nintendo Gameboy Advance**  
DPR has ported Notaz's GpSP (Original Source Code by Exophase). All criteria considered it is currently the best emulator for the system on the Raspberry Pi. 
Download Link - https://www.dropbox.com/s/2x9tz60v06h15u9/gpsp.tar.gz

**PicoDrive - Sega MegaDrive/Genesis**  
Steev has compiled PicoDrive (Built from Notaz’s Source Code). The main advantage over other emulators (e.g. DGEN) is that it’s compatible with 32X titles (although performance isn’t 100%) and Mega/Sega CD titles (which work flawlessly). All criteria considered it is currently the best emulator for the system on the Raspberry Pi. 
Download Link - https://docs.google.com/file/d/0B-PSbqQ ... U4d2s/edit

**OsmOse - Sega Master System/Game Gear**  
Palerider has compiled OsmOse (Built from Vedder Bruno’s Source Code). All criteria considered it is currently the best emulator for the system on the Raspberry Pi. 
Download Link - https://www.dropbox.com/s/z6l69wge8q1xq ... 22.tar.bz2

**Pcsx_ReARMed - Sony PlayStation 1**  
Shea Silverman (PiMAME) has compiled Pcsx_ReARMed (Built from Notaz’s Source Code). It is currently the only emulator for the system on the Raspberry Pi. 
Download Link - http://sheasilverman.com/rpi/raspbian/pcsx_rearmed.zip

**Mupen64plus-Rpi - Nintendo 64 (WIP)**  
Shea Silverman (PiMAME) has compiled Mupen64plus-Rpi (Ric_rpi’s WIP ‘Alpha’ See SOURCE CODE Below). It is currently the only emulator for the system on the Raspberry Pi.
Download Link - http://sheasilverman.com/rpi/raspbian/m ... us-rpi.zip

**UAE4All - Commodore Amiga**  
Chips has ported an optimised version of UAE4All. 
Download Link - http://fdarcel.free.fr/uae4all-src-rc3. ... .2.tar.bz2

**VICE - Commodore 64**  
I have compiled and made available the C64 Binary from VICE (See SOURCE CODE - Compile Your Own Binaries below), because, lets be honest, who wants a Commodore PET Emulator? PLUS4 anyone? Anyone!? All criteria considered it is currently the best emulator for the system on the Raspberry Pi. 
Link - viewtopic.php?f=78&t=69420

**Atari800 - Atari 8bit Computer Line & 5200 Console**  
I aim to be impartial in this Thread (to preclude argument), but after posting the C64 VICE Binary and while this already has a Link in THE PI STORE Section, I thought it prudent to give further consideration in these pages to what many (including myself) consider the greatest, yet often overlooked (especially here in the UK) Personal Computer of its time, the Atari 8Bit Line. 
As Archer Mclean noted on the challenge of porting Dropzone to Commodore's less capable Hardware (I concur having similar issues with my own, humble, software) “The Atari, being the Porsche of home computers, is capable of running Dropzone 2.5 times faster than the 64 and can handle any amount of blobs on screen, even when you release a Strata Bomb. It is visually, sonically etc., identical and about 12K shorter. However, the 64 is still a respectable BMW316”.
Considering the first variations of the Hardware (Atari 400/800) were originally released in 1979, three years before the C64, makes it even more remarkable and a testament to Jay Miner’s* Custom Chip design (ANTIC, CTIA/GTIA, POKEY) genius. 

*Jay Miner was also the designer of the ‘Pong on a Chip’ for Atari’s consumer Pong Consoles, the Atari VCS/2600 TIA and the Commodore Amiga’s 'Lorraine' custom Chipset. 

Andrey (Unreal Speccy, Fecux) has ported an optimised version of Atari800. All criteria considered it is currently the best emulator for the system on the Raspberry Pi.
Download Link - http://sourceforge.net/projects/atari80 ... p/download

**OpenMSX - MSX Computer Line**  
MSX was conceived by Kazuhiko Nishi in 1983, Vice-president at Microsoft Japan and Director at ASCII Corporation in an attempt to create a unified standard Hardware for Personal Computers. From a Gaming view point it can be likened performance wise to the Colecovision and Sega SG1000 using the similar (although not identical) TI Graphics Chip (TMS9918) and GI Sound Chip (AY-3-8910). Hugely popular in Japan, Holland and the Middle East many of the big Japanese manufactures; Sony, Panasonic, Yamaha, Canon, Toshiba, Hitachi, Pioneer etc. supported the System which although standardized for Software compatibility allowed enhancements to the basic Specifications to concede for Hardware USP’s (Unique Selling Points). Yamaha for instance included MIDI interfaces for Sequencing of Synthesizers, Pioneer released a compatible LaserDisc Module (Sega’s Astron Belt and other Titles were converted), Sony’s Models included large amounts of RAM for use in professional Video Editing etc. Ulysess has posted a Binary of OpenMSX on his Website (there is also plenty of other RPi related material there, do have a look around!) and instruction on how to compile it yourself if you so desire.
Link - http://misapuntesde.com/post.php?id=382 

**Uae4Armiga4Pi - Commodore Amiga**  
The Armiga Project Team is working on a mix of hardware and software that aims to take back the original Amiga experience..., even its look and feel! They have modified and released an Alpha version of the software, a fork of UAE4All, which includes a very nice Custom GUI. 
Link - viewtopic.php?f=78&t=78597

**RetroArch - Multiple Systems (Including the New 'Fullspeed' PC Engine/TurboGrafx-16 CD Core)**  
RetroArch, the cross-platform portable, modular, multisystem emulator which forms the Basis of SD Card Images RetroPie and UltraSlim, now offers 'Fullspeed' emulation of the PC Engine/TurboGrafx-16 CD System! As regular readers of my postings will no doubt have realised by now, I’m rather fond of the PC Engine, it kick started the 'Grey Import' market in the UK and I didn't hesitate to purchase one myself in 1988 after being “Astonished” witnessing R-Type running on NEC's little White Marvel. Vanfanel has compiled the latest version of RetroArch which also includes other Cores such as PicoDrive (MegaDrive/Genesis + Mega/Sega CD), Stella (Atari VCS/2600) and FCEUmm (NES/Famicom). All criteria considered it is currently the best emulator for these Systems (amongst many others!) on the Raspberry Pi.
Link - viewtopic.php?f=78&t=80357

**UAE4ALL2 - Commodore Amiga**  
rSI has compiled the updated UAE4ALL2. There are many improvements over UAE4ALL including increased performance and the GUI is neater allowing 'multiple' Floppy Drives without any fuss. Software is also emulated more accurately with CinemaWare Titles for instance, now running without glitches in Cut Scenes and the infamous 'Juggler' Demo rendering correctly (in UAE4ALL there were heavy graphical errors). All criteria considered it is currently the best emulator for the system on the Raspberry Pi
Link - viewtopic.php?f=78&t=80602

