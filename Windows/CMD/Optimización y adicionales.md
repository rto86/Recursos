___
Atajos, recursos, configuraciones y herramientas útiles

# ⚡ **1. Atajos de teclado esenciales (CMD + Windows)**



```cmd
Win + R        # abrir ejecutar
Win + X        # menú avanzado (administración rápida)
Win + Pause    # información del sistema
Win + L        # bloquear sesión
Win + Shift + S # recorte de pantalla
Ctrl + Shift + Esc # abrir administrador de tareas
Alt + Tab      # cambiar entre ventanas
Win + E        # abrir explorador
Win + .        # abrir emojis
```

# 🧰 **2. Herramientas administrativas ocultas**


```cmd
compmgmt.msc      # administración del equipo
secpol.msc        # políticas de seguridad local
gpedit.msc        # editor de directivas de grupo
lusrmgr.msc       # usuarios y grupos locales
taskschd.msc      # programador de tareas
services.msc      # servicios
devmgmt.msc       # administrador de dispositivos
diskmgmt.msc      # administrador de discos
eventvwr.msc      # visor de eventos
perfmon.msc       # monitor de rendimiento
```

# 🧩 **3. Paneles de configuración avanzados**


```cmd
control           # panel de control clásico
control printers  # dispositivos e impresoras
control keyboard  # configuración del teclado
control mouse     # configuración del ratón
control netconnections # conexiones de red
control userpasswords2 # gestión avanzada de usuarios
```

# 🗂️ **4. Rutas importantes del sistema**


```cmd
%appdata%         # configuración de aplicaciones del usuario
%localappdata%    # datos locales del usuario
%programdata%     # datos globales del sistema
%temp%            # carpeta temporal
%windir%          # carpeta de Windows
%systemroot%      # raíz del sistema
%userprofile%     # perfil del usuario
```

# 🔧 **5. Configuración avanzada de red (sin repetir comandos)**

```cmd
ncpa.cpl          # abre adaptadores de red
wf.msc            # firewall avanzado
netsh winsock reset # reinicia pila TCP/IP
netsh advfirewall firewall add rule # añadir reglas al firewall
netsh interface show interface # muestra interfaces
```

# 🧪 **6. Diagnóstico avanzado del sistema**


```cmd
dxdiag            # diagnóstico DirectX
msinfo32          # información del sistema detallada
resmon            # monitor de recursos
cleanmgr          # liberador de espacio
powercfg /batteryreport # informe de batería
powercfg /energy  # informe de eficiencia energética
```

# 🔐 **7. Seguridad y auditoría (sin repetir)**


```cmd
certmgr.msc       # administrador de certificados
credwiz           # copia/recupera credenciales
cipher /e         # encripta archivos NTFS
cipher /d         # desencripta archivos NTFS
auditpol /get /category:* # auditoría del sistema
```

# 🧩 **8. Configuración del arranque y recuperación**

```cmd
bcdedit           # editar configuración de arranque
shutdown /r /o    # reiniciar en modo recuperación
reagentc /info    # estado del entorno de recuperación
reagentc /enable  # habilitar WinRE
```

# 🧼 **9. Limpieza, mantenimiento y optimización**


```cmd
cleanmgr /sageset:1 # configuración avanzada de limpieza
cleanmgr /sagerun:1 # ejecutar limpieza avanzada
defrag C: /U /V     # desfragmentación con detalles
dism /online /cleanup-image /startcomponentcleanup # limpieza de componentes
```

# 🧩 **10. Recursos del sistema y herramientas útiles**


```cmd
sysdm.cpl         # propiedades del sistema
inetcpl.cpl       # opciones de Internet
timedate.cpl      # fecha y hora
appwiz.cpl        # programas y características
mmsys.cpl         # sonido
main.cpl          # ratón
```

# 🧨 **11. Cosas especiales que pocos conocen**


```cmd
shell:startup         # carpeta de inicio del usuario
shell:common startup  # carpeta de inicio global
shell:sendto          # menú "Enviar a"
shell:recent          # archivos recientes
shell:downloads       # descargas
```

# 🎯 **12. Recursos útiles para administración**


```cmd
gpresult /h informe.html # genera informe de directivas
tasklist /svc            # procesos + servicios asociados
driverquery /v           # lista drivers instalados
wmic product get name    # lista programas instalados
```

# 🧩 **13. Cosas de Windows que no son comandos pero son oro**


```cmd
Win + R → shell:startup # añadir scripts al inicio
Win + R → msconfig      # arranque selectivo
Win + R → optionalfeatures # activar/desactivar características
Win + R → sysdm.cpl,3   # variables de entorno
Win + R → regedit       # registro
```