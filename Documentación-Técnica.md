# 1. Resumen General
* Motivación del proyecto
> Esta documentación presenta el proceso de diseño, desarrollo, implementación y validación del sistema, incluyendo su arquitectura, restricciones de diseño, configuración experimental, resultados y posibles mejoras futuras.
*  Justificación

> Para abordar este problema, se ha desarrollado un sistema IoT funcional que permite la monitorización y detección en tiempo real de crecidas en ríos. El sistema emplea sensores de ultrasonido y de lluvia, junto con un buzzer para alertar sobre el aumento crítico del nivel del agua. Se prioriza una notificación in situ mediante alarmas físicas y una visualización en tiempo real, sin depender de redes de telecomunicaciones.

*  Estructura de la documentación

>  Esta documentación presenta el proceso de diseño, desarrollo, implementación y validación del sistema, incluyendo su arquitectura, restricciones de diseño, configuración experimental, resultados y posibles mejoras futuras.

# 2. Solución Propuesta
## Restricciones de Diseño

* **Técnicas:** El sistema debía ser autónomo y no depender de internet o redes de comunicación para su funcionamiento.

* **Económicas:** Se buscó utilizar componentes accesibles como Arduino, sensores de ultrasonido y de lluvia, y un buzzer para alertas.

* **Regulatorias:**

* **Espacio:** El prototipo debía ser compacto y resistente a condiciones de humedad y exposición prolongada.

* **Escalabilidad:** Si bien el prototipo funciona para un área específica, el diseño permite adaptaciones para monitorear múltiples ríos.

* **Temporales:** Dado que se requería un desarrollo rápido, se priorizó una arquitectura simple pero efectiva.

## Arquitectura Propuesta

El sistema consta de los siguientes módulos:

1.Módulo de Sensado:

> * Sensor de ultrasonido: Mide la distancia entre el sensor y el nivel del agua, permitiendo detectar incrementos críticos.
> * Sensor de lluvia: Detecta la presencia y cantidad de precipitación en la zona.
2. Módulo de Procesamiento:

> * Arduino: Recibe y procesa las señales de los sensores, comparándolas con umbrales críticos predefinidos.
3.Módulo de Alerta:

> * Buzzer: Activa una alarma sonora en caso de crecida del agua.


*  Diagrama de bloques (hardware y software)
## Desarrollo Teórico Modular
* Criterios de diseño establecidos
* Diagramas UML de la solución y módulos
* Esquemáticos de Hardware

# 3. Configuración Experimental, Resultados y Análisis
*  Descripción de pruebas realizadas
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
