# Semana 10: Introducción a FreeRTOS

## Qué es FreeRTOS

FreeRTOS es un kernel de tiempo real para microcontroladores, de código abierto y con licencia MIT [1]. Con él, un programa se divide en tareas independientes que tienen prioridades, y el kernel decide cuál se ejecuta en cada momento.

Lo único que garantiza es que la tarea lista de mayor prioridad se ejecutará lo antes posible. Los plazos no están garantizados [2]: que se cumplan depende de las prioridades y los tiempos que asigne el desarrollador, como se vio en la semana 9.

## Estructura del kernel

El núcleo es pequeño. Tiene un módulo para las tareas y el planificador, otro para las colas, los semáforos y los mutex, y uno más para las listas internas que usa el planificador. Lo que depende de cada procesador está en una capa portable, junto con la gestión de memoria [1].

## Tareas y estados

Cada tarea tiene su propia pila y un bloque de control (TCB), donde se guardan, entre otros datos, el puntero a la pila y la prioridad [2]. La prioridad 0 es la más baja, y el número de niveles se configura [1].

Una tarea puede estar en cuatro estados [2]:

- Running (en ejecución): está usando la CPU.
- Ready (lista): podría ejecutarse, pero hay otra en curso de igual o mayor prioridad.
- Blocked (bloqueada): espera un tiempo o un evento y no consume CPU.
- Suspended (suspendida): está detenida hasta que otra tarea la reanude.

Al crearse, la tarea queda en Ready, y pasa a Running cuando el planificador la elige. Si otra la expropia, vuelve a Ready. Cuando tiene que esperar algo pasa a Blocked, y sale de ahí hacia Ready en cuanto ocurre el evento o se agota el tiempo de espera. Se puede suspender desde cualquiera de esos tres estados, y al reanudarla regresa a Ready.

Existe además una tarea idle, que se crea al iniciar el planificador. Corre cuando ninguna otra puede hacerlo y libera la memoria de las tareas eliminadas [2].

## Cómo funciona el planificador

FreeRTOS tiene una lista de tareas listas por cada nivel de prioridad. Toma la lista no vacía de mayor prioridad y reparte los turnos entre sus tareas en *round-robin* [2].

En un ARM Cortex-M esto se hace con dos interrupciones [3]. SysTick genera el *tick*, que es la base de tiempo del sistema: en cada uno se incrementa un contador, y las tareas cuya espera ya terminó pasan a la lista de listas. PendSV hace el cambio de contexto hacia la tarea elegida.

Hay tres modos de planificación [4]. En el cooperativo, la tarea en ejecución tiene que ceder la CPU. En el expropiativo sin rodajas de tiempo, una tarea de mayor prioridad se la puede quitar. El tercero añade las rodajas de tiempo, con lo que las tareas de igual prioridad se turnan en cada tick.

## Comunicación y sincronización

Para pasar datos entre tareas se usan colas. Quien envía o recibe puede quedarse bloqueado hasta un tiempo máximo de espera [4]. El semáforo binario sirve para avisar que ocurrió un evento, incluso desde una interrupción [4]. Para proteger un recurso compartido está el mutex, que incluye herencia de prioridad; el semáforo binario no la tiene [1].

Un ejemplo (elaboración propia): una tarea lee un sensor cada medio segundo y manda el dato por una cola a otra de mayor prioridad, que lo procesa. La segunda pasa casi todo el tiempo bloqueada esperando datos, así que no acapara la CPU a pesar de su prioridad. Cuando llega un dato pasa a Ready y expropia a la primera.

## Gestión de memoria

El kernel trae cinco implementaciones de memoria dinámica (*heap*), numeradas del 1 al 5 [1]. La primera es la más simple y no permite liberar memoria. La cuarta sí lo permite, y une los bloques libres contiguos para reducir la fragmentación.

## Lo que muestran los estudios

El propio kernel consume tiempo. Miranda et al. lo midieron en un Cortex-M4 a 84 MHz con 10 tareas periódicas: el tick tardó entre 1,5 µs y 60,75 µs, y el peor caso se dio cuando todas las tareas se activaban a la vez. En otra prueba, el cambio de contexto tomó aproximadamente entre 1,5 y 4,4 µs [3].

También puede haber inanición. Lin y Wang analizaron el planificador con métodos formales y encontraron que las tareas que nunca ceden la CPU pueden impedir que otras avancen. Con rodajas de tiempo, una tarea puede incluso perder su turno por una interrupción de tick pendiente. Los autores sugieren añadir esperas (*delays*) a las tareas [4].

En procesadores de varios núcleos, como el del ESP32, quedan problemas sin resolver de rendimiento y determinismo [5].

## Fuentes

Formato IEEE. Consultadas el 29 de diciembre de 2026. La fuente [1] es técnica (repositorio oficial del proyecto); las demás son académicas.

[1] FreeRTOS, "FreeRTOS-Kernel", repositorio oficial, rama principal (V11.1.0+). Disponible en: https://github.com/FreeRTOS/FreeRTOS-Kernel

[2] J. F. Ferreira, C. Gherghina, G. He, S. Qin y W.-N. Chin, "Automated verification of the FreeRTOS scheduler in Hip/Sleek", *International Journal on Software Tools for Technology Transfer*, vol. 16, n.º 4, pp. 381-397, 2014. doi: [10.1007/s10009-014-0307-4](https://doi.org/10.1007/s10009-014-0307-4). Analiza la versión 6.1.1. Acceso abierto: https://core.ac.uk/download/322320136.pdf

[3] B. D. Miranda, R. S. de Oliveira y A. Carminati, "Analysis of FreeRTOS Overheads on Periodic Tasks", en *Proc. 20th Workshop on Performance of Computer and Communication Systems (WPerformance)*, SBC, 2021, pp. 119-130. doi: [10.5753/wperformance.2021.15728](https://doi.org/10.5753/wperformance.2021.15728)

[4] C.-K. Lin y B.-Y. Wang, "Analyzing FreeRTOS Scheduling Behaviors with the Spin Model Checker", arXiv:2205.07480, 2022 (preprint). Disponible en: https://arxiv.org/abs/2205.07480

[5] J. Arm, O. Baštán, O. Mihálik y Z. Bradáč, "Measuring the Performance of FreeRTOS on ESP32 Multi-Core", *IFAC-PapersOnLine*, 2022. doi: [10.1016/j.ifacol.2022.06.048](https://doi.org/10.1016/j.ifacol.2022.06.048)
