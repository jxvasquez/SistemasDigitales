# Semana 8: Sistemas Operativos de Tiempo Real (RTOS)

## Qué es un RTOS

En un sistema de tiempo real, un resultado correcto que llega tarde cuenta como incorrecto. Un RTOS es el sistema operativo que da soporte a este tipo de aplicaciones, que deben calcular bien y además cumplir plazos (*deadlines*) [1].

Se suele creer que tiempo real quiere decir rápido. Stankovic discutió esa idea en 1988: importa más que el sistema sea predecible, es decir, que se pueda asegurar de antemano que los plazos se van a cumplir [2].

## Clasificación según el plazo

Los sistemas de tiempo real se dividen según lo que ocurre cuando se pierde un plazo [1]. Si el sistema falla, es duro (*hard*); el control de un airbag sería un ejemplo. En uno firme (*firm*) el plazo también es estricto, pero se tolera perderlo con baja probabilidad, como podría pasar en la inspección visual de una línea de producción. En uno suave (*soft*) solo baja el rendimiento y el sistema sigue funcionando. Es lo que pasa cuando un video se entrecorta.

## Qué debe ofrecer

Baskiyar y Meghanathan recogen los requisitos básicos [1]. El sistema debe ser multitarea y expropiativo (*preemptive*), de modo que una tarea urgente pueda quitarle la CPU a otra, y debe manejar interrupciones con distintos niveles de prioridad. También necesita suficientes niveles de prioridad para las tareas y una sincronización predecible entre ellas. Por último, hay que conocer de antemano cuánto tardan el cambio de tarea, la atención de una interrupción y su despacho.

En cuanto a la memoria, una opción habitual es dividirla en bloques de tamaño fijo. En muchos sistemas embebidos el kernel y la aplicación comparten el mismo espacio, sin protección [1].

## Diferencia con un sistema de propósito general

Un sistema de propósito general busca un buen rendimiento promedio y reparte la CPU de forma justa entre los procesos. En un RTOS manda la prioridad o el plazo, aunque el reparto quede desigual. También suele ser mucho más pequeño, porque solo incluye la funcionalidad necesaria [1].

Adaptar un sistema de tiempo compartido no basta para volverlo predecible. Ramamritham y Stankovic ya lo sostenían en 1994, y decían lo mismo de la mayoría de los kernels comerciales de entonces [3].

## Tipos de RTOS

Stankovic y Rajkumar distinguen en el mercado los kernels propietarios, los que se arman por composición (se eligen los componentes que hacen falta) y las versiones de tiempo real de sistemas conocidos, como Linux o Windows NT [4]. Aparte están los kernels de investigación, por ejemplo Spring y EMERALDS [1].

## Enfoques de planificación

Ramamritham y Stankovic describen cuatro paradigmas [3]:

- Estático por tabla: el orden de ejecución se calcula antes de arrancar.
- Expropiativo con prioridades estáticas: siempre corre la tarea lista de mayor prioridad.
- Dinámico con planificación: una tarea nueva se acepta solo si puede cumplir su plazo.
- Dinámico de mejor esfuerzo: se intenta cumplir los plazos, sin garantía.

En la semana 9 se ven dos algoritmos concretos, Rate Monotonic y EDF.

## Inversión de prioridades

Supongamos que una tarea de prioridad alta espera un recurso que tiene una de prioridad baja. Si en ese momento una tarea de prioridad media expropia a la baja, la tarea urgente termina esperando a otra menos importante que ella. A esto se le llama inversión de prioridades [1].

Sha, Rajkumar y Lehoczky estudiaron dos soluciones [5]. Con la herencia de prioridad, la tarea que tiene el recurso recibe por un tiempo la prioridad de la que está esperando. El protocolo de techo de prioridad (*priority ceiling*) va más lejos: en el peor caso, el bloqueo dura lo que tarda una sola sección crítica de una tarea de menor prioridad.

## Fuentes

Formato IEEE. Consultadas el 29 de diciembre de 2026.

[1] S. Baskiyar y N. Meghanathan, "A Survey of Contemporary Real-time Operating Systems", *Informatica*, vol. 29, n.º 2, pp. 233-240, 2005. Disponible en: https://informatica.si/index.php/informatica/article/download/36/30

[2] J. A. Stankovic, "Misconceptions about real-time computing: a serious problem for next-generation systems", *Computer* (IEEE), vol. 21, n.º 10, pp. 10-19, oct. 1988. doi: [10.1109/2.7053](https://doi.org/10.1109/2.7053)

[3] K. Ramamritham y J. A. Stankovic, "Scheduling algorithms and operating systems support for real-time systems", *Proceedings of the IEEE*, vol. 82, n.º 1, pp. 55-67, ene. 1994. doi: [10.1109/5.259426](https://doi.org/10.1109/5.259426)

[4] J. A. Stankovic y R. Rajkumar, "Real-Time Operating Systems", *Real-Time Systems*, vol. 28, n.º 2-3, pp. 237-253, 2004. doi: [10.1023/B:TIME.0000045319.20260.73](https://doi.org/10.1023/B:TIME.0000045319.20260.73)

[5] L. Sha, R. Rajkumar y J. P. Lehoczky, "Priority inheritance protocols: an approach to real-time synchronization", *IEEE Transactions on Computers*, vol. 39, n.º 9, pp. 1175-1185, sep. 1990. doi: [10.1109/12.57058](https://doi.org/10.1109/12.57058)
