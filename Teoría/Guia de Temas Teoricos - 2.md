

1. Analizar beneficios introduce este esquema de administración de la memoria
	**Ruptura de la exigencia de carga completa y contigüidad física**
	- *En esquemas tradicionales (paginacion sencilla o particiones):* Todas las paginas o la totalidad de la imagen del proceso debian residir obligatoriamente en memoria fisica para que el proceso pudiera ejecutarse
	- *Con paginacion por demanda: Ya no es necesario que todo el proceso este en memoria principal* Basta con que se encuentren en memoria fisica la porcion que contiene la *siguiente instruccion a ejecutar* y la porcion con el *siguiente dato* referenciado
	- *Justificacion operativa:* En la practica, *no todo el espacio de direcciones de un proceso se necesita al mismo tiempo*
		- Rutinas de inicializacion o librerias que se ejecutan una unica vez al arrancar
		- Codigo de manejo de errores o excepciones infrecuentes
		- Estructuras de datos sobredimensionadas (tablas o arreglos asignados por encima de lo utilizado)
		- Regiones de memoria alocadas dinamicamente (heap) y luego liberadas
	**Procesos mas grandes que la memoria fisica instalada**
	- Permite que el tamaño del espaico de direcciones logico de un proceso sea *considerablemente mayor que la memoria fisica (RAM) disponible en la computadora*
	- *La limitación ya no la impone la cantidad de módulos de RAM física*, sino la *Arquitectura del hardware* (el tamaño del bus de direcciones virtuales del procesador, por ejemplo $2^{32}$  direcciones en 32 bits o $2^{64}$ en 64 bits) y la capacidad de almacenamiento en la memoria secundaria (disco / area de Swap)
	**Mayor grado de multiprogramación y mejor aprovechamiento de la CPU**
	- Como en memoria física solo se carga una porción reducida de cada proceso (su *conjunto residente* o resident set), cada proceso consume mucho menos marcos físicos
	- Esto permite *alojar simultáneamente una mayor cantidad de procesos activos en la memoria principal*
	- Al haber mas procesos concurrentes en memoria, *aumenta la probabilidad de que siempre haya al menos un proceso en estado Listo(Ready)* para tomar la CPU cuando otros se bloquean por operaciones de Entrada/Salida (E/S), optimizando la utilización global del procesador
	**Alivio para el programador (Abstracción y Transparencia)**
	- El usuario programador *se desentiende de las restricciones físicas de memoria* de la maquina donde correrá la aplicación 
	- Elimina definitivamente la necesidad de diseñar técnicas manuales de superposición (overlays), donde el propio programador debia coordinar que modulos de codigo cargar y descargar manuealmente segun el flujo del programa. La administracion la resuelven de forma transparente la MMU y el Kernel
	**Menor sobrecarga de E/S y arranque mas veloz**
	- Al no tener que transferir el programa completo desde el disco hacia la RAM en el momento de creacion del proceso, se reducen los accesos iniciales a memoria secundaria
	- Las paginas solo se transfieren desde el disco a medida que realmente se van referenciando en tiempo de ejecucion (fetch bajo demanda)
	**Proteccion y comparticion eficiente de memoria**
	- *Proteccion*: Cada proceso cuenta con su propio espacio de direcciones virtuales desacoplado de la memoria real, impidiendo que un proceso acceda o altere marcos asignados a otros procesos o al Kernel
	- *Comparticion*: Dos o mas procesos pueden mapear paginas virtuales independientes hacia un *mismo marco fisico* (por ejemplo, para codigo de librerias compartidas de solo lectura o segmentos de memoria compartida para IPC), evitando duplicar codigo identico en RAM

En Resumen **Paginacion sencilla vs. Memoria virtual con paginacion por demanda**:

| Característica                 | Paginación Sencilla (Pura)                           | Memoria Virtual por Demanda                                        |
| ------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------------ |
| **Carga del proceso**          | Todas las páginas deben cargarse en RAM              | **Solo las páginas necesarias en cada momento**                    |
| **Tamaño máximo del proceso**  | Limitado estrictamente por el tamaño de la RAM libre | **Puede superar holgadamente la RAM física**                       |
| **Grado de multiprogramación** | Menor (pocos procesos ocupan toda la RAM)            | **Mayor (entran más procesos al ocupar menos marcos c/u)**         |
| **Estructuras requeridas**     | Tabla de páginas básica                              | Tabla de páginas con **bits de control (V, M, R)** + Área de Swap  |
2. ¿En que se debe apoyar el Kernel para su implementación?
**Soporte de Hardware (la MMU y la CPU)**
	El procesador debe contar con una arquitectura diseñada para paginación por demanda:
- *Unidad de manejo de Memoria (MMU)*: Es el dispositivo de hardware integrado en la CPU encargado de realizar la traducción matemática en tiempo real de direcciones lógicas a direcciones físicas a traves de la tabla de paginas
- *Verificación de bits de control en la PTE*: En cada acceso a memoria, la MMU debe consultar automáticamente el bit de presencia/validez (*Bit V*). Si este bit vale 0, el hardware detiene el ciclo de instrucción y dispara una excepción de hardware o interrupción interna: el *fallo de pagina (Page Fault Trap)*
- *Actualizacion de bits de estado (R y M)*: La MMU debe ser capaz de poner en 1 el *Bit de Referencia (R)* ante cualquier acceso (lectura/escritura) y el *Bit de Modificacion (M o Dirty)* cuando la CPU ejecuta una instruccion de escritura en la pagina
- *Buffer de Traduccion Rapida (TLB)*: Memoria asociativa de alta velocidad que almacena las traducciones recientes de paginas a marcos para no tener que acceder a RAM dos veces en cada instruccion, haciendo viable el rendimiento del sistema
- *Capacidad de reiniciar la instruccion (Instruction Restart)*: Tras resolver el fallo de pagina y cargar la porcion que faltaba en RAM, el hardware de la CPU debe permitir guardar el estado previo y *reiniciar exactamente la misma instruccion maquina que fallo*, de manera transparente para el proceso
**Dispositivos de Memoria Secundaria (Disco/Area de Intercambio)**
El sistema necesita almacenamiento secundario rapido y de gran capacidad que brinde soporte fisico a las paginas ausentes de la RAM
- *Area de Intercambio (Swap Area)*: Particion o archivo dedicado en el disco secundario donde se resguardan las paginas del espacio de direcciones que no residen actualmente en la memoria fisica principal
- *Estructuras de mapeo en disco:* El sistema operativo necesita asociar cada pagina virtual desalojada con su bloque fisico correspondiente en el dispositivo de almacenamiento (por ejemplo, el descriptor de bloques de disco o mapa de disco)
**Modulos y Politicas de Software del Kernel**
El Kernel debe contar con rutinas internas y algoritmos para orquestar la transferencia de paginas entre la memoria principal y la secundaria:
- *Rutina de atencion de fallos de pagina (Page Fault Handler)*: Codigo en modo supervisor que se activa con el *trap*, suspende temporalmente al proceso afectado, solicita la E/S a disco para traer la pagina faltante, asigna el marco libre, actualiza la tabla de paginas y devuelve el proceso a la cola de listos (Ready)
- *Algoritmos de seleccion de pagina victima:* Mecanismos de reemplazo (como FIFO, LRU, Segunda Chance / Reloj) para decidir que marco desalojar cuando la memoria RAM esta llena
- *Politicas de administracion del conjunto residente*: Reglas para definir el tamaño de marcos asignados a cada proceso (fija o variable) y el alcance de reemplazo (local o global)
- *Demonio de paginacion (Page Daemon)*: Proceso en segundo plano del sistema operativo (como `kswapd` en Linux) que se ejecuta periodicamente para mantener marcos libres y sincronizar paginas modificadas con el swap antes de que se produzca una escasez critica de memoria

**Memoria Virtual = Hardware (MMU con Trap, TLB y Reinicio) + Swap en Disco + Software del Kernel (Handler, Reemplazo y Demonio)**

3. ¿Qué modificaciones (actividades de kernel y estructuras de datos) se requieren para utilizar paginación por demanda?
**Estructura de Datos requeridas**
A diferencia de la paginación tradicional o pura, el Kernel debe mantener nuevas estructuras e incorporar campos de control
- *Tabla de paginas enriquecida con bits de control (PTE)*: Cada entrada de la tabla de paginas (Page Table Entry) ahora debe incluir bits de estado indispensables para la paginación por demanda
	- *Bit V (Valido / Presente)*: Indica si la pagina reside actualmente en un marco de la memoria fisica (V = 1) o si se encuentra ausente / en disco secundario ( V = 0 ). Lo activa y desactiva el Sistema Operativo y lo consulta la MMU por hardware
	- *Bit M (Modificado / Dirty)*: Indica si la pagina ha sido modificada por una instrucción de escritura desde que se cargo en RAM. Lo pone en 1 el hardware (la MMU) y lo consulta y limpia el Sistema Operativo
	- *Bit R (Referenciado / Accedido)*: Se pone en 1 por hardware ante cualquier lectura o escritura reciente. Sirve de insumo a los algoritmos de reemplazo para predecir el comportamiento futuro en base al pasado
	- *Bits de Proteccion:* Delimitan los permisos de acceso (lectura, escritura y ejecucion)
- *Tabla o Lista de Marcos Libres (Free Frame List)*: Estructura donde el Kernel mantiene el inventario de que marcos fisicos de la memoria RAM estan disponibles y desocupados para asignarse ante un nuevo requerimiento
- *Estructuras de ubicacion en disco de paginas ausentes (Disk Map / Mapa de Disco)*: Dado que la ubicacion fisica en disco de una pagina ausente con *V = 0* no la conoce el hardware, el Kernel debe mantener una estructura que asocie cada pagina virtual del proceso con el bloque o direccion fisica exacta del dispositivo de almacenamiento donde reside
- *Estructuras de administracion del Area de Intercambio (Swap)*: Tablas para gestionar el espacio libre, reservado y ocupado dentro de la particion o archivo de Swap
**Actividades y Tareas del Kernel**
El Kernel debe incorporar nuevos modulos de software y rutinas en modo supervisor para coordinar el movimiento de informacion entre la RAM y memoria secundaria
- *Atender el Fallo de Pagina (Page Fault Handler)*: Es la rutina que se ejecuta ante la interrupcion por trap de la MMU. Comprueba la legalidad de la direccion, pone al proceso en estado Bloqueado (Waiting), emite la orden de E/S hacia el disco y al completarse la transferencia, vuelve a pasar el proceso a estado Listo (Ready) para que reejecute la instruccion que fallo
- *Ejecutar algoritmos de reemplazo de paginas victimas:* Cuando ocurre un fallo de pagina y la lista de marcos libres esta vacia, el Kernel debe ejecutar la politica de reemplazo (como FIFO, LRU, Segunda Chance / Reloj) para seleccionar que marco fisico desalojar
- *Gestion de E/S de paginas*:
	- Si la pagina victima elegida tiene el bit *M = 1*, el Kernel debe *escribirla previamente en el area de Swap* antes de sobreescribir el marco
	- Si la victima tiene *M = 0*, el Kernel se ahorra la escritura a disco
	- Enviar la solicitud de lectura a la controladora de disco para traer la pagina que genero el fallo
- *Actualizacion de la PTE e invalidacion de la TLB*: Una vez alojada la pagina, el Kernel actualiza la entrada de la tabla (pone el numero de marco, *V = 1, R = 1 y M = 0)* e invalida las entradas correspondientes en la TLB para asegurar la consistencia de las traducciones
- *Administracion del Conjunto Residente (Resident Set)*: Decidir cuantos marcos fisicos se asignan a cada proceso (asignacion fija o variable) y el alcance de la victima (reemplazo local o global)
- *Mantenimiento en segundo plano (Demonio de Paginacion)*: Proceso del Kernel (como `kswapd`) que se despierta periodicamente para limpiar paginas modificadas hacia el Swap y liberar marcos anticipadamente, garantizando que siempre exista un colchon de memoria disponible
- *Control de carga y grado de multiprogramacion*: Monitorear la tasa global de fallos de pagina para detectar situaciones de *Hiperpaginacion (Trashing)* y si es necesario, suspender procesos para redistribuir sus marcos y devolver la estabilidad al sistema

**Resumen**
*Estructuras:* Tabla de paginas (con bits V,M,R), lista de marcos libres, mapa de paginas en disco (disk map) y tablas del Swap
*Actividades*: Rutina de fallo de pagina, seleccion de victima (reemplazo), lecturas/escrituras de Swap, actualizacion de PTE/TLB, gestion del conjunto residente y demonio de paginacion

4. Fallos de Página (Page Faults). Definición. Solución.
Un *fallo de pagina* es una *excepcion o interrupcion interna de hardware (trap)* generada automaticamente por la Unidad de Manejo de Memoria (MMU) cuando la CPU intenta acceder a una direccion virtual cuya pagina no se encuentra presente fisica en la memoria RAM
- *Deteccion por hardware*: Al momento de traducir la direccion logica, la MMU consulta la entrada correspondiente de la tabla de paginas (PTE) del proceso. Si el *Bit de Validez/Presencia vale 0 ( V = 0 o marcado como invalido)* significa que la pagina esta ausente de su conjunto residente (alojada en el disco / area de swap)
- *No es un error de programacion ni una llamada al sistema*: El proceso no sabe de antemano que la pagina no esta en RAM ni ejecuta una SysCall; es el hardware el que interrumpe la ejecucion del proceso y transfiere inmediatamente el control al Kernel en modo supervisor
**Solucion: Secuencia de atencion del Kernel**
La resolucion de un fallo de pagina sigue un protocolo estricto coordinado entre el hardware y el Sistema Operativo para cargar la pagina requerida y reanudar la ejecucion sin que el proceso note la interrupcion


```
           [ 1. Referencia a Memoria ]
                     │
            (¿Página en RAM?)
             ├── SÍ (V = 1) ──&gt; Acceso a memoria normal
             └── NO (V = 0)
                     │
           [ 2. Trap de Hardware a la CPU ]
                     │
           [ 3. Kernel: Manejador de Page Fault ]
                     │
          (¿Hay marcos libres en RAM?)
             ├── SÍ ──&gt; Asigna marco libre
             └── NO ──&gt; Ejecuta Algoritmo de Reemplazo (Víctima)
                           │
                     (¿Víctima modificada M = 1?)
                        ├── SÍ ──&gt; Escribe víctima en Swap
                        └── NO ──&gt; Descarta la página directamente
                     │
           [ 4. E/S: Lee la página faltante de Swap ]
           (El proceso pasa a estado Bloqueado / Waiting)
                     │
           [ 5. Interrupción de E/S al terminar la carga ]
                     │
           [ 6. Actualización: PTE con nuevo marco y V = 1 ]
                     │
           [ 7. Proceso a Listo y REINICIO de la instrucción ]

```

**Paso a paso detallado**
- *Disparo del trap y resguardo de contexto*
	Al detectar V = 0, la MMU suspende la instruccion en curso y emite el trap hacia el manejador de fallos de pagina (Page Fault Handler) del Kernel. La CPU guarda los registros y el contador de programa (Program Counter) del proceso interrumpido
- *Verificacion de legalidad de la direccion*:
	- El Kernel analiza si la direccion virtual solicitada pertenece al espacio logico valido del proceso. Si el acceso viola la proteccion o cae fuera de los limites asignados, no se atiende el fallo sino que se aborta el proceso por violacion de segmento (segmentacion fault)
- *Obtencion de un marco fisico (frame)* 
	- El Kernel consulta su lista de marcos libres para ubicar un espacio en memoria RAM
		- *Si hay marcos libres:* Selecciona uno directamente sin desalojar a nadie
		- *Si la memoria esta llena:* Ejecuta un *Algoritmo de reemplazo* (FIFO, Segunda Chance, LRU, etc) Para seleccionar una *Pagina Victima*
			- Si la victima tiene el bit *M = 1 (Modificada)*, su contenido cambio en RAM y debe escribirse previamente en el area de swap para no perder los datos
			- Si la victima tiene el bit en *M = 0*, se descarta directamente ya que su copia en disco sigue intacta
- *Operacion de Entrada/Salida a disco*:
	El Kernel localiza la pagina ausente en el almacenamiento secundario (backing store/swap) y emite la orden de lectura a la controladora de disco hacia el marco fisico asignado
	- Durante la transferencia E/S, *el proceso que fallo pasa a estado Bloqueado (Waiting/Blocked)* y el planificador le asigna la CPU a otro proceso para no desperdiciar ciclos de computo
- *Actualizacion de tablas de paginas e invalidacion:*
	Cuando la controladora de disco finaliza la lectura, emite una interrupcion de E/S. El Kernel retoma el control y actualiza la PTE del proceso:
	- Escribe el *numero de marco fisico* donde quedo cargada
	- Coloca el *Bit V = 1* (presente)
	- Setea el *Bit R = 1* y reinicia el *Bit M = 0*
	- Actualiza o invalida la entrada correspondiente en la TLB
- *Desbloqueo y reinicio de la instruccion (Instruction Restart)*:
	El proceso pasa nuevamente al estado *Listo (Ready)* en la cola de planificacion. Al volver a recibir tiempo de CPU, el hardware repite *exactamente la misma instruccion maquina que habia fallado*, logrando ahora una traduccion exitosa hacia la RAM