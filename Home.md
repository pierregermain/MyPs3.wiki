# Welcome to the MyPs3 hen wiki!

Guide (pero no uses los ficheros):
https://www.psx-place.com/threads/tutorial-ps3hen-the-great-ps3-hen-all-in-one-guide.24369/



## 1. Hen Prep

#### About entering recovery mode

1. Insert USB into your Ps3
2. From a powered off state, press and hold the power button on your Ps3.
3. Keep held until the Ps3 has shut down again.
4. Press and hold the power button again until you hear 2 beeps in quick succession.
You are now in Recovery Mode.


#### 1.1 Instalar OFW 4.92:

0. Check no hen en el sistema
1. reiniciar en recovery mode
1. Pillar el SO oficial de Sony https://www.playstation.com/es-es/support/hardware/ps3/system-software/
2. Instalarlo desde Recovery Mode con un fat32 mbr

#### 1.2 Instalar HFW 4.92:

Instalar HFW 4.92 desde Recover Mode

## 2. Install Hen

ACTIVAR AUTO CIERRE de POPUPS

La forma mas facil es online con navegador web de la ps3. pero no siempre funciona. esperar a que la web funcione Buscar método actual. Ejemplo: https://www.psx-place.com/threads/ps3hen-official-release-thread-homebrew-enabler-for-the-ps3.23955/

En mi caso use http://ps3xploit.me/hen/installer


## 3. Habilitar tu mod 

Por ejemplo WebMAN es el mas versatil

https://github.com/aldostools/webMAN-MOD/releases

meter el pkg en USB. Usar instalador estandar. Una vez instalado el instalador apretar L1 para instalar Webman

**La Wiki tiene mucha info util!**

## 4. Apollo

Select + Start te da la IP

Mete por ftp a `/dev_hdd0/packages/`  tus apps.

#### 4.1 apollo

> Mete bucanero / apollo
> Activa PS3

> Reinicia dos veces

## 5. Meter programas

Select + Start te da la IP


#### 5.1 meter programas con pkg / rap

- Mete el pkg en `/dev_hdd0/packages`
- Mete el rap en `/dev_hdd0/exdata`
- Reinicia

Si no funciona:
- Mete en /exdata de tu usb fat32 mbr el rap file (.rap minuscula)
- Arranca la consola con el pendrive contectado. Debe ser USB 2.0 (No uses 3.0 ... si eso usa un cable antiguo alargador para conectar tu usb a la consola).
- Al instalar el pkg cogerá automaticamente el rap file del usb

---

```
/dev_hdd0/packages/    ----> Aca metes el pkg
/dev_hdd0/home/000000XX/exdata/ (*.rif) ---> Ahi se genera al importar el rap
USB licenses	/dev_usb00x/exdata/ (*.rap) ----> Aca metes el rap file
```

Import/Export Licenses
Allows you to export all the .rif licenses from the console's hard drive as RAP files.

On the contrary, you can also import RAP licenses from the USB drive to be signed as .rif licenses if the console is activated.

#### 4.2 Meter ISO's

0. Sometimes you need to decrypt

PS3Dec Simple GUI

For filename format use the ones you would use if you were to download the key from [redump]http://redump.org/discs/system/ps3/region/Am/letter/t/. For example: Title 2 (USA) (En,Fr)
- put iso inside the iso folder
- put key (extension .dkey) inside the keys folder. https://ps3.aldostools.org/dkey.html
- run the exe

1. Put ISO inside
```
/dev_hdd0/PS3ISO/my-program.iso
```
--> launch the program with Webman, 


# Play PS2 games

0. Install PS2-Classics-Placeholder-r3-HEN.pkg

1. put the iso inside your ps3 inside PS2ISO folder.

2. open apollo tool > user tools > ps2 encrypt from hdd
It will encrypt the iso into .BIN.ENC

3. Exit Apollo.

4. go into Webman and refesh the XMB and Games. 

5. Restart the console.

6. Now, once your console is restarted, enable HEN and go to webMAN. There should be a folder called PS2 which holds your game. Tap on it and you should get a message in the top right corner saying your BIN.ENC file has been loaded. Then you'll see the **TODO: INSTALL ps2 classics placeholder** logo pop up. Don't worry just click it. AND BOOM. You're now playing !!!!

FOR THOSE EXPERIENCING MEMORY CARD ISSUES, OR GAME ERRORS READ ON:

If you run into a memory card issue where the game isn't being detected, watch this short guide. It saved my ass: https://m.youtube.com/watch?si=eF62qxhMpBmSK8lK&v=TUYYD16Nh2U&feature=youtu.be

If you are experiencing a glitch in your PS2 game, go to this website: https://ps3.aldostools.org/ps2config.html

You'll see an option near the top that says CFW/HEN, click HEN. You are now seeing a list of encyrpted configs for HEN users. Search your game, and download the corresponding config file. Its a small download so don't worry. Rename it to the corresponding game you wanna patch. For example if your game is named "God.BIN.ENC" in the PS2ISO folder, then you'll need to rename it to "God.BIN.ENC.CONFIG". NOTE: This may not fix all glitches or bugs.