___
Aquí hay algunas cosas más que conviene añadir para dejar un sistema fino.

## ✔️ **1. Configurar el hostname**


```bash
sudo hostnamectl set-hostname mi-equipo
```

Sirve para ponerle nombre al sistema.

## ✔️ **2. Activar el servicio SSH (si lo necesitas)**


```bash
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```

Para poder conectarte remotamente.

## ✔️ **3. Instalar firmware y drivers (muy importante en portátiles)**


```Shell
sudo apt install firmware-linux firmware-linux-nonfree
```

Mejora compatibilidad con WiFi, Bluetooth, GPU, etc.

## ✔️ **4. Instalar herramientas de compresión**


```Shell
sudo apt install zip unzip p7zip-full rar unrar
```

Para trabajar con cualquier tipo de archivo comprimido.

## ✔️ **5. Instalar herramientas de monitoreo**


```Shell
sudo apt install htop btop neofetch fastfetch
```

Para ver CPU, RAM, procesos, etc.

## ✔️ **6. Instalar herramientas de red**


```Shell
sudo apt install net-tools nmap traceroute dnsutils
```

Para diagnosticar problemas de red.

## ✔️ **7. Configurar el firewall (UFW)**


```Shell
sudo apt install ufw
sudo ufw enable
sudo ufw allow ssh
```

Protege el sistema desde el primer día.

## ✔️ **8. Instalar herramientas de desarrollo (si las necesitas)**


```Shell
sudo apt install build-essential gcc g++ make cmake
```

Para compilar software.

## ✔️ **9. Configurar el swap (si hace falta)**


```Shell
sudo swapon --show
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Útil en máquinas con poca RAM.

## ✔️ **10. Instalar codecs multimedia**


```Shell
sudo apt install ubuntu-restricted-extras
```

Para reproducir MP3, MP4, etc.

## ✔️ **11. Instalar herramientas de gestión del sistema**


```Shell
sudo apt install gparted timeshift
```

- **GParted**: gestionar particiones
    
- **Timeshift**: crear puntos de restauración del sistema
    

## ✔️ **12. Configurar el archivo** `/etc/hosts`


```Shell
sudo nano /etc/hosts
```

Para resolver nombres localmente.

## ✔️ **13. Instalar herramientas de logs**


```Shell
sudo apt install rsyslog
```

Para gestionar logs del sistema.

## ✔️ **14. Instalar herramientas de red modernas**


```Shell
sudo apt install iproute2
```

Aunque ya viene en la mayoría de distros.

## ✔️ **15. Instalar utilidades varias**


```Shell
sudo apt install tree # instala tree, muestra directorios en forma de árbol. Ej: tree /home
sudo apt install ncdu # instala ncdu, analiza el uso del disco de forma interactiva. Ej: ncdu /
sudo apt install tmux # instala tmux, permite sesiones persistentes en terminal. Ej: tmux new -s trabajo
sudo apt install screen # instala screen, alternativa a tmux para sesiones persistentes. Ej: screen -S sesion
sudo apt install ranger # instala ranger, gestor de archivos en terminal. Ej: ranger /etc
sudo apt install lsd # instala lsd, versión moderna y colorida de ls. Ej: lsd -l
sudo apt install batcat # instala batcat, versión mejorada de cat con colores. Ej: batcat archivo.txt

```