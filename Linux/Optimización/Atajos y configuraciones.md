___
# 🧩 **Comandos esenciales tras instalar Linux (configuración inicial)**

## 🌍 **Localización, idioma y teclado**


```Shell
locales # muestra o configura los idiomas disponibles. Ej: locales
sudo dpkg-reconfigure locales # reconfigura los idiomas del sistema. Ej: dpkg-reconfigure locales
sudo dpkg-reconfigure tzdata # configura la zona horaria. Ej: dpkg-reconfigure tzdata
sudo dpkg-reconfigure keyboard-configuration # configura el teclado. Ej: dpkg-reconfigure keyboard-configuration
loadkeys es # cambia el teclado a español en consola. Ej: loadkeys es
```

## 🔧 **Actualización del sistema**


```Shell
sudo apt update # actualiza la lista de paquetes. Ej: sudo apt update
sudo apt update -y # lo mismo pero automático. Ej: sudo apt update -y
sudo apt upgrade # instala actualizaciones. Ej: sudo apt upgrade
sudo apt full-upgrade -y # actualiza TODO incluso dependencias críticas. Ej: sudo apt full-upgrade -y
sudo apt autoremove # elimina paquetes innecesarios. Ej: sudo apt autoremove
sudo apt autoclean # limpia paquetes descargados. Ej: sudo apt autoclean
```

## 🧹 **Limpieza y mantenimiento básico**



```Shell
sudo apt clean # borra la caché de paquetes. Ej: sudo apt clean
journalctl --vacuum-size=100M # reduce logs del sistema. Ej: journalctl --vacuum-size=100M
sudo rm -rf /var/log/*.gz # borra logs antiguos. Ej: rm -rf /var/log/*.gz
```

## 🖥️ **Información del sistema**


```Shell
uname -a # info completa del kernel. Ej: uname -a
lsb_release -a # info de la distribución. Ej: lsb_release -a
hostnamectl # info del sistema y hostname. Ej: hostnamectl
df -h # uso del disco. Ej: df -h
free -h # memoria RAM. Ej: free -h
fastfetch # muestra información del sistema

```

## 🔌 **Red y conectividad**


```Shell
ip a # muestra interfaces de red. Ej: ip a
ip r # muestra rutas. Ej: ip r
ping google.com # prueba conexión. Ej: ping google.com
systemctl restart NetworkManager # reinicia red. Ej: systemctl restart NetworkManager
```

## 🧰 **Instalación de paquetes básicos recomendados**


```Shell
sudo apt install build-essential # herramientas de compilación. Ej: sudo apt install build-essential
sudo apt install curl wget git # utilidades esenciales. Ej: sudo apt install curl wget git
sudo apt install htop # monitor de procesos. Ej: sudo apt install htop
sudo apt install net-tools # ifconfig, netstat, etc. Ej: sudo apt install net-tools
```

## 🔐 **Usuarios y permisos**


```Shell
sudo passwd # cambia la contraseña del usuario actual. Ej: sudo passwd
sudo adduser ruben # crea un usuario. Ej: sudo adduser ruben
sudo usermod -aG sudo ruben # añade usuario al grupo sudo. Ej: sudo usermod -aG sudo ruben
```

## 🧩 **Servicios y arranque**


```Shell
systemctl enable servicio # activa un servicio al inicio. Ej: systemctl enable ssh
systemctl disable servicio # lo desactiva. Ej: systemctl disable ssh
systemctl status servicio # estado del servicio. Ej: systemctl status ssh
```