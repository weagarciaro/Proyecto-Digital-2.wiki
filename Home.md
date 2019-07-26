# REPRODUCTOR WAVes
Carlos Andres Arevalo Rodriguez - Wendy Alejandra Garcia Rojas - Diana Natali Maldonado Ramirez

Este documento se realiza como parte del proyecto final de electronica digital II y busca darle al lector una idea general del funcionamiento de nuestro proyecto y su proceso de diseño e implementacion.

## DESCRIPCIÓN DEL PROYECTO
Diseñar un reproductor .WAV mediante la implementacion del SoC LM32, integrandole los perifericos necesarios para su funcionamiento(pantalla LCD, memoria, botones, parlante o audifono y acelerometro) mediante el uso de diferentes protocolos de comunicacion(SPI, GPI, I2S e I2C) y enlazados con el procesador mediante un bus wishbone.

### PROTOCOLO I2S - SALIDA DE AUDIO
Para la salida del sonido emplearemos el protocolo I2S, y el modulo UDA1334 compatible con este mismo protocolo. El modulo trabajara en modo esclavo en relacion al I2S y al wishbone. La descripcion del hardware del I2S fue realizada en Verilogl, pero la integracion del SoC se realizara en Python.

Para realizar la descripcion del hardware del I2S partimos del hecho de que la caja negra del I2S requiere cuatro entradas y cuatro salidas, en la entrada tenemos reloj de la FPGA (CLK) , una señal de reinicio (reset), los datos que deseamos transmitir (iData) y una señal de habilitacion (enable). Por el lado de la salida tenemos una señal de ocupado (bussy), una señal de 1 bit que esta reproduciendo el modulo (I2S_DATA), el reloj de transmicion (BCLK) y el canal de salida (WSelect), todas las anteriores señales son de 1 bit a excepcion de iData que es de 32 bits.

Para una correcta transmision se requiere de un divisor de frecuencia el cual obtenemos a partir de un contador que funciona con el CLK, la frecuencia que sale de este divisor (TCLK) es la que nos marcara el ritmo de transmision de los datos es decir es BCLK.

Para la transmision de los datos enviamos los primeros 16 bits por un canal y los siguientes 16 bits por el otro, para sincronizar el envio de los bits, trabajamos con el flanco de bajada de nuestro reloj TLCK, y enviamos bit a bit hasta completar la trama.

![](https://scontent-atl3-1.xx.fbcdn.net/v/t1.0-9/67360256_10219710407975412_2511686261836611584_n.jpg?_nc_cat=109&_nc_oc=AQndK6x0EbAHXmaR0PRoS_ZNUOUuANFx5Qu71Dxpan6v18Jn73hW5W3xcskALv73kFs&_nc_ht=scontent-atl3-1.xx&oh=33e49010be2cb1c76620c8eb4eb7e61d&oe=5DA9605A)


#### Enable & Bussy

Enable: Este registro de 1 bit se encarga de habilitar o deshabilitar el modulo.

Bussy: Este registro se muestra el modulo como ocupado mientras no este en flanco en flanco de bajada del Wselect, aprovecha esta señal para ponerse en alto o bajo.

#### Counter Shift Register

A partir del divisor de frecuencia, se recorre la iData con este shift register, y se sacara bit a bit por el i2sbitData cada uno de los datos de reproducción a una frecuencia aceptable para el modulo de audio(i2s). Ademas de este mismo se genera una señal Wselec correspondiente 1, durante la mitad de su ciclo, y a 0 durante la otra mitad del ciclo.


### GPI - BOTONES

Emplearemos para nuestro proyecto únicamente entradas por esta razón el protocolo es GPI y no GPIO. Nuestras entradas serán cuatro botones, tres serán para reproducir una onda cuadrada con diferente frecuencia y el último será para pausar la reproducción.

Este módulo está compuesto de tres partes, un divisor de frecuencia, un submódulo para controlar el efecto de rebote de los botones y el módulo general donde se definen las entradas del módulo (nuestros cuatro botones) y las salidas que son cuatro registros destinados a realizar interrupciones para realizar el cambio entre las diferentes señales o pausar la reproducción. Dichas interrupciones serán explicadas más a fondo en la implementación del SoC.

El divisor de frecuencia nos genera un reloj de 200ms, y este reloj lo usamos en el módulo antirrebote para saber si se hemos oprimido un botón o si fue un error, el módulo antirrebote emplea dos flip-flops para almacenar en un registro si oprimimos el botón, espera 200ms y toma el nuevo valor del registro, si ambos valores son iguales significa que se ha oprimido el boton, pero si por el contrario son diferentes se asume que el boton no fue oprimido.

![](https://scontent-atl3-1.xx.fbcdn.net/v/t1.0-9/67403286_10219710374374572_3264551147871928320_n.jpg?_nc_cat=101&_nc_oc=AQkaFyiIYnEHkMmXV3IBG5-KXEzKd5YjIETuJeA9CormK_L2u2MkuU9LhK1xAU9EtGI&_nc_ht=scontent-atl3-1.xx&oh=700012ba00e24da3334f355d945d642d&oe=5DE4C5F3)


## IMPLEMENTACIóN DEL SoC

Como se menciono anteriormente aunque la descripcion de los modulos se realizo en Verilog, la implementacion del SoC se realizo en python, por medio de la herramienta de Litex, la cual se encarga de enlazar nuestras señales digitales a registros, estos registros serán guardados en la memoria de nuestro microprocesador el cual es el LM32, y estos registros a su vez harán uso del bus whisbone para comunicarse entre procesador, y perifericos. La combinación entre programacion y hardware conforman el siguiente SoC.

![](https://scontent-atl3-1.xx.fbcdn.net/v/t1.0-9/67396247_10219710529498450_7138476658041815040_n.jpg?_nc_cat=101&_nc_oc=AQniQjoU03ep9xnKk0d_R4KuIOM22LDnaWzL-fUAcpEN9sO7zem__d1uvFcc0cjZJ_w&_nc_ht=scontent-atl3-1.xx&oh=bf8d2a730ba6652a50ff987356819307&oe=5DA6AE71)

En software se define la interacción entre botones y audio, ya que cada boton emite una interrupción la cual cambia la frecuencia de la señal que suena, para los botones asignamos la posicion '8', de nuestro registro de 32 interrupciones, y para el audio la '7'. Para el audio la interrupción se encarga de cambiar el valor de los datos tramitidos a traves de iData por medio de una variable de nombre dataA, y en caso de las interrupciones para los botones se encarga de cambiar el estado de una variable de nombre state_player, esta variable state_player se encarga de modificar la frecuencia de reproduccion del dataA, la variable state_player no está sola, ya que se encarga hacer uso de una funcion llamada wait_ms, la cual usa el timer, como un reloj para contar en milisegundos, a partir de esta funcion state_player mantiene los valores de dataA, lo cual al final nos representa un cambio en la frecuencia. Los botones tienen ofrecen cuatro distintas posibilidades.

1: Pausa,dataA=0x00000000 por tiempo indefinido, hasta que se oprima otro boton.

2: Pausa,dataA=0x00000000 y dataA=0x7FFF7FFF por 2500 us cada uno, lo cual en terminos de frecuencia es una onda de 200 hz, hasta que se oprima otro boton.

3: Pausa,dataA=0x00000000 y dataA=0x7FFF7FFF por 5000 us cada uno, lo cual en terminos de frecuencia es una onda de 100 hz, hasta que se oprima otro boton.

4: Pausa,dataA=0x00000000 y dataA=0x7FFF7FFF por 7500 us cada uno, lo cual en terminos de frecuencia es una onda de 66,67 hz, hasta que se oprima otro boton.

Estas frecuencias pueden ser cambiadas facilmente por cualquier futuro usuario, dentro de la carpeta de software se encuentran, en el archivo main.c, si cambia la cantidad de espera en us obtendra distintas frecuencias, ejemplo para una espera de 100 us, obtendra una frecuencia de 10kHz y para una de 1000 us obtendra una de 1kHz



 