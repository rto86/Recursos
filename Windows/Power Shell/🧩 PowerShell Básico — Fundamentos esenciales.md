___

# 📁 **1. Navegación y sistema de archivos**


```powershell
Get-ChildItem # lista archivos y carpetas (equivale a dir). Ej: Get-ChildItem
Set-Location ruta # cambia de directorio. Ej: Set-Location C:\Windows
Get-Location # muestra la ruta actual. Ej: Get-Location
New-Item archivo # crea archivo. Ej: New-Item notas.txt
New-Item -ItemType Directory carpeta # crea carpeta. Ej: New-Item -ItemType Directory Logs
Remove-Item archivo # elimina archivo o carpeta. Ej: Remove-Item viejo.txt
Copy-Item origen destino # copia archivos. Ej: Copy-Item a.txt C:\backup\
Move-Item origen destino # mueve archivos. Ej: Move-Item a.txt C:\docs\
```

# 🔍 **2. Búsqueda y filtrado**


```powershell
Get-ChildItem -Recurse # lista todo recursivamente. Ej: Get-ChildItem -Recurse
Get-ChildItem *.log # filtra por extensión. Ej: Get-ChildItem *.log
Select-String "texto" archivo # busca texto dentro de archivos. Ej: Select-String "error" log.txt
Where-Object { condición } # filtra objetos. Ej: Get-Process | Where-Object {$_.CPU -gt 50}
```

# 🖥️ **3. Procesos y tareas**


```powershell
Get-Process # lista procesos. Ej: Get-Process
Stop-Process -Name nombre # detiene proceso. Ej: Stop-Process -Name notepad
Start-Process programa # inicia programa. Ej: Start-Process notepad.exe
Get-Service # lista servicios. Ej: Get-Service
Start-Service nombre # inicia servicio. Ej: Start-Service spooler
Stop-Service nombre # detiene servicio. Ej: Stop-Service wuauserv
```

# 🌐 **4. Red básica**


```powershell
Test-Connection IP # ping avanzado. Ej: Test-Connection 8.8.8.8
Get-NetIPAddress # muestra IPs. Ej: Get-NetIPAddress
Get-NetAdapter # muestra adaptadores. Ej: Get-NetAdapter
Resolve-DnsName dominio # consulta DNS. Ej: Resolve-DnsName google.com
```

# 📦 **5. Información del sistema**

```powershell
Get-ComputerInfo # info completa del sistema. Ej: Get-ComputerInfo
Get-WmiObject Win32_OperatingSystem # versión de Windows. Ej: Get-WmiObject Win32_OperatingSystem
Get-WmiObject Win32_LogicalDisk # discos. Ej: Get-WmiObject Win32_LogicalDisk
Get-WmiObject Win32_BIOS # BIOS. Ej: Get-WmiObject Win32_BIOS
```

# 🧰 **6. Variables, objetos y pipes**


```powershell
$var = "Hola" # crea variable. Ej: $mensaje = "Hola"
Get-Process | Select-Object Name,CPU # selecciona propiedades
Get-Service | Sort-Object Status # ordena objetos
Get-Service | Format-Table # muestra tabla
```

# 🧪 **7. Alias útiles (equivalentes a CMD)**


```powershell
ls # alias de Get-ChildItem
cd # alias de Set-Location
cat # alias de Get-Content
ps # alias de Get-Process
kill # alias de Stop-Process
```

# 📝 **8. Lectura y escritura de archivos**


```powershell
Get-Content archivo # muestra contenido. Ej: Get-Content notas.txt
Set-Content archivo "texto" # sobrescribe. Ej: Set-Content notas.txt "Hola"
Add-Content archivo "texto" # añade texto. Ej: Add-Content notas.txt "Nueva línea"
```

# 🧩 **9. Scripting básico (.ps1)**


```powershell
# Ejecutar script
.\script.ps1

# Habilitar ejecución (solo si es necesario)
Set-ExecutionPolicy RemoteSigned
```