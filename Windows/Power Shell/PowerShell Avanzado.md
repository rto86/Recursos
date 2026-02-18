___

🧩 **PowerShell Avanzado — Administración, automatización y scripting profesional**

# ⚙️ **1. Módulos y administración avanzada**


```powershell
Get-Module -ListAvailable # lista módulos instalados
Import-Module nombre # carga un módulo
Find-Module nombre # busca módulos en PSGallery
Install-Module nombre # instala módulo desde PSGallery
Update-Module nombre # actualiza módulo
Remove-Module nombre # descarga módulo de la sesión
```

# 🖥️ **2. WMI / CIM (administración profunda del sistema)**


```powershell
Get-WmiObject Win32_ComputerSystem # info del sistema
Get-WmiObject Win32_NetworkAdapterConfiguration # adaptadores de red
Get-WmiObject Win32_Service # servicios vía WMI
Get-CimInstance Win32_OperatingSystem # versión del SO (CIM)
Get-CimInstance Win32_LogicalDisk # discos (CIM)
Invoke-CimMethod # ejecutar métodos WMI/CIM
```

# 🌐 **3. PowerShell Remoting (administración remota)**


```powershell
Enable-PSRemoting # habilita remoting
Enter-PSSession equipo # sesión remota interactiva
Invoke-Command -ComputerName equipo -ScriptBlock { comando } # ejecutar comandos remotos
New-PSSession -ComputerName equipo # crea sesión persistente
Get-PSSession # lista sesiones
Remove-PSSession # elimina sesiones
```

# 🧰 **4. Manipulación avanzada de objetos**


```powershell
Select-Object propiedad1,propiedad2 # selecciona propiedades
Sort-Object propiedad # ordena objetos
Group-Object propiedad # agrupa por propiedad
Measure-Object # estadísticas (count, sum, avg)
Where-Object { $_.Prop -gt 10 } # filtrado avanzado
ForEach-Object { $_.Prop } # iteración en pipeline
```

# 📦 **5. JSON, CSV y XML (importación/exportación)**


```powershell
ConvertTo-Json objeto # convierte a JSON
ConvertFrom-Json json # convierte JSON a objeto
Import-Csv archivo.csv # importa CSV como objetos
Export-Csv archivo.csv -NoTypeInformation # exporta CSV
[xml]$xml = Get-Content archivo.xml # carga XML
$xml.DocumentElement.ChildNodes # navegar XML
```

# 🧪 **6. Funciones avanzadas y parámetros**


```powershell
function Nombre {
    param(
        [string]$Texto,
        [int]$Numero
    )
    Write-Output "Texto: $Texto Número: $Numero"
}

function Get-Saludo {
    [CmdletBinding()]
    param([Parameter(Mandatory)]$Nombre)
    "Hola $Nombre"
}
```

# 🔄 **7. Tareas programadas (Task Scheduler)**


```powershell
Get-ScheduledTask # lista tareas
Register-ScheduledTask # crea tarea
Unregister-ScheduledTask # elimina tarea
Start-ScheduledTask # ejecuta tarea
Set-ScheduledTask # modifica tarea
```

# 🔐 **8. Seguridad, credenciales y certificados**


```powershell
Get-Credential # solicita credenciales
ConvertTo-SecureString # crea cadenas seguras
New-SelfSignedCertificate # crea certificado
Get-ChildItem Cert:\LocalMachine\My # certificados instalados
Import-PfxCertificate # importa certificados
```

# 🧩 **9. Registro de Windows (Registry)**


```powershell
Get-Item HKLM:\Software # muestra clave
Get-ItemProperty HKCU:\Software\Microsoft # propiedades
Set-ItemProperty ruta clave valor # modifica valor
New-Item HKCU:\Software\MiClave # crea clave
Remove-Item HKCU:\Software\MiClave -Recurse # elimina clave
```

# 🧨 **10. Administración de red avanzada**


```powershell
Get-NetTCPConnection # conexiones TCP activas
Get-NetFirewallRule # reglas del firewall
New-NetFirewallRule # crea regla
Get-DnsClientServerAddress # DNS configurados
Set-DnsClientServerAddress # cambia DNS
Get-NetRoute # rutas
New-NetRoute # añade ruta
```

# 🧰 **11. Gestión avanzada de servicios y procesos**


```powershell
Get-Service | Where-Object {$_.Status -eq "Stopped"} # servicios detenidos
Restart-Service nombre # reinicia servicio
Get-Process | Sort-Object CPU -Descending # procesos por CPU
Get-Process | Where-Object {$_.WorkingSet -gt 200MB} # procesos pesados
```

# 🧩 **12. Logs, eventos y auditoría**


```powershell
Get-EventLog -LogName System -Newest 50 # últimos eventos
Get-WinEvent -LogName Security # eventos de seguridad
Get-WinEvent -FilterHashtable @{LogName="Application";ID=1000} # filtrado avanzado
```

# 🧪 **13. Scripts avanzados: control de errores y logs**


```powershell
try {
    comando
} catch {
    Write-Output "Error: $_"
} finally {
    Write-Output "Finalizado"
}

Start-Transcript archivo.txt # inicia log
Stop-Transcript # detiene log
```

# 🧩 **14. PowerShell como herramienta de automatización masiva**


```powershell
Get-ADUser -Filter * # requiere RSAT, lista usuarios AD
Get-ADComputer -Filter * # equipos en dominio
Invoke-Command -ComputerName (Get-Content equipos.txt) -ScriptBlock { comando } # ejecutar en muchos equipos
```