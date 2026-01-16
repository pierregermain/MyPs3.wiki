# Welcome to the MyPs3 hen wiki!

Guide (pero no uses los ficheros):
https://www.psx-place.com/threads/tutorial-ps3hen-the-great-ps3-hen-all-in-one-guide.24369/



## 1. Hen Prep

#### About recovery mode (Solo necesario en la super slim)

To update a PS3 in recovery mode, 
1. turn off the console, then press and hold the power button until you hear a beep
2. release, press and hold again until you hear another beep and the console turns off,
3. then press and hold a third time until two quick beeps sound, release, 
4. connect a wired controller and press the PS button, and select "[System Update] using a FAT32 USB drive with the PS3UPDAT.PUP file in a PS3/UPDATE folder for manual installation when online updates fail.


#### 1.1 Instalar OFW 4.92:

0. Check no hen en el sistema
1. reiniciar en recovery mode
1. Pillar el SO oficial de Sony https://www.playstation.com/es-es/support/hardware/ps3/system-software/
2. Instalarlo desde Recovery Mode con un fat32 mbr

#### 1.2 Instalar HFW 4.92:

Instalar HFW 4.92 desde Recover Mode

## 2. Install Hen

La forma mas facil es online. Buscar método actual. Ejemplo: https://www.psx-place.com/threads/ps3hen-official-release-thread-homebrew-enabler-for-the-ps3.23955/

## 3. Habilitar tu mod 

Por ejemplo WebMAN es el mas versatil

https://github.com/aldostools/webMAN-MOD/releases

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