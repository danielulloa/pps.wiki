# Instrumentos
## Metrel MI 2092
Es un analizador de calidad de energía que puede ser operado a baterías o a tensión de red. El cargador de baterías está integrado en el instrumento, por lo tanto solo es necesario conectarlo a la red mediante el cable de alimentación provisto, para verificar el nivel de batería se debe girar la perilla, ubicada a la derecha del panel frontal, hacia la posición CONFIG. Antes de realizar una medición se debe elegir y configurar el método de medicion:

* 4 hilos, 3 fases y neutro
* 3 hilos, 3 fases
* Aaron, 3 fases

Para configurar el instrumento primero se elegir la opcion SYSTEM dentro del modo CONFIG, presionar ENTER e ingresar la contraseña, por defecto, "LEFT SELECT RIGHT ENTER". Esto corresponde a presionar los botones "flecha izquierda", "select", "flecha derecha" y "enter". El instrumento confirmará que la contraseña es correcta y permitirá acceder a los menúes restantes. Utilizar "flecha abajo" para descender por la estructura del menú hasta la opción METER. El método se elige en la opcion que se llama "connection", presionar SELECT y utilizar las flechas izquierda y derecha hasta que visualice el método deseado, presionar ENTER para guardar y luego ESC para volver al menú anterior.

### Modos de Operación
El instrumento tiene 5 modos de operación:

1. SCOPE : Osciloscopio, permite visualizar formas de onda de los pares tensión y corriente de cada fase (L1, L2, L3) y también la terna de tensiones (3U) o la terna de corrientes (3I), según el método elegido son las formas de onda que están disponibles. La tecla SELECT alterna las formas de onda, para escalar las tensiones utilizar las flechas izquierda y derecha, para escalar las corrientes utilizar las flechas arriba y abajo.
2. METER : Medidor, muestra las cantidades medidas del sistema trifásico, voltaje de fase RMS, corriente de fase RMS, potencias activa, aparente y reactiva, factor de potencia, angulo entre la tensión y la corriente, voltaje entre fase y fase RMS, potencias totales activa, aparente y reactiva, factor de potencia total del sistema, frecuencia del sistema y corriente de neutro.
3. SPECTRUM : Análisis de armónicos, la pantalla muestra el resultado de realizar la FFT de las señales. La escala es automática, con las flechas se puede elegir un armónico y mostrar su valor absoluto y frecuencia. Con la tecla SELECT se puede elegir la señal de entrada deseada (U1, I1, U2, I2, U3, I3)
4. ENERGY : Contador de energía, muestra en tres regiones la energía activa, energía reactiva capacitiva y energía reactiva inductiva. En la región LAST IP se muestra la energía positiva y negativa si se está realizando un Data Logging.
5. RECORD : Data logging, permite grabar datos y configurar los parámetros de la grabación. Para comenzar una grabación presionar SELECT, ingresar la contraseña, presionar enter luego de la confirmación para iniciar.

### Conexión a PC
Al conectar el instrumento a la computadora es posible realizar las mismas configuraciones que están disponibles mediante los menúes pero con una interfaz gráfica más amigable. Es posible descargar los datos que fueron almacenados durante el Data Logging y generar reportes con gráficas y tablas.

Para poder utilizar el software Power Link v1.53 en un sistema operativo moderno es necesaria una máquina virtual corriendo Windows 8.1 de 32bits o anterior. En Oracle VM VirtualBox es posible compartir un puerto serie entre el sistema operativo Host y el Guest, en las opciones de la máquina ir a la opción Serial Ports y configurar de la siguiente manera si se utiliza el puerto serie integrado en la placa madre de la computadora:
![imagen](https://user-images.githubusercontent.com/25185005/162502913-8a6a9eb4-a944-4a12-90b8-e5a8eb3a94a1.png)

Si se utiliza un conversor USB-RS232, se recomienda uno que utilice el circuito integrado CH341, elegir el puerto correspondiente en "Port Number".

Una vez instalado Power Link, al ejecutarlo se presentará la siguiente ventana inicial:

![imagen](https://user-images.githubusercontent.com/25185005/162503823-f992eaf7-c2e1-4aef-abe5-f8d030b3713d.png)


![imagen](https://user-images.githubusercontent.com/25185005/162502360-42523c8c-69cd-46ba-90cd-417ac24e99fa.png)

Para configurar el puerto en Power Link dirigirse a Config>Serial Port, se abrirá la siguiente ventana:

![imagen](https://user-images.githubusercontent.com/25185005/162502517-12b95aea-72e7-42b6-b377-ecdeeaa9ec43.png)

Elegir COM2 y 9600.

Presionar Remote Start para comenzar la conexión con el instrumento. Si se pulsa Download se descargan los datos almacenados por el Data Logger, mientras que Settings permite configurar el instrumento. Direct Link permite utilizar la pantalla de la computadora como osciloscopio
