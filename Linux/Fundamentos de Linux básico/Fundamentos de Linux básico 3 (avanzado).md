___
## 🧱 **Sistema, kernel y hardware**


```Shell
lsblk # lista discos y particiones. Ej: lsblk
blkid # muestra UUID y tipo de particiones. Ej: blkid
fdisk # gestiona particiones (modo interactivo). Ej: fdisk /dev/sda
parted # gestiona particiones (modo avanzado). Ej: parted /dev/sda
lsmod # lista módulos del kernel cargados. Ej: lsmod
modprobe # carga o descarga módulos del kernel. Ej: modprobe vfat
uname -r # muestra versión del kernel. Ej: uname -r
lscpu # muestra info detallada de la CPU. Ej: lscpu
lspci # lista dispositivos PCI. Ej: lspci
lsusb # lista dispositivos USB. Ej: lsusb
dmidecode # muestra info del hardware (BIOS, RAM, etc.). Ej: dmidecode
```

## 📦 **Servicios y systemd (administración real)**


```Shell
systemctl # gestiona servicios. Ej: systemctl restart ssh
systemctl enable # activa un servicio al arranque. Ej: systemctl enable nginx
systemctl disable # desactiva un servicio. Ej: systemctl disable nginx
systemctl isolate # cambia de target (runlevel). Ej: systemctl isolate multi-user.target
journalctl # muestra logs del sistema. Ej: journalctl -xe
journalctl -u # logs de un servicio. Ej: journalctl -u ssh
```

## 🌐 **Red avanzada**


```Shell
ip addr # muestra interfaces y direcciones IP. Ej: ip addr
ip route # muestra tabla de rutas. Ej: ip route
ip link # gestiona interfaces. Ej: ip link set eth0 up
ss # muestra conexiones de red (moderno). Ej: ss -tulpn
tcpdump # captura tráfico de red. Ej: tcpdump -i eth0
nmap # escanea puertos y servicios. Ej: nmap 192.168.1.1
dig # consulta DNS. Ej: dig google.com
host # consulta DNS simple. Ej: host google.com
traceroute # muestra saltos de red. Ej: traceroute google.com
```

## 🧩 **Procesos, rendimiento y depuración**


```Shell
strace # traza llamadas al sistema de un proceso. Ej: strace ls
lsof # lista archivos abiertos por procesos. Ej: lsof -i
pidstat # estadísticas por proceso. Ej: pidstat 1
iotop # monitoriza I/O en tiempo real. Ej: iotop
vmstat # estadísticas de memoria y procesos. Ej: vmstat 1
sar # estadísticas históricas del sistema. Ej: sar -u 1 3
perf # analiza rendimiento del kernel. Ej: perf stat ls
```

## 🧰 **Archivos, backups y sincronización avanzada**


```Shell
rsync -a # sincronización avanzada. Ej: rsync -a origen/ destino/
tar -xzvf # descomprime tar.gz. Ej: tar -xzvf archivo.tar.gz
dd # copia a bajo nivel (clonado). Ej: dd if=/dev/sda of=/dev/sdb
mount -o loop # monta imágenes ISO. Ej: mount -o loop archivo.iso /mnt
fsck # repara sistemas de archivos. Ej: fsck /dev/sda1
mkfs # crea sistemas de archivos. Ej: mkfs.ext4 /dev/sdb1
```

## 🔐 **Seguridad y usuarios avanzados**


```Shell
chmod -R # cambia permisos recursivamente. Ej: chmod -R 755 carpeta
chattr # protege archivos contra borrado. Ej: chattr +i archivo
lsattr # muestra atributos especiales. Ej: lsattr archivo
sudo visudo # edita configuración segura de sudo. Ej: sudo visudo
passwd -l # bloquea un usuario. Ej: passwd -l ruben
faillog # muestra intentos fallidos de login. Ej: faillog
```

## 🧪 **Texto, logs y manipulación avanzada**


```Shell
awk # procesa texto por columnas. Ej: awk '{print $1}' archivo
sed # edita texto en flujo. Ej: sed 's/error/ok/' archivo
cut # corta columnas. Ej: cut -d':' -f1 /etc/passwd
sort # ordena líneas. Ej: sort archivo
uniq # elimina duplicados. Ej: uniq archivo
tee # duplica salida a archivo y pantalla. Ej: comando | tee salida.txt
xargs # ejecuta comandos desde entrada estándar. Ej: ls | xargs rm
```

## 🧱 **Contenedores y virtualización (mínimos esenciales)**


```Shell
docker ps # lista contenedores. Ej: docker ps
docker images # lista imágenes. Ej: docker images
docker exec # ejecuta comandos dentro de contenedores. Ej: docker exec -it contenedor bash
docker logs # muestra logs de un contenedor. Ej: docker logs contenedor
```

## 🧩 **Gestión avanzada de paquetes**


```Shell
apt-cache search # busca paquetes. Ej: apt-cache search nginx
apt-mark hold # bloquea actualizaciones. Ej: apt-mark hold kernel
dpkg -l # lista paquetes instalados. Ej: dpkg -l
rpm -qa # lista paquetes RPM. Ej: rpm -qa
dnf history # historial de transacciones. Ej: dnf history
```