___

Comandos más avanzados, útiles para administración, diagnóstico y soporte técnico.

# ⚙️ **1. Servicios del sistema**



```cmd
sc query # lista servicios y su estado. Ej: sc query
sc start nombre # inicia un servicio. Ej: sc start wuauserv
sc stop nombre # detiene un servicio. Ej: sc stop spooler
net start # lista servicios iniciados. Ej: net start
net stop nombre # detiene un servicio. Ej: net stop bits
```

# 🖥️ **2. Procesos y rendimiento**


```cmd
tasklist # muestra procesos activos. Ej: tasklist
taskkill /im nombre.exe /f # cierra un proceso. Ej: taskkill /im chrome.exe /f
wmic process list brief # lista procesos con más detalle. Ej: wmic process list brief
wmic cpu get loadpercentage # muestra carga de CPU. Ej: wmic cpu get loadpercentage
```

# 🌐 **3. Red avanzada**



```cmd
ipconfig /release # libera IP. Ej: ipconfig /release
ipconfig /renew # renueva IP. Ej: ipconfig /renew
netstat -ano # muestra puertos abiertos + PID. Ej: netstat -ano
nslookup dominio # consulta DNS. Ej: nslookup google.com
route print # muestra tabla de rutas. Ej: route print
tracert dominio # traza ruta hacia un host. Ej: tracert microsoft.com
```

# 🔐 **4. Usuarios y permisos (avanzado)**

```cmd

net user usuario contraseña /add # crea usuario. Ej: net user Ruben 1234 /add
net localgroup administradores usuario /add # añade usuario a admin. Ej: net localgroup administradores Ruben /add
net user usuario /delete # elimina usuario. Ej: net user Ruben /delete
whoami /groups # muestra grupos del usuario. Ej: whoami /groups
```

# 📁 **5. Archivos y sistema (avanzado)**


```cmd
attrib archivo # muestra atributos. Ej: attrib documento.txt
attrib +h archivo # oculta archivo. Ej: attrib +h secreto.txt
compact /c carpeta # comprime archivos NTFS. Ej: compact /c C:\logs
cipher /w:ruta # limpia espacio libre (borrado seguro). Ej: cipher /w:C:
fsutil volume diskfree C: # muestra espacio libre. Ej: fsutil volume diskfree C:
```

# 🧰 **6. Diagnóstico y reparación**



```cmd
sfc /scannow # repara archivos del sistema. Ej: sfc /scannow
chkdsk C: /f # repara errores en disco. Ej: chkdsk C: /f
DISM /Online /Cleanup-Image /RestoreHealth # repara imagen del sistema. Ej: DISM /Online /Cleanup-Image /RestoreHealth
eventvwr # abre visor de eventos. Ej: eventvwr
```

# 🔄 **7. Red y compartición**



```cmd
net share # lista recursos compartidos. Ej: net share
net share nombre=ruta # crea recurso compartido. Ej: net share datos=C:\datos
net use # muestra unidades de red conectadas. Ej: net use
net use Z: \\servidor\carpeta # monta unidad de red. Ej: net use Z: \\NAS\backup
```

# 🧩 **8. Información del sistema (avanzado)**



```cmd
wmic os get caption # muestra versión de Windows. Ej: wmic os get caption
wmic logicaldisk get size,freespace,caption # info de discos. Ej: wmic logicaldisk get size,freespace,caption
systeminfo | find "Tiempo" # uptime del sistema. Ej: systeminfo | find "Tiempo"
```

# 🧪 **9. Automatización básica (Batch)**


```cmd
echo texto > archivo # crea archivo. Ej: echo Hola > hola.txt
echo texto >> archivo # añade texto. Ej: echo Más >> hola.txt
for /l %i in (1,1,10) do comando # bucle. Ej: for /l %i in (1,1,5) do echo %i
if exist archivo comando # condición. Ej: if exist datos.txt type datos.txt
```