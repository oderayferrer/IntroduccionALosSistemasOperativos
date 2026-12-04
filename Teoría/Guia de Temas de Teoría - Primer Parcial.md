f# Introducción

1. ¿Qué es un Sistema Operativo?
Un sistema operativo es un software que actúa como intermediario y mediador entre el usuario/aplicaciones y el hardware del equipo. Sus objetivos principales son brindar abstracciones de alto nivel a los procesos de usuario y administrar eficientemente los recursos del sistema (CPU, memoria, dispositivos E/S y almacenamiento)

2. Enumere qué componentes/aspectos del Hardware (Apoyo) son requeridos para poder cumplir los objetivos de un Sistema Operativo.
Para que el SO cumpla sus objetivos de protección y administración segura, el hardware debe proveer:
	- **_Modo Dual de Ejecucion:_**
		Componente del Hardware: PSW (Program Status Word) o palabra de estado del programa.
		Como funciona: La PSW es un registro especial de control y estado de la CPU que contiene un *bit de modo* (o mode bit)
			Bit en 0 (o modo supervisor / Kernel): La CPU esta en Modo Privilegiado y puede ejecutar cualquier instruccion
			Bit en 1 (o modo usuario): La CPU restringe las instrucciones privilegiadas
			Causa del cambio: Ante un trap o interrupción, la propia CPU cambia este bit a Modo Kernel en la PSW de forma automatica
	- **_Protección de la Memoria_**
		Componentes de Hardware: **Registro Base** (Relocation Register) y **Registro Limite** (Limit Register)
		Como funciona: 
			El Registro Base guarda la direccion fisica donde comienza el espacio de memoria del proceso
			El Registro Limite guarda el tamaño maximo permitido para ese proceso
			En cada instruccion, la unidad de hardware (**MMU**) verifica que la direccion requerida no supere el registro limite. Si lo supera, genera una excepcion de hardware(trap)
	- **_Proteccion de la CPU_**
		Componentes de Hardware: **Clock** (Reloj del sistema) y un **Contador por Hardware** 
		Como funciona: El Kernel carga un valor inicial en el contador. Con cada impulso o tick del reloj (clock), el hardware decrementa automaticamente el contador. Al llegar a cero, el temporizador genera una **Interrupcion por reloj** que obliga a la CPU a ceder el control al Kernel para replanificar
	- _**Mecanismo de Interrupciones y Control de Instrucciones**_
		Componentes de Hardware:
			**PC (Program Counter)**: Registro que contiene la direccion de la proxima instruccion a buscar
			**IR (Instruction Register)**: Registro que almacena la instrucción en ejecucion
			**Vector de Interrupciones y Controlador de Interrupciones**: Tabla y circuito que mapean las lineas de interrupcion con las RAI (Rutinas de Atencion de Interrupciones) en el Kernel
		Como funciona:
			1. Ciclo de Instrucción Normal (Fetch y Execute):
				Durante la ejecucion habitual del programa, la CPU repite continuamente un ciclo de dos pasos:
				_- Fase de busqueda_ (Fetch): El procesador consulta la direccion de memoria que esta almacenada en el PC, trae la instruccion desde la memoria RAM y la guarda en el IR. Inmediatamente, el PC se incrementa para apuntar a la direccion de la siguiente instruccion
				_- Fase de Ejecución_ (Execute): La CPU decodifica y ejecuta la instruccion que se encuentra cargada en el IR
			2. Deteccion y chequeo de la interrupcion:
				Al finalizar la fase de ejecucion de cada instruccion, el procesador pasa por una **Etapa de Interrupcion (Interrupt Stage)** 
					1. Un dispositivo externo (como un disco o teclado) o un temporizador envia una señal electrica al **Controlador de Interrupciones**
					2. La CPU comprueba si existe alguna interrupcion pendiente
						- Si **no hay** interrupciones, la CPU continua con el siguiente ciclo Fetch normal usando el valor actualizado del PC
						- Si **hay una interrupción pendiente** (y esta habilitada) la CPU suspende la secuencia normal de ejecución del programa
			3. Transición a Modo Kernel y Salvado de Estado
				Para garantizar que el programa interrumpido pueda reanudarse mas tarde sin errores:
					1. El hardware guarda automáticamente el valor actual del **PC** (la dirección de retorno) y la **PSW** en el Stack en Modo Kernel
					2. El bit de modo dentro de la PSW conmuta automáticamente de Modo Usuario a Modo Kernel (supervisor)
			4. Mapeo con el Vector de Interrupciones y Salto a la RAI
				1. El **Controlador de Interrupciones** le entrega a la CPU un numero de identificación de la interrupcion
				2. La CPU utiliza ese numero para buscar en el **Vector de Interrupciones** (una tabla protegida en memoria que asocia cada interrupción con la dirección de memoria de su manejador)
				3. Se obtiene la dirección del inicio de la **RAI** (Rutina de Atención de Interrupción) correspondiente en el kernel y se carga directamente en el PC
			5. Ejecucion de la RAI y Retorno al Programa
				1. En el siguiente ciclo, la CPU realiza el Fetch trayendo la primera instrucción de la RAI apuntada por el PC y cargándola en el IR para ejecutarla en Modo Kernel
				2. La RAI atiende el evento del dispositivo 
				3. Al finalizar, la rutina ejecuta una instrucción de retorno que restaura el valor original de la PSW y el PC desde el stack

3. Enumere componentes de un Sistema Operativo. Cite diferencias entre ellos y que apoyo requieren para cumplir sus objetivos.
	- **Kernel (Núcleo)**: Componente principal que ejecuta en modo privilegiado, gestiona la CPU, la Memoria Principal, los Dispositivos E/S y los Procesos
	- **Shell (Interprete de comandos)**: Interfaz en espacio de usuario que lee los comandos e interactúa con el Kernel
	- **Sistema de Archivos (File System)**: Estructura encargada de organizar, referenciar, almacenar y proteger los datos en memoria secundaria
4. ¿Que es una llamada al sistema (system call)? ¿Cómo es posible implementarlas?
		Una *System Call* es el mecanismo o interfaz formal mediante el cual un programa en Modo Usuario solicita un servicio al Kernel
		Implementación: Se realiza mediante una **Interrupción de Software o Trap**. Al ejecutarse la instrucción de trap, el hardware cambia automáticamente el bit de Modo Kernel y transfiere el control a la rutina correspondiente del SO de forma segura. Los parámetros se pasan mediante registros de la CPU, la pila (Stack) o bloques de memoria 

# Administración de CPU y Procesos

1. Defina y diferencie Programa y Proceso.
	- Programa: Es una entidad Estática, un archivo en disco que contiene código y datos (Existe desde que se edita/compila hasta que se borra).
	- Proceso: Es una entidad Dinámica, se define fundamentalmente como un *programa en ejecución* (tarea, job y proceso son sinónimos). Posee un ciclo de vida, un Program Counter propio y su estado cambia continuamente en memoria.

2. ¿Cuál es la información mínima que el Kernel debe tener sobre un proceso? ¿En qué estructura de datos asociada almacena dicha información?
	Información minima necesaria:
		- *Identificación*: **PID(Process ID)** y **PPID(Parent Process ID)**
		- *Información de estado del procesador*: Valores de registros de la CPU, como el **PC**, **PSW** y el puntero de la pila (**Stack Pointer**)
		- *Información de control/planificación*: Estado del proceso, prioridad y tiempo de CPU consumido.
		- *Administración de memoria y E/S*: Punteros a su espacio de direcciones en memoria y descriptores de archivos/dispositivos abiertos.
	Estructura de datos: Se almacena en el **PCB (Process Control Block)**. Es una estructura de datos asociada al proceso (abstracción) que existe una por cada proceso, es lo primero que se crea al nacer el proceso y lo ultimo que se borra al finalizar

3. ¿Qué objetivos persiguen los algoritmos de planificación (scheduling).
Los objetivos fundamentales son:
	*Equidad:* Otorgar una parte justa del tiempo de CPU a cada proceso
	*Maximizar el uso de CPU*: Mantener la CPU ocupada la mayor parte del tiempo posible
	*Balance del sistema*: Mantener ocupadas todas las partes del sistema (CPU y dispositivos de E/S)
	*Minimizar tiempos de espera y retornos*: Reducir el tiempo promedio que un proceso pasa en la cola de listos y el tiempo total para completar su ejecución.


4. ¿Qué significa que un algoritmo de scheduling sea apropiativo o no apropiativo (Preemptive o Non-Preemptive)?
	*Apropiativo (Preemptive)*: Existen situaxiones (como la finalizacion de un quantum o la llegada de un proceso de mayor prioridad) donde el scheduler expropia o expulsa a un proceso de la CPU contra su voluntad. 
	*No Apropiativo (Non-Preemptive)*: El proceso en ejecución mantiene la CPU de forma voluntaria hasta que finaliza (mediante `exit`) o se bloquea esperando una operación de E/S

5. ¿Qué tareas realizan los siguientes módulos de planificación? ¿Cuándo se ejecutan?
	a. Short Term Scheduler
		*Planificador a Corto Plazo*: Selecciona de la cola de listos en memoria principal cual proceso se ejecutara a continuación en la CPU. Se ejecuta con **alta frecuencia** ante eventos de reloj, E/S o terminación
	b. Long Term Scheduler
		*Planificador a Largo Plazo*: Controla el **grado de multiprogramación** (cantidad de procesos en memoria principal) seleccionando procesos de la cola de Nuevos para cargarlos en memoria. Se ejecuta con **baja frecuencia** cuando se crean nuevos procesos o se liberan recursos
	c. Medium Term Scheduler
		*Planificador a Mediano Plazo*: Realiza el **swapping** (intercambio), sacando temporalmente procesos de memoria principal (swap out) hacia el disco o volviéndolos a traer (swap in) para reducir o equilibrar la carga de memoria. Se ejecuta cuando la memoria disponible se encuentra sobrecargada
	d. Dispatcher
		Modulo que efectua el **cambio de contexto** (context switch), conmuta de Modo Kernel a Modo Usuario y salta la instrucción indicada por el PC del proceso elegido. Se ejecuta **cada vez que el Short Term Scheduler selecciona un nuevo proceso**
	e. Loader
		Carga en memoria principal el código ejecutable y las secciones del proceso seleccionado por el Long Term Scheduler. Se ejecuta durante la transición de estado **Nuevo** a **Listo**

6. Detallar qué acciones se realizan en el Context Switch.
	Durante la conmutación de contexto realizada por el Dispatcher:
	1. Se guardan los valores de los registros de la CPU (PC,PSW, Registros generales, puntero de la pila) en el **PCB del proceso saliente**
	2. Se actualiza la información de control del PCB saliente (estado, tiempo consumido) y se mueve a la cola correspondiente
	3. Se selecciona el PCB del nuevo proceso y se cambia su estado a Ejecución
	4. Se restauran los registros de la CPU, el PC y la PSW desde el **PCB del nuevo proceso**
	5. Se conmuta la CPU a Modo Usuario y se salta a la dirección apuntada por el PC cargado

7. ¿Qué significa que un proceso sea “CPU Bound” y “I/O Bound”?
	*CPU-bound*: Proceso que pasa la **mayor parte de su tiempo realizando cómputo en la CPU**, teniendo ráfagas de CPU largas y muy pocas interrupciones por E/S
	*I/O-bound*: Proceso que pasa la **mayor parte de su tiempo esperando por operaciones de Entrada/Salida**, caracterizado por ráfagas de CPU muy cortas y bloqueos frecuentes

8. ¿Cuáles son los estados posibles por los que puede atravesar un proceso? ¿Qué representa que un proceso se encuentre en los estados enumerados? Utilizando un diagrama explique las transiciones entre los estados.
	Estados fundamentales:
		-*Nuevo(New/Created)*: Se solicita la creación del proceso y se reserva su PCB
		-*Listo(Ready/Ready to run)*: El proceso reside en memoria principal esperando que el scheduler le asigne la CPU
		-*En Ejecución (Running)*: Sus instrucciones se ejecutan activamente en la CPU
		*-En espera/Bloqueado(Waiting/ Asleep)*: El proceso se suspende esperando un evento externo (finalización de E/S o señal)
		-*Terminado/Zombie(Exit/Zombie)*: Ejecutó la finalización. Mantiene datos de su código de salida hasta que el padre los lea 
		Con swapping se añaden:
		*Ready/Swapped (Listo en memoria secundaria)*: El proceso ya no necesita esperar ningún evento (esta listo para ejecutar y sole le falta la CPU), pero sigue residiendo en la memoria secundaria (disco).
			Como se vuelve a ejecutar?
			-El Short Term Scheduler (planificador a corto plazo) no puede asignarle la CPU directamente a un proceso en este estado porque sus instrucciones no están en la memoria RAM
			-El Medium Term Scheduler (swapper) debe realizar un swap in, cargando nuevamente el proceso desde el disco hacia la memoria principal
			-Una vez cargado en RAM, el proceso pasa al estado Ready (Listo en memoria), donde ya puede competir normalmente por un turno de CPU
		*Sleep/Swapped (Bloqueado/En espera en memoria secundaria)*: El proceso se encuentra esperando un evento externo (como la finalización de una E/S o una señal) y al mismo tiempo, sus paginas o espacio de memoria fueron movidos al disco(area de SWAP) para liberar espacio en la memoria RAM física.
			Transición:  
			- Ocurre una operación de swap out sobre un proceso que estaba en estado waiting/sleep en RAM
			- Cuando el evento o E/S que estaba esperando finalmente se cumple (wakeup), el proceso no vuelve directamente a la RAM sino que pasa al estado Ready/Swapped.

$$\text{Running} \xrightarrow{\text{I/O or Event}} \text{Waiting (RAM)} \xrightarrow{\text{Swap Out}} \text{Sleep/Swapped (Disco)}$$ $$\text{Sleep/Swapped (Disco)} \xrightarrow{\text{Event Completion}} \text{Ready/Swapped (Disco)}$$ $$\text{Ready/Swapped (Disco)} \xrightarrow{\text{Swap In (Medium Term)}} \text{Ready (RAM)} \xrightarrow{\text{Dispatch (Short Term)}} \text{Running}$$
![[Pasted image 20261001175656.png]]
Transiciones:
	*New $\Rightarrow$ Ready*: Admitted / Carga en memoria por el Long Term Scheduler y Loader 
	*Ready $\Rightarrow$ Running*: Dispatch/Asignación de CPU por el Short Term Scheduler y Dispatcher
	*Running $\Rightarrow$ Waiting*: I/O or Event Wait / Solicitud voluntaria de E/S o bloqueo
	*Waiting $\Rightarrow$ Ready*: I/O or Event Completion / Finalización de la E/S
	*Running $\Rightarrow$ Ready*: Timeout/Preemption/Expropiación por fin de quantum o prioridad mayor
	*Running $\Rightarrow$ Exit*: Terminación por `exit()` voluntario o error fatal

9. ¿Cuáles de los schedulers mencionados anteriormente se encargan de las transiciones entre los estados enumerados?
	- *Long Term Scheduler*: Transición New $\Rightarrow$ Ready (o New $\Rightarrow$ Ready/Swapped)
	- *Short term Scheduler*: Transición Ready $\Rightarrow$ Running
	- *Medium Term Scheduler*: Transiciones de swapping entre memoria principal y secundaria (Ready ↔ Ready/Swapped y Waiting ↔ Sleep/Swapped)
	
10. Creación de procesos. Diferentes técnicas.
	*Creación en arbol / Jerárquica (Familia UNIX/Linux)*: Un proceso existente (padre) invoca una llamada al sistema para duplicar o generar un nuevo proceso hijo. El hijo hereda contexto y recursos, identificándose con su PID y PPID
	*Creación independiente / Desde cero (Sistemas por lotes/ Windows)*: El sistema operativo crea un proceso completamente nuevo cargando un ejecutable limpio sin relación estricta de jerarquía o herencia con el invocador

11. Systemcalls fork, execev, exit, wait.
- `fork()`:  Crea un proceso hijo idéntico duplicando el espacio de direcciones y el contexto del proceso padre.
	Cuando un proceso invoca a `fork()`, el núcleo duplicara exactamente el proceso actual: copia su espacio de direcciones (memoria, código y pila) y crea un nuevo PCB con un nuevo PID.
	Lo particular de `fork()` es que **se invoca una sola vez pero retorna dos veces (una en el padre y otra en el hijo)**
```
pid_t pid = fork();
if (pid == 0) {
 // === CÓDIGO DEL HIJO === 
 // En el proceso recién creado, fork() retorna estrictamente 0. 
} else if (pid > 0) {
 // === CÓDIGO DEL PADRE === 
 // En el proceso original, fork() retorna el PID del hijo (un número > 0). } else {
  // === ERROR === 
  // fork() retorna un valor negativo (-1) si falló la creación. 
  }
```
`if (pid == 0)`?
El código fuente es exactamente el mismo para ambos procesos. Como el espacio de memoria se duplicó, tanto el padre como el hijo continuaran ejecutándose desde la instrucción inmediatamente posterior al `fork()`.
La unica diferencia que les permite saber "quien es quien" es el valor devuelto por la función `fork()`:
El *hijo* ve `0`, por lo que entra al bloque `if pid == 0`
El *padre* recibe el PID numérico de su hijo (ej `748`), por lo que la condición `pid == 0` da falsa y salta esa porción de codigo

- `execve()`: Reemplaza el código, datos y pila del proceso actual con la imagen de un nuevo archivo ejecutable en disco, manteniendo el mismo PID.
`exceve(path, argv, envp)`
	Sobreescribe el espacio de direcciones.
	Borra el código, datos y pila del proceso actual y carga el ejecutable indicado desde el disco
	Si `execve()` funciona bien, el código que este escrito **debajo de esa linea NUNCA se llegara a ejecutar**, porque el programa antiguo fue pisado por el nuevo

- `exit()`:Finaliza voluntariamente el proceso, liberando sus recursos de memoria/archivos y dejando su código de salida en estado Zombie.
	`exit(status)` 
	**Cualquier linea ubicada después de un `exit()` no se ejecuta**

- `wait()`:Suspende al proceso padre hasta que alguno de sus procesos hijos finalice, recolectando su código de salida y permitiendo eliminar definitivamente su PCB Zombie
	`wait(status) / waitpid()` Permite al padre recolectar el código de terminación del hijo destruyendo definitivamente el PCB del proceso hijo Zombie

#### Ejemplo:
**Ejercicio de la Autoevaluación 2**

```
printf("Anda a rendir el Primer Parcial de Promo!\n"); 
newpid = fork();
if (newpid == 0) { 
	printf("Estoy comenzando el Examen\n"); 
	execv("ps"); 
	printf("Termine el Examen"); // <- ¿Se ejecuta? 
} 
printf("¿Como te fue?\n"); 
exit(0); 
printf("Ahora anda a descansar\n"); // <- ¿Se ejecuta?
```

Análisis paso a paso:
1. Antes del `fork()`: Se ejecuta `printf("Anda a rendir...")` una sola vez en el proceso padre
2. Llega el `fork()`: Se crea el hijo.
3. Flujo del Hijo (`newpid == 0`)
	- Imprime `"Estoy comenzando el Examen"`
	- Ejecuta `execv("ps")`: Carga el comando `ps` en su memoria pisando el programa actual
	- La instrucción `printf("Termine el Examen")` **NUNCA se ejecuta** porque fue borrada la memoria por el `execv`
	- Imprime el listado de procesos de Linux (salida del comando `ps`)
4. Flujo del padre (`newpid > 0`)
	- Evalúa el `if (newpid == 0)`, como da falso salta todo el bloque del `if`
	- Imprime `"Cómo te fue?"`
	- Ejecuta `exit(0)` y **finaliza inmediatamente**
	- La instrucción `printf("Ahora anda a descansar")` **NUNCA se ejecuta debido al exit(0)**
Resultado final impreso:
	- En el padre:
		`Anda a rendir el Primer Parcial de Promo!`
		`Cómo te fue?`
	- En el Hijo:
		`Estoy comenzando el examen`
		(Listado de procesos generado por un `ps`)

# Administración de Memoria - Introducción al tema

1. ¿Qué es la MMU y qué funciones cumple?
	**MMU (Memory Management Unit)**: Es un componente de *hardware* dedicado que se ubica entre la CPU y la memoria física
	Funciones principales:
		- Realizar la **traducción o conversión dinámica de direcciones lógicas** (virtuales) generadas por la CPU a **direcciones físicas reales en la memoria RAM** 
		- Implementar el **control de protección de memoria** en tiempo real mediante registros base y limite (o tablas de paginas/segmentos), disparando una excepción o trap (addressing error) si un proceso intenta acceder fuera de su rango permitido.
2. ¿Que representa el espacio de direcciones de un proceso?
	Representa el conjunto total de **direcciones lógicas/virtuales** que un proceso puede generar y referenciar durante su ejecución. Contiene sus secciones de código, datos globales, pila (stack) y heap, aislándolo del espacio de direcciones de otros procesos y del propio kernel.

3. Explique y relacione los siguientes conceptos:
	**Dirección Lógica o Virtual:** Es la dirección de memoria generada por la CPU desde la perspectiva del programa. Va desde `0` hasta el tamaño máximo del espacio de direcciones del proceso.
	
	**Dirección Física:** Es la posición o celda real en el chip de memoria RAM donde se almacena físicamente el dato o la instrucción
	
	**Relación:** Un proceso nunca manipula directamente direcciones físicas. La **MMU** toma la dirección lógica generada por la CPU y le suma la dirección base en la tabla correspondiente para obtener la dirección física real.

4. Para las siguientes técnicas de administración de memoria principal: particiones
fijas , particiones dinámicas, paginación (pura), segmentación y segmentación paginada, trabajar los siguientes puntos.
	1. Analizar cómo funciona cada técnica. Tenga en cuenta que estructuras de datos (información) se necesitan, quien las crea, quien las mantiene, quien las define.
	2. Tareas que debe realizar el Kernel y cuales realiza el HW
	3. Ventajas y desventajas de cada una.
	4. Fragmentación (interna y/o externa según corresponda). Indicar la solución a la fragmentación según el tipo y la técnica y quien es responsable de solucionarla.
	5. Realice gráficos que le ayuden a indicar cómo se resuelven direcciones lógicas a físicas.
	 **Particiones Fijas**:
		  *Funcionamiento y Estructuras de Datos:*
			 *Funcionamiento*: La memoria RAM física se divide desde el inicio del sistema en regiones o compartimientos estáticos llamados **particiones de tamaño fijo** (pueden ser todas del mismo tamaño o de tamaños desiguales) Cada partición aloja un único proceso a la vez.
			 *Estructuras de Datos:* 
				 **Tablas de Particiones:** Una tabla o vector que registra cada partición indicando: ID de partición, dirección física de inicio (base), tamaño/limite y estado (libre u ocupada por el PID del proceso)
				 **Responsabilidad:** **El Kernel** define, crea y mantiene esta tabla en su espacio de memoria
		 *Tareas del Kernel vs Hardware*
			**Kernel**: Lleva la tabla de particiones, asigna los procesos a una partición libre utilizando criterios/algoritmos (First fit, Best fit) y libera la partición cuando el proceso finaliza.
			**Hardware (MMU):** Durante la ejecución del proceso, la **MMU** compara la dirección lógica con el **Registro Limite** (tamaño de la partición) y le suma el **Registro Base** (inicio físico) para verificar que el proceso no acceda a la memoria de otros.
		 *Ventajas y Desventajas*
			*Ventajas*: Implementación extremadamente sencilla para el SO y mínimo soporte requerido de hardware.
			*Desventajas*: Ineficiente aprovechamiento de la RAM, impone un tope rigido al tamaño de los procesos (si un proceso supera el tamaño de la partición maxima, no puede ejecutarse)
		*Fragmentación*
			Tipo: **Fragmentación Interna** ocurre cuando el espacio de direcciones del proceso es menor que el tamaño de la partición asignada, quedando espacio inutilizado dentro de la misma
			Solución: Diseñar particiones de **diferente tamaño** o migrar a esquemas de asignación no contigua (Paginación)
			Responsable: El **Kernel** (mediante el diseño de las particiones)
		*Traducción de Direcciones (Lógica $\Rightarrow$ Física)*
			$$\text{Dirección Lógica } (L) \xrightarrow{\text{Si } L < \text{Límite}} \text{Dirección Física} = \text{Registro Base} + L$$ (Si_ $L \ge \text{Límite}$, el hardware dispara una excepción o trap de violación de memoria)
	**Particiones Dinamicas**
		*Funcionamiento y Estructuras de Datos:*
			*Funcionamiento*: La memoria no se divide previamente. A medida que los procesos ingresan a la RAM el SO les reserva una partición del tamaño exacto que requieren. Las particiones varian en tamaño y cantidad dinamicamente.
			*Estructuras de Datos*: 
				*Lista de Huecos Libres y Particiones Ocupadas*: Estructura de datos (lista enlazada o tabla) que registra la dirección de inicio y tamaño de cada bloque ocupado y de cada hueco disponible (hole)
				Responsabilidad: Creada, actualizada y mantenida **exclusivamente por el Kernel** en cada carga/liberación de proceso
		*Tareas del Kernel vs Hardware*
			*Kernel*: Busca en la lista de huecos libres aplicando algoritmos de selección (First Fit, Next Fit, Best Fit, Worst Fit), divide el hueco encontrado para asignar el tamaño justo al proceso y ejecuta la **compactación** cuando la memoria esta fragmentada.
			*Hardware (MMU)*: Guarda en el registro de reubicación (Relocation Register) la dirección de inicio asignada por el Kernel y traduce cada dirección sumandola al vuelo
		*Ventajas y Desventajas*
			*Ventajas*: Elimina por completo la fragmentación interna al asignar tamaño estricto solicitado por el proceso
			*Desventajas*: Con el tiempo y la finalización alternada de procesos, la memoria se llena de pequeños espacios libres dispersos e inutilizables (fragmentacion externa)
		*Fragmentacion*
			Tipo: **Fragmentación Externa** Son bloques libres dispersos que, aunque sumen memoria suficiente en total, no estan contiguos para alocar un nuevo proceso
			Solución: **Compactación de memoria** (reubicar los procesos en ejecución hacia un extremo de la RAM para unir todos los huecos libres en un unico bloque grande)
			Responsable: El **Kernel** (Es una solucion muy costosa en tiempo de CPU)
		*Traducción de Direcciones (Lógica $\Rightarrow$ Fisica)*
			$$\text{Dirección Lógica } (L) \xrightarrow{\text{Si } L < \text{Registro Límite}} \text{Dirección Física} = \text{Registro Base (Reubicación)} + L$$
	**Paginación (Pura)** 
		*Funcionamiento y Estructuras de Datos*
			Funcionamiento: 
				La memoria física (RAM) se divide en bloques de tamaño fijo llamados **marcos de pagina (frames)**
				El espacio de direcciones lógico del proceso se divide en bloques del mismo tamaño llamados paginas
				Una pagina se aloca en cualquier marco libre de la RAM, sin requerir contigüidad física
			*Estructura de Datos*:
				**Tabla de Paginas (Page Table)**: Una por cada proceso, que mapea el numero de pagina (p) con el marco físico (f) donde se aloja
				**Tabla de Marcos (Frame Table)**: Estructura global del sistema que lleva el registro del estado libre/ocupado de todos marcos de la RAM
				Responsabilidad: El *Kernel* crea la tabla de paginas en RAM al nacer el proceso, la mantiene en el PCB y gestiona la tabla de marcos libres
			*Tareas del Kernel vs. Hardware*
				*Kernel*: Asigna marcos libres a las paginas del proceso, construye y actualiza la Tabla de Paginas y carga en el registro del procesador (ej. PTBR - Page Table Base Register) la dirección base de la tabla del proceso activo durante el cambio de contexto
				*Hardware (MMU)*: Intercepta la dirección lógica generada por la CPU, separa automaticamente los bits del numero de pagina (p) y el desplazamiento (d), busca p en la Tabla de Paginas para obtener f, y concatena/calcula la dirección fisica real en tiempo de ejecución
			*Ventajas y Desventajas*
				*Ventajas*: Elimina totalmente la fragmentación externa y no requiere que los procesos esten almacenados de forma contigua en RAM
				*Desventajas*: Ocupa memoria adicional para almacenar las Tablas de Paginas e introduce una pequeña sobrecarga de tiempo para acceder a memoria
			*Fragmentación*
				Tipo: **Fragmentación Interna únicamente en la ultima pagina del proceso**. Si el tamaño total del proceso no es un multiplo exacto del tamaño de pagina, la procion restante del ultimo marco queda sin utilizar.
				Solución: Usar tamaños de pagina pequeños o ajustados por diseño del hardware (ej. 512 B, 2KiB o 4 KiB)
				Responsable: Indisoluble por software, es una caracteristica estructural propia del tamaño de pagina fijado por el Hardware/Kernel
			*Esquema de Traducción de Direcciones (Lógica $\Rightarrow$ Física)*
				La dirección lógica $v$ se compone de un par $(p, d)$:

- $p = \text{Número de Página} = \text{Dirección Lógica} \mathbin{/\!/} \text{Tamaño de Página}$ (o bits más significativos)12.
- $d = \text{Desplazamiento / Offset} = \text{Dirección Lógica} \pmod{\text{Tamaño de Página}}$ (o bits menos significativos)12.

$$\text{Dirección Lógica } (p, d) \xrightarrow{\text{Consulta Tabla: } \text{Página } p \to \text{Marco } f} \text{Dirección Física} = (\text{Marco } f \times \text{Tamaño de Página}) + d$$
	**Segmentación (Pura)**
		*Funcionamiento y Estructuras de Datos*
			*Funcionamiento*: Divide el espacio de direcciones según la **vista lógica del programador/usuario** en bloques de tamaño variable llamados **segmentos** (ej. segmento de código/texto, segmento de datos, segmento de pila/stack). Cada segmento requiere un bloque fisico contiguo en RAM.
			*Estructura de Datos*:
				**Tabla de Segmentos**: Una por proceso. Cada entrada guarda la **Dirección Base** (inicio fisico en RAM) y la **Longitud/Limite** del segmento.
				Responsabilidad: El *Kernel* la crea y actualiza
		*Tareas del Kernel vs. Hardware*
			*Kernel:* Busca espacio fisico contiguo para cada segmento, gestiona la tabla de segmentos e implementa politicas de protección/compartición de segmentos entre procesos
			*Hardware(MMU)*: Toma el numero de segmento (s) y el desplazamiento (d). Compara el desplazamiento d contra el Limite de grabado en la entrada s, Si es valido ($0 \le d < \text{Límite}$) le suma la Base para obtener la dirección fisica. Si $d \ge \text{Límite}$, genera un **Trap por error de direccionamiento/ Segmentation Fault**
		*Ventajas y desventajas*
			Ventajas: Modula la memoria segun la estructura real del programa, facilita enormemente la protección de código y el comportamiento de segmentos entre procesos. No tiene fragmentación interna 
			Desventajas: Requiere asignación fisica contigua para cada segmento individual, lo que genera desperdicio de memoria
		*Fragmentación*
		Tipo: **Fragmentación Externa**. A medida que los segmentos de distitntos tamaños se crean y destruyen, quedan huecos libres entre segmentos
		Solución: Compactación o evolucionar hacia la **Segmentación Paginada**
		Responsable: El *Kernel*
		*Esquema de Traducción de Direcciones (Lógica $\Rightarrow$ Fisica)*
La dirección lógica es el par $(s, d)$ ($s = \text{segmento}$, $d = \text{desplazamiento}$):

$$\text{Dirección Lógica } (s, d) \xrightarrow{\text{Consulta Tabla: Entry } s = [\text{Base}, \text{Límite}]}$$ $$\text{Verificación: } \begin{cases} \text{Si } d < \text{Límite} \implies \mathbf{\text{Dirección Física}} = \text{Base} + d \\ \text{Si } d \ge \text{Límite} \implies \mathbf{Trap / Addressing Error} \end{cases}$$
	**Segmentación Paginada**
		*Funcionamiento y Estructuras de Datos*
			*Funcionamiento*: Combina las fortalezas de ambas tecnicas. El espacio de direcciones del proceso se organiza lógicamente en **segmentos** (vista de usuario), pero a su vez, **cada segmento se divide en paginas de tamaño fijo**. De este modo, los segmentos no necesitan almacenarse en bloques físicamente contiguos en la RAM
			*Estructuras de Datos:* 
				**Tabla de Segmentos del Proceso**: Cada entrada del segmento apunta a la dirección de memoria donde se encuentra la **Tabla de Paginas de dicho segmento**
				**Tablas de Paginas (una por cada segmento)**: Asocian el numero de pagina dentro del segmento con el marco fisico correspondiente
				Responsabilidad: El *Kernel* construye y enlaza toda esta jerarquia de estructuras
		*Tareas del Kernel vs. Hardware*
			*Kernel*: Administra la jerarquía de tablas, asigna marcos libres a las paginas de cada segmento y gestiona la memoria virtual
			*Hardware (MMU)*: Realiza la traducción en dos niveles: usa el segmento s para ubicar la Tabla de Paginas del segmento, luego usa la pagina p para hallar el marco f, y finalmente le suma el desplazamiento d
		*Ventajas y desventajas*
			Ventajas: Ofrece organización lógica e ideal de programas (protección/compartición por segmentos) **sin sufrir fragmentación externa**, ya que los segmentos se alocan por paginas en marcos dispersos
			Desventajas: Alta complejidad de administración y mayor sobrecarga de memoria debido a la multiplicación de tablas y la necesidad de multiples accesos indireccionados a la RAM
		*Fragmentación*
			Tipo: **Fragmentación Interna** (unicamente en la ultima pagina de cada segmento)
			Solución: Ajuste del tamaño de pagina
			Responsable: Estructural al diseño de la MMU/Kernel
		*Esquema de Traducción de Direcciones (Lógica $\Rightarrow$ Física)*
		La dirección lógica es la tupla $(s, p, d)$:

1. **MMU** usa $s$ para buscar en la **Tabla de Segmentos** $\implies$ Obtiene la dirección de inicio de la **Tabla de Páginas del Segmento** $s$
2. **MMU** usa $p$ para buscar en esa **Tabla de Páginas** $\implies$ Obtiene la **Dirección Base del Marco** $f$
3. **Dirección Física** = $\text{Dirección Base del Marco } f + d$
#### Cuadro Comparativo Integrador 

| Técnica                   | Estructura Principal                   | Responsable de la Asignación         | Fragmentación que sufre                      | Solución a la Fragmentación          |
| ------------------------- | -------------------------------------- | ------------------------------------ | -------------------------------------------- | ------------------------------------ |
| **Particiones Fijas**     | Tabla de Particiones                   | Kernel / MMU (hardware verifica)     | **Interna**                                  | Usar particiones de distinto tamaño  |
| **Particiones Dinámicas** | Lista de Huecos Libres                 | Kernel                               | **Externa**                                  | Compactación (Kernel)                |
| **Paginación Pura**       | Tabla de Páginas (por proceso)         | MMU (traduce) / Kernel (crea/asigna) | **Interna** (sólo última página)             | Tamaño de página adecuado            |
| **Segmentación**          | Tabla de Segmentos (por proceso)       | MMU (limite + base) / Kernel         | **Externa**                                  | Compactación / Segmentación Paginada |
| **Segmentación Paginada** | Tabla de Segmentos + Tablas de Páginas | MMU (doble nivel) / Kernel           | **Interna** (última página de cada segmento) | Tamaño de página adecuado            |
5. Para particiones fijas analice: Particiones de igual tamaño y Particiones de diferente tamaño. Ventajas y desventajas de cada una.
	En la técnica de **Particiones fijas**, la memoria RAM se divide al iniciar el sistema en regiones o compartimentos estáticos. Cada partición aloja un unico proceso a la vez
	**Particiones Fijas de Igual Tamaño**
		Todos los bloques de memoria asignados por el sistema tienen exactamente la misma dimensión fisica
		Ventajas:
			*Simplicidad extrema de implementación*: El Kernel solo requiere llevar un registro simple (vector o tabla de estados) de que particiones estan libres u ocupadas
			*Asignación inmediata*: Cualquier proceso que quepa en la partición fija se puede cargar en cualquiera de las particiones disponibles sin requerir cálculos ni búsquedas complejas
		Desventajas:
			*Incapacidad para procesos grandes*: Si el tamaño de un proceso supera el tamaño fijo establecido para las particiones, el proceso no puede cargarse ni ejecutarse.
			*Severa fragmentación interna*: Si llega un proceso pequeño a una partición grande, la porción restante no utilizada dentro de la partición queda completamente desperdiciada
	**Particiones Fijas de Diferente Tamaño**
		La memoria física se divide desde el arranque en particiones de distintos tamaños predefinidos
		Ventajas:
			*Soporta variabilidad de procesos*: Permite ejecutar procesos de gran tamaño asignándoles las particiones mas grandes, sin necesidad de dividir toda la memoria en bloques gigantescos.
			*Minimiza la Fragmentación Interna*: Al colocar procesos pequeños en particiones pequeñas y procesos grandes en particiones de mayor escala, el espacio inutilizado dentro de cada partición se reduce considerablemente.
		Desventajas:
			*Mayor complejidad de gestión*: El Kernel debe administrar la asignación evaluando que partición disponible se ajusta mejor al tamaño de cada proceso
			*Riesgo de subutilización o inanición*: Si llegan muchos procesos de un tamaño especifico y sus particiones correspondientes están ocupadas, esos procesos deberán esperar aunque existan particiones de otros tamaños libres

6. Analice los siguientes algoritmos de asignación de memoria a los procesos: Best Fit, Worst Fit, First Fit y Next Fit. Cite ventajas y desventajas de cada algoritmo para cada técnica.
	1. First Fit (Primer Ajuste)
		Funcionamiento: Recorre la lista de bloques o huecos libres desde el inicio de la memoria y asigna el **primer hueco libre** que tenga un tamaño suficiente para alojar el proceso.
		Ventajas: Es generalmente el algoritmo **mas rapido y eficiente en tiempo de ejecución**, ya que detiene la búsqueda en cuanto encuentra un espacio valido.
		Desventajas: Tiende a concentrar las asignaciones y particiones en las primeras posiciones de la memoria, acumulando pequeños huecos inutilizables al principio y obligando a recorrerlos repetidamente en búsquedas futuras
	2. Next Fit (Siguiente Ajuste)
		Funcionamiento: Es una variante del First Fit que inicia la búsqueda del bloque libre a partir de la ubicación donde se realizo la **ultima asignación de memoria**
		Ventajas: Distribuye las asignaciones y los huecos libres de manera mas uniforme a lo largo de toda la memoria RAM, evitando la acumulación de fragmentos exclusivamente al comienzo
		Desventajas: Suele fragmentar el bloque grande de memoria libre que generalmente se ubica al final del espacio de memoria física, dificultando la llegada posterior de procesos de gran tamaño
	3. Best Fir (Mejor Ajuste)
		Funcionamiento: Recorre **toda la lista** de huecos libres y selecciona aquel bloque cuyo tamaño sea el **mas cercano y ajustado** al tamaño solicitado por el proceso (el que deje menor diferencia)
		Ventajas: Busca preservar intactos los bloques libres mas grandes para cuando ingresen procesos que realmente requieran un gran espacio de direcciones.
		Desventajas:
			Es **lento** porque requiere examinar la lista completa de espacios libres en cada asignación
			En particiones dinámicas genera la **peor fragmentación externa**: al dejar el sobrante mas pequeño posible, produce "mini huecos" tan diminutos que resultan inservibles para cualquier otro proceso
	4. Worst Fit (Peor Ajuste)
		Funcionamiento: Recorre **toda la lista** de huecos libres y asigna el **bloque libre de mayor tamaño posible** en el sistema
		Ventajas: Al recortar el hueco de mayor tamaño, el espacio sobrante que queda suele ser lo suficientemente grande para alojar cómodamente a otro proceso posterior.
		Desventajas: 
			Es un algoritmo **lento** al requerir la revision completa de la lista de huecos libres
			Agotara rápidamente los bloques de memoria mas grandes del sistema, impidiendo la carga futura de procesos con grandes requerimientos de memoria.
		
Resumen Comparativo de Algoritmos de Asignación

| Algoritmo     | Criterio de Búsqueda                                 | Velocidad      | Impacto Principal en Memoria                             |
| ------------- | ---------------------------------------------------- | -------------- | -------------------------------------------------------- |
| **First Fit** | Primer bloque donde quepa el proceso                 | **Muy Rápido** | Acumula pequeños huecos al inicio de la RAM.             |
| **Next Fit**  | Primer bloque donde quepa desde la última asignación | **Rápido**     | Distribuye parejas de huecos a lo largo de toda la RAM.  |
| **Best Fit**  | El bloque con el tamaño más ajustado                 | **Lento**      | Genera fragmentos residuales muy pequeños e inservibles. |
| **Worst Fit** | El bloque de mayor tamaño en toda la lista           | **Lento**      | Destruye rápidamente los bloques grandes disponibles.    |
