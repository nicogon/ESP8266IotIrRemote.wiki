# Wiki del proyecto
##Configuracion del entorno
agregar


## Reseteo
Se borra la configuracion de wifi y comandos si se aprieta el pulsador de la plaqueta a la misma vez que se conecta el cable usb

## Arquitectura web
Se orienta a microservicios JSON los cuales se comunican con una "Single page" programada con jquery/boostrap

## Rutas Web

Accesibles por 192.168.1.1 en wifi AP mode
o iot.local si esta conectado a la red wifi

### /wifilist
devuelve un json con los wifi disponibles

### /status
devuelve un json indicando si esta conectado a un wifi y si tiene los codigos guardados

### /guardarwifi
hay que pasarle por comando post o get primero el ssid y luego la contraseña. El orden importa (no interpreta el nombre del atributo, si el orden) ej /guardarwifi?salkdjaskdjl=nico&pass=123 es lo mismo que decir /guardarwifi?ssid=nico&miauuuuuuuuu=123

### /emitir
Se le pasa por comando post o get el comando PRENDER o APAGAR (respetar mayusculas)
Ej /emitir?comando=PRENDER

 
### /guardarcodigo 
Recibe como parametro el codigo a guardar (PRENDER o APAGAR) y contesta con un ok cuando el comando fue guardado o con error si hubo un problema (Ejemplo un timeout a los 15 seg) 


##Pendientes

1. Limpieza de codigo
2. Pagina y funcionabilidad para las reglas por tiempo
3. Manejo de errores y actualizacion cada tanto del  la libreria de tiempo
4. Posibilitar la comunicacion con un servicio MQTT externo 

5.Si sobra tiempo panel de configuracion del mqtt 


### 3.
Las reglas se tienen que guardar como un archivo .regla sobre el file sistem del embebido usando las funciones de SPIFFS.
El contenido de la misma sera el siguiente formato
accion-horas-minutos-repite o es unica vez(1 o 0)-Lunes (1 o 0) - M - m - j - v - s - d
Ej
de lunes a viernes a las 2  y cuarto de la mañana apagar el aire acondicionado
APAGAR-2-15-1-1-1-1-1-1-0-0
Un timer que se ejecute una vez por minuto leera todos los archivos terminados en .regla y evaluara si tiene que ejecutar la accion o no.

ruta 
/guardarRegla?accion=####&hora=##&minutos=##&repite=#&L=#&M=#&MI=##&J=#&V=#&S=#&D=#

/listarReglas 
devuelve lista json con las reglas 



