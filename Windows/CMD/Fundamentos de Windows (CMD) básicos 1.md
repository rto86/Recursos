___

A continuación tienes **los comandos esenciales** para moverse por la consola de Windows (CMD). Son los equivalentes a los básicos de Linux: navegación, archivos, sistema, red y utilidades.

# 📁 **1. Navegación por el sistema de archivos**


```cmd
cd # cambia de directorio. Ej: cd C:\Windows
cd .. # sube un nivel. Ej: cd ..
dir # lista archivos y carpetas del directorio actual. Ej: dir
cls # limpia la pantalla. Ej: cls
tree # muestra estructura de carpetas en forma de árbol. Ej: tree
```


# 📄 **2. Gestión básica de archivos y carpetas**



```cmd
copy origen destino # copia archivos. Ej: copy archivo.txt D:\backup\
move origen destino # mueve archivos. Ej: move foto.jpg C:\imagenes\
del archivo # elimina un archivo. Ej: del notas.txt
mkdir carpeta # crea una carpeta. Ej: mkdir proyectos
rmdir carpeta # elimina una carpeta vacía. Ej: rmdir temp
rmdir /s carpeta # elimina carpeta y contenido. Ej: rmdir /s logs
```

# 🖥️ **3. Información del sistema**



```cmd
systeminfo # muestra información del sistema. Ej: systeminfo
hostname # muestra el nombre del equipo. Ej: hostname
ver # muestra la versión de Windows. Ej: ver
tasklist # lista procesos en ejecución. Ej: tasklist
taskkill /im nombre.exe /f # cierra un proceso. Ej: taskkill /im notepad.exe /f

```

# 🌐 **4. Comandos básicos de red**



```cmd
ipconfig # muestra configuración de red. Ej: ipconfig
ipconfig /all # muestra información detallada. Ej: ipconfig /all
ping IP # comprueba conectividad. Ej: ping 8.8.8.8
tracert IP # traza la ruta hacia un host. Ej: tracert google.co
netstat # muestra conexiones y puertos abiertos. Ej: netstat
arp -a # muestra tabla ARP. Ej: arp -a
```

# ⚙️ **5. Utilidades básicas**



```cmd
help # muestra ayuda general. Ej: help
comando /? # muestra ayuda de un comando. Ej: dir /?
cls # limpia la pantalla. Ej: cls
exit # cierra la consola. Ej: exit

```

# 🔐 **6. Usuarios y permisos (básico)**

```cmd
whoami # muestra el usuario actual. Ej: whoami
net user # lista usuarios del sistema. Ej: net user
net user usuario # muestra info de un usuario. Ej: net user Juan
```
# 📦 **7. Exploración del sistema**

```cmd
echo texto # imprime texto. Ej: echo Hola
type archivo # muestra contenido de un archivo. Ej: type notas.txt
find "texto" archivo # busca texto dentro de un archivo. Ej: find "error" log.txt
```
