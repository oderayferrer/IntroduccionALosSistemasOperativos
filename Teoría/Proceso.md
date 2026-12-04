
[[Programa]] en ejecución. 
Para nosotros serán sinónimos: tarea, job y proceso.
Cuando empieza, se crea un [[Process Control Block (PCB)]]. Cuando termina, este se borra.
#### Características
- Es dinámico
- Tiene un *program counter*.
- Su ciclo de vida comprende desde que se solicita ejecutar hasta que termina.

El proceso es la estructura que el [[Kernel]] crea para poder ejecutar el programa.

### El modelo de Proceso
*(insertar imagen de ppt)*
- Multiprogramación de 4 procesos.
- Modelo conceptual de 4 procesos secuenciales e independientes.
- Solo un proceso se encontrará activo en cualquier instante (por CPU)

### Componentes
Proceso: entidad de abstracción.
Para poder ejecutarse incluye (como mínimo):
- Sección de código (texto).
- Sección de datos (variables globales).
- Stack(s) (datos temporales: parámetros, variables temporales y direcciones de retorno).
	Tiene generalmente 2 porque el kernel debería tener su propia pila, para que cosas del kernel no terminen sin querer en procesos del usuario.

### Atributos
- Identificación del proceso, y del proceso padre.
	 *Todo proceso nace de otro proceso que lo pidió*.
- Identificación del usuario que lo "disparó".
- Si hay una estructura de grupos, grupo que lo disparó.
- En ambientes multiusuario, desde qué terminal y quien lo ejecutó.

### Comportamiento de los procesos 
CPU-bound
✔ Mayor parte del tiempo utilizando la CPU
I/O-bound (I/O = E/S)
✔ Mayor parte del tiempo esperando por I/O
La velocidad de la CPU es mucho mas rápida
que la de los dispositivos de E/S
✔ Pensar: Necesidad de atender rápidamente procesos
I/O-bound para mantener el dispositivo ocupado y
aprovechar la CPU para procesos CPU-bound

Cuando ocurre una interrupción se cambia a modo Kernel, la ejecución va a continuar.
Llama a la rutina de gestion de interrupciones, El mismo HW cambia el stackPointer y apila (En la pila del Kernel, ya que el Kernel no puede confiar en la pila del usuario) el Program Counter y el Program Status Word (PSW)
Cuando empieza a ejecutarse el código del Kernel es muy probable que durante su ejecución necesite modificar registros (es probable que guarde algunos registros, también los apila) Antes que el Kernel se apropie (Apropiativo),.
El planificador selecciona cual proceso de la cola se ejecuta, cuando termine de ejecutarse el sts(short) se ejecuta el Dispacher(quien cambia de contexto) Context Switch, cuando termino el P1 guardo en la PCB (se resguarda). Luego carga el proceso entrante, se cargaron los valores de los registros y el contexto del entrante, comienza a ejecutarse, se regresa a modo de usuario y recién ahí arranca la ejecución del proceso 2  
Apila:
Modo usuario:
Datos (variables)
Texto (Codigo)
Stack (Modo usuario)
Modo Kernel:
Stack
Datos
codigo

- Existen 2 estrategias de guardado del estado del proceso:
	- Guardar solo la próxima instrucción a ejecutar (*PC*) y algún registro crítico (por ejemplo el registro de estado).
	- Guardar todos los registros del procesador.
- El objetivo de esta operación es el de restablecer el estado del procesador al terminar el servicio de la interrupción.

### Algoritmos Apropiativos y No Apropiativos
En los algoritmos Apropiativos (preemtive) existen situaciones que hacen que el proceso en ejecución sea expulsado de la CPU
En los algoritmos No Apropiativo (nonpreemptive) los procesos se ejecutan hasta
que el mismo (por su propia cuenta) abandone la CPU
– Termina (Syscall Exit), Se bloquea voluntariamente (SysCall wait, sleep, etc), Solicita una operación de E/S bloqueante (Syscall Read, Write, etc)
– No hay decisiones de planificación durante las interrupciones de reloj

No cualquier algoritmo aplica a cualquier modelo, por eso hay Apropiativos y No Apropiativos
Linux es apropiativo
### Categorías de los Algoritmos de Planificación
Según el ambiente es posible requerir algoritmos
de planificación diferentes, con diferentes metas:
✔ Equidad: Otorgar una parte justa de la CPU a cada
proceso
✔ Balance: Mantener ocupadas todas las partes del
sistema
Ejemplos:
✔ Procesos por lotes (batch)
✔ Procesos Interactivos
✔ Procesos en Tiempo Real


### Procesos Batch
No existen usuarios que esperen una respuesta
en una terminal.
Se pueden utilizar algoritmos no apropiativos
Metas propias de este tipo de algoritmos:
✔ Rendimiento: Maximizar el número de trabajos por
hora
✔ Tiempo de Retorno: Minimizar los tiempos entre el
comienzo y la finalización
✔ El Tiempo es espera se puede ver afectado
✔ Uso de la CPU: Mantener la CPU ocupada la mayor
cantidad de tiempo posible

## Ejemplos de Algoritmos:
✔ FCFS – First Come First Served
✔ SJF – Shortest Job First (La estimacion (que es mentira) la hace el Kernel)
(Dificil de determinar su valor)
![[Pasted image 20260904120525.png]]

### Procesos Interactivos
No solo interacción con los usuarios
✔ Un servidor, necesita de varios procesos para dar
respuesta a diferentes requerimientos
Son necesarios algoritmos apropiativos para
evitar que un proceso acapare la CPU
Metas propias de este tipo de algoritmos:
✔ Tiempo de Respuesta: Responder a peticiones con
rapidez
✔ Proporcionalidad: Cumplir con expectativas de los
usuarios
⬥ Si el usuario le pone STOP al reproductor de música, que la
música deje de ser reproducida en un tiempo
considerablemente corto.

Ejemplos de Algoritmos:
✔ Round Robin![[Pasted image 20260904120942.png]]
✔ Prioridades
✔ Colas Multinivel
![[Pasted image 20260904121004.png]]
✔ SRTF – Shortest remaining time first

### Política Versus Mecanismo
Existen situaciones en las que es necesario
que la planificación de uno o varios procesos
se comporte de manera diferente
El algoritmo de planificación debe estar
parametrizado, de manera que los
procesos/usuarios pueden indicar los
parámetros para modificar la planificación

El Kernel implementa el mecanismo
El usuario/proceso/administrador utiliza los
parámetros para determinar la Política
Ejemplo:
✔ Un algoritmo de planificación por prioridades y una
System Call que permite modificar la prioridad de un
proceso (man nice)
✔ Un proceso puede determinar las prioridades de los
procesos que el crea, según la importancia de los
mismos.

### Medium Term Scheduler (swapping)
Si es necesario, reduce el grado de multiprogramación
Saca temporalmente de memoria los procesos que sea
necesario para mantener el equilibrio del sistema.
Términos asociados: swap out (sacar de memoria), swap
in (volver a memoria).

![[Pasted image 20260904123835.png]]

### Procesos en espera y swapeados

![[Pasted image 20260904123856.png]]


### Creación de procesos
Un proceso es creado por otro proceso
Un proceso padre tiene uno o mas procesos hijos
Se forma un árbol de procesos

Actividades en la creación
- Crear la PCB
- Asignar PID (Process IDentification) único
- Asignarle memoria para regiones
	– Stack, Text y Datos
- Crear estructuras de datos asociadas
	– Fork (copiar el contexto, regiones de datos, text y stack)

### Relación entre procesos Padre e Hijo
Con respecto a la Ejecución:
- El padre puede continuar ejecutándose concurrentemente con su hijo
- El padre puede esperar a que el proceso hijo (o los procesos hijos) terminen para
continuar la ejecución.

Con respecto al Espacio de Direcciones:
- El hijo es un duplicado del proceso padre (caso Unix)
- Se crea un nuevo espacio de direcciones
copiando el del padre
- Se crea el proceso y se le carga adentro el programa (caso Windows)
- Se crea un nuevo espacio de direcciones vacío

- En UNIX: (2 System Calls)
	-system call fork() crea nuevo proceso igual al llamador
	-system call execve(), generalmente usada después del fork, carga un nuevo programa en el espacio de direcciones.

 - En Windows: (1 System Call)
	-system call CreateProcess() crea un nuevo proceso y carga el programa para ejecución.

### ¿Como funciona [[Fork]]? 

![[Pasted image 20260915084352.png]]

![[Pasted image 20260915084408.png]]

#### Ejemplo [[System calls]] fork
![[Pasted image 20260915084430.png]]

### Terminación de procesos
- Ante un (exit), se retorna el control al sistema operativo
	 -El proceso padre puede esperar recibir un código de retorno (via wait). Generalmente se lo usa cuando se requiere que el padre espere a los hijos.
- Proceso padre puede terminar la ejecución de sus hijos (kill)
	-La tarea asignada al hijo se terminó
	-Cuando el padre termina su ejecución
		-Habitualmente no se permite a los hijos continuar, pero existe la opción.
		-Terminación en cascada

#### Ejemplo pSysCall fork+wait+exit
![[Pasted image 20260915085845.png]]

#### Ejemplo SysCall fork + execv

![[Pasted image 20260915091024.png]]

cuando se ejecuta os.execv, no se imprime ninguno de los dos ni a ni b ni se ejecuta el exit
cuando aparece execv se borra todo y se arranca un programa nuevo en el mismo proceso


## Fork / Exec – Ejemplo

![[Pasted image 20260915092307.png]]
## Creación y Terminación de Procesos
Un ejemplo de una CLI (command line interface) o shell
![[Pasted image 20260915092352.png]]

El comportamiento de un proceso es individual
