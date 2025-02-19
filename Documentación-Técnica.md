# 1. Resumen General

## Motivación del proyecto

Los ríos son un pilar fundamental de la riqueza natural de Colombia, desempeñando un papel clave en la biodiversidad, el equilibrio ecológico y el desarrollo económico del país. Representan una fuente invaluable de recursos, no solo en términos de abastecimiento de agua, sino también en actividades como la **pesca, el turismo y el transporte de mercancías**.  

Gracias a su importancia, muchas poblaciones y asentamientos han surgido a lo largo de sus riberas, estableciendo una estrecha relación entre las comunidades y estos cuerpos de agua.  

Sin embargo, esta cercanía también conlleva **riesgos significativos**, especialmente debido a las frecuentes lluvias que afectan diversas regiones del país. Las **precipitaciones constantes** pueden provocar el aumento del caudal de los ríos, generando **desbordamientos e inundaciones** que ponen en peligro la vida de las personas y sus viviendas.  

A lo largo de los años, estos eventos han causado **pérdidas humanas y materiales considerables**, evidenciando la necesidad de contar con mecanismos efectivos de **monitoreo y prevención**.  


## Justificación

* Para abordar este problema, se ha desarrollado un sistema  funcional que permite la monitorización y detección en tiempo real de crecidas en ríos. El sistema emplea sensores de ultrasonido y de lluvia, junto con un buzzer para alertar sobre el aumento crítico del nivel del agua. Se prioriza una notificación in situ mediante alarmas físicas y una visualización en tiempo real, sin depender de redes de telecomunicaciones.



## Estructura de la documentación

* Esta documentación presenta el proceso de diseño, desarrollo, implementación y validación del sistema, incluyendo su arquitectura, restricciones de diseño, configuración experimental, resultados y posibles mejoras futuras.

# 2. Solución Propuesta
## Restricciones de Diseño

* **Técnicas:** El sistema debía ser autónomo y no depender de internet o redes de comunicación para su funcionamiento.

* **Económicas:** Se buscó utilizar componentes accesibles como Arduino, sensores de ultrasonido y de lluvia, y un buzzer para alertas.


* **Espacio:** El prototipo debía ser compacto y resistente a condiciones de humedad y exposición prolongada.

* **Escalabilidad:** Si bien el prototipo funciona para un área específica, el diseño permite adaptaciones para monitorear múltiples ríos.

* **Temporales:** Dado que se requería un desarrollo rápido, se priorizó una arquitectura simple pero efectiva.

## Arquitectura Propuesta

El sistema consta de los siguientes módulos:

1.Módulo de Sensado:

> * Sensor de ultrasonido: Mide la distancia entre el sensor y el nivel del agua.

> * Sensor de lluvia: Detecta la presencia y cantidad de precipitación.

2. Módulo de Procesamiento:

> * Arduino: Recibe y procesa las señales de los sensores, comparándolas con umbrales críticos predefinidos.
3. Módulo de Alerta:

> * Buzzer: Activa una alarma sonora en caso de crecida del agua.


*  Diagrama de bloques (hardware y software)

## Desarrollo Teórico Modular

###  Criterios de diseño establecidos
* Niveles de Alerta según la Medición del Sensor
* * Alerta alta 🚨: Si la distancia detectada por el sensor es menor a 6 cm, se activa una señal de emergencia.
* * Alerta media ⚠️: Si la distancia está entre 6 cm y 10 cm, se activa una alerta preventiva.
Alerta baja 🟢: Si la distancia es mayor a 10 cm, no se activa ninguna alarma.
* Escalado del modelo
* * El sensor de ultrasonido se colocó a 2 cm del tope del contenedor.
* * A escala del modelo, 2 cm representan 1 metro en la realidad, por lo que el umbral de desbordamiento en la simulación equivaldría a un incremento de 1 metro en un río real.
 * Ubicacion de sensores
* * El sensor de ultrasonido debía estar ubicado en una zona estable y protegida contra interferencias externas como el viento o reflejos de la superficie del agua.
* * El sensor de lluvia debía estar expuesto a la intemperie para captar de manera precisa la cantidad de precipitación.

* Activacion del buzzer
* * Si el nivel del agua alcanza el umbral de alerta alta (menos de 6 cm), se activa el buzzer para emitir una señal sonora de advertencia.
* * La duración de la alarma y la repetición de las alertas dependen del tiempo en que se mantenga el nivel crítico.

* Esquemáticos de Hardware

![Diagrama bloques challenge drawio](https://github.com/user-attachments/assets/50a2880c-8610-4b3d-b6f0-6de445435a71)

* Diagramas UML de la solución y módulos


# 3. Configuración Experimental, Resultados y Análisis
## Entornos de Pruebas

Las pruebas se desarrollaron en un **entorno controlado**, donde se simuló el aumento del nivel de los ríos virtiendo agua en un **recipiente** que permitió replicar, a escala, las crecidas. El sensor ultrasonico se ubico en la parte superior de este recipiente para poder calcular la distancia de este respecto al agua. El sensor de lluvia se ubi

Este enfoque permitió:  
- Evaluar la **efectividad** de la solución propuesta  
- Realizar **ajustes** necesarios para mejorar su precisión  
- Validar el sistema de **alertas** en diferentes escenarios  

Gracias a este método, se pudo comprobar el funcionamiento del sistema antes de su implementación en un entorno real.

## Descripción de pruebas realizadas
* *Para las pruebas de funcionamiento, se elaboró un prototipo que nos permitió aumentar detenidamente el nivel del agua y comprobar la precisión del sensor ultrasónico. Las mediciones arrojadas por el sensor eran correctas, con un pequeño margen de error. En una protoboard se realizó el montaje de un display LCD y un buzzer, los cuales nos permitieron generar alertas en el momento en que se detectó un cambio considerable en el nivel del agua.
*  Comparación de resultados esperados vs obtenidos
# 4. Autoevaluación del Protocolo de Pruebas
*  Análisis crítico del protocolo de pruebas
# 5. Conclusiones
*  Retos enfrentados
*  Trabajo futuro
# 6. Anexos
* Código Fuente


`print("Hola, IoT Project!")`

* Material complementario
# 7. Video de Validación
📹 Enlace al video demostrativo
