
1. Para los siguientes algoritmos de Scheduling: 
 ➢ FCFS (First Come First Served) 
 ➢ SJF (Shortest Job First) 
 ➢ Round Robin 
 ➢ Prioridades 
a. Explique su funcionamiento mediante un ejemplo. 
# First Come First Served:
Este algoritmo funciona de la siguiente manera, tenes una fila de comensales (cola de procesos) queriendo entrar al restaurante en el cual trabaja un solo cocinero, se les va tomando la comanda, al primero que se le toma la comanda es al primero que se le entrega, se hace en orden en el cual se tomaron los pedidos, no importa cuanto pueda tardar, si se le toma primero al que pidió un Bife de chorizo con salsa de hongos y ultimo al que pidió fideos con manteca, no importa que el de fideos tarde menos, como llego ultimo, se le entrega ultimo.
Es decir, los procesos se ejecutan por orden de llegada sin importar lo que tarden.

# Shortest Job First
En este algoritmo sigo con el ejemplo del restaurante, Cuando el cocinero termina el plato actual, revisa todas las comandas pendientes en la mesa y elige la que sabe que va a tardar menos tiempo en cocinarse, sin importar cuál llegó primero
Es decir, cuando termina un proceso, se ejecuta el que menos tarde a continuación

# Round Robin
En este algoritmo se tiene un Quantum (medida que determina cuánto tiempo podrá usar el procesador cada proceso). En la cocina existe una nueva regla: cada cierta cantidad de tiempo hay que dejar una comanda esperando para seguir con la siguiente. Cuando termino todas las que tengo en la cola vuelvo a empezar con la primera que deje, así voy trabajando un poco en cada pedido hasta terminarlos.

# Prioridades
Pensemos el siguiente ejemplo: La cocina esta llena de comandas, pero de repente llega una persona de mucha importancia, que debe ser tratada con prioridad, una vez que termino la comanda que estoy haciendo (proceso) tomo como siguiente la comanda de esta persona de importancia 

b. ¿Alguno de ellos cuentan con parámetros para su funcionamiento? Identifique y enunciarlos 

- El único algoritmo que podríamos considerar que tiene parámetros es Round Robin, que tiene  Quantum como parámetro para su funcionamiento, para saber cada cuanto se pasa de un proceso a otro

c. Cual es el más adecuado según los tipos de procesos y/o SO. 
## FCFS (First Come First Served) y SJF (Shortest Job First)
Los procesos mas adecuados para estos algoritmos es [[Procesos Batch (por lotes)]].
En los sistemas por lotes no existen usuarios esperando una respuesta inmediata en una terminal. Por lo tanto, se suelen utilizar **algoritmos no apropiativos** (_non-preemptive_).

- **FCFS:** Asigna la CPU en estrict orden de llegada; es simple pero puede generar tiempos de espera altos si un proceso largo bloquea a los demás.
    
- **SJF:** Prioriza los trabajos más cortos para minimizar el tiempo de espera promedio y el tiempo de retorno. Sus metas principales son maximizar el rendimiento (número de trabajos por hora) y mantener la CPU ocupada

## Round Robin y Prioridades
**Procesos Interactivos** (y sistemas de tiempo compartido o servidores).
En estos entornos se requiere la interacción con usuarios o dar respuesta rápida a múltiples requerimientos en paralelo. Para ello, son indispensables los **algoritmos apropiativos** (_preemptive_) que evitan que un proceso acapare la CPU de manera indefinida.

- **Round Robin:** Utiliza un cuanto de tiempo (_quantum_) para garantizar equidad y tiempos de respuesta rápidos, obligando a los procesos a rotar en la CPU.
    
- **Prioridades:** Permite asignar un nivel de importancia a cada proceso (o usar colas multinivel), asegurando que las tareas críticas o interactivas tengan preferencia frente a procesos de menor relevancia. Sus metas clave son minimizar el tiempo de respuesta y asegurar la proporcionalidad esperada por el usuario.



d. Cite ventajas y desventajas de su uso. 
# FCFS (First Come First Served)

- **Ventajas:**
    
    - Es **muy sencillo de implementar** y entender conceptualmente, ya que utiliza una cola de tipo FIFO (_First In, First Out_).
        
    - No requiere cálculos complejos de tiempos de ráfaga ni estimaciones previas.
        
- **Desventajas:**
    
    - Sufre del **efecto convoy**: si un proceso largo llega primero, todos los procesos cortos que vengan detrás deberán esperar un tiempo excesivo, lo que empeora notablemente el tiempo de espera promedio.
        
    - No es apropiativo, por lo que un proceso con una ráfaga de CPU muy extensa puede acaparar el procesador de forma indefinida.
    
    # Shortest Job First (SJF)

- **Ventajas:**
    
    - Es **matemáticamente óptimo** en cuanto al tiempo de espera promedio, ya que minimiza el tiempo total que los procesos pasan en la cola de listos.
        
    - Favorece de manera natural a los procesos cortos, permitiendo un alto rendimiento (_throughput_) en sistemas por lotes (_batch_).
        
- **Desventajas:**
    
    - **Es imposible de implementar** en su forma pura en sistemas de propósito general, ya que los sistemas operativos no pueden conocer de antemano la duración exacta de la ráfaga de CPU de un proceso antes de que este se ejecute.
        
    - Puede provocar **inanición (_starvation_)** o postergación indefinida para los procesos largos si el flujo de procesos cortos es constante.
        

# 3. Round Robin

- **Ventajas:**
    
    - Garantiza una **alta equidad y buenos tiempos de respuesta**, lo que lo hace ideal para sistemas interactivos y de tiempo compartido.
        
    - Ningún proceso puede acaparar la CPU de forma permanente gracias a la interrupción por el cuanto de tiempo (_quantum_).
        
- **Desventajas:**
    
    - El rendimiento del algoritmo depende críticamente del tamaño del _quantum_:
        
        - Si el _quantum_ es **demasiado corto**, se generan demasiados cambios de contexto (_context switch_), lo que desperdicia ciclos de CPU en la sobrecarga del sistema.
            
        - Si el _quantum_ es **demasiado largo**, el algoritmo se degenera y pasa a comportarse prácticamente como un FCFS, perdiendo su agilidad interactiva.
            

# 4. Prioridades

- **Ventajas:**
    
    - Permite **reflejar la importancia relativa** de los procesos, asegurando que las tareas críticas, de sistema o de tiempo real reciban atención preferencial de inmediato.
        
    - Es altamente flexible al poder combinarse con otros mecanismos (como colas multinivel).
        
- **Desventajas:**
    
    - Al igual que SJF, su gran riesgo es la **inanición (_starvation_)**: los procesos con baja prioridad pueden quedar bloqueados indefinidamente si siempre hay procesos de mayor prioridad ingresando al sistema. (Esto suele solucionarse implementando una técnica de envejecimiento o _aging_).
    
e. Defina Tiempo de retorno (TR) y Tiempo de espera (TE) para un proceso. 
- **Tiempo de Retorno (TR - _Turnaround Time_):**
    
    Es el intervalo de tiempo total transcurrido desde que un proceso es creado (o ingresa al sistema) hasta que completa su ejecución de forma definitiva. Representa cuánto tiempo le toma al sistema procesar el trabajo por completo.
    
    - _Fórmula:_ $\text{Tiempo de Finalización} - \text{Tiempo de Llegada}$
        
- **Tiempo de Espera (TE - _Waiting Time_):**
    
    Es el tiempo total acumulado que un proceso pasa esperando en la cola de listos (_ready queue_) a la espera de que se le asigne el procesador. Este valor **no** incluye el tiempo de ejecución real en la CPU ni el tiempo que pasa bloqueado esperando por operaciones de E/S.
    
    - _Fórmula:_ $\text{Tiempo de Retorno} - \text{Tiempo de Ráfaga de CPU}$ (o la suma de todos los intervalos de tiempo transcurridos en la cola de listos).
    - 
f. Defina Tiempo Promedio de Retorno (TPR) y Tiempo promedio de espera (TPE) para un lote de procesos. 
- **Tiempo Promedio de Retorno (TPR):**
    
    Es la **suma de los tiempos de retorno** de todos los procesos que componen el lote, dividida por el número total de procesos ($n$). Representa el tiempo medio que le toma al sistema completar un trabajo desde su llegada.
    
    $$\text{TPR} = \frac{\sum_{i=1}^{n} \text{TR}_i}{n}$$
    
- **Tiempo Promedio de Espera (TPE):**
    
    Es la **suma de los tiempos de espera** que cada proceso pasó en la cola de listos, dividida por el número total de procesos ($n$). Representa el tiempo medio que un proceso pasa aguardando para acceder a la CPU dentro del lote.
    
    $$\text{TPE} = \frac{\sum_{i=1}^{n} \text{TE}_i}{n}$$
g. Defina tiempo de respuesta
En los sistemas operativos y la planificación de procesos, el **Tiempo de Respuesta** (_Response Time_) se define de la siguiente manera:

- **Tiempo de Respuesta:**
    
    Es el intervalo de tiempo que transcurre desde que un proceso ingresa al sistema (o a la cola de listos) hasta que **obtiene la CPU por primera vez**.
    

En los entornos interactivos, este indicador es fundamental, ya que mide qué tan rápido comienza el sistema a atender una solicitud del usuario o a dar una primera señal de procesamiento.

- _Fórmula:_ $\text{Tiempo de Primera Asignación de CPU} - \text{Tiempo de Llegada}$


2. Dado el siguiente lote de procesos en el que todos arriban al sistema en el instante 0 (cero):

| Job | Unidades de CPU |
| --- | --------------- |
| 1   | 7               |
| 2   | 15              |
| 3   | 12              |
| 4   | 4               |
| 5   | 9               |
a. Realice los diagramas de Gantt según los siguientes algoritmos scheduling:

i. FCFS (First Come, First Served)

ii. SJF (Shortest Job First)

iii. Round Robin con quantum = 4

b. Para cada algoritmo calcule el TR y TE para cada job así como el TPR y el TPE.

c. En base a los tiempos calculados compare los diferentes algoritmos