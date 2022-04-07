> # Etapa de Diseño
Para la etapa de diseño se tuvo en cuenta la siguiente información proporcionada en el  enunciado del cliente.
Se deben tener en cuenta los siguientes requerimientos para el desarrollo del proyecto: 

![imagen_2022-04-06_203602](https://user-images.githubusercontent.com/62405298/162102739-1a890cd7-221f-4a7f-a176-9759f4686216.png).
_Proceso en estudio_.

1. Automatizar el proceso utilizando PLC, sensores y actuadores.

2.La automatización debe permitir al operador iniciar el procesoy pararlo en caso de emergenciadesde una interfazHMI (Human Machine Interface)y por medio de interruptoresfísicos.

3.ElHMI  debe proporcionar en  tiempo  real los  estadosde  cada  etapadel  proceso(por  medio  de “animaciones”),de sensores y actuadores(por medio de indicadores luminosos), i.e., un HMI que simule claramente la automatización del proceso. El HMI se debe desarrollaren Codesys. 

4.Por medio de un prototipo funcional, se debe demostrar al Gerentede la empresalas funcionalidades de laautomatización diseñaday desarrolladapara el proceso descrito.Para el montaje físicodel prototipo,utilice unaplataforma que soporte OpenPLC(el cual correrá la lógica Ladderdesarrollada), pulsadores, leds y servo motor(es).5.La programación del PLC se debe realizar en lenguaje Laddery empleando una aproximación de proceso controlado por tiempo.


# Etapa de Desarrollo 

Visualización HMI de CODESYS:

![imagen_2022-04-07_072730](https://user-images.githubusercontent.com/62405298/162198414-438c6ebd-fed1-4913-8fdb-fdea462f48e8.png)

Propuesta grafica realizada en tinker cad para la demostración del circuito con Arduino. 
 
![imagen_2022-04-06_203026](https://user-images.githubusercontent.com/62405298/162102155-785f90cc-2d95-4bce-afe4-8fc7d7245467.png)
_Prototipo físico_

Se desarrolla la declaración de las variables a utilizar en el simulador CODESYS. 
| Nombre de la Variable | Tipo de variable | Descripción | 
| ------------- | ------------- | ------------- |
| Boton_Inicio | BOOL| Iniciar el sistema, variable de entrada |
| Boton_Apagado | BOOL|Bloqueo del sistema en caso de emergencia, variable de entrada|
|Motobomba_1 | BOOL ||
|Motobomba_2| BOOL||
contador_tiempo_llenado_tanques| TON ||
|guarda_tiempo_lleva_llenado_tanques| TIME ||
|sensor_Nivel_Tanque_1| BOOL ||
|sensor_Nivel_Tanque_2| BOOL ||
|Valvula_1| BOOL ||
|Valvula_2| BOOL ||
|Valvula_3| BOOL||
|sensor_Nivel_Tanque_3| BOOL ||
|contador_tiempo_llenado_tanque| TON  ||
|guarda_tiempo_llenado_tanque_principal| TIME ||
|Mezcladora| BOOL ||
|contador_tiempo_mezclador| TON||
|guarda_tiempo_mezclador| TIME||
|contador_tiempo_vaciar_tanque_principal| TON ||
|guarda_tiempo_vaciar_tanque_principal| TIME ||
|contador_times_sistema| CTU ||
|cuenta_veces_lleva| INT||
|reinicio| BOOL||
|reinicio_sys| BOOL||

Desarrollo de código en CODESYS

![image](https://user-images.githubusercontent.com/62405298/162216360-46a18215-bb52-4e86-aaca-0a7a2ae9be3a.png)
![image](https://user-images.githubusercontent.com/62405298/162216452-7446ef3a-14ff-4a10-a18d-6f3983f0c5b7.png)
![image](https://user-images.githubusercontent.com/62405298/162216568-f2ab067f-1193-46c7-add1-1c4dfb82bdb2.png)
![image](https://user-images.githubusercontent.com/62405298/162216690-96f3ee75-a403-4b31-84ce-03e85d2993fb.png)


# Etapa de Implementación 



## Demostración de circuito en Arduino 

