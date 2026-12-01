# Reporte Técnico de Configuración de Laboratorio

Pre-entrega 2: Mi primer laboratorio seguro de ciberseguridad - Coderhouse, comisión 90890

Facundo Vasquez - 1 de diciembre de 2026

El mismo reporte está en PDF: [Reporte_Laboratorio_Pre-entrega2_Facundo_Vasquez.pdf](Reporte_Laboratorio_Pre-entrega2_Facundo_Vasquez.pdf)

**Equipo usado.** Mi notebook con Windows 11 (15 GB de RAM) y VirtualBox 7.2.22. La máquina virtual se llama "Lab - Ubuntu": Ubuntu 26.04.1 LTS, 4 GB de RAM, 2 CPU y disco de 24 GB. Como mi VM es Ubuntu, el punto de Windows lo hice sobre la notebook, que es el equipo que quiero proteger.

## 1. La Fundación: VirtualBox y Red Aislada

![Configuración de red de la VM en NAT](capturas/01-red-nat.jpg)

*Figura 1. Configuración de red de la VM "Lab - Ubuntu": Adaptador 1 conectado a NAT.*

Dejé el adaptador en NAT porque así la VM tiene Internet para bajar actualizaciones y herramientas, pero no entra a la red de mi casa: VirtualBox le arma una red aparte y la VM no recibe una IP de mi Wi-Fi.

Para mi máquina real esto significa que la VM no aparece como un equipo más en la red y que desde afuera no se le puede iniciar una conexión, porque no configuré reenvío de puertos. Si en una práctica algo sale mal adentro de la VM, queda mucho más contenido. No usé modo Puente porque ahí la VM sí queda visible en el Wi-Fi como cualquier otro dispositivo.

## 2. Capa Windows: Usuarios y Actualizaciones

En Windows creé un usuario local llamado **practicas**, de tipo estándar, aparte de mi cuenta de Administrador. La idea es no usar la cuenta con todos los permisos para las prácticas: con el usuario estándar no se puede instalar programas ni cambiar configuración del sistema sin la clave del administrador. También revisé Windows Update y quedó sin actualizaciones pendientes.

![Cuenta de Administrador](capturas/02-cuenta-administrador.jpg)

*Figura 2. Cuenta principal del equipo, con rol de Administrador.*

![Usuario estándar practicas](capturas/03-usuario-estandar.jpg)

*Figura 3. Cuentas > Otros usuarios: usuario "practicas" como cuenta local estándar.*

![Windows Update al día](capturas/04-windows-update.jpg)

*Figura 4. Windows Update: "¡Todo está actualizado!". Solo queda ofrecida una versión preliminar opcional (KB5132057), que no instalé porque no es una versión estable.*

## 3. Capa Linux: Permisos y Gestión

En la terminal creé un archivo con `touch practica.txt` y miré los permisos con `ls -l`. Sale `-rw-rw-r--`: el guion del principio es porque es un archivo común, después mi usuario y mi grupo pueden leer y escribir (`rw-`) y el resto solo leer (`r--`). Nadie lo puede ejecutar.

![Salida de ls -l](capturas/05-ls-l.jpg)

*Figura 5. Salida de ls -l sobre el archivo practica.txt.*

Después corrí `sudo apt update`, que encontró 135 paquetes para actualizar, y los instalé con `sudo apt upgrade -y`. Usé sudo solo para esos dos comandos, no trabajé como root.

![sudo apt update](capturas/06-apt-update.jpg)

*Figura 6. sudo apt update: índices descargados, 135 paquetes actualizables.*

![sudo apt upgrade](capturas/07-apt-upgrade.jpg)

*Figura 7. Final de sudo apt upgrade -y, sin errores.*

## 4. La Red de Seguridad: Snapshot Inicial

![Administrador de Instantáneas](capturas/08-snapshot.jpg)

*Figura 8. Administrador de Instantáneas de VirtualBox con la instantánea "Clean Install - Hardening applied".*

Cuando ya tenía la red en NAT y Ubuntu actualizado tomé la instantánea **"Clean Install - Hardening applied"**. Guarda la VM tal como está ahora, así que si más adelante rompo algo o se infecta en una práctica, la restauro y vuelvo a este punto sin tener que reinstalar todo.
