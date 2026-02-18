___
# 🧩 **LINUX AVANZADO — TODO UNIFICADO (DevOps / SRE / Arquitectura)**
Todo lo que hemos agrupado —Kubernetes, Docker, redes avanzadas, observabilidad, automatización, seguridad, alta disponibilidad, infraestructura como código…— pertenece a un mismo mundo:

# ⭐ **Administración profesional de sistemas y plataformas modernas**

(DevOps, SRE, Arquitectura Cloud)

En otras palabras:

Es el conjunto de **herramientas, técnicas y conceptos** que se usan hoy en día para **construir, desplegar, mantener y escalar aplicaciones en servidores modernos**, ya sea en la nube o en centros de datos.

# 🧠 **¿Qué problemas resuelve este “mundo” en general?**

### ✔️ **Automatizar servidores y despliegues**

Nada de instalar cosas a mano. Todo se hace con código (Terraform, Ansible).

### ✔️ **Ejecutar aplicaciones en contenedores**

Docker y Kubernetes permiten que las apps funcionen igual en cualquier sitio.

### ✔️ **Escalar automáticamente**

Si hay más tráfico, se crean más instancias. Si baja, se destruyen.

### ✔️ **Asegurar la comunicación entre servicios**

Service Mesh (Istio, Linkerd) añade seguridad y control sin tocar el código.

### ✔️ **Monitorizar todo**

Prometheus, Grafana, Loki, Tempo… Sirven para saber qué pasa en el sistema en tiempo real.

### ✔️ **Alta disponibilidad**

HAProxy, Keepalived, Pacemaker… Evitan que un servicio caiga aunque falle un servidor.

### ✔️ **Redes complejas**

Cilium, Calico, eBPF… Gestionan tráfico entre miles de contenedores.

### ✔️ **Seguridad avanzada**

SELinux, AppArmor, Zero Trust… Protegen sistemas críticos.

### ✔️ **Recuperación ante desastres**

Velero, snapshots, backups… Permiten restaurar un cluster entero si algo explota.

# 🎯 **En resumen:**

Todo este tema trata sobre **cómo funcionan las plataformas modernas que usan las empresas para ejecutar sus aplicaciones**, y cómo se gestionan:

- de forma **automática**,
    
- **segura**,
    
- **escalable**,
    
- **observada**,
    
- **resiliente**,
    
- y **repetible**.
    

Es decir:

# 👉 **Cómo se construyen y mantienen los sistemas que hacen funcionar Internet hoy en día.**
## ☸️ **Kubernetes (administración real)**



```Shell
kubectl get pods # lista pods. Ej: kubectl get pods
kubectl describe pod # detalles de un pod. Ej: kubectl describe pod app
kubectl logs -f # sigue logs. Ej: kubectl logs -f app
kubectl exec -it # entra en un pod. Ej: kubectl exec -it app -- bash
kubectl apply -f # aplica manifiestos. Ej: kubectl apply -f deploy.yaml
kubectl rollout restart # reinicia despliegue. Ej: kubectl rollout restart deployment/app
kubectl cordon # marca nodo como no programable. Ej: kubectl cordon nodo1
kubectl drain # vacía nodo. Ej: kubectl drain nodo1 --ignore-daemonsets
kubectl top nodes # métricas. Ej: kubectl top nodes
kubectl auth can-i # verifica permisos RBAC. Ej: kubectl auth can-i create pods
```

## 🕸️ **Service Mesh (Istio / Linkerd)**



```Shell
istioctl proxy-status # estado de sidecars. Ej: istioctl proxy-status
istioctl analyze # analiza configuración. Ej: istioctl analyze
istioctl authn tls-check # verifica mTLS. Ej: istioctl authn tls-check app
linkerd check # verifica salud. Ej: linkerd check
linkerd viz stat # estadísticas. Ej: linkerd viz stat deploy
```

## 🧱 **Red avanzada (eBPF, Cilium, Calico, BGP)**



```Shell
cilium status # estado del dataplane. Ej: cilium status
cilium monitor # tráfico en tiempo real. Ej: cilium monitor
cilium hubble observe # trazas de red. Ej: cilium hubble observe
calicoctl get nodes # nodos en Calico. Ej: calicoctl get nodes
ip link add vxlan0 type vxlan id 42 # crea VXLAN. Ej: ip link add vxlan0 type vxlan id 42
bridge fdb show # tabla de forwarding. Ej: bridge fdb show
```

## 📦 **Infraestructura como Código (IaC)**


```Shell
terraform init # inicializa proyecto. Ej: terraform init
terraform plan # muestra cambios. Ej: terraform plan
terraform apply # aplica cambios. Ej: terraform apply
terraform import # importa recursos. Ej: terraform import aws_vpc.main vpc-123
ansible-playbook # ejecuta playbooks. Ej: ansible-playbook deploy.yml
ansible-vault encrypt # cifra secretos. Ej: ansible-vault encrypt secrets.yml
```

## 🧰 **Contenedores (Docker avanzado)**


```Shell
docker ps # lista contenedores. Ej: docker ps
docker logs -f # sigue logs. Ej: docker logs -f app
docker exec -it # entra en contenedor. Ej: docker exec -it nginx bash
docker inspect # inspecciona contenedor. Ej: docker inspect nginx
docker network create # crea red. Ej: docker network create backend
docker-compose up -d # levanta servicios. Ej: docker-compose up -d
```

## 📊 **Observabilidad (Prometheus, Loki, Tempo, Grafana)**


```Shell
promtool check config # valida config. Ej: promtool check config prometheus.yml
promtool tsdb analyze # analiza TSDB. Ej: promtool tsdb analyze /var/lib/prometheus
loki-canary # prueba estabilidad. Ej: loki-canary -config.file=loki.yml
tempo-cli traces search # busca trazas. Ej: tempo-cli traces search --service app
grafana-cli admin reset-admin-password # resetea admin. Ej: grafana-cli admin reset-admin-password
```

## 🔐 **Seguridad avanzada (SELinux, AppArmor, Zero Trust)**


```Shell
semanage fcontext # asigna contextos. Ej: semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"
restorecon -Rv # restaura contextos. Ej: restorecon -Rv /web
auditctl -w # vigila archivos. Ej: auditctl -w /etc/shadow -p wa
apparmor_status # estado de AppArmor. Ej: apparmor_status
nft add rule # añade reglas. Ej: nft add rule inet filter input tcp dport 443 accept
```

## 🧱 **Almacenamiento distribuido (Ceph, GlusterFS, Longhorn)**


```Shell
ceph status # estado del cluster. Ej: ceph status
ceph osd tree # topología. Ej: ceph osd tree
gluster volume create # crea volumen distribuido. Ej: gluster volume create datos replica 2 nodo1:/datos nodo2:/datos
gluster volume heal # repara réplicas. Ej: gluster volume heal datos
longhornctl volume ls # lista volúmenes. Ej: longhornctl volume ls
```

## 🧩 **Alta disponibilidad (HAProxy, Keepalived, Pacemaker)**


```Shell
haproxy -c -f # valida config. Ej: haproxy -c -f /etc/haproxy/haproxy.cfg
keepalived -l # modo debug. Ej: keepalived -l
pcs resource move # mueve recursos. Ej: pcs resource move vip nodo2
crm configure show # muestra configuración. Ej: crm configure show
```

## 🧪 **Debugging de producción (SRE real)**


```Shell
strace -f # traza procesos. Ej: strace -f nginx
perf record # captura perfiles. Ej: perf record -g comando
perf report # analiza perfiles. Ej: perf report
coredumpctl gdb # analiza volcados. Ej: coredumpctl gdb PID
dmesg -T # logs del kernel. Ej: dmesg -T
```

## 🧰 **Automatización avanzada**


```Shell
systemd-run # ejecuta servicios temporales. Ej: systemd-run --on-active=5s comando
crontab -l # lista tareas. Ej: crontab -l
parallel # ejecuta en paralelo. Ej: parallel echo ::: 1 2 3
```