**Welcome to the 2023‐A3‐ROS‐ESP32 wiki!**
# **🖋️ Acá van los updates de la bitácora UwU**
## Semana del 11 de Septiembre
Investigamos sobre la portación de micro ROS a ESP32.

Estuvimos viendo que materiales íbamos a necesitar y organizamos los pasos a seguir.

Organizamos las tareas a realizar, hicimos un diagrama de GANTT : 
![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/2f710061-6bcc-4fca-9eac-ae83b4eee6e9)


Encontramos un libro que nos ayudo con la investigación: Koubaa, A. (Ed.). (2023). Robot Operating System (ROS): The Complete Reference (Volume 7). College of Computer Science and Information Systems, Prince Sultan University, Riyadh, Saudi Arabia. Springer Nature Switzerland AG.

Estamos leyendo el manual oficial de ESP32 de espressif: https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf

Estuvimos mirando un par de videos de youtube: 
* https://www.youtube.com/watch?v=F321087yYy4&ab_channel=DigiKey
* https://www.youtube.com/watch?v=RdbH1-_UMBQ&ab_channel=RoboFuntastic


## Semana del 18 de Septiembre
Investigamos y documentamos acerca de ESP32, requerimientos energéticos, antena WIFI, configuración de puertos, entre otros.

Estuvimos intentando de hacer la portación de ROS.

Nos encontramos con un par de dificultades con utilizar una maquina virtual como un agente ROS. 

Aca un documento con el sufrimiento vivido en la instalación de micro ROS: pdf

....

Logramos cargar un código de micro ROS llamado int32_publisher dentro del ESP32

(link a tutorial: https://github.com/micro-ROS/micro_ros_espidf_component )

![Screenshot from 2023-09-23 12-56-02](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/00c491fc-2de4-4c83-ba30-dc836437cab1)


Creamos las ramas:

![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/e5727ba7-664f-4e1b-a8d7-fb9d7200efdc)


## Semana del 25 de Septiembre
Continuamos con la portación de microROS a ESP32, ya viendo era posible hacerlo en una maquina virtual habiendolo hecho en una PC con PopOS.

Investigamos un poco mas de la interfaz web para realizar el joystick para el movimiento del auto.

## Semana del 2 de Octubre
Se logro la portación de microROS a ESP32 usando códigos de ejemplo provistos por la libreria.

Estamos leyendo los ejemplos para entender mejor el funcionamiento de microROS.

Logramos genera un ejemplo de pagina web utilizando el siguiente codigo:

![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/d8077e92-803a-4893-8796-e41e4cb758ee)

Obteniendose algo muy simple:

![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/6214703f-a55d-4959-bfac-e83814e48491)

Logramos un formato mas lindo:

![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/5b95a0e5-1393-4ed1-aa42-90d269171a15)

Creamos mas ramas y subimos el codigo de la página web:

![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/fa4ebfba-ce4a-4c6f-9ecd-694751461fc2)

pusheamos todo al git:

![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/f58d55f6-0f26-4812-b136-7bbd26db7fad)

merge con rama develop:

![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/21c9552c-4638-4ae1-8d81-57271e1c8a52)


## Semana del 9 de Octubre

* Investigamos del uso de pines de propósito general (GPIO) del ESP32 dentro de la extensión de ESPRESSIF. Leímos la siguiente guía: https://embeddedexplorer.com/esp32-gpio-tutorial/ 

* Analizamos los distintos ejemplos disponibles para el manejo de tópicos de un nodo microROS, utilizamos el siguiente link: https://github.com/uLipe/microROS-esp32-fun/tree/master

* Analizamos el uso de la consola ROS2 para publicar manualmente información en los tópicos disponibles, utilizamos el link: https://roboticsbackend.com/ros2-topic-cmd-line-tool-debug-ros2-topics-from-the-terminal/

* Por último, hicimos la prueba de encender y apagar un LED, el cual se puede observar en el siguiente video subido a youtube: https://youtu.be/FwCSLoq9AoY?si=uY-M7wjv_K6fgwtN


## Semana del 16 de Octubre

Estuvimos investigando el backend de la pagina web que va a controlar el auto y prender dos Leds. 

Logramos levantar el servidor en un localhost y a través de la IP local acceder a través de un celular u otra computadora.

Utilizamos el siguiente código:
![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/113917101/f7ab3769-03c7-42ab-8ebf-223f90a79a37)

Logramos prender y apagar un LED con una simple página web conectada al agente microROS, aquí hay un video demostrando lo logrado: https://www.youtube.com/watch?v=gTUDyCnPE6I

Utilizamos los siguientes enlaces para lograr lo que se ve en el video:

* Librería utilizada para la comunicación de la página: https://github.com/RobotWebTools/roslibjs/tree/develop

* Documentación de ROS bridge: https://wiki.ros.org/rosbridge_suite/Tutorials/RunningRosbridge

* Uso de ROS bridge con ROS2: https://foxglove.dev/blog/using-rosbridge-with-ros2

* Ejemplo de express con ROS: https://github.com/woshidag/ros-express/blob/master/index.js

* Documentación express js: http://expressjs.com/en/4x/api.html#req

Además, pusheamos los cambios del feature al repositorio en la rama develop.


## Semana del 23 de Octubre

Investigamos sobre el pwm en ESP32 para la implementación en los motores dados por la cátedra. Así comenzamos a mover el autito.

Utilizamos la siguientes librerías para la investigación: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/mcpwm.html

## Semana del 30 de Octubre 

Implementamos un suscriptor de tópico dentro de micro ROS para recibir las coordenadas X e Y del joystick, para eso utilizamos un tipo de mensaje estándar llamado "Vector 3": https://docs.ros.org/en/melodic/api/geometry_msgs/html/msg/Vector3.html

Implementamos el joystick dentro de nuestra interfaz web, logrando hacer que cada vez que se modifique su estado se publiquen las nuevas coordenadas en el mismo tópico que esta escuchando nuestra ESP32. 

Para la creación del joystick utilizamos la siguiente referencia: https://www.instructables.com/Making-a-Joystick-With-HTML-pure-JavaScript/

Por último testeamos el funcionamiento de las librerías PWM en nuestra ESP32.

Utilizamos el siguiente subscriptor al tópico de las velocidades del motor:
![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/74282241/bd6067d1-9e1b-41b9-90a2-abf9744b5b5d)

Agregamos que del lado del cliente se realize el pre-procesamiento de coordenadas a velocidades de motor: 
![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/74282241/8b515efd-fd4b-4a11-845b-3caf746cafc2)

Por último testeamos el funcionamiento del mismo en un ambiente controlado:
https://youtube.com/shorts/TSA_1KL3Y0A?si=553IGrpWMCNGsesD

## Semana del 6 de Noviembre

Investigamos sobre la implementación del ultrasonido en el auto para prevenir que se choque con objetos a menos de medio metro.

Implementamos el ultrasonido, aunque se nos esta presentando una dificultad a la hora de hacer que tres tópicos funcionen a la vez (los motores, el LED y el ultrasonido).

## Semana del 13 de Noviembre

Fuimos a comprar los materiales para hacer la PCB. 

Investigamos el tema de los tópicos, porque no se podían usar mas de dos, intentamos enviar un string con toda la información necesaria en un solo tópico.

## Semana del 20 de Noviembre

Terminamos de hacer el diseño de la PCB. Empezamos a soldar los componentes en la placa.

Además, investigamos sobre el uso de memoria de las tareas del ESP32 y el uso de memoria de microROS; para no enviar un string.

Nos basamos en las siguientes fuentes:
* https://micro.ros.org/docs/concepts/benchmarking/memo_prof/
* https://micro.ros.org/docs/concepts/rtos/comparison/
* https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/kconfig.html

De esta forma podemos ver si el limitante de suscriptores se debe a un tamaño de pila asignado a ala tarea inferior al necesario.

## Semana del 27 de Noviembre

Terminamos de soldar el PCB. En las siguientes imagenes se puede observar el autito con la PCB incluida:

![Imagen de WhatsApp 2023-11-28 a las 17 19 02_a74532f8](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/bf6e0ea1-459f-4f13-a452-9f0c2657c3a0)

![Imagen de WhatsApp 2023-11-28 a las 17 19 05_22bf8a3e](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/cdfd7c9a-088e-4656-b993-b1c10fd7d5dc)

Investigando mas a fondo el tema de la pila, nos encontramos que este no era el problema, sino que hay dos valores que contienen la cantidad de publicadores y la cantidad de suscriptores que ya vienen por defecto. Estos los sobreescribimos en el codigo, buildeando de nuevo todo. Entonces pudimos resolver el problema de la cantidad de tópicos. 

Utilizamos el siguiente recurso para descubrir esto:
* https://micro.ros.org/docs/tutorials/advanced/microxrcedds_rmw_configuration/
* https://github.com/micro-ROS/micro_ros_setup/issues/180

En la siguiente imagen se puede observar los valores modificados:
![Imagen de WhatsApp 2023-11-29 a las 01 26 40_0693f481](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/8b13346b-69e9-47e8-b736-0fda6e13b975)

Actualizamos la interfaz web:
![image](https://github.com/tpII/2023-A3-ROS-ESP32/assets/89547839/9c7af7f4-1ff9-48e9-9715-a88e7c0da4dd)

## Semana 4 de Diciembre 
Finalización del proyecto. 
Entrega de informe final.
Creación del Realesce. 