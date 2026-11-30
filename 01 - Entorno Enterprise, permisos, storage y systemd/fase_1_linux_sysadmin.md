# Fase 1: Entorno Enterprise, Permisos, Storage y `systemd`

> **Objetivo de la Fase:** Adquirir soltura operativa y criterio de administración sobre servidores Linux sin entorno gráfico (*headless*), dominando las dos familias principales del mercado empresarial, la gestión granular de permisos, el ciclo de vida de procesos/servicios y la resolución de emergencias de almacenamiento.

---

## 0. Preparación del Entorno de Práctica (Tu Laboratorio)

Para aprovechar esta fase al máximo, trabajá sobre **dos máquinas virtuales limpias** (usando VirtualBox, VMware Workstation Player, KVM o Proxmox) instaladas en modo **Minimal / Server (sin interfaz gráfica)**:

1. **VM 1 — Familia Debian:** Ubuntu Server 24.04 LTS o Debian 12.
2. **VM 2 — Familia Red Hat (RHEL):** AlmaLinux 9 o Rocky Linux 9.

*Tip operativo:* Aprendé a conectarte a ambas desde tu terminal anfitriona mediante `ssh usuario@ip_vm` en lugar de escribir directamente en la consola de la ventana de VirtualBox/VMware. En producción siempre vas a operar por SSH.

---

## 1. Las Dos Familias Enterprise: Debian/Ubuntu vs. RHEL

En entornos corporativos no se usan distribuciones *rolling release*; se prioriza la estabilidad, los ciclos de soporte largo (LTS) y la compatibilidad con software certificado.

### Tabla Comparativa de Referencia Rápida

| Concepto | Familia Debian (Debian / Ubuntu LTS) | Familia Red Hat (RHEL / AlmaLinux / Rocky) |
| :--- | :--- | :--- |
| **Formato de paquete** | `.deb` | `.rpm` |
| **Gestor de alto nivel** | `apt` | `dnf` |
| **Gestor de bajo nivel** | `dpkg` | `rpm` |
| **Control de acceso (MAC)** | AppArmor | SELinux |
| **Usuario admin por defecto** | `sudo` (grupo `sudo`) | `wheel` (grupo `wheel`) |
| **Logs de autenticación** | `/var/log/auth.log` | `/var/log/secure` |
| **Configuración de red** | Netplan (`/etc/netplan/`) o `interfaces` | NetworkManager (`nmcli` / `/etc/NetworkManager/`) |

### Comandos de Gestión de Paquetes que tenés que dominar

* **Buscar y ver información antes de instalar:**
  * Debian/Ubuntu: `apt update && apt search <paquete>` | `apt show <paquete>`
  * RHEL/Alma/Rocky: `dnf search <paquete>` | `dnf info <paquete>`
* **Auditar qué paquete instaló un archivo específico (vital en troubleshooting):**
  * Debian/Ubuntu: `dpkg -S /usr/sbin/nginx`
  * RHEL/Alma/Rocky: `rpm -qf /usr/sbin/nginx`
* **Listar archivos instalados por un paquete (para encontrar dónde dejó sus configs):**
  * Debian/Ubuntu: `dpkg -L nginx`
  * RHEL/Alma/Rocky: `rpm -ql nginx`

---

## 2. Usuarios, Grupos y Permisos Finos

Un error de permisos puede tumbar una aplicación web o abrir una brecha de seguridad crítica.

### 2.1 Administración de Identidades Locales
* Crear usuario de sistema (sin directorio `/home` ni shell interactiva, ideal para correr servicios):
  ```bash
  useradd --system --no-create-home --shell /usr/sbin/nologin app_worker
  ```
* Crear usuario operativo normal y sumarlo a un grupo secundario (¡nunca olvides el `-a` en `-aG` o vas a pisar sus grupos actuales!):
  ```bash
  useradd -m -s /bin/bash deploy
  usermod -aG sudo deploy   # En RHEL usar 'wheel' en lugar de 'sudo'
  ```
* Auditar identidad y grupos de un usuario: `id deploy` y `getent passwd deploy`.

### 2.2 Permisos Estándar y `umask`
* **Notación octal:** Lectura (`r=4`), Escritura (`w=2`), Ejecución (`x=1`).
  * Archivos de configuración sensibles: `640` (`rw-r-----`) o `600` (`rw-------`).
  * Directorios de aplicaciones: `750` (`rwxr-x---`) o `755` (`rwxr-xr-x`).
* **`umask`:** Define qué permisos se *restan* por defecto al crear archivos (`666 - umask`) y directorios (`777 - umask`). Con un `umask 022` estándar, los archivos nacen `644` y los directorios `755`.

### 2.3 Permisos Especiales (SUID, SGID, Sticky Bit)
1. **SUID (`4xxx` o `u+s`):** Al ejecutar un binario, el proceso corre con los permisos del *dueño* del archivo (ej. `/usr/bin/passwd` corre como `root`).
2. **SGID (`2xxx` o `g+s`):** Aplicado a un **directorio**, obliga a que todos los archivos creados adentro hereden el **grupo dueño del directorio**, sin importar el grupo primario del usuario que los cree. *Uso clásico:* carpetas compartidas entre desarrolladores o servicios web.
3. **Sticky Bit (`1xxx` o `+t`):** Aplicado a un **directorio** (como `/tmp`), permite que todos creen archivos, pero impide que un usuario borre o renombre archivos que no le pertenecen.

### 2.4 ACLs (Access Control Lists)
Cuando necesitás darle acceso de lectura/escritura a un usuario puntual sobre una carpeta sin cambiar el dueño ni crear un grupo nuevo:
```bash
# Dar permiso de lectura y ejecución al usuario 'auditor' sobre /var/log/nginx
setfacl -m u:auditor:rx /var/log/nginx

# Verificar las ACLs activas (notarás un símbolo '+' al final de los permisos en ls -l)
getfacl /var/log/nginx
```

### 2.5 Delegación Segura con `sudoers`
Nunca edites `/etc/sudoers` directamente con `nano` o `vim`; si dejás un error de sintaxis, bloqueás el acceso `sudo` en todo el servidor. Usá siempre `visudo` y creá archivos modulares dentro de `/etc/sudoers.d/`:

```bash
visudo -f /etc/sudoers.d/deploy-ops
```
Contenido ejemplo (principio de mínimo privilegio):
```text
# Permite al usuario 'deploy' reiniciar solo nginx sin pedir contraseña, pero nada más
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```

---

## 3. Procesos y `systemd` a Fondo

`systemd` es el proceso `PID 1` en prácticamente todas las distribuciones modernas. Controla el arranque, los servicios, los puntos de montaje y los logs del sistema.

### 3.1 Estados de Procesos y Señales
Al revisar `ps aux` o `top`/`htop`, prestá atención a la columna `STAT`:
* **`R` (Running):** Ejecutándose o listo en la cola de CPU.
* **`S` (Interruptible Sleep):** Esperando un evento (red, input, timer). Es el estado normal de la mayoría de los demonios.
* **`D` (Uninterruptible Sleep):** Esperando I/O de disco o red a nivel kernel. **Alerta:** Un proceso en estado `D` *no responde a `kill -9`* hasta que el kernel resuelva la llamada de I/O (suele indicar discos fallando o un montaje NFS colgado).
* **`Z` (Zombie):** El proceso terminó su ejecución, pero su proceso padre aún no leyó su código de salida. No consumen RAM ni CPU, pero ocupan una entrada en la tabla de procesos.

**Señales esenciales:**
* `kill -15 <PID>` (`SIGTERM`): Pide al proceso que cierre conexiones, guarde estado y termine limpiamente. **Siempre probá esta primero.**
* `kill -1 <PID>` (`SIGHUP`): Fuerza a muchos demonios (como Nginx o SSHD) a recargar su configuración sin cortar conexiones activas.
* `kill -9 <PID>` (`SIGKILL`): El kernel mata el proceso inmediatamente sin darle oportunidad de limpiar nada. Último recurso.

### 3.2 Operación con `systemctl` y `journalctl`
```bash
# Ver estado detallado, PID principal, memoria consumida y últimas líneas de log
systemctl status nginx

# Habilitar inicio automático en el boot Y arrancarlo ahora mismo en un solo paso
systemctl enable --now nginx

# Recargar configuración sin reiniciar el servicio (si la unit lo soporta)
systemctl reload nginx

# Bloquear completamente un servicio para que ni siquiera otro servicio pueda levantarlo
systemctl mask apache2

# Listar todos los servicios que fallaron al arrancar
systemctl --failed
```

**Filtrado quirúrgico de logs con `journalctl`:**
```bash
# Logs en tiempo real de un servicio específico
journalctl -u nginx -f

# Errores desde el último arranque del servidor
journalctl -b -p err

# Logs en una ventana de tiempo exacta (clave durante un incidente)
journalctl -u sshd --since "2026-11-30 08:00:00" --until "2026-11-30 09:30:00"
```

### 3.3 Crear tu propio Unit File (`.service`)
Si tenés un script o binario propio que debe correr como servicio en segundo plano y levantarse solo si se cae, creá `/etc/systemd/system/mi-app.service`:

```ini
[Unit]
Description=Worker de procesamiento interno
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=app_worker
Group=app_worker
WorkingDirectory=/opt/mi-app
ExecStart=/usr/bin/python3 /opt/mi-app/worker.py
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```
Después de crear o modificar un archivo `.service`, siempre ejecutá:
```bash
systemctl daemon-reload
systemctl enable --now mi-app.service
```

---

## 4. Storage de Emergencia y LVM Práctico

Quedarse sin espacio en disco es uno de los tickets más frecuentes en soporte N2/N3 y SysAdmin Jr.

### 4.1 Diagnóstico Rápido de Disco Lleno
1. **Ver uso por partición y tipo de filesystem:**
   ```bash
   df -hT
   ```
2. **Revisar si se agotaron los inodos** (el disco tiene GB libres, pero hay millones de archivos diminutos y no deja crear más):
   ```bash
   df -ih
   ```
3. **Encontrar qué directorio pesa más:**
   ```bash
   du -xh --max-depth=1 /var | sort -hr
   ```
   *(El flag `-x` evita que `du` salte hacia otros puntos de montaje como `/proc` o discos externos).*
4. **El caso trampa (Archivos borrados pero abiertos):** Si `df -h` dice que `/` está al 100%, pero `du` solo suma el 40%, un proceso tiene abierto un archivo de log gigante que alguien borró con `rm`. El espacio no se libera hasta que se cierra el *file descriptor*. Detectalo con:
   ```bash
   lsof +L1
   ```
   *Solución:* Reiniciá el servicio dueño de ese PID (ej. `systemctl restart nginx`) y el espacio volverá al instante.

### 4.2 LVM (Logical Volume Manager) en la Práctica
LVM agrega una capa de abstracción entre los discos físicos y el sistema de archivos, permitiéndote redimensionar particiones en vivo sin apagar el servidor.

**Jerarquía de LVM:**
1. **PV (Physical Volume):** El disco o partición física (`/dev/sdb`, `/dev/sdc1`).
2. **VG (Volume Group):** Un "pool" de almacenamiento que agrupa uno o más PVs (`vg_datos`).
3. **LV (Logical Volume):** Las "particiones virtuales" que creás desde el VG (`lv_logs`, `lv_db`).

**Flujo completo de creación y expansión en caliente:**
```bash
# 1. Inicializar el disco físico como Physical Volume
pvcreate /dev/sdb

# 2. Crear un Volume Group llamado 'vg_data'
vgcreate vg_data /dev/sdb

# 3. Crear un Logical Volume de 5 GB llamado 'lv_app'
lvcreate -L 5G -n lv_app vg_data

# 4. Formatear el volumen lógico (ext4 o xfs)
mkfs.ext4 /dev/vg_data/lv_app

# 5. Obtener el UUID para montarlo de forma segura
blkid /dev/vg_data/lv_app

# 6. Agregar entrada en /etc/fstab (NUNCA uses /dev/sdb directamente)
# UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /mnt/app_data  ext4  defaults,nofail  0  2

# 7. Montar y validar que /etc/fstab no tenga errores de sintaxis
mkdir -p /mnt/app_data
mount -a
df -h /mnt/app_data
```

**Expandir el volumen en vivo cuando se llena (el flag `-r` redimensiona el filesystem automáticamente):**
```bash
# Supongamos que agregaste espacio al VG o tenés espacio libre en vg_data:
lvextend -r -L +3G /dev/vg_data/lv_app
```

---

## 5. Mini-Lab Integrador de la Fase 1

Ejecutá este escenario completo en tu VM de **AlmaLinux / Rocky Linux** (y luego repetilo en **Ubuntu Server** para fijar las diferencias):

1. **Identidades y Permisos:**
   * Creá un grupo `devs` y dos usuarios: `dev1` y `dev2` pertenecientes a ese grupo.
   * Creá el directorio `/srv/proyecto` con dueño `root:devs` y permisos `2770` (activando **SGID**). Verificá que cuando `dev1` crea un archivo adentro, el grupo del archivo sea `devs` y `dev2` pueda editarlo.
   * Configurá una regla en `/etc/sudoers.d/` para que `dev1` pueda ejecutar `systemctl restart crond` (o `cron` en Ubuntu) sin contraseña, pero no pueda ejecutar `systemctl stop firewalld`.
2. **Storage con LVM:**
   * Apagá la VM, agregale un **segundo disco virtual de 10 GB** desde la configuración del hipervisor y volvé a encenderla.
   * Creá un PV en `/dev/sdb`, un VG llamado `vg_storage` y un LV de `4 GB` llamado `lv_web`.
   * Formatealo en `xfs` (en Rocky) o `ext4` (en Ubuntu), montalo en `/var/www/datos` usando su `UUID` en `/etc/fstab` y comprobá el montaje con `mount -a`.
   * Simulá un llenado parcial creando un archivo de 3 GB: `fallocate -l 3G /var/www/datos/test.bin`.
   * Expandí `lv_web` sumándole `4 GB` más **en caliente** con `lvextend -r` y verificá con `df -h` que el nuevo tamaño sea ~8 GB sin haber desmontado ni perdido `test.bin`.
3. **Servicio Custom en `systemd`:**
   * Creá un script `/usr/local/bin/heartbeat.sh` que escriba cada 10 segundos la fecha y el uso de memoria (`free -m | awk 'NR==2{print $3"/"$2"MB"}'`) en `/var/www/datos/health.log`.
   * Creá una unit `/etc/systemd/system/heartbeat.service` que lo ejecute bajo un usuario sin privilegios, habilitalo con `systemctl enable --now` y verificá sus logs con `journalctl -u heartbeat -f`.

---

## 6. Checklist de Dominio (Criterio de Paso a Fase 2)

Antes de avanzar a la Fase 2 (Networking y Web Stack), asegurate de poder responder y ejecutar sin mirar apuntes:

- [ ] Explicar la diferencia entre `apt`/`dpkg` y `dnf`/`rpm`, y saber averiguar qué paquete instaló un binario.
- [ ] Configurar permisos octales, entender para qué sirve el bit `SGID` en carpetas compartidas y aplicar una `ACL` puntual.
- [ ] Delegar un comando específico mediante `visudo` sin otorgar `root` completo.
- [ ] Diferenciar `SIGTERM` (`-15`), `SIGHUP` (`-1`) y `SIGKILL` (`-9`), y saber qué significa un proceso en estado `D` o `Z`.
- [ ] Escribir un archivo `.service` de `systemd`, recargar el demonio y filtrar errores por horario con `journalctl`.
- [ ] Diagnosticar un disco lleno, detectar archivos borrados retenidos por un proceso (`lsof +L1`) y extender un volumen `LVM` en caliente.