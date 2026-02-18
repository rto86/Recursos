___

# ⚙️ **1. Servicios y administración del sistema**


```cmd
sc query # lista servicios y su estado. Ej: sc query
sc start nombre # inicia un servicio. Ej: sc start wuauserv
sc stop nombre # detiene un servicio. Ej: sc stop spooler
sc config nombre start= auto # cambia el tipo de inicio. Ej: sc config bits start= auto
net start # lista servicios iniciados. Ej: net start
net stop nombre # detiene un servicio. Ej: net stop dhcp
services.msc # abre el administrador de servicios. Ej: services.msc
```

# 🖥️ **2. Procesos, rendimiento y diagnóstico**


```cmd
tasklist # lista procesos activos. Ej: tasklist
taskkill /im nombre.exe /f # cierra un proceso. Ej: taskkill /im chrome.exe /f
wmic process list full # info detallada de procesos. Ej: wmic process list full
wmic cpu get loadpercentage # carga de CPU. Ej: wmic cpu get loadpercentage
wmic os get lastbootuptime # último arranque. Ej: wmic os get lastbootuptime
perfmon # abre monitor de rendimiento. Ej: perfmon
eventvwr # visor de eventos. Ej: eventvwr
```

# 🌐 **3. Red avanzada**

```cmd
ipconfig /all # info completa de red. Ej: ipconfig /all
ipconfig /flushdns # limpia caché DNS. Ej: ipconfig /flushdns
netstat -ano # puertos abiertos + PID. Ej: netstat -ano
nslookup dominio # consulta DNS. Ej: nslookup google.com
tracert dominio # traza ruta. Ej: tracert microsoft.com
route print # tabla de rutas. Ej: route print
route add IP mask MASCARA puerta_enlace # añade ruta. Ej: route add 10.0.0.0 mask 255.255.255.0 192.168.1.1
arp -a # tabla ARP. Ej: arp -a
netsh interface ip show config # configuración avanzada. Ej: netsh interface ip show config
netsh wlan show profiles # redes WiFi guardadas. Ej: netsh wlan show profiles
```

# 🔐 **4. Usuarios, grupos y permisos**

```cmd
net user # lista usuarios. Ej: net user
net user usuario contraseña /add # crea usuario. Ej: net user Ruben 1234 /add
net user usuario /delete # elimina usuario. Ej: net user Ruben /delete
net localgroup # lista grupos. Ej: net localgroup
net localgroup administradores usuario /add # añade usuario a admin. Ej: net localgroup administradores Ruben /add
whoami /groups # grupos del usuario actual. Ej: whoami /groups
whoami /priv # privilegios del usuario. Ej: whoami /priv
```

# 📁 **5. Archivos, discos y sistema**


```cmd
attrib archivo # muestra atributos. Ej: attrib datos.txt
attrib +h archivo # oculta archivo. Ej: attrib +h secreto.txt
compact /c carpeta # comprime NTFS. Ej: compact /c C:\logs
cipher /w:ruta # limpia espacio libre. Ej: cipher /w:C:
fsutil volume diskfree C: # espacio libre. Ej: fsutil volume diskfree C:
fsutil file createnew archivo tamaño # crea archivo vacío. Ej: fsutil file createnew test.bin 10000
chkdsk C: /f # repara disco. Ej: chkdsk C: /f
sfc /scannow # repara archivos del sistema. Ej: sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth # repara imagen del sistema. Ej: DISM /Online /Cleanup-Image /RestoreHealth
```

# 🧰 **6. Red y compartición avanzada**


```cmd
net share # lista recursos compartidos. Ej: net share
net share nombre=ruta # crea recurso. Ej: net share datos=C:\datos
net share nombre /delete # elimina recurso. Ej: net share datos /delete
net use # lista unidades de red. Ej: net use
net use Z: \\servidor\carpeta # monta unidad. Ej: net use Z: \\NAS\backup
net use Z: /delete # desmonta unidad. Ej: net use Z: /delete
```

# 🧪 **7. Información avanzada del sistema**


```cmd
systeminfo # info completa del sistema. Ej: systeminfo
wmic os get caption # versión de Windows. Ej: wmic os get caption
wmic logicaldisk get size,freespace,caption # discos. Ej: wmic logicaldisk get size,freespace,caption
wmic bios get serialnumber # número de serie. Ej: wmic bios get serialnumber
wmic computersystem get model # modelo del equipo. Ej: wmic computersystem get model
```

# 🧩 **8. Automatización avanzada (Batch)**


```cmd
echo texto > archivo # crea archivo. Ej: echo Hola > hola.txt
echo texto >> archivo # añade texto. Ej: echo Más >> hola.txt
for /l %i in (1,1,10) do comando # bucle. Ej: for /l %i in (1,1,5) do echo %i
for %f in (*.txt) do type %f # recorre archivos. Ej: for %f in (*.log) do type %f
if exist archivo comando # condición. Ej: if exist datos.txt type datos.txt
set variable=valor # crea variable. Ej: set nombre=Ruben
call script.bat # ejecuta otro script. Ej: call backup.bat
```

# 🧨 **9. Herramientas administrativas y utilidades ocultas**


```cmd
gpupdate /force # actualiza directivas de grupo. Ej: gpupdate /force
gpresult /r # muestra directivas aplicadas. Ej: gpresult /r
msconfig # configuración del sistema. Ej: msconfig
regedit # editor del registro. Ej: regedit
taskschd.msc # programador de tareas. Ej: taskschd.msc
compmgmt.msc # administración del equipo. Ej: compmgmt.msc
devmgmt.msc # administrador de dispositivos. Ej: devmgmt.msc
diskmgmt.msc # administrador de discos. Ej: diskmgmt.msc
```

# 🎯 **10. Seguridad y auditoría**


```cmd
secpol.msc # políticas de seguridad local. Ej: secpol.msc
lusrmgr.msc # usuarios y grupos locales. Ej: lusrmgr.msc
auditpol /get /category:* # auditoría del sistema. Ej: auditpol /get /category:*
net accounts # políticas de contraseñas. Ej: net accounts
```

# 🧩 **11. Red y diagnóstico profesional**


```cmd
pathping IP # diagnóstico avanzado. Ej: pathping 8.8.8.8
netsh advfirewall firewall show rule name=all # reglas del firewall. Ej: netsh advfirewall firewall show rule name=all
netsh interface ipv4 show subinterfaces # subinterfaces. Ej: netsh interface ipv4 show subinterfaces
netsh wlan show drivers # info del adaptador WiFi. Ej: netsh wlan show drivers
```