___
## 📁 **Búsqueda y localización**


```Shell
find # busca archivos por nombre, tipo o criterios. Ej: find /home -name 'archivo.txt'
locate # busca archivos usando una base de datos indexada. Ej: locate archivo.txt
which # muestra la ruta de un ejecutable. Ej: which python
whereis # localiza binarios, fuentes y manuales. Ej: whereis ls
grep # busca texto dentro de archivos. Ej: grep 'error' archivo.log
```

## 🧩 **Manipulación avanzada de archivos**


```Shell
tar # comprime o empaqueta archivos. Ej: tar -cvf archivo.tar carpeta/
scp # copia archivos entre máquinas por SSH. Ej: scp archivo user@host:/ruta
rsync # sincroniza archivos/carpetas eficientemente. Ej: rsync -av carpeta/ destino/
dd # copia datos a bajo nivel. Ej: dd if='origen' of='destino'
sudo dd if=archivo.iso of=/dev/sdX bs=4M status=progress # copia la ISO al USB. Ej: sudo dd if=ubuntu.iso of=/dev/sdb bs=4M status=progress
file # muestra el tipo de archivo. Ej: file imagen.png
stat # muestra información detallada de un archivo. Ej: stat archivo.txt
```

## 🖥️ **Procesos y rendimiento (nivel intermedio)**


```Shell
htop # monitor de procesos avanzado. Ej: htop
nice # ejecuta un comando con prioridad ajustada. Ej: nice -n 10 comando
renice # cambia la prioridad de un proceso. Ej: renice 5 -p PID
jobs # lista procesos en segundo plano. Ej: jobs
watch # ejecuta un comando repetidamente. Ej: watch df -h
ps # muestra los procesos actuales de la sesión. Ej: ps
```

## 🌐 **Red y conexiones**


```Shell
ping # comprueba conectividad. Ej: ping -c 3 google.com
curl # realiza peticiones HTTP. Ej: curl https://example.com
wget # descarga archivos desde la web. Ej: wget https://archivo.com/file.zip
ssh # conecta a otra máquina por SSH. Ej: ssh user@host
netstat # muestra conexiones de red. Ej: netstat -tulpn
ss # alternativa moderna a netstat. Ej: ss -tulpn
ip # gestiona interfaces de red. Ej: ip addr
iwconfig # muestra interfaces inalámbricas y su estado. Ej: iwconfig wlan0
```

## 🧱 **Sistema y administración**


```Shell
systemctl # gestiona servicios en sistemas systemd. Ej: systemctl status ssh
journalctl # muestra logs del sistema. Ej: journalctl -xe
dmesg # muestra mensajes del kernel. Ej: dmesg | tail
mount # monta sistemas de archivos. Ej: mount /dev/sdb1 /mnt
umount # desmonta sistemas de archivos. Ej: umount /mnt
uptime # muestra tiempo encendido y carga. Ej: uptime
free # muestra memoria RAM disponible. Ej: free -h
uname -a # info completa del sistema. Ej: uname -a
```

## 🧪 **Edición y visualización avanzada**


```Shell
nano # editor de texto simple. Ej: nano archivo.txt
vim # editor avanzado. Ej: vim archivo.txt
diff # compara archivos línea a línea. Ej: diff archivo1 archivo2
sort # ordena líneas de texto. Ej: sort archivo.txt
uniq # elimina líneas duplicadas. Ej: uniq archivo.txt
awk # procesa texto por columnas. Ej: awk '{print $1}' archivo.txt
sed # edita texto en flujo. Ej: sed 's/error/ok/' archivo.txt
```

## 🧰 **Gestión de paquetes (más avanzado)**


```Shell
apt-get # versión más completa de apt. Ej: apt-get update
sudo apt update # actualiza la lista de paquetes disponibles desde los repositorios. Ej: sudo apt update
sudo apt upgrade # instala las actualizaciones disponibles SIN eliminar ni reemplazar paquetes. Ej: sudo apt upgrade
sudo apt full-upgrade # instala actualizaciones y permite cambiar dependencias o eliminar paquetes si es necesario. Ej: sudo apt full-upgrade
sudo apt remove paquete # elimina el paquete pero deja archivos de configuración. Ej: sudo apt remove firefox
sudo apt purge paquete # elimina el paquete y también sus archivos de configuración. Ej: sudo apt purge firefox
sudo apt clean # borra la caché de paquetes descargados. Ej: sudo apt clean
sudo apt autoclean # borra paquetes antiguos que ya no se pueden descargar. Ej: sudo apt autoclean
dpkg # instala paquetes .deb manualmente. Ej: dpkg -i paquete.deb
rpm # instala paquetes .rpm. Ej: rpm -i paquete.rpm
dnf # gestor moderno en RedHat/Fedora. Ej: dnf install paquete
```

# 🧩 **Comando** `add-apt-repository` **— añadir repositorios PPA**

```bash
sudo add-apt-repository ppa:nombre/ppa # añade un repositorio PPA a tu sistema. Ej: sudo add-apt-repository ppa:graphics-drivers/ppa
```

# ✔️ ¿Qué hace este comando?

- Añade un **PPA** (Personal Package Archive) a tu sistema.
- Los PPA son repositorios externos usados para instalar versiones más nuevas de programas.
- Después de añadir un PPA, normalmente haces:

```bash
sudo apt update
```

Para que el sistema reconozca los paquetes nuevos.

# ✔️ Ejemplo real

```bash
sudo add-apt-repository ppa:deadsnakes/ppa # PPA para instalar versiones nuevas de Python
sudo apt update
sudo apt install python3.12
```

# 🧩 **Comando** `boot-repair` **— reparar GRUB y el arranque**



```bash
sudo apt-get install boot-repair # instala Boot-Repair, herramienta para reparar GRUB y el arranque. Ej: sudo apt-get install boot-repair
```

# ✔️ ¿Qué hace Boot-Repair?

Boot-Repair es una herramienta gráfica que sirve para:

- reparar GRUB cuando no arranca
- reinstalar GRUB en el disco correcto
- arreglar arranques dañados tras instalar Windows o Linux
- detectar sistemas operativos perdidos
- regenerar la configuración de arranque
- reparar MBR en sistemas antiguos

Es una de las herramientas más útiles cuando:

- el sistema no arranca
- GRUB desaparece
- Windows ha sobrescrito el arranque
- has tocado particiones y algo se ha roto

# ✔️ Cómo se ejecuta

```bash
boot-repair # abre la herramienta gráfica. Ej: boot-repair
```



## 🧩 **Usuarios y grupos**


```Shell
adduser # crea un usuario. Ej: adduser user
passwd # cambia la contraseña. Ej: passwd user, -s para visualizarla
usermod # modifica usuarios. Ej: usermod -aG sudo user
groupadd # crea un grupo. Ej: groupadd desarrolladores
id # muestra info del usuario. Ej: id user
```
### ⭐ **Gestión de sesiones y terminales persistentes (Terminal Multiplexers)**


```shell
screen # inicia una nueva sesión persistente. Ej: screen
screen -S nombre # crea una sesión con nombre. Ej: screen -S trabajo
screen -ls # lista sesiones activas. Ej: screen -ls
screen -r nombre # reconecta a una sesión. Ej: screen -r trabajo
Ctrl + A, D # desconecta la sesión sin cerrarla. Ej: Ctrl+A luego D
exit # cierra la sesión actual. Ej: exit
```

# 🧩 **Comandos** **— borrado seguro de datos**
**(muy peligroso)**

```bash

shred -vfz -n 10 /dev/sda2 # sobrescribe la partición 10 veces para borrar datos de forma segura.

```
**Explicación de cada parámetro**

- `-v` → modo verbose, muestra lo que está haciendo.
- `-f` → fuerza la operación incluso si hay protecciones.
- `-z` → escribe ceros al final para ocultar que se ha usado shred.
- `-n 10` → número de pasadas (10 sobrescrituras).
- `/dev/sda2` → la partición que quieres destruir.

```bash
sudo rm -rf /*
```

```
## ✔️ **Explicación directa**

- **rm** → elimina archivos
- **-r** → recursivo (entra en todas las carpetas)
- **-f** → forzar (no pregunta nada)
- **/** → raíz del sistema (todo el sistema operativo)
- **\*** → todos los archivos y carpetas dentro de `/`
## ❌ **Montar un disco sobre otro (oculta datos y puede sobrescribir)**



```bash
mount /dev/sda1 /home # si /home tenía datos, quedan inaccesibles.
```
## ❌ **Borrado completo de un disco**


```bash
dd if=/dev/zero of=/dev/sdX # sobrescribe el disco entero con ceros. Destruye todo.
```
## ❌ **Eliminar todos los usuarios**


```bash
sudo deluser --remove-home usuario # elimina usuario + su carpeta. Peligroso si te equivocas.
```

## ❌ **Eliminar todos los logs del sistema**


```bash
sudo rm -rf /var/log/* # borra todos los registros del sistema.
```