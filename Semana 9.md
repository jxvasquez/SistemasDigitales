# Semana 9: Procesos y Threads. Conceptos de planificación

## Procesos y threads

Un proceso es un programa en ejecución con sus propios recursos, y un thread (hilo) es una secuencia de ejecución dentro de él. En un proceso tradicional de tipo UNIX hay un espacio de direcciones y un único flujo de ejecución. Los threads separan ambas cosas, así que varios flujos pueden usar la misma memoria y los mismos descriptores de E/S [1].

Crear un proceso es costoso, y para comunicarlo con otro hacen falta mecanismos específicos. A cambio queda aislado, y si falla, el daño normalmente no sale de ahí. Los threads se crean con poco costo y se comunican directamente por la memoria compartida, aunque eso también permite que uno dañe los datos de los demás.

### Threads de usuario y de kernel

De los threads de usuario se encarga una biblioteca, sin intervención del kernel, y por eso son muy rápidos. El problema aparece cuando uno se bloquea en el kernel por una operación de E/S o un fallo de página, porque entonces se bloquea también el hilo de kernel que lo sostiene. Con los threads de kernel eso no pasa, ya que el sistema operativo los planifica directamente, pero cada operación cuesta más [1].

Anderson et al. midieron cuánto costaba crear y terminar cada uno en el hardware de su época: 34 µs un thread de usuario, 948 µs uno de kernel y 11 300 µs un proceso [1]. Esos tiempos ya no son vigentes, pero dan una idea de la proporción. Un proceso costaba unas 12 veces más que un thread de kernel, y este unas 28 veces más que uno de usuario.

### Problemas de compartir memoria

Lee critica los threads porque son un modelo muy no determinista: el orden en que se intercalan cambia de una ejecución a otra, y le toca al programador descartar los casos incorrectos [2]. Para controlar ese orden se usan mutex, semáforos y colas.

## Conceptos de planificación

El planificador (*scheduler*) es la parte del kernel que elige qué tarea usa la CPU. Cada vez que pasa de una a otra hay un cambio de contexto: se guarda el estado de la tarea actual y se restaura el de la siguiente, lo cual también consume tiempo de CPU.

La planificación es expropiativa (*preemptive*) cuando el sistema puede interrumpir a la tarea en ejecución. En la cooperativa, la tarea conserva la CPU hasta que la cede; si nunca lo hace, las demás no avanzan, situación que se conoce como inanición [3]. A la planificación expropiativa se le pueden añadir rodajas de tiempo (*time slicing*), con las que una tarea también pierde la CPU cuando se le acaba su porción [3].

Una tarea periódica se describe con su tiempo de ejecución (C) y su periodo (T). En el modelo básico, el plazo coincide con el inicio del siguiente periodo. La utilización de la CPU (U) es la suma de C dividido para T de todas las tareas [4].

## Rate Monotonic y EDF

Liu y Layland analizaron los dos algoritmos en 1973. Supusieron un solo procesador, tareas periódicas e independientes y tiempos de ejecución constantes [4].

Rate Monotonic (RM) usa prioridades fijas: a menor periodo, mayor prioridad. Ningún otro algoritmo de prioridad fija puede cumplir los plazos de un conjunto de tareas que RM no pueda cumplir. Los garantiza mientras la utilización no pase de un límite que depende del número de tareas: cerca del 83 % con dos, 78 % con tres y alrededor del 69 % cuando son muchas. Superar ese límite no implica que se vayan a perder plazos; solo significa que hay que analizar el caso.

Earliest Deadline First (EDF) cambia las prioridades sobre la marcha y ejecuta primero la tarea con el plazo más cercano. En un procesador es óptimo. Se cumplen todos los plazos si la utilización es de hasta el 100 %, y por encima de ese valor es imposible.

### Ejemplo 1 (elaboración propia)

Tres tareas necesitan 1 unidad de CPU cada 4, 2 cada 6 y 1 cada 10. La utilización es 0,250 + 0,333 + 0,100 = 0,683, o sea 68,3 %. El límite de RM para tres tareas es 78 %, así que RM garantiza todos los plazos.

### Ejemplo 2 (elaboración propia)

La tarea 1 necesita 2 unidades cada 5 y la tarea 2 necesita 4 cada 7. La utilización sube a 97,1 %, por encima del 83 % que RM garantiza con dos tareas.

Con RM, la tarea 1 tiene prioridad y ocupa la CPU de 0 a 2 y de 5 a 7. A la tarea 2 le quedan solo 3 unidades antes del instante 7, necesita 4 y pierde su plazo.

Con EDF la situación cambia en el instante 5. La tarea 2 vence en 7 y la nueva activación de la tarea 1 vence en 10, de modo que la tarea 2 continúa y termina en 6. Como la utilización no pasa del 100 %, los plazos siguientes también se cumplen.

## Limitaciones en la práctica

RM asigna la prioridad según la frecuencia, sin mirar la importancia. Una tarea frecuente pero poco crítica puede quedar por encima de otra crítica y lenta [5]. Además, el modelo básico supone que las tareas son independientes, y cuando comparten recursos aparece la inversión de prioridades que se vio en la semana 8.

## Fuentes

Formato IEEE. Consultadas el 29 de diciembre de 2026.

[1] T. E. Anderson, B. N. Bershad, E. D. Lazowska y H. M. Levy, "Scheduler Activations: Effective Kernel Support for the User-Level Management of Parallelism", *ACM Transactions on Computer Systems*, vol. 10, n.º 1, pp. 53-79, feb. 1992. Disponible en: https://homes.cs.washington.edu/~tom/pubs/sched_act.pdf

[2] E. A. Lee, "The Problem with Threads", *Computer* (IEEE), vol. 39, n.º 5, pp. 33-42, may. 2006. doi: [10.1109/MC.2006.180](https://doi.org/10.1109/MC.2006.180)

[3] C.-K. Lin y B.-Y. Wang, "Analyzing FreeRTOS Scheduling Behaviors with the Spin Model Checker", arXiv:2205.07480, 2022 (preprint). Disponible en: https://arxiv.org/abs/2205.07480

[4] C. L. Liu y J. W. Layland, "Scheduling Algorithms for Multiprogramming in a Hard-Real-Time Environment", *Journal of the ACM*, vol. 20, n.º 1, pp. 46-61, ene. 1973. Disponible en: https://www.cis.upenn.edu/~lee/07cis505/Lec/liu73scheduling.pdf

[5] S. Baskiyar y N. Meghanathan, "A Survey of Contemporary Real-time Operating Systems", *Informatica*, vol. 29, n.º 2, pp. 233-240, 2005. Disponible en: https://informatica.si/index.php/informatica/article/download/36/30
