>### David Fernando Barragán Hernández, Juan Diego Caicedo Castro, Vanesa García Lopez 
 # Etapa de Diseño
Para la etapa de diseño se tuvo en cuenta la siguiente información proporcionada en el  enunciado del cliente.
Se deben tener en cuenta los siguientes requerimientos para el desarrollo del proyecto: 

![imagen_2022-04-06_203602](https://user-images.githubusercontent.com/62405298/162102739-1a890cd7-221f-4a7f-a176-9759f4686216.png).
_Proceso en estudio_.

##  Diagrama de secuencia del proceso.

![Untitled Diagram drawio](https://user-images.githubusercontent.com/62405298/162227493-21766986-e500-402f-ac41-2c588730e6c1.png)

## Requerimientos del sistema. 

1. Automatizar el proceso utilizando PLC, sensores y actuadores.

2.La automatización debe permitir al operador iniciar el proceso y pararlo en caso de emergencia desde una interfaz HMI (Human Machine Interface)y por medio de interruptores físicos.

3.ElHMI  debe proporcionar en  tiempo  real los  estados de  cada  etapa del  proceso(por  medio  de “animaciones”),de sensores y actuadores(por medio de indicadores luminosos), i.e., un HMI que simule claramente la automatización del proceso. El HMI se debe desarrollaren CODESYS. 

4.Por medio de un prototipo funcional, se debe demostrar al Gerente de la empresa las funcionalidades de la automatización diseñada y desarrollada para el proceso descrito. Para el montaje físico del prototipo, utilice una plataforma que soporte OpenPLC(el cual correrá la lógica Ladder desarrollada), pulsadores, leds y servo motor(es).5.La programación del PLC se debe realizar en lenguaje Ladder y empleando una aproximación de proceso controlado por tiempo.


# Etapa de Desarrollo 

Visualización HMI de CODESYS:

![imagen_2022-04-07_072730](https://user-images.githubusercontent.com/62405298/162198414-438c6ebd-fed1-4913-8fdb-fdea462f48e8.png)

Se desarrolla la declaración de las variables a utilizar en el simulador CODESYS. 
| Nombre de la Variable | Tipo de variable | Descripción | Atributo |
| ------------- | ------------- | ------------- | ------------- |
| Boton_Inicio | BOOL| Iniciar el sistema, variable de entrada | INPUT| 
| Boton_Apagado | BOOL| Bloqueo del sistema en caso de emergencia, variable de entrada| INPUT |
|Motobomba_1 | BOOL | Encendido y apagado de la motobomba | INPUT
|Motobomba_2| BOOL| Encendido y apagado de la motobomba  | INPUT
contador_tiempo_llenado_tanques| TON | Temp. Llenado de tanques 1 y 2 | OUTPUT | 
|guarda_tiempo_lleva_llenado_tanques| TIME | Guarda el tiempo de llenado de los tanques 1 y 2 | OUTPUT | 
|sensor_Nivel_Tanque_1| BOOL | Sensor de nivel lleno del tanque | INPUT |
|sensor_Nivel_Tanque_2| BOOL | Sensor de nivel lleno del tanque | INPUT |
|Valvula_1| BOOL | Abrir y cerrar la válvula | INPUT |
|Valvula_2| BOOL |Abrir y cerrar la válvula | INPUT |
|Valvula_3| BOOL| Abrir y cerrar la válvula | INPUT |
|sensor_Nivel_Tanque_3| BOOL | Sensor de nivel lleno del tanque | INPUT |
|contador_tiempo_llenado_tanque| TON |  Temp. Llenado de tanque 3 | OUTPUT |
|guarda_tiempo_llenado_tanque_principal| TIME | Guarda el tiempo de llenado de los tanque 3 | OUTPUT | 
|Mezcladora| BOOL | Encendido y apagado del motor del mezclador | INPUT |
|contador_tiempo_mezclador| TON| Temp. del tiempo del mezclador encendido | OUTPUT | 
|guarda_tiempo_mezclador| TIME| Guarda tiempo del mezclador al terminar | OUTPUTD | 
|contador_tiempo_vaciar_tanque_principal| TON |Temp. del tiempo para vaciar el tanque 3 | OUTPUT |
|guarda_tiempo_vaciar_tanque_principal| TIME | Guarda el tiempo al vaciar el tanque 3 | OUTPUT |
|contador_times_sistema| CTU | Lleva la cuenta de los ciclos de sistema completo | OUTPUT | 
|cuenta_veces_lleva| INT| Suma la cuenta de los ciclos del sistema | OUTPUT | 
|reinicio| BOOL|  | INPUT |
|reinicio_sys| BOOL| Relay para no pasar energía y reiniciarlo| INPUT |

## Desarrollo del codigo en CODESYS Ladder

![image](https://user-images.githubusercontent.com/62405298/162216959-5bdb72ef-4852-4c7b-80b4-af5e6be4f42a.png)
![image](https://user-images.githubusercontent.com/62405298/162216452-7446ef3a-14ff-4a10-a18d-6f3983f0c5b7.png)
![image](https://user-images.githubusercontent.com/62405298/162216568-f2ab067f-1193-46c7-add1-1c4dfb82bdb2.png)
![image](https://user-images.githubusercontent.com/62405298/162216690-96f3ee75-a403-4b31-84ce-03e85d2993fb.png)

## Desarrollo del código en OpenPLC
![image](https://user-images.githubusercontent.com/62405298/162238061-7adf6311-f412-410f-aecb-d9c3055a1e85.png)
![image](https://user-images.githubusercontent.com/62405298/162238124-f8d5445f-f17b-4b29-b60f-c60166724a3b.png)
![image](https://user-images.githubusercontent.com/62405298/162238157-ccb649e9-3dc9-48f8-9381-9fdd8bcd5a2f.png)
![image](https://user-images.githubusercontent.com/62405298/162238180-dae2697e-8f19-4ac0-91d3-c9283b1fe88f.png)


# Etapa de Implementación 

## Demostración de circuito electrónico con Arduino 

Propuesta grafica realizada en Tinker CAD para la demostración del circuito electrónico con Arduino.

 
![image](https://user-images.githubusercontent.com/62405298/162230365-07badc9e-7d48-4cda-b0dc-9bd2db25712c.png)

## Montaje físico del circuito electrónico

![image](https://user-images.githubusercontent.com/62405298/162238236-5e65ac9d-c121-41a1-a04a-f541dc335b9d.png)
![image](https://user-images.githubusercontent.com/62405298/162237011-a70513ef-3d67-47b5-8409-5c147ff5faa5.png)

Al terminar el montaje se conecta la placa Arduino al computador y se ejecuta.

