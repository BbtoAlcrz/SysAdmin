# Preparación del entorno de práctica (Lab. VM)
Para mis primeros pasos y prácticas instalaremos una Virtual Machine con dos de las principales familias de distribuciones enterprise más usadas: **Debian** y **Red Hat Eenterprise Linux (RHEL)**, ambas en modo mínimo/server sin interfaz gráfica. Ambas presentan una versión pensada para mantenerse estable, recibir parches de seguridad y corrección de errores durante varios años. Son comunes dentro de los servidores, no así las distribuciones Rolling Release como Arch Linux

## Elección de una Virtual Machine adecuada
Como yo utilizo Arch Linux, puedo aprovechar el ecosistema de virtualización que Linux ofrece de manera nativa, sin embargo, tengo una Notebook con éstos componentes: 
- CPU: Intel Celeron N4500.
- RAM: 4GB DDR4.
- SSD: NVMe 250GB.

Como sus especificaciones no están pensadas para una virtualización, en mi elección de una VM tuve en cuenta algo funcional y optimizado para mi caso: **KVM + QEMU**.
-   **KVM:** proporciona la virtualización por hardware utilizando capacidades del procesador
-   **QEMU:** proporciona el hardware virtualizado que verá el sistema operativo invitado

Con todo ésto podremos crear la máquina virtual y posteriormente administrarla mediante SSH.

## Comprobaciones antes de la instalación
Antes de empezar a instalar cosas, comprobaré que mi procesador permita utilizar KVM.
Abrimos la terminal y ejecutaremos lo siguiente:

|comando|salida esperada|
|---|---|
| `lscpu` | información completa de mi procesador, y que me indique la virtualización en **VT-x** |
| <code>grep -Eoc '(vmx&#124;svm)' /proc/cpuinfo</code> | Un resultado mayor a 0 que detecte apariciones de flags de virtualización Intel |
| <code>lsmod &#124; grep kvm</code> |Una salida con kvm_intel y kvm que nos indica que los módulos de KVM están cargados en el Kernel|

Con todo ésto estamos listos para instalar y preparar todo.

## Instalación del entorno de pruebas
En una terminal ejecutamos:
```bash
sudo pacman -S qemu-full libvirt virt-manager \
    dnsmasq iptables-nft
```

Después habilitamos libvirtd, para administrar las máquinas virtuales mediante una interfaz unificada:
```bash
sudo systemctl enable --now libvirtd
```

Luego nos agregamos como usuario al grupo:
```bash
sudo usermod -aG libvirt,kvm tu-usuario
```

> [!important]
> Aquí debemos reiniciar la sesión actual para aplicar los cambios.
--- 
**Verificación final** <br>
Para comprobar que el entorno está correctamente configurado, ejecutamos:
```bash
sudo virt-host-validate qemu
virsh list --all
groups
```
Deberíamos tener correctamente configurados los grupos y pertenecer a `libvirt`, `kvm` y `wheel`.

## Crear la primera VM
En mi laboratorio de prubas voy a descargar [Alma Linux OS 10](https://almalinux.org/get-almalinux/) y [Ubuntu Server 26 LTS](https://ubuntu.com/download/server).

Ejecutamos:
```bash
virt-manager
```

Abrirá una herramienta de interfaz gráfica para administrar maquinas virtuales mediante libvirt:
1. Nos aparecerá una conexión **QEMU/KVM**, la seleccionamos
2. Clic en el simbolo "**+**" de Crear una nueva máquina virtual y abrirá una ventana
3. Dejamos seleccionada la opción de "Medio de instalación local (imagen ISO o CDROM)"
4. Buscá el archivo ISO que descargaste antes
5. lo configuro con 1024MiB de memoria,1 CPU, 16GiB de almacenamiento virtual y la red en Virtual network: default (NAT)

En éste punto se abrirá y ejecutará GRUB junto a las opciones de instalación de AlmaLinux en la VM y podremos pasar a configurar todo.
