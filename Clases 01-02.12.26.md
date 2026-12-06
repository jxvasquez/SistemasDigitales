1. Fundamentos de RTOS y ESP32 (diapositivas 3 a 7)

Un RTOS (sistema operativo de tiempo real) es un sistema operativo muy pequeño para microcontroladores que atiende lo urgente primero y siempre a tiempo. La presentación aclara que no acelera el procesador; lo que aporta es que el comportamiento sea predecible.

Windows o Linux reparten el tiempo "un poco para cada programa". Un RTOS reparte por prioridades y garantiza un tiempo de respuesta máximo. La presentación lo compara con un buffet y una sala de urgencias, donde se atiende primero al más grave.

En el superloop (setup()/loop()) todo va en fila y delay() bloquea el programa, así que una pulsación de botón se pierde porque solo se revisa cada ~2 s. Con FreeRTOS el mismo programa se divide en 3 tareas independientes y el botón se revisa cada 20 ms.

FreeRTOS lo creó Richard Barry en 2003, es de AWS desde 2017 con licencia MIT, ocupa entre 5 y 10 KB y viene incluido en el ESP32. El chip tiene dos núcleos: el Core 0 (PRO_CPU) maneja Wi-Fi y Bluetooth, y el Core 1 (APP_CPU) ejecuta tu setup() y loop().

2. Arquitectura RTOS (diapositivas 8 y 9)

Tareas: se crean con xTaskCreate() o con xTaskCreatePinnedToCore(), que la fija a un núcleo. Cada tarea tiene su propia pila (LIFO).
Planificador: siempre le da el procesador a la tarea lista con más prioridad.
Estados de una tarea: Running, Ready, Blocked y Suspended. vTaskDelay() duerme solo esa tarea; delay() congela todo.
Colas (xQueueSend / xQueueReceive): pasan datos entre tareas de forma segura, copiando el dato y en orden FIFO.
Mutex (xSemaphoreTake / xSemaphoreGive): funciona como una llave para compartir un bus como I2C o SPI. Sin él, los datos se corrompen.

3. UART (diapositivas 10 a 15)

Es una comunicación asíncrona punto a punto, sin cable de reloj, en la que ambos lados acuerdan antes el baud rate. Cada byte viaja con un bit de Start, 8 bits de datos, un bit de paridad y un bit de Stop. Las líneas TX y RX van cruzadas y la tierra (GND) común es obligatoria.

El ESP32 tiene 3 UART:
UART0: monitor serie.
UART1: choca con la memoria flash, hay que reasignarla.
UART2: para periféricos externos.
Con la GPIO Matrix, casi cualquier pin puede ser TX o RX.

Usos: depuración, GPS, sensores y comunicación con otro microcontrolador.
Ventajas: solo necesita 2 cables y es full-duplex.
Desventajas: conecta solo 2 dispositivos y es sensible al ruido y a la distancia.

4. I2C (diapositivas 16 a 19)

Es un bus síncrono de 2 hilos, SDA (datos) y SCL (reloj), más GND. Usa una arquitectura Controller/Target con direcciones de 7 bits (de 0x00 a 0x7F), y solo responde con un ACK el Target cuya dirección coincide. Como el bus es open-drain, necesita resistencias pull-up. Los pines por defecto son GPIO21 (SDA) y GPIO22 (SCL), y se pueden reasignar. Trabaja a 3.3 V, así que con módulos de 5 V hay que tener cuidado.

Ventajas: ahorra pines y permite varios sensores en el mismo bus.
Desventajas: conflictos si dos dispositivos tienen la misma dirección, menor velocidad (100 o 400 kHz) y sensibilidad a cables largos.

5. SPI y comparativa (diapositivas 20 a 22)

SPI es un bus síncrono full-duplex de alta velocidad que usa SCLK, MOSI, MISO y un CS por periférico. El dispositivo activo es el que tiene su CS en bajo (LOW).

Pines en el ESP32:
VSPI: 18, 19, 23 y 5.
HSPI: 14, 12, 13 y 15.

Usos: microSD, pantallas TFT, RFID e IMU.

En la comparativa, UART es la más sencilla de conectar, I2C la que más pines ahorra y SPI la más rápida, aunque usa más GPIO y no tiene ACK nativo.

Conclusión (diapositiva 23): FreeRTOS divide el proyecto en tareas predecibles que no se bloquean con delay(). UART sirve para depurar, I2C ahorra pines cuando hay varios sensores y SPI da la máxima velocidad.

Extra: RTOS explicado

Piensa en el ESP32 como una cocina con varios cocineros (las tareas) y un jefe de cocina (el planificador). Cada cocinero tiene una prioridad, y si entra un pedido urgente, como la pulsación de un botón o una alarma, el jefe pausa al menos importante para atenderlo. El RTOS garantiza que la tarea crítica nunca espere más de cierto tiempo máximo. A eso se le llama ser determinista, y por eso se usa en airbags, drones o marcapasos.

Cuando una tarea llama a vTaskDelay(), pasa a Blocked y deja la CPU libre para las demás, mientras que un delay() en el superloop para todo el programa. Las tareas se pasan datos con colas: una lee la temperatura y la mete en la cola, y otra la saca para mostrarla en pantalla. Si dos tareas necesitan el mismo bus I2C, se turnan con un mutex para no mezclar los bits. En el ESP32, además, el núcleo 0 lleva el Wi-Fi y el Bluetooth y el núcleo 1 tu código, así la red no interrumpe tu programa.
