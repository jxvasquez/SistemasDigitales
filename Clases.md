# Microcontrolador y arquitectura
Sistema embebido: ejecuta una sola tarea en tiempo real
Microcontrolador: 
- Computadora que cumple una sola funcion. Compuesta por CPU-MEMORIA-PERIFERICOS (E/S) en un solo circuito integrado.
- Bajo consumo, control dedicado, costo bajo, memoria interna.
Micropocesador:
- Solo cpu, memoria externa, costo alto-medio, consumo alto-medio, proposito general como pc o servidores, velocidad alta
Los microcontroladores tienen valores 1 y 0 logicos dependiendo de la configutacion tienen rangos logicos establecidos
1 logico: 5V-3,6V -> activacion
0 logico: 3,5V-0V -> apagado
El microcontrolador trabaja maximo a 32 bits donde hace sus registros.
Logica Secuencial: tiene memoria
Logica Combinacional: no tiene memoria
# Buses
 bus de direcciones: donde se guarda la informacion  
 bus de datos: lelva la informacion
 bus de control: leer o escribir
  cada bus tiene su propio proposito
 Flip-Flop: dispositivo lleno de compuertas logicas las cuales estan llenas de transistores
 ## Dentro de la cpu
 ALU: unidad aritmetidoc logica, suma resta, y hace AND, OR, XOR, compuesta por compuertas
 REGISTROS:  casilleros internos rapidos. el AVR tiene 32: r0 a r31, unidad de almacenamiento
 UNIDAD DE CONTROL: lee cada instruccion y decide que hacer
 CONTADOR DE PROGRAMA PC: GUARDA LA DIRECCION DE LA SIGUIENTE INSTRUCCION
NUCLEO (core); es una CPU completa

La cpu repite 3 pasos al ritmo del reloj

Buscar->Decodificar->Ejecutar->Buscar
Reloj: 16MHz 16 millones de pulsos por segundo. Cada pulso dura 62.5ns.

Buscar: trae la instruccion desde la memoria
Decodificar: entender que pide
Ejecutar: hacerlo
# Del pc al microprocesador
la computadora lee numeros binarios, pulsos; las personas leen en hexadecimal
Hexadecimal: Diseños de paginas, etc
Octal: Lenguaje linux
Binario: Pulsos electricos

CPU:
Uniad de central de procesamiento, el microprocesador tambien se conoce como procesador, es el ccerebro de la maquina

Memoria:
Existen varios tipos de memoria, volatiles y no volatiles.
Se almacenan con flip-flops compuestos por compuerta y tansistores y silicio
Los buses transportan registros.

## Perifericos
GPIO:
- Pone un pin en 1 o 0, sirve tambien para leerlo
Timer:
- Cuenta los pulsos para medir el tiempo
Interrupcion:
- Avisa a la CPU que ocurrio un problema
## Herramientas del microcontrolador
LDI: carga inmediatamente
ADD: suma dos registros
SBI: escribe un 1 en un indice en cierto registro
CBI: escribe un 0 en un indice en cierto registro
RJMP: salto de linea
El lenguaje C escribe el desarrollador, el ensamblador entiende "SBI 0x05,5" Y LA MAQUINA RECIBE BITS QUE INDICAN CUAL ACTIVAR, DONDE GUARDARy que va a guardar, finalmente, los pulsos es la energia que recibe la maquina

# Bits y leds
Direccion: 0x25
Dato: 0010 0000
Tipo: Escritura
Registro PORT B (dir 0x25)
0010 000

DDRB: Direccion: entrada o salida, bit en 1 entrada, bit en 0 salida
PORTB: Salida: valor que sale. Entrada: actuva pullup
PIN B Lee el voltaje real del pin
ejemplo:
DDRB=1 -> salida (todo el puerto b sera salida)
- PORT B = 0 -> 0V
- PORT B = 1 -> 5V
DDRB=0 -> entrada
- PORT B = 0 -> Activa altaimpedancia -> aislamiento de pin: conexion de sensores sensibles como el de temperatura (sensores analogicos)
- PORT B = 1 -> resistencias pull-up la cual envia constantemente un 1 logico, pull down envia un 0 logico

# CAPAS de abstracion

Codigo > core arduino-ESP32 > espressif > registros - hardware

Pines de Strapping:
GPIO 0: btn Boot, baja al arrancar -> modo carga
GPIO 2: tiene el LED azul de la placa > bajo o al aire para cargar
GPIO 12: Alto arranca > flash a 1,8V. La placa no arranca

uint8_t sin signo: 204
int8_t con signo (bit alto) = -52

# Temporizadores de Hardware
Nro de GPIO es nombre
25 pines GPIO
34 pines en total del ESP32
los GPIO 34-39 son solo entrada
el temporizador es un circuito dentro del microcontrolador que cuenta pulsos del reloj
delay -> espera sin hacer nada
milis -> pregunta si ya paso en cada vuelta del reloj
temporizador -> avisa la hora exacta cuando ya paso algo
contador -> es un registro del temporizador, se almacena en bits; le suma 1 en cada pulso
Temporizador agrega 1 en cada pulso al contador y avisa cuando una tarea terminó

Reloj del temporizador
Reloj -> señal q sube y baja a ritmo fijo. Cada subida es un pulso 
ABP-> bus de perifericos del ESP32. Su reloj de 90 MHz es el q llega a los temporizadores
La CPU se comunica con perifericos del circuito a 80MHz los cuales son 80 millones de pulsos. 

El prescaler
Es un divisor que deja pasar al contador solo 1 de cada N pulsos
N -> valor definido
Si el valor de N es pequeño, los ticks son cortos y se usa menos memoria
Cuando el valor de N es grande los ticks son largos y se usa mas memoria

Resolucion:
es lo que dura un tick
Formula:
$Resolucion = 1/f$
f=ticks por segundo

Alarma: tiempo que avisa el temporizador, numero que se guarda en un registro. Cuando el contador lo alcanza, el temporizador genera un aviso.
$tiempo = alarma X resolucion$
$alarma = tiempo X frecuencia$
el temporizador es un periferico o un circuito integrado

