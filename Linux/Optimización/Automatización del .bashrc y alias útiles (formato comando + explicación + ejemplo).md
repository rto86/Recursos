___

Estos son solo algunos de los miles de ejemplos que hay, tu necesidad e imaginación hacen el resto.

## 📁 **Abrir y editar el** `.bashrc`



```bash
nano ~/.bashrc # abre el archivo .bashrc para editarlo. Ej: nano ~/.bashrc
```

## 🔄 **Recargar el** `.bashrc` **sin cerrar la terminal**


```bash
source ~/.bashrc # recarga la configuración del .bashrc. Ej: source ~/.bashrc
```

## ➕ **Añadir alias útiles al** `.bashrc`

### 📌 Alias para mejorar `ls`


```bash
echo "alias ls='lsd'" >> ~/.bashrc # usa lsd como ls por defecto. Ej: ls
echo "alias ll='lsd -l'" >> ~/.bashrc # listado largo. Ej: ll
echo "alias la='lsd -a'" >> ~/.bashrc # muestra archivos ocultos. Ej: la
```

### 📌 Alias para mejorar `cat`


```bash
echo "alias cat='batcat'" >> ~/.bashrc # usa batcat como cat. Ej: cat archivo.txt
```

### 📌 Alias para actualizar el sistema rápido


```bash
echo "alias update='sudo apt update && sudo apt upgrade -y'" >> ~/.bashrc # actualiza todo. Ej: update
echo "alias clean='sudo apt autoremove -y && sudo apt autoclean'" >> ~/.bashrc # limpia paquetes. Ej: clean
```

### 📌 Alias para navegar más rápido


```bash
echo "alias ..='cd ..'" >> ~/.bashrc # sube un nivel. Ej: ..
echo "alias ...='cd ../..'" >> ~/.bashrc # sube dos niveles. Ej: ...
echo "alias home='cd ~'" >> ~/.bashrc # va al home. Ej: home
```

### 📌 Alias para herramientas instaladas


```bash
echo "alias ranger='ranger'" >> ~/.bashrc # abre ranger rápido. Ej: ranger
echo "alias tree='tree -C'" >> ~/.bashrc # tree con colores. Ej: tree
echo "alias disk='ncdu /'" >> ~/.bashrc # analiza disco. Ej: disk
```

### 📌 Alias para tmux


```bash
echo "alias tm='tmux new -s session'" >> ~/.bashrc # crea sesión tmux. Ej: tm
echo "alias ta='tmux attach'" >> ~/.bashrc # adjunta sesión. Ej: ta
```

## 🧹 **Alias para limpiar la terminal**


```bash
echo "alias c='clear'" >> ~/.bashrc # limpia pantalla. Ej: c
echo "alias cls='clear'" >> ~/.bashrc # alternativa. Ej: cls
```

## 🧪 **Alias para ver información del sistema**


```bash
echo "alias info='fastfetch'" >> ~/.bashrc # muestra info del sistema. Ej: info
echo "alias mem='free -h'" >> ~/.bashrc # muestra memoria. Ej: mem
echo "alias cpu='lscpu'" >> ~/.bashrc # info CPU. Ej: cpu
```