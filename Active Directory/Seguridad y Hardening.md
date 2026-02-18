___

## 🔐 1. Políticas de contraseñas y bloqueo


```powershell
Get-ADDefaultDomainPasswordPolicy # ver política de contraseñas
Set-ADDefaultDomainPasswordPolicy -MinPasswordLength 12 -ComplexityEnabled $true -LockoutThreshold 5 # endurecer política
Get-ADFineGrainedPasswordPolicy # ver políticas granulares
New-ADFineGrainedPasswordPolicy -Name "AdminsPolicy" -MinPasswordLength 16 -Precedence 1 # crear política granular
Add-ADFineGrainedPasswordPolicySubject -Identity "AdminsPolicy" -Subjects "GrupoAdmins" # aplicar a grupo
```

## 🧱 2. Cuentas privilegiadas y separación de roles


```powershell
Get-ADGroupMember "Domain Admins" # ver miembros Domain Admins
Get-ADGroupMember "Enterprise Admins" # ver miembros Enterprise Admins
Get-ADUser -Filter * -Properties AdminCount | Where-Object {$_.AdminCount -eq 1} # cuentas protegidas
New-ADGroup -Name "Admins-Delegados" -GroupScope Global -GroupCategory Security # grupo para delegación
```

## 🧩 3. Delegación de permisos (principio de mínimo privilegio)

> La idea: **no usar Domain Admins para todo**, sino delegar tareas concretas.


```powershell
Get-ACL "AD:\OU=Usuarios,DC=empresa,DC=com" # ver permisos de una OU
$acl = Get-ACL "AD:\OU=Usuarios,DC=empresa,DC=com"
$rule = New-Object System.DirectoryServices.ActiveDirectoryAccessRule(
    (New-Object System.Security.Principal.NTAccount("EMPRESA\Admins-Delegados")),
    "CreateChild,DeleteChild,WriteProperty",
    "Allow",
    [Guid]"bf967aba-0de6-11d0-a285-00aa003049e2", # User class
    "All"
)
$acl.AddAccessRule($rule)
Set-ACL "AD:\OU=Usuarios,DC=empresa,DC=com" $acl
```

## 🧨 4. Auditoría y seguimiento


```powershell
auditpol /get /category:* # ver auditoría actual
auditpol /set /category:"Logon/Logoff" /success:enable /failure:enable # habilitar auditoría de inicio de sesión
Get-WinEvent -LogName Security -MaxEvents 50 # ver últimos eventos de seguridad
Get-ADUser -Filter * -Properties LastLogonDate | Sort-Object LastLogonDate # actividad de usuarios
Search-ADAccount -LockedOut # cuentas bloqueadas
Search-ADAccount -AccountInactive -UsersOnly # usuarios inactivos
```

## 🧰 5. Hardening de controladores de dominio


```powershell
Get-WindowsFeature AD-Domain-Services # comprobar rol
Get-WindowsFeature RSAT-AD-Tools # herramientas de administración
Get-NetFirewallProfile # perfiles de firewall
Set-NetFirewallProfile -Profile Domain -Enabled True # asegurar firewall activo
Get-SmbShare # recursos compartidos
Get-LocalUser # usuarios locales (no debería haber muchos en DC)
```

## 🧪 6. Limpieza y control de cuentas


```powershell
Get-ADUser -Filter * -Properties PasswordNeverExpires | Where-Object {$_.PasswordNeverExpires -eq $true} # cuentas sin caducidad
Get-ADUser -Filter * -Properties Enabled | Where-Object {$_.Enabled -eq $false} # cuentas deshabilitadas
Get-ADGroup -Filter * | Where-Object {$_.GroupCategory -eq "Security"} # grupos de seguridad
Search-ADAccount -AccountExpired # cuentas expiradas
```

## 🧩 7. GPO de seguridad clave (a nivel conceptual)

- **Restringir RDP** solo a grupos específicos.
    
- **Deshabilitar SMBv1**.
    
- **Restringir ejecución de PowerShell** (solo firmados, por ejemplo).
    
- **Deshabilitar almacenamiento de contraseñas en caché** donde no sea necesario.
    
- **Aplicar LAPS** (Local Administrator Password Solution) para contraseñas locales únicas.
    

# 🧩 Active Directory — Migraciones y Fusiones

## 🧭 1. Inventario previo (imprescindible)


```powershell
Get-ADUser -Filter * -Properties * | Export-Csv usuarios_origen.csv -NoTypeInformation
Get-ADComputer -Filter * -Properties * | Export-Csv equipos_origen.csv -NoTypeInformation
Get-ADGroup -Filter * -Properties * | Export-Csv grupos_origen.csv -NoTypeInformation
Get-ADDomain # info del dominio origen
Get-ADForest # info del bosque origen
```

## 🔗 2. Confianza entre dominios (trusts)

> Normalmente se hace con GUI (Domains and Trusts), pero a nivel conceptual:

- Crear **trust bidireccional** entre dominios origen y destino.
    
- Verificar resolución DNS entre ambos.
    
- Comprobar autenticación cruzada.
    

## 🧩 3. Migración de usuarios y grupos (concepto + ejemplo)

> En la práctica se usa mucho **ADMT**, pero también se puede hacer con scripts.


```powershell
Import-Csv usuarios_origen.csv | ForEach-Object {
    New-ADUser -Name $_.Name -SamAccountName $_.SamAccountName -UserPrincipalName $_.UserPrincipalName -Enabled $true -Path "OU=Usuarios,DC=destino,DC=local"
}
```


```powershell
Import-Csv grupos_origen.csv | ForEach-Object {
    New-ADGroup -Name $_.Name -GroupScope $_.GroupScope -GroupCategory $_.GroupCategory -Path "OU=Grupos,DC=destino,DC=local"
}
```

## 🖥️ 4. Migración de equipos


```powershell
Import-Csv equipos_origen.csv | ForEach-Object {
    New-ADComputer -Name $_.Name -Path "OU=Equipos,DC=destino,DC=local"
}
```

> Luego, en cada equipo, se cambia de dominio (normalmente manual o con script local).

## 🧨 5. Migración de GPO


```powershell
Backup-GPO -All -Path C:\BackupGPO_Origen # backup en dominio origen
# Copiar carpeta al dominio destino
Restore-GPO -Name "NombreGPO" -Path C:\BackupGPO_Origen # restaurar en destino
```

## 🌐 6. Fusiones de bosques / dominios (visión general)

- Establecer **trusts** entre bosques.
    
- Migrar objetos (usuarios, grupos, equipos) por fases.
    
- Migrar GPO, scripts de inicio, perfiles.
    
- Redirigir servicios (DNS, DHCP, etc.).
    
- Despromocionar DCs antiguos cuando todo esté migrado.
    

## 🧪 7. Verificación post-migración


```powershell
Get-ADUser -Filter * | Measure-Object # contar usuarios
Get-ADComputer -Filter * | Measure-Object # contar equipos
Get-ADGroup -Filter * | Measure-Object # contar grupos
Get-ADReplicationPartnerMetadata -Target * # comprobar replicación
Get-ADDomainController -Filter * # DCs activos
```

# 🧩 Active Directory — Scripts completos de automatización

Aquí te dejo **bloques de scripts reales**, listos para adaptar.

## 🧱 1. Crear usuarios en masa desde CSV

**usuarios.csv:**

```text
Nombre,Usuario,OU,Email
Juan Perez,jperez,OU=Usuarios,DC=empresa,DC=com,jperez@empresa.com
Ana Lopez,alopez,OU=Usuarios,DC=empresa,DC=com,alopez@empresa.com
```

**Script:**


```powershell
Import-Module ActiveDirectory

$usuarios = Import-Csv .\usuarios.csv

foreach ($u in $usuarios) {
    $password = Read-Host "Contraseña para $($u.Usuario)" -AsSecureString

    New-ADUser `
        -Name $u.Nombre `
        -SamAccountName $u.Usuario `
        -UserPrincipalName "$($u.Usuario)@empresa.com" `
        -EmailAddress $u.Email `
        -Path $u.OU `
        -AccountPassword $password `
        -Enabled $true `
        -ChangePasswordAtLogon $true
}
```

## 👥 2. Añadir usuarios a grupos según CSV

**grupos.csv:**


```text
Usuario,Grupo
jperez,Soporte
alopez,Marketing
```

**Script:**


```powershell
Import-Module ActiveDirectory

$datos = Import-Csv .\grupos.csv

foreach ($d in $datos) {
    Add-ADGroupMember -Identity $d.Grupo -Members $d.Usuario
}
```

## 🧨 3. Deshabilitar usuarios inactivos y moverlos a OU de “Archivados”


```powershell
Import-Module ActiveDirectory

$inactivos = Search-ADAccount -AccountInactive -UsersOnly -TimeSpan 90.00:00:00

foreach ($u in $inactivos) {
    Disable-ADAccount $u.SamAccountName
    Move-ADObject -Identity $u.DistinguishedName -TargetPath "OU=Archivados,DC=empresa,DC=com"
}
```

## 🧪 4. Informe de usuarios con contraseñas que no caducan


```powershell
Import-Module ActiveDirectory

Get-ADUser -Filter * -Properties PasswordNeverExpires |
    Where-Object {$_.PasswordNeverExpires -eq $true} |
    Select-Object Name,SamAccountName,PasswordNeverExpires |
    Export-Csv usuarios_sin_caducidad.csv -NoTypeInformation
```

## 🧰 5. Script de revisión diaria (tipo “salud de AD”)


```powershell
Import-Module ActiveDirectory

$fecha = Get-Date -Format "yyyyMMdd_HHmm"
$log = "Informe_AD_$fecha.txt"

"=== CONTROLADORES DE DOMINIO ===" | Out-File $log
Get-ADDomainController -Filter * | Out-File $log -Append

"`n=== REPLICACIÓN ===" | Out-File $log -Append
Get-ADReplicationFailure -Target * | Out-File $log -Append

"`n=== USUARIOS BLOQUEADOS ===" | Out-File $log -Append
Search-ADAccount -LockedOut | Out-File $log -Append

"`n=== USUARIOS INACTIVOS (90 días) ===" | Out-File $log -Append
Search-ADAccount -AccountInactive -UsersOnly -TimeSpan 90.00:00:00 | Out-File $log -Append
```

## 🧩 6. Script para clonar un usuario (mismo grupo, distinta identidad)


```powershell
Import-Module ActiveDirectory

$origen = "jperez"
$nuevo = "mgarcia"
$nombreNuevo = "Maria Garcia"

$usuarioOrigen = Get-ADUser $origen -Properties *

New-ADUser `
    -Name $nombreNuevo `
    -SamAccountName $nuevo `
    -UserPrincipalName "$nuevo@empresa.com" `
    -Path $usuarioOrigen.DistinguishedName.Substring($usuarioOrigen.DistinguishedName.IndexOf("OU=")) `
    -Enabled $true `
    -AccountPassword (Read-Host "Contraseña para $nuevo" -AsSecureString) `
    -ChangePasswordAtLogon $true

$grupos = Get-ADPrincipalGroupMembership $origen | Where-Object {$_.Name -ne "Domain Users"}

foreach ($g in $grupos) {
    Add-ADGroupMember -Identity $g.Name -Members $nuevo
}
```