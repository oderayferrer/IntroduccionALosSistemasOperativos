###  ¿Qué es un [[sistema operativo]]?
 es un **software** que actúa como intermediario entre el usuario de una computadora y su hardware.
 Es software por lo que necesita un procesador y una memoria para ejecutarse.
#### Características:
-  Es software por lo que necesita un procesador y una memoria para ejecutarse.
- Gestiona el hardware
- Controla la ejecución de procesos
- Interfaz entre aplicaciones y hw
- Actúa como intermediario entre un usuario de una computadora y el hw de la misma.

#### Dos perspectivas:
- Desde el usuario (de arriba hacia abajo)
	- Abstracción con respecto a la arquitectura 
		 [[Arquitectura]]: conjunto de instrucciones, organización de memoria, E/S, estructura de bus) 
	- El SO “oculta” el HW y presenta a los programas abstracciones más simples de manejar. 
	- Los programas de aplicación son los “clientes” del SO. 
	- Comparación: uso de escritorio y uso de comandos de texto 
	- Comodidad, “amigabilidad” (friendliness)
	
- Desde el sistema(de abajo hacia arriba)
	- Administra los recursos de HW de uno o más procesos 
	- Provee un conjunto de servicios a los usuarios del sistema 
	- Maneja la memoria secundaria y dispositivos de I/O (Input/Output – Entrada/Salida) 
	- Ejecución simultánea de procesos 
	- Multiplexación en tiempo (CPU) y en espacio (memoria)

#### Objetivos de los SO
- Comodidad: hacer más fácil el uso del hardware.
- Eficiencia: hacer uso más eficiente de recursos del sistema
- Evolución: permitir la introducción de nuevas funciones al sistema sin interferir con funciones anteriores.

#### Funciones principales
- Brindar abstracciones de alto nivel a los procesos del usuario
- Administrar eficientemente uso de:
	- [[CPU]]
	- [[Arquitectura/Memoria]]
	- Otros dispositivos
- Brindar asistencia para la realización de E/S por parte de los procesos.

#### Componentes del SO
- [[Kernel]]
- [[Shell]]
	- GUI (Graphical User Interface)
	- CUI (Command User Interface)
	- CLI (Command Line Interface)
- Herramientas
	Editores, compiladores, librerías, etc.
 
![[SO gráfico esfera.png]]

#### Servicios de un SO
- Administración y planificación del procesador
	- Multiplexación de la carga de trabajo 
	- Imparcialidad, “justicia” en la ejecución (Fairness) 
	- Que no haya bloqueos 
	- Manejo de Prioridades
- Administración de Memoria 
	- Administración de memoria eficientemente 
	- Memoria física vs memoria virtual. Jerarquías de memoria 
	- Protección de programas que compiten o se ejecutan concurrentemente.
- Administración del almacenamiento Sistema de archivos
	- Acceso a medios de almacenamiento externos
- Administración de dispositivos 
	- Ocultamiento de dependencias de HW
	- Administración de accesos simultáneos
- Detección de errores y respuestas 
	- Errores de HW internos y Externos 
		- Errores de Memoria/CPU 
		- Errores de Dispositivos 
	- Errores de SW 
		- Errores Aritméticos 
		- Acceso no permitido a direcciones de memoria
	- Incapacidad del SO para conceder una solicitud de una aplicación
- Interacción del Usuario (Shell) 
- Contabilidad 
	- Recoger estadísticas del uso 
	- Monitorear parámetros de rendimiento 
	- Anticipar necesidades de mejoras futuras 
	- Dar elementos si es necesario facturar tiempo de procesamiento
### Problemas que debe evitar
- Que un proceso se apropie de la [[CPU]] (Protección de CPU/[[Modos de ejecución]]).
- Que un proceso intente ejecutar instrucciones de “importantes” (Protección de E/S).
	- E/S / flags del procesador /
- Que un proceso intente acceder a una posición de memoria fuera de su espacio declarado (Protección de memoria).
	- Proteger los espacios de direcciones
##### ¿Cómo los intenta evitar?
- Gestionar uso de [[CPU]].
- Detectar intentos de ejecución de instrucciones de E/S ilegales.
- Detectar accesos ilegales a memoria.
- Proteger el [[vector de interrupciones]], así como las RAI (rutinas de atención de interrupciones).

#### [[Modos de ejecución]]
bit o flag dentro del procesador (CPU) que indica a quien pertenecen las instrucciones que se están ejecutando.
	*Las instrucciones privilegiadas deben ejecutarse en modo **supervisor o kernel .*

- **Modo supervisor**: Necesitan acceder a estructuras del kernel, o ejecutar código que no es del proceso. 
	 *Ejemplo: el kernel del SO de ejecuta en este modo*.	
- En **modo Usuario**, el proceso puede acceder sólo a su espacio de direcciones, es decir, a las direcciones "propias".
	 *Ejemplo: el resto del SO y los programas de usuario se ejecutan en este modo.*
 
#### Protección de la memoria
Delimitar el espacio de direcciones del proceso Poner limites a las direcciones que puede utilizar un proceso Por ejemplo: Uso de un registro base y un registro límite El kernel carga estos registros por medio de instrucciones privilegiadas. Esta acción sólo puede realizarse en modo Kernel
La memoria principal aloja al SO y a los procesos de usuario 
- El kernel debe proteger para que los procesos de usuario no puedan acceder donde no les corresponde 
- El kernel debe proteger el espacio de direcciones de un proceso del acceso de otros procesos.

	Acceso indebido a memoria: excepción ([[Interrupción]] por software).

![[Protección de memoria.png]]


#### Protección de la E/S
Las instrucciones de E/S se definen como privilegiadas. 
Deben ejecutarse en Modo Kernel
- Se deberían gestionar en el kernel del sistema operativo 
- Los procesos de usuario realizan E/S a través de llamadas al SO (es un servicio del SO)
	La manera de hacerlo son los [[System calls]].
#### Protección de la CPU
- Uso de interrupción por clock para evitar que un proceso se apropie de la CPU 
- Se implementa normalmente a través de un clock y un contador. 
- El kernel le da valor al contador que se decrementa con cada tick de reloj y al llegar a cero puede expulsar al proceso para ejecutar otro.