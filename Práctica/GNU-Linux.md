## 1.​ Características de GNU/Linux:
a.​ Mencione y explique las características más relevantes de GNU/Linux
	Algunas de las características mas relevantes de GNU/Linux son:
	-Multiusuario: Permite que varios usuarios usen el sistema a la vez y que un mismo usuario ejecute varios procesos de forma concurrente, aprovechando CPUs múltiples (SMP).
	-Multitarea y multiprocesador: Soporta la ejecución concurrente de varios procesos y aprovecha arquitecturas con múltiples procesadores (multiprocesamiento simétrico/ SMP)
	-Altamente portable: El código fuente (escrito mayoritariamente en C y assembler) fue pensado para portarse a distintas arquitecturas de hardware
	- Código abierto (Open Source): Acceso libre al código fuente, lo que habilita la auditoria, personalización y estudio del sistema
	- Case sensitive: Diferencia estricta entre mayúsculas y minúsculas en los nombres de los archivos (Archivo != archivo)
	- En GNU/Linux "todo es un archivo": los dispositivos, directorios y flujos de E/S se abstraen y gestionan a través de interfaces de archivos (por ejemplo, en /dev)
	- Manejo robusto de usuarios y permisos: Control granular de seguridad y privilegios sobre los recursos del sistema de archivos
	- Interpretes de comando programables (CLI): Usa shells como `sh`, `ksh` o `bash` que soportan historial, autocompletado y scripting
	- Particiones independientes por directorio: Cada directorio del arbol (/home, /tmp, etc) se puede montar en particiones o discos fisico separados
	- Memoria virtual hibrida: Combina la memoria fisica (RAM) con espacios de intercambio (SWAP)
	- Núcleo monolítico hibrido: Combina un núcleo monolítico con la capacidad de cargar y descargar controladores o extensiones de forma dinámica en caliente mediante módulos.

b.​ Mencione otros sistemas operativos y compárelos con GNU/Linux en cuanto a
los puntos mencionados en el inciso a.
	**Windows:** Comparte la capacidad de ser multiusuario, multitarea y usar memoria virtual, pero difiere tajantemente en que es **propietario**, utiliza un sistema de letras de unidad (`C:\`, `D:\`) en lugar de montar todo bajo un árbol único con particiones por directorio, y tradicionalmente es **case-insensitive** (no distingue mayúsculas de minúsculas en nombres de archivos). Su kernel es híbrido, pero no maneja la filosofía de "todo es un archivo" de la misma manera que Unix/Linux.
	**macOS:** Al estar basado en Unix (Darwin/BSD), **comparte muchas similitudes conceptuales** con GNU/Linux: es multiusuario, multitarea, case-sensitive (configurable), soporta POSIX y la jerarquía de archivos se parece más a la de los sistemas tipo Unix. La diferencia principal radica en que la capa gráfica y gran parte del ecosistema de usuario de macOS son **propietarios** y cerrados, a diferencia del _open source_ total de GNU/Linux.

c.​ ¿Qué es GNU? / d.​ Indique una breve historia sobre la evolución del proyecto GNU.
	GNU significa GNU No es Unix, fue iniciado por Richard Stallman en 1983 con el objetivo de crear un SO completo de tipo Unix pero 100% libre, en 1985 se creo FSF(Free Software Foundation) para apoyar el proyecto y se desarollo la licencia GPL bajo el comcepto de copyleft para garantizar las 4 libertades escenciales del software libre (usar con cualquier proposito, estudiar, distribuir y mejorar), para 1990 GNU ya tenia herramientas clave (como el editor Emacs y el compilador GCC) pero le faltaba el Kernel (Nucleo), en 1992 se combino con el kernel Linux de Linus Torvalds formando el SO GNU/Linux

e.​ Explique qué es la multitarea, e indique si GNU/Linux hace uso de ella.
	Multitarea es la capacidad del SO de mantener multiples tareas o procesos cargados en memoria de forma simultanea, permite que la CPU no quede ociosa cuando un proceso se frena por una operacion de E/S (la cual es mas lenta que el procesador), asignandole el procesador a otro proceso. Se apoya en mecanismos como interrupciones por clock (con contadores) para expropiar la CPU si un proceso excede su tiempo y requiere cambios de contexto (context switch) para guardar y restaurar los estados de los procesos.
	GNU/Linux hace uso completo de la multitarea(apropiativa/preemptive) combinandola con soporte multiusuario y multiprocesador (SMP) para multiplexar eficientemente el tiempo de la CPU

f.​ ¿Qué es POSIX?
	Portable Operating System Interface (Interfaz de sistema operativo portable) es una familia de estandares tecnicos definidos por la IEEE, su proposito: especifica a las APIs (llamadas al sistema, interfaces de shell/comandos y utilidades) que un SO debe cumplir para asegurar que el software desarrollado para un sistema tipo Unix pueda compilarse y ejecutarse en otro compatible (Como GNU/Linux o macOS) sin mayores modificaciones


## 2.​ Distribuciones de GNU/Linux:
a.​ ¿Qué es una distribución de GNU/Linux? Nombre al menos 4 distribuciones de
GNU/Linux y cite diferencias básicas entre ellas.
	Una distribucion de GNU/Linux hace referencia a un conjunto de aplicaciones reunidas que facilita la instalacion y uso de un sistema basado en GNU/Linux. Combina el nucleo Linux con herramientas y bibliotecas de GNU y software adicional. Se define formalmente como una customizacion formada por una version de kernel y determinados programas con sus configuraciones, diferenciandose principalmente por sus herramientas de configuracion y administracion de paquetes
	4 ejemplos de distribuciones:
		Debian (distribucion principal)
		Ubuntu (basada en debiam)
		Fedora (continuacion del proyecto Red Hat)
		Slackware (distribucion principal clasica)
	Las diferencias basicas tienen que ver con:
		Administracion de paquetes: varian en las herramientas y el sistema de gestion/formato de paquetes de software instalables 
		Software libre o propietario: cada distribucion puede incluir distinta cantidad de software adicional, permitiendo desde esquemas estrictamente libres hasta la incorporacion de programas o controladores propietarios (como Adobe Reader)
		Herramientas de configuracion y proposito: cambian los utilitarios de configuracion especificos de la distro y el foco de uso
b.​ ¿En qué se diferencia una distribución de otra?
	Como ya he mencionado en el punto anterior las principales diferencias entre distribuciones son:
	Enfoque y proposito: algunas apuntan a servidores ultra-estables (como debian), otras al escritorio amigable (como ubuntu o linux mint), al rendimiento personalizado (Gentoo) o a la filosofia minimalista (Arch)
	Gestor de paquetes y formato: varian segun usen .deb (como debian/ubuntu), .rpm (como Fedora), o gestion por compilacion (emerge en Gentoo), o pacman (Arch)
	Política de software libre/privetario: Algunas exigen 100% software libre estricto, mientras que otras integran fácilmente drivers privativos de GPU, codecs multimedia ofirmware en la instalación o repositorios no libres
	-Ciclo de lanzamiento (release cycle):Versiones de soporte extendido (LTS), lanzamientos fijos cada 6/12 meses, o modelo de actualización continua (rolling release).
	Herramientas de configuración y administración propias: Cada familia o distro suma utilidades específicas para red, usuarios o despliegue (ej. YaST en openSUSE).
	
c.​ ¿Qué es Debian? Acceda al sitio https://www.debian.org/ e indique cuáles son
los objetivos del proyecto y una breve cronología del mismo.
	Es una de las distribuciones madre más importantes y longevas de GNU/Linux, compuesta enteramente por software libre y mantenida por una comunidad global de voluntarios. Sirve de base para muchas otras distros (como Ubuntu) .
	**Objetivos del proyecto:**
	- Producir una distribución de sistema operativo **compuesta enteramente de software libre** 
	- Mantener altos estándares de calidad mediante políticas y procedimientos abiertos de empaquetamiento y dependencias estrictas (_micro-empaquetado_ para consistencia en actualizaciones) 
	- Operar de forma abierta, democrática y comunitaria (con Contrato Social, Guías de Software Libre y Constitución propia), sin fines comerciales directos.
	Breve cronologia:
	- **16 de agosto de 1993:** Ian Murdock funda oficialmente el proyecto Debian (el nombre surge de combinar _Debra_, su esposa, y _Ian_) .
    - **1993–1994:** Lanzamiento de las primeras versiones preliminares (0.01 a 0.90) y la versión 0.91 con sistema de paquetes primitivo.
	- **1994–1995:** Patrocinado por el proyecto GNU de la FSF durante un año.
	- **Fines de los 90:** Ian Murdock deja el liderazgo y asume Bruce Perens; se formaliza el Contrato Social y las Directrices de Software Libre de Debian (DFSG), consolidando el empaquetamiento avanzado (`dpkg`/`apt`).
	- **2000s–Actualidad:** Evoliona en múltiples arquitecturas de hardware, convirtiéndose en el pilar de estabilidad para servidores y base de innumerables distribuciones de escritorio y empresariales.

## 3.​ Estructura de GNU/Linux:
a.​ Nombre cuáles son los componentes fundamentales de GNU/Linux.
	Los tres componentes fundamentales de GNU/Linux:
	-El **Kernel** (Nucleo): El corazon del sistema operativo, encargado de que el software y el hardware trabajen juntos
	-El **Shell**: El programa que lee lo escrito en la terminal y lo traduce a instrucciones para el sistema operativo
	-El **FileSystem**:  La forma en que dentro del SO se organizan y administran los archivos

b.​ Mencione y explique la estructura básica del Sistema Operativo GNU/Linux.
	*Nucleo* (Kernel/ Modo Kernel): Es el corazon del sistema, ejecutandose en espacio privilegiado con acceso irrestricto al hardware. Gestiona los procesos, la memoria virtual hibrida (RAM + SWAP), las interrupciones y el subsistema de E/S. Es un nucleo monolitico hibrido: permite cargar y descargar modulos en caliente y admite preempcion(preemptive: capacidad del sistema operativo por la cual un proceso que se encuentra en ejecucion es expulsado de la CPU antes de que finalice por su cuenta) de controladores
	*Capas de abstraccion/ Interfaces de System Calls*: Permiten la transicion y comunicacion segura entre el espacio del usuario y el modo kernel (cambio de modo ante llamadas al sistema o interrupciones)
	*Interprete de comandos / Shell (CLI)*: Programas en espacio de usuario (`bash`, `sh`,`ksh`) que leen lo que escribis en la terminal y lo traducen a invocaciones o flujos que entiende el sistema. No forman parte del kernel basico
	*Sistema de archivos (FileSystem) / Jerarquia FHS*: Organiza y administra los archivos bajo un arbol unificado de directorios (`/bin`,`/etc`,`/home`,`/dev`, etc), aplicando la filosofia de que "Todo es un archivo"
	*Utilidades y aplicaciones de usuario (Modo Usuario)*: Bibliotecas, compiladores (`gcc`), editores(`vi`,`emacs`), herramientas de red y entornos graficos (`GNOME`,`KDE`) que corren en espacio de usuario sin privilegios directos de hardware

## 4.​ Kernel:
a.​ ¿Cuáles son sus funciones principales?
	*Administracion de memoria:* Reserva de espacio de direcciones para procesos, swapping, gestion de paginas y segmentos
	*Administracion de la CPU(Procesador):* Multiplexacion de la carga de trabajo, garantia de fairness (imparcialidad), prevencion/manejo de bloqueos y administracion de prioridades
	*Administracion de dispositivos / Gestion de E/S:* Reserva canales de E/S, gestion de buferes y manejo de dispositivos asignados a los procesos
	*Administracion de procesos:* Creacion, terminacion, planificacion, intercambio, sincronizacion y soporte para la comunicacion de procesos
	*Funciones de soporte*: Gestion de interrupciones, auditoria y monitoreo
b.​ ¿Es posible tener más de un Kernel de GNU/Linux instalado en la misma
máquina?(ayuda /boot)
	Si, si es posible tener mas de un kernel instalado de manera simultanea en una misma maquina. De hecho, es una practica habitual al actualizar el nucleo para conservar una version anterior funcional por seguridad o compatibilidad. El gestor de arranque (como GRUB) permite elegir con cual de ellos se desea iniciar (bootear) en el arranque
c. ¿En qué directorio se encuentra ubicado?
	Los archivos binarios o imágenes de los núcleos instalados se ubican en el directorio **`/boot`****

## 5.​ Intérprete de comandos (Shell):
a.​ ¿Qué es y cuáles son sus funciones?
	Es un programa que actua como interfaz de comunicacion entre el usuario y el SO, esperando comandos de texto por teclado en una consola/terminal. Sus funciones principales: Interpretar las ordenes del usuario, traducirlas a instrucciones ejecutables por el SO, coordinar la ejecucion de programas, manejar redirecciones y pipes y ofrecer facilidades de asistencia interactiva (historial y autocompletado)

b.​ Investigue y mencione al menos 3 intérpretes de comandos que existen para
GNU/Linux y compárelos entre ellos.
	`/bin/sh` (Bourne Shell): Estandar historico muy basico y liviano, garantizado para funcionar en cualquier plataforma
	`/bin/bash` (Bourne Again Shell): El mas popular y avanzado en GNU/Linux (licencia GNU) incorpora historial con cursores y autocompletado con arriba/abajo o TAB
	`/bin/zsh` : Diseñado para maxima interaccion, mezcla virtudes de `bash` y `ksh` con agregados originales propios

c.​ ¿Dónde se ubican (path) los comandos propios y externos al Shell?
	*Comandos propios (internos):* No estan en un archivo ejecutable fisico de disco, sino hardcodeados/resueltos directamente por la logica interna del shell (ej: `cd`,`exit`,`export`)
	*Comandos externos:* Se ubican en rutas como `/bin`, `/usr/bin`, `usr/local/bin` o cualquier directorio listado en la variable `PATH` (`echo $PATH`)

d.​ ¿Por qué considera que el Shell no es parte del Kernel de GNU/Linux?
	El shell no forma parte del nucleo basico del sistema operativo; opera en espacio de usuario y simplemente "dialoga" con el kernel, es levantado en tiempo de ejecucion por un proceso de autenticacion llamado "login"
 
e.​ ¿Es posible definir uno distinto para cada usuario?
	Si, si es posible asignar una shell diferente por usuario, la shell predeterminada de cada cuenta de usuario se registra y consulta directamente en el archivo de configuracion de usuarios `etc/passwd` permitiendo que cada usuario personalice su interfaz

## 6.​ El sistema de Archivos (File System) en Linux:
a.​ ¿Qué es?
	Es la forma en que un sistema de computo organiza y administra los archivos. Comprende metodos de acceso, manejo y proteccion de ficheros, gestion de memoria secundaria y mecanismos de integridad

b.​ ¿Cuál es la estructura básica de los File System en GNU/Linux? Mencione los
directorios más importantes e indique qué tipo de información se encuentra en
ellos. ¿A qué hace referencia la sigla FHS?
	FHS (FileSystem Hierarchy Standard) Estandar de 1994 (ampliado en 1995) para unificar la organizacion de directorios en GNU/Linux y Unix, donde todo cuelga de la raiz `/`
	Directorios principales:
		`/bin`: Binarios/ejecutables esenciales (`cp`, `ls`,`mv`)
		`/dev`: Controladores de dispositivo (device drivers) para hardware
		`/etc`: Archivos de configuracion del sistema (`/etc/passwd`)
		`/sbin`: Programas esenciales para el administrador
		`/home`: Directorios personales de los usuarios
		`/lib`: Imagenes de librerias compartidas
		`/proc`: Sistema de ficheros virtual en memoria (procesos activos)
		`/root`: Directorio home de root
		`/tmp`: Archivos temporales
		`/usr`: Programas, utilidades y codigo fuente del nucleo (`/usr/src/linux`)
		`/var`: Datos de tamaño variable o creyente (`/var/log`,`/var/spool`)

c.​ Mencione sistemas de archivos soportados por GNU/Linux.
	Familias nativas/extensibles de Linux: `ext2`,`ext3`, `ext4`, `ReiserFS`,`XSF` y `Btrfs`
	Soporte de interoperabilidad con otros SO `FAT` y `NTFS` (Windows)

## 7.​ Particiones:
a.​ Definición. Tipos de particiones. Ventajas y Desventajas.
	Una particion es una division logica del disco fisico, permite fragmentar el espacio del disco en secciones independientes para administrar sistemas de archivos o sistemas operativos distintos
	Tipos de particiones:
		*Primaria*: Division cruda del disco. Maximo **4 por disco**. La informacion de su rango se guarda en el MBR. Solo las primarias se pueden marcar como activas/booteables
		*Extendida*: Diseñada para superar el limite de 4 primarias. Solo puede existir **una por disco**. No almacena un sistema de archivos directamente; actua como contenedor logico
		*Logica*: Ocupa la totalidad o parte de la particion extendida. Se conectan como una lista enlazada y sobre ellas si se define un tipo de FileSystem [^1]
	Ventajas:
		Aislar diferentes sistemas operativos en una misma maquina (multi-boot)
		Separar datos de usuario de las aplicaciones y del SO
		Proteger componentes criticos (ej. ubicar el Kernel en una particion de solo lectura o no montada)
		Facilitar tareas de backup, mantenimiento o restauracion (restore partition)
	Desventajas:
	Particionar demasiado un disco puede tener desventajas
		Desperdicio/fragmentacion de espacio libre: Si una particion se llena y otra adyacente sobra espacio, no se aprovechan de forma elastica sin reestructurar o usar LVM
		Mayor complejidad administrativa y riesgo operativo al redimensionar
		Limites estructurales restrictivos en esquemas viejos (MBR)

b.​ ¿Cómo se identifican las particiones en GNU/Linux? (Considere discos IDE, SCSI
y SATA).
	En GNU/Linux se identifican bajo el directorio `/dev` con la convencion `/dv/[tipo]X[numero]`
	Discos IDE: Prefiriente `hd`. Ejemplos basados en buses:
		`/dev/hda`: master en 1er bus IDE
		`/dev/hdb`: slave en 1er bus IDE
		`/dev/hdc`: master en 2do bus IDE
		`/dev/hdd`: slave en 2do bus IDE
	Discos SCSI: Se basa en LUN, con denominación basada en la identificación de los buses (`/dev/sda`, `/dev/sdb`, `/dev/sdc`, `/dev/sdd`, ...) 
	Discos SATA: Denominación basada en la identificación de los buses, al igual que SCSI (`/dev/sda`, `/dev/sdb`, ...)
	Numeracion de particiones:
		del 1 al 4: Particiones primarias (Solo estas se pueden marcar como activas/booteables)
		Desde el 5 en adelante: Particiones logicas dentro de la extendida 

Evolución y nomenclatura en udev:
- Desde _Debian/Squeeze_ todos los dispositivos llamados `hdX` pasaron a denominarse `sdX` 

- Se utiliza `udev` (`.rules`) como gestor de dispositivos, soportando _Persistent Device Naming_, sin basarse en _Major_ y _Minor Number_, motivado por no poder garantizar que tras distintos arranques los dispositivos se sigan llamando igual 

- Mecanismos de nomenclado persistente:
    - Nombres persistentes por **UUID** (_Universal Unique Identifier_) (ej. `$ ls -l /dev/disk/by-uuid/` vinculando UUID con `sda1`, `sda7`) 
    - Utilizando **labels** (ej. `$ ls -l /dev/disk/by-label` vinculando data/data2 con `sdb2`/`sda2`)

c.​ ¿Cuántas particiones son necesarias como mínimo para instalar GNU/Linux?
Nómbrelas indicando tipo de partición, identificación, tipo de File System y
punto de montaje.
Cantidad mínima: Como mínimo se necesita **1 partición** (para el raíz `/`)  _(Se recomienda crear al menos 2: `/` y `SWAP`)_

| Elemento/Proposito    | Tipo de Particion   | Indentificacion | Tipo de File System | Punto de Montaje        |
| --------------------- | ------------------- | --------------- | ------------------- | ----------------------- |
| Minimo estricto       | Primaria (o logica) | `/dev/sda1`     | ext4 (o ext3,xfs)   | /                       |
| Recomendado (Clasico) | Primaria/Logica     | `/dev/sda1`     | ext4                | /                       |
| Recomendado (Clásico) | Primaria/Logica     | `/dev/sda2`     | linux-swap          | n/a area de intercambio |
| Opcional              | Primaria            | `/dev/hda2`     | ext3/ext4           | /boot                   |
_(Nota de la filmina: Las particiones se formatean con un tipo de filesystem destino como `fat, ntfs, ext, etc.`, usando específicamente `ext` para la raíz del sistema GNU/Linux)_


d.​ Dar ejemplos de diversos casos de particionamiento dependiendo del tipo de
tarea que se deba realizar en su sistema operativo.
Escenario de ejemplo de instalación (Multi-S.O. / DOS + Linux):
	- `/dev/hda1`: DOS con Windows (2 GB) 
	- `/dev/hda2`: `/boot` (~60 MB) 
	- `/dev/hda3`: `/` (~6 GB)
	- `/dev/hda4`: área de intercambio (`SWAP`)
Casos segun objetivo/ buenas practicas de administracion:
	- Aislamiento de sistemas operativos: Cada SO se instala en una particion separada
	- Proteccion del Kernel: Ubicar el Kernel en una particion de solo lectura, o en una que ni si quiera se monta
	- Recuperacion del sistema: Disponer de una particion de restore de todo el sistema
	- Organizacion de datos: Separar los datos del usuario de las aplicaciones y/o el sistema operativo
Escenarios para generar espacio (si se necesita espacio libre sin particionar)
	Usar espacio libre no particionado
	Usar particion no usada
	Usar espacio libre de una particion activa (aplicando cambio destructivo o no destructivo)


e.​ ¿Es posible visualizar particiones del tipo FAT y NTFS (que son de Windows) en
GNU/Linux?
	Si, si es posible, las particiones se pueden formatear con tipos de filesystem como fat,ntfs,ext,etc. GNU/Linux tiene soporte para leer sistemas de archivos nativos de Windows como FAT y NTFS

f.​ ¿Qué tipo de software para particionar existe? Menciónelos y compare.
	Existen dos tipos:
	Software Destructivo: Permiten crear y eliminar particiones, por ejemplo fdisk (una utilidad que formaba parte de una variedad de SO y luego fue reemplazada por diskpart)
	Software No Destructivo: Permiten crear, eliminar y modificar/redimensionar particiones (nota: algunas herramientas como fips permiten crear y eliminar, mientras que otras desde floppy/gparted premiten redimensionar) Generalmente permiten hacerlo desde la interfaz de instalacion

[^1]: Nota: En esquemas GPT modernos se pueden crear hasta 128 particiones directas sin este tope primaria/extendida

## 8.​ Arranque (bootstrap) de un Sistema Operativo:
a.​ ¿Qué es el BIOS? ¿Qué tarea realiza?
	El BIOS: En arquitecturas x86 es un codigo grabado en un chip (ROM,NVRAM) que en cierto sentido forma parte del bootloader.
	Tareas que realiza:
		Se empieza a ejecutar su codigo de ejecucion encadenada
		Ejecuta el POST
		Es responsable de iniciar la carga del SO atraves del MBC (Master Boot Code)
		Carga el programa de booteo/ lee el sector de arranque (MBR)
		Su ultima accion es leer el MBC y llevarlo a memoria

b.​ ¿Qué es UEFI? ¿Cuál es su función?
	UEFI : Unified Extensible Firmware Interface, propiedad de UEFI Forum (Alianza de compañias para modernizar el proceso de arranque). Toma como base la especificacion EFI, la cual es propiedad de Intel
	-Funciones y aportes principales:
		- Estandariza la comunicación entre el S.O. y el firmware 
	    -Gestiona el arranque (_BootManager_): Carga aplicaciones y drivers (ej. GRUB) directo desde un _UEFI filesystem_ (FAT32), eliminando el arranque en varias etapas 
		- Expone servicios y hardware: Brinda información de hardware, configuración y punteros a rutinas del firmware para los bootloaders 
		- Usa GPT: Reemplaza limitaciones de cantidad de particiones del MBR 
		- Seguridad y utilidades: Aporta interfaz gráfica, autenticación de red, criptografía y Secure Boot (validación de integridad de imágenes/drivers mediante claves asimétricas) 

c.​ ¿Qué es el MBR? ¿Qué es el MBC?
	MBR (Master Boot Record):
	Es un sector de 512 bytes (tamaño estandar de sector) ubicado al inicio del disco, existe en todos los discos porque contiene la tabla de particiones de cada uno
	**Estructura (512B totales):**
	- Primeros 446 bytes $\rightarrow$ **MBC**.
	- 64 bytes $\rightarrow$ Tabla de particiones (a partir del byte 446) 
	- 2 bytes finales $\rightarrow$ Libres o para firmar el MBR 
	MBC (Master Boot Code):
		Son los primeros 446 bytes del MBR, es un pequeño codigo que permite arrancar el SO, la ultima accion del BIOS es leer el MBC, llevarlo a memoria y ejecutarlo, segun el escenario: si hay un sistema instalado, usa un bootloader de MBC tipico; si no, usa uno diferente(multietapa)

d.​ ¿A qué hacen referencia las siglas GPT? ¿Qué sustituye? Indique cuál es su formato
	GPT: hace referencia a GUID Partition Table (Tabla de particiones GUID)
	Se puede ver como una sustitucion del MBR, creada para solucionar limitaciones de este ultimo (como la cantidad de particiones) (nota: se mantiene un MBR "heredado" para conservar compatibilidad con el esquema BIOS)
	FORMATO:
	-Utiliza un direccionamiento logico (LBA - logical block addressing) en lugar del esquema tradicionar cylinder-header-sector
	-LBA 0: Almacena el MBR "heredado"
	-LBA 1: Contiene la cabecera GPT primaria (Primary GPT Header)
	-Bloques sucesivos: Almacenan la tabla de particiones en si (entradas)
	-Redundancia: La cabecera GPT y la tabla de particiones estan escritas tanto al principio como al final del disco

e.​ ¿Cuál es la funcionalidad de un “Gestor de Arranque”? ¿Qué tipos existen? ¿Dónde se instalan? Cite gestores de arranque conocidos.
	Permitir cargar e iniciar el SO (o un entorno previo), encargandose especificamente de cargar una imagen de Kernel desde alguna particion para su ejecucion.
	Tipos: Se suelen utilizar cargadores multietapas (donde varios programas pequeños se van invocando de forma encadenada) o bien el enfoque moderno donde el bootloader es una aplicacion UEFI
	En esquemas tradicionales BIOS se instalan en el MBR (pudiendo utilizar MBR gap en los sectores adyacentes) o en el sector de arranque de la particion raiz/activa (VBR-Volume Boot Record)
	En esquemas UEFI se instalan como una aplicacion UEFI que reside dentro del UEFI filesystem (formato FAT32)
	Gestores de arranque conocidos: GRUB,LILO,NTLDR,GAG,YaST,etc.

f. ¿Cuáles son los pasos que se suceden desde que se prende una computadora hasta que el Sistema Operativo es cargado (proceso de bootstrap)? 
	El proceso de inicio y carga del S.O. se denomina bootstrap y se concibe como una serie de programas de ejecución encadenada 
-Variación por arquitectura: En x86 el firmware es el BIOS (vía MBC) o UEFI; en mainframes es Power-on Reset + IPL; en SPARC es OBP (OpenBoot PROM)
- Macro-secuencia general:
    1. **Autodiagnóstico y Firmware**: Ejecución de POST y lectura del sector de arranque por parte del BIOS/UEFI.

    2. **Carga del gestor de arranque**: Ejecución del MBC/bootloader 

    3. **Carga del núcleo**: El bootloader lee la imagen del Kernel y los drivers iniciales (_initrd_/_initramfs_).

    4. **Transferencia de control**: El Kernel prueba dispositivos, monta el root filesystem definitivo y cede el control al proceso inicial de espacio de usuario (`init`, PID 1).


g. Analice el proceso de arranque en GNU/Linux y describa sus principales pasos.
El proceso de arranque (bootstrap) se concibe arquitectonicamente como una serie de pequeños programas de ejecucion encadenada, Las etapas principales comprenden:
	-Fase de Firmware y BIOS
		Se empieza a ejecutar el codigo del BIOS
		El BIOS ejecuta el POST
		El BIOS lee el sector de arranque (MBR)
	-Fase del Gestor de Arranque (Bootloader):
		Se carga el gestor de arranque desde el MBC
		El bootloader tiene la finalidad de cargar una imagen de Kernel desde una particion para su ejecucion. En GRUB Legacy, esto abarca la fase 1 (MBR), fase 1.5 (MBR gap) y fase 2 (interfaz/carga); En GRUB 2 la fase 1.5 desaparece y se configura via `/boot/grub/grub.cfg`
	-Fase de Carga del Nucleo y initrd:
		El bootloader carga el kernel y el initrd
		El Kernel prueba y hace disponibles los dispositivos
		Se monta el initrd como sistema de archivos raiz y se inicializan componentes escenciales como el scheduler
	-Fase del Proceso init (PID 1):
		El kernel ejecuta el proceso `init` (con PID 1, sin padre y padre de todos los procesos) y se desmonta el initrd
		`init` se encarga de montar los filesystems, hacer disponibles los dispositivos y cargar los subprocesos necesarios para el SO
	-Fase de Niveles/Servicios (Runleves/ Systemd):
		En esquemas SysV init. se lee la configuracion en `/etc/inittab`
		Se ejecutan los scripts apuntados por el runlevel 1 (modo monousuario) y su finalizacion indica la transicion al runlevel por defecto
		Se ejecutan los scripts del runlevel por defecto (organizados mediante enlaces simbolicos en `/etc/rcX.d` con prefijo S/K, ordenados por prioridad y resolviendo dependencias con `insserv`  )
		El sistema queda listo para ser usado/ obtencion del login

El arranque en GNU/Linux desglosa técnicamente los macro-pasos anteriores en capas de S.O.:

1. **Fase de Firmware**: POST y lectura del MBR/sector de arranque (o UEFI _BootManager_ desde partición FAT32).
    
2. **Fase del Bootloader**: Carga desde el MBC/gap. Distinción: GRUB Legacy (fases 1, 1.5, 2) vs GRUB 2 (`/boot/grub/grub.cfg`).
    
3. **Fase de Núcleo y Ramdisk**: Carga del Kernel + `initrd`, testeo de hardware y montaje transitorio del root filesystem para inicializar componentes críticos (_scheduler_).
    
4. **Fase PID 1 (`init`)**: Ejecución de `/sbin/init` (PID 1, sin padre), desmontaje del `initrd` y montaje de filesystems definitivos.
    
5. **Fase de Servicios/Niveles**:
    
    - _SysV init_: lectura de `/etc/inittab`, ejecución de scripts de _runlevel 1_ (monousuario) y transición a _runlevel por defecto_ mediante links en `/etc/rcX.d` (prefijo S/K ordenados con `insserv`).
        
    - _Systemd_: transición moderna a _targets_ administrados por `systemctl` hasta la obtención del _prompt_ de login
	

h. ¿Cuáles son los pasos que se suceden en el proceso de parada (shutdown) de GNU/Linux? 
Se invoca el comando shutdown (poweroff/halt/reboot), con privilegios de super usuario
init o systemd envia una señal (SIGTERM y a los que no responden SIGKILL) a todos los procesos para que terminen ordenadamente
Se detienen los servicios en orden inverso al que fueron iniciados ( SysV ejecutando los scripts K de `/etc/rcN.d/` en systemd, deteniendo las units siguiendo el grafo de dependencias)
Se desmontan los sistemas de archivos y se hace sync para volcar a disco cualquier dato pendiente en el buffer/cache
El kernel corta la alimentacion (o reinicia segun el caso) a traves de una llamada al firmware (ACPI en la mayoria de las PCs modernas)


i. ¿Es posible tener en una PC GNU/Linux y otro Sistema Operativo instalado? Justifique
Sí, es posible, se denomina dual boot.
Esta coexistencia la podemos fundamentar por lo siguiente:
Instalacion particionada (multiboot/dualboot): Se divide el disco fisico en particiones independientes por sistema operativo. Por ejemplo se asigna una particion primaria para DOS/Windows (ej `/dev/hda1`) y particiones dedicadas para GNU/Linux (`/boot`, `/` y el area de intercambio `swap` )
Virtualizacion o emulacion : Capa logica que permite ejecutar varios SO de forma concurrente compartiendo los recursos de hardware del equipo (tecnologia aplicada desde los IB< System/360)

## 9. Archivos y editores: 
a. ¿Cómo se identifican los archivos en GNU/Linux? 
	- A nivel de usuairo/ruta: Se identifican por su path (ruta completa en el arbol jerarquico unificado bajo `/`) y su nombre
	- Extensiones: La extension ( `.txt`, `.exe`,etc ) no es requerida ni interpretada por el kernel para definir la naturaleza del archivo; es una mera convencion visual para el usuario (De hecho, permite crear un ejecutable/archivo plano como prueba.exe sin inconvenientes)
	- A nivel interno del Filesystem: Cada archivo esta asociado de forma univoca a un numero de inodo (index node), que contiene los metadatos y punteros a los bloques de datos fisicos en disco. El nombre y path del archivo son simplemente entradas en un directorio que apuntan a ese inodo
	- Identificacion real del contenido: El comando `file` inspecciona los primeros bytes (magic number) para determinar la verdadera naturaleza del archivo mas alla de su nombre
	- Propiedades sistemicas: Los nombres son casesensitive (sensibles a las mayusculas y minusculas) y la jerarquia utiliza la barra `/` como separador
	
	
	
b. Investigue el funcionamiento de los editores vim, nano y mcedit, y los comandos cat, more y less.
	_vim, nano y mcedit_ son editores de texto en consola
	_vim_ : Editor modal potente (presente en la mayoria de las distros). Opera mediante 3 modos principales:
		1. Modo insert(`i`) para escribir
		2. Modo visual (`v`) para seleccion
		3. Modo de Ordenes/Normal(`esc`) para control (`w` para guardar, `q`/`q!` para salir, `dd` para cortar, `y`/`p` para copiar/pegar, `u` para deshacer, `/frase` para buscar)
	_nano_: Alternativa no modal y mas sencilla/intuitiva. Se edita directo y muestra los atajos de control abajo (`Ctrl+O` para guardar, `Ctrl+X` salir )
	_mcedit_: Editor de texto integrado en modo caracter asociado al gestor de archivos Midnight Commander (`mc`), operando de forma no modal con soporte de menus y atajos tipo panel (ej. `F2` guardar, `F10` salir)
	_cat, more y less_ son comandos de visualizacion rapida:
		_cat/cat -n_: Vuelca todo el contenido secuencialmente a la salida estandar (`stdout`). Con `-n` numera las lineas. Ideal para concatenar archivos cortos
		_more_: Muestra el contenido de forma paginada (avanzando pantalla a pantalla hacia adelante)
		_less_: Paginador intermedio/superior que permite desplazamiento bidireccional (arriba/abajo), busqueda y carga eficiente por bloques sin levantar el archivo entero de golpe a memoria

c. Cree un archivo llamado “prueba.exe” en su directorio personal usando el vim. El mismo debe contener su número de alumno y su nombre. 
TODO

d. Investigue el funcionamiento del comando file. Pruébelo con diferentes archivos. ¿Qué diferencia nota? 
TODO

e. Investigue la funcionalidad y parámetros de los siguientes comandos relacionados con el uso de archivos: i. cd ii. mkdir iii. rmdir iv. ln v. tail vi. locate vii. ls viii. pwd ix. cp x. mv xi. find

1. cd : Permite cambiar el directorio de trabajo actual
	Uso basico: `cd directorio`(va hacia un directorio inferior) `cd..` (vuelve al directorio anterior/padre)
2. mkdir : Crea un nuevo directorio
	Uso basico: `mkdir nom_directorio` crea un directorio con nombre `nom_directorio`
	Parametro util `-p` crea la ruta completa de directorios padres si no existen
	
3. rmdir : Elimina un directorio vacio
	Uso basico: `rmdir nom_directorio`
	
4. ln: Crea enlaces entre arrchivos (duros o simbolicos)
	Parametros claves: sin opciones crea un hard link (enlace fisico al inodo); `-s` crea un symbolic linl (enlace simbolico/acceso directo a una ruta)
	
5. tail : Muestra las ultimas lineas de un archivo
	Uso basico: `tail archivo`
	Parametros clave: `-n K` (muestra las ultimas K lineas), `-f` (follow actualiza la salida en tiempo real a medida que el archivo crece. ideal para logs)
	
6. locate: Localiza archivos de forma rapida consultando una base de datos indexada del sistema ( `updatedb` ), sin buscar en disco en tiempo real
	Parametros clave: `-i` (ignorar mayusculas/minusculas), `-r` (permite usar expresiones regulares)
	
7. ls: Lista el contenido de un directorio
	Parametros: Sin opciones lista ficheros; `-l` muestra propiedades y atributos detallados; `-la` incluye archivos ocultos del sistema; combinable con pipes como `ls -la | more`
	
8. pwd: Visualiza (Print Working Directory) la ruta completa del directorio de trabajo actual

9. cp: Realiza copias de ficheros o directorios
	Parametros: `-dpR` (Copia recursiva de directorios preservando enlaces y atributos)
	
10. mv: Mueve y/o renombra ficheros o directorios (`mv origen destino`)

11. find: Busca ficheros recorriendo el arbol de directorios en tiempo real
	Uso/Parametro: `find directorio -name unNombre`
	
## 10. Indique qué comando es necesario utilizar para realizar cada una de las siguientes acciones. Investigue su funcionamiento y parámetros más importantes: 
a. Cree la carpeta ISOCSO
	Comando: `mkdir ISOCSO`
	Función/Parámetro: `mkdir nom_directorio` crea un directorio vacio, parametro util `-p` crea los directorios padres si no existen
b. Acceda a la carpeta 
	Comando: `cd ISOCSO`
	Función/Parámetro:`cd nombre_directorio` cambia el directorio de trabajo actual
c. Cree dos archivos con los nombres isocso.txt e isocso.csv 
	Comando: `touch isocso.txt isocso.csv`
	Función/Parámetro:`touch [-am][-t] fichero` crea los archivos vacios o actualiza sus marcas temporales de acceso/modificacion
d. Liste el contenido del directorio actual 
	Comando: `ls -la` o `ls`
	Función/Parámetro: `-l` muestra propiedades y atributos detallados, `-a` incluye los ficheros ocultos del sistema
e. Visualizar la ruta donde estoy situado
	Comando: `pwd`
	Función/Parámetro: Imprime en pantalla la ruta absoluta del directorio actual de trabajo
f. Busque todos los archivos en los que su nombre contiene la cadena “iso*” 
	Comando: `find . -name "iso*"`
	Función/Parámetro: `find directorio -name unNombre` recorre el arbol de directorios buscando coincidencias con el patron
g. Informar la cantidad de espacio libre en disco 
	Comando: `df` (comunmente usado con `-h` para lectura humana en GB/MB )
	Función/Parámetro: Muestra informacion general sobre particiones montadas, espacio ocupado y disponible
h. Verifique los usuarios conectados al sistema 
	Comando: `who` o `users`
	Función/Parámetro: Muestra informacion/listado de los usuarios con sesion activa en el sistema
i. Editar a el archivo isocso.txt e ingresar Nombre y Apellido
	Comando: `nano isocso.txt` (alternativas validas `vin isocso.txt` o `mcedit isocso.txt` )
	Función/Parámetro: Abre el editor de texto en modo consola para interactuar con el contenido del fichero
j. Mostrar en pantalla las últimas líneas de un archivo.
	Comando: `tail -n N archivo` (por defecto muestra 10 lineas si se omite el `-n N`)
	Función/Parámetro: Vuelca las ultimas lineas de un archivo hacia la salida estandar

## 11. Investigue el objetivo, parámetros y ubicación (directorio) de los siguientes comandos: 
➔ man 
	Ubicacion: `/usr/bin/man`
	Objetivo: Visualizar la documentacion o paginas de manual del sistema para comandos, llamadas al sistema (system calls ej. `man 2 write` ) funciones y archivos de configuracion
	Parametros principales: `<seccion> <comando>` (ej. `man 2 write` ) `-k <palabra_clave>` (busca coincidencias en las descripciones)
➔ shutdown 
	Ubicacion: `/sbin/shutdown`
	Objetivo: Apagar, detener o reiniciar el sistema de manera segura y ordenada, advirtiendo a los usuarios conectaods
	Parametros principales: `-h` halt/apagar, `-r` reboot/reiniciar, `now` o `<tiempo>` (ej. `+5` minutos) `-t<segundos>` (tiempo de gracia). `shutdown -t1 -h now`
➔ reboot 
	Ubicacion: `/sbin/reboot`
	Objetivo: Reiniciar el sistema operativo de forma inmediata (por debajo suele invocar o apuntar a la gestion del sistema de init/systemd)
	Parametros principales: `-f` para forzar el reinicio sin invocar shutdown. `-p` para apagar el equipo si es posible tras reiniciar``
➔ halt 
	Ubicacion: `/sbin/halt`
	Objetivo: Deneter la CPU del sistema (detiene la ejecucion del nucleo/hardware en estado de parada)
	Parametros principales: `-f` forzar parada, `-p` power-off corta la alimentacion electrica tras la detencion
➔ uname 
	Ubicacion: `/bin/uname`
	Objetivo: Mostrar informacion detallada acerca del sistema operativo y el nucleo (kernel)
	Parametros principales: `-a` toda la informacion del sistema, `-r` version de release del kernel, `-s` nombre del kernel, `-m` arquitectura del procesador/maquina. ej. `uname -a`
➔ dmesg 
	Ubicacion: `/bin/dmesg` o `/usr/bin/dmesg`
	Objetivo: Imprimir o controlar el bufer de mensajes del kernel de Linux (diagnostico de hardware y arranque)
	Parametros principales: `-T` marcas de tiempo legibles por humanos, `-c` limpiar el bufer tras leerlo, `-l <nivel>` filtrar por nivel de severidad/prioridad
➔ lspci
	Ubicacion: `/usr/bin/lspci`
	Objetivo: Listar todos los buses PCI y los dispositivos conectados a ellos (tarjetas de red,grafica.chipset)
	Parametros principales: `-v` / `-vv` salida detallada/verbose, `-k` muestra el driver del kernel asociado a cada dispositivo, `-nn` muestra identificadores numericos de fabricante/dispositivo 
➔ at 
	Ubicacion: `/usr/bin/at`
	Objetivo: Programar la ejecucion de un comando o script en un momento especifico en el futuro
	Parametros principales: `<hora>` (ej. `at now + 1 hour`, `at 14:30`), `-l` lista trabajos pendientes en la cola, `-r <id>` eliminar un trabajo programado
➔ head 
	Ubicacion: `/usr/bin/head`
	Objetivo: Mostrar las primeras lineas de un archivo de texto hacia la salida estandar
	Parametros principales: `-n K` muestra las primeras K lineas, por defecto 10, `-c K` muestra los primeros K bytes
➔ tail
	Ubicacion: `/usr/bin/tail`
	Objetivo: Mostrar las ultimas lineas de un archivo de texto hacia la salida estandar
	Parametros principales: `-n K` muestra las ultimas K lineas por defecto 10, `-f` follow actualiza la vista en tiempo real a medida que el archivo crece, estandar para seguimiento de logs