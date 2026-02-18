___

# 🏢 **1. Cmdlets esenciales de Active Directory (RSAT)**

_(Todos requieren el módulo ActiveDirectory)_


```powershell
Import-Module ActiveDirectory # carga el módulo AD
Get-ADDomain # info del dominio
Get-ADForest # info del bosque
Get-ADDomainController # lista DCs
Get-ADReplicationPartnerMetadata -Target * # info de replicación
```

# 👤 **2. Usuarios (crear, modificar, eliminar)**


```powershell
New-ADUser -Name "Juan Perez" -SamAccountName jperez -AccountPassword (Read-Host -AsSecureString) -Enabled $true # crea usuario
Set-ADUser jperez -EmailAddress "jperez@empresa.com" # modifica usuario
Set-ADUser jperez -ChangePasswordAtLogon $true # obliga a cambiar contraseña
Disable-ADAccount jperez # deshabilita usuario
Enable-ADAccount jperez # habilita usuario
Remove-ADUser jperez # elimina usuario
Get-ADUser -Filter * -Properties * # lista usuarios con propiedades
```

# 👥 **3. Grupos (creación, membresía, administración)**


```powershell
New-ADGroup -Name "Soporte" -GroupScope Global -GroupCategory Security # crea grupo
Add-ADGroupMember Soporte jperez # añade usuario al grupo
Remove-ADGroupMember Soporte jperez -Confirm:$false # elimina usuario del grupo
Get-ADGroupMember Soporte # lista miembros
Get-ADPrincipalGroupMembership jperez # grupos de un usuario
```

# 🗂️ **4. Unidades Organizativas (OU)**


```powershell
New-ADOrganizationalUnit -Name "Usuarios" -Path "DC=empresa,DC=com" # crea OU
Move-ADObject -Identity "CN=Juan Perez,OU=Temp,DC=empresa,DC=com" -TargetPath "OU=Usuarios,DC=empresa,DC=com" # mueve objeto
Get-ADOrganizationalUnit -Filter * # lista OUs
Remove-ADOrganizationalUnit -Identity "OU=Antiguos,DC=empresa,DC=com" -Recursive # elimina OU
```

# 🖥️ **5. Equipos (computers)**


```powershell
New-ADComputer -Name PC01 -Path "OU=Equipos,DC=empresa,DC=com" # crea equipo
Get-ADComputer -Filter * -Properties * # lista equipos
Disable-ADAccount PC01$ # deshabilita equipo
Enable-ADAccount PC01$ # habilita equipo
Remove-ADComputer PC01$ # elimina equipo
```

# 🔐 **6. Políticas de contraseñas y seguridad**


```powershell
Get-ADDefaultDomainPasswordPolicy # muestra política de contraseñas
Set-ADDefaultDomainPasswordPolicy -MinPasswordLength 12 # cambia requisitos
Get-ADFineGrainedPasswordPolicy # políticas granulares
New-ADFineGrainedPasswordPolicy # crea política granular
Add-ADFineGrainedPasswordPolicySubject # asigna política a usuario/grupo
```

# 🔄 **7. Replicación y controladores de dominio**


```powershell
Get-ADReplicationPartnerMetadata -Target * # socios de replicación
Get-ADReplicationFailure -Target * # fallos de replicación
Sync-ADObject -Object "CN=Juan Perez,OU=Usuarios,DC=empresa,DC=com" -Source DC1 -Destination DC2 # fuerza replicación de un objeto
Get-ADDomainController -Filter * # lista DCs
```

# 🌐 **8. Sitios y servicios (AD Sites & Services)**


```powershell
Get-ADReplicationSite # lista sitios
New-ADReplicationSite "Madrid" # crea sitio
Get-ADReplicationSubnet # lista subredes
New-ADReplicationSubnet "10.10.0.0/16" -Site "Madrid" # crea subred
Get-ADReplicationSiteLink # enlaces de sitio
```

# 🧩 **9. Consultas avanzadas (filtros LDAP)**


```powershell
Get-ADUser -LDAPFilter "(mail=*@empresa.com)" # usuarios con email
Get-ADComputer -LDAPFilter "(operatingsystem=*Windows*)" # equipos Windows
Get-ADUser -LDAPFilter "(!(enabled=TRUE))" # usuarios deshabilitados
Get-ADUser -LDAPFilter "(lastlogon<=132000000000000000)" # usuarios inactivos
```

# 📦 **10. Exportación e inventario**


```powershell
Get-ADUser -Filter * | Export-Csv usuarios.csv -NoTypeInformation # exporta usuarios
Get-ADComputer -Filter * | Export-Csv equipos.csv -NoTypeInformation # exporta equipos
Get-ADGroup -Filter * | Export-Csv grupos.csv -NoTypeInformation # exporta grupos
```

# 🧪 **11. Auditoría y logs de AD**


```powershell
Get-ADUser -Filter * -Properties LastLogonDate # últimos inicios de sesión
Search-ADAccount -LockedOut # usuarios bloqueados
Search-ADAccount -AccountInactive -UsersOnly # usuarios inactivos
Search-ADAccount -PasswordExpired # contraseñas expiradas
```

# 🧰 **12. Gestión de GPO (Group Policy)**


```powershell
Get-GPO -All # lista GPOs
New-GPO -Name "Seguridad" # crea GPO
Get-GPResultantSetOfPolicy -ReportType Html -Path informe.html # RSoP
Backup-GPO -Name "Seguridad" -Path C:\Backup # backup GPO
Restore-GPO -Name "Seguridad" -Path C:\Backup # restaurar GPO
```

# 🧨 **13. Delegación y permisos en AD**


```powershell
Get-ACL "AD:\OU=Usuarios,DC=empresa,DC=com" # ver permisos
Set-ACL "AD:\OU=Usuarios,DC=empresa,DC=com" # aplicar permisos
Add-ADPermission # delegar permisos específicos
```

# 🧩 **14. Automatización masiva en AD**


```powershell
Import-Csv usuarios.csv | ForEach-Object {
    New-ADUser -Name $_.Nombre -SamAccountName $_.Usuario -Enabled $true
} # crea usuarios desde CSV

Get-Content equipos.txt | ForEach-Object {
    Disable-ADAccount $_
} # deshabilita equipos en lote
```