# Actividad Individual N.° 1

## Taller Modelado y Representación Arquitectónica del Sistema


---


### Estudiante

Juan Jose Pareja Ruiz


### Universidad

Universidad de Manizales  


### Facultad

Facultad de Ciencias e Ingeniería


### Programa Académico

Programa de Ingeniería de Sistemas Virtual


### Curso

Arquitectura de Software


### Profesor

Jose Ubaldo Carvajal


---


### Introducción

Este documento presenta la arquitectura de un Sistema Inteligente de Movilidad Urbana. Su propósito es organizar los requisitos, actores, componentes y vistas arquitectónicas que permiten gestionar el tráfico, optimizar rutas, controlar semáforos y atender incidentes en tiempo real.

### Descripción del Sistema

El sistema recopila información de sensores, cámaras, GPS y dispositivos IoT. Luego procesa y analiza esos datos para identificar congestiones, incidentes y condiciones de la vía. Con esta información, calcula rutas óptimas, ajusta semáforos, genera alertas y comunica los resultados a conductores, operadores, aplicaciones móviles, paneles VMS y servicios externos como mapas, clima y estaciones de carga para vehículos eléctricos.


---


# Fase 1. Especificación Inicial de Requisitos

## 1. Identificación de Módulos Funcionales

El sistema se organiza en los siguientes módulos, Cada uno posee responsabilidades bien definidas.

- Gestión del Tráfico = Monitorear y analizar el estado del tráfico en tiempo real mediante la consolidación de información de movilidad, identificando niveles de congestión e indicadores relevantes para la toma de decisiones.  

- Gestión de Semáforos Inteligentes = Controlar y ajustar dinámicamente los ciclos semafóricos utilizando información del estado del tráfico y modelos de predicción para optimizar el flujo vehicular.     

- Gestión de Rutas Óptimas = Calcular y proporcionar rutas óptimas considerando variables como tiempo estimado de viaje, nivel de congestión, incidentes y criterios de optimización definidos por el sistema.   

- Gestión de Sensores Urbanos = Capturar, validar, filtrar y normalizar los datos provenientes de sensores de tráfico, cámaras y dispositivos IoT para garantizar información confiable.

- Gestión de Alertas = Generar, clasificar y distribuir alertas relacionadas con congestión, accidentes, cierres viales y fallos de infraestructura a partir de eventos detectados por el sistema.

- Integración con Aplicaciones Móviles = Exponer servicios y APIs seguras para aplicaciones móviles y sistemas externos, permitiendo la consulta de rutas, recepción de alertas y envío de información por parte de los usuarios.

- Administración del Sistema = Administrar la configuración del sistema, gestionar usuarios y permisos, supervisar el estado operativo de la plataforma y facilitar la consulta de indicadores mediante paneles de control.


## 2. Especificación de Requisitos Funcionales

## Módulo Gestión del Tráfico

- RF01. El sistema debe recopilar datos de tráfico en tiempo real provenientes de cámaras, sensores y dispositivos GPS para monitorear las condiciones de movilidad.
- RF02. El sistema debe analizar patrones de tráfico, volumen y niveles de congestión para identificar cuellos de botella e indicadores de rendimiento.
- RF03. El sistema debe permitir la detección y verificación de incidentes, tales como accidentes y cierres viales, mediante el análisis de datos de vigilancia.
- RF04. El sistema debe calcular la velocidad promedio del tráfico y los tiempos de viaje estimados para todos los segmentos de la red vial.
- RF05. El sistema debe consolidar la información de movilidad para generar una vista estratégica y táctica del estado de la red para los operadores.

## Módulo Gestión de Semáforos Inteligentes

- RF06. El sistema debe ajustar dinámicamente los tiempos de los semáforos basándose en las condiciones de tráfico detectadas en tiempo real.
- RF07. El sistema debe optimizar los ciclos semafóricos para mejorar el flujo vehicular y reducir las detenciones innecesarias en las intersecciones.
- RF08. El sistema debe permitir el control remoto de los modos de operación de los semáforos (manual, automático, adaptativo o destello) desde el centro de control.
- RF09. El sistema debe transmitir información sobre el estado de la fase actual y el tiempo restante para el cambio de fase a los vehículos conectados.
- RF10. El sistema debe gestionar la priorización de paso para vehículos de emergencia y transporte público en intersecciones semaforizadas.

## Módulo Gestión de Rutas Óptimas

- RF11. El sistema debe calcular rutas óptimas para los vehículos considerando variables de congestión, incidentes y cierres viales.
- RF12. El sistema debe sugerir rutas alternativas de manera dinámica ante la detección de incidentes graves o cambios bruscos en las condiciones climáticas.
- RF13. El sistema debe proporcionar instrucciones de navegación giro a giro a los conductores basándose en el plan de ruta optimizado.
- RF14. El sistema debe integrar datos históricos y en tiempo real para predecir la ruta más eficiente según los objetivos de mantenimiento o movilidad definidos.
- RF15. El sistema debe reoptimizar las rutas automáticamente si un vehículo se desvía de su trayectoria asignada o si las condiciones de la vía cambian significativamente.

## Módulo Gestión de Sensores Urbanos

- RF16. El sistema debe capturar y procesar datos provenientes de diversos dispositivos IoT, incluyendo lazos inductivos, radares y sensores ambientales.
- RF17. El sistema debe adquirir la información de los sensores en su formato nativo y normalizarla para su integración en el modelo de datos central.
- RF18. El sistema debe validar y filtrar los datos capturados para garantizar la eliminación de ruido y asegurar información confiable para la toma de decisiones.
- RF19. El sistema debe monitorear el estado operativo de cada sensor y generar registros de fallos o pérdida de comunicación en tiempo real.

## Módulo Gestión de Alertas

- RF20. El sistema debe generar alertas automáticas al detectar condiciones peligrosas como accidentes, obstáculos en la vía o calzadas resbaladizas.
- RF21. El sistema debe clasificar las alertas según su gravedad y tipo, incluyendo cierres por obras, zonas de accidentes y fallos en la infraestructura.
- RF22. El sistema debe distribuir las alertas y actualizaciones de tráfico a los usuarios finales a través de diversos canales, como paneles de mensaje variable y aplicaciones móviles.
- RF23. El sistema debe notificar a los centros de gestión de emergencias sobre la ubicación exacta, severidad y naturaleza de los incidentes detectados.

## Módulo Integración con Aplicaciones Móviles

- RF24. El sistema debe exponer APIs seguras que permitan a las aplicaciones móviles consultar rutas óptimas y estados de congestión.
- RF25. El sistema debe permitir que los usuarios móviles reporten incidentes o peligros en la vía para ser validados por el sistema central.
- RF26. El sistema debe enviar notificaciones push personalizadas de alertas de tráfico y seguridad a los usuarios según su ubicación geográfica.
- RF27. El sistema debe establecer canales de comunicación bidireccional seguros entre el centro de operaciones y las unidades móviles para el intercambio de datos telemáticos.

## Módulo Administración del Sistema

- RF28. El sistema debe gestionar la autenticación de usuarios y el control de acceso basado en roles para operadores y administradores.
- RF29. El sistema debe mantener registros (logs) detallados de todas las transacciones, modificaciones de configuración y acciones realizadas por los usuarios.
- RF30. El sistema debe permitir la configuración de los parámetros operativos de la red vial, incluyendo la definición de segmentos, nodos y objetivos de nivel de servicio.
- RF31. El sistema debe proporcionar paneles de control (dashboards) para la supervisión de indicadores clave de rendimiento (KPI) y el estado de salud de la plataforma.
- RF32. El sistema debe supervisar continuamente el estado de las comunicaciones con todos los componentes de campo y subsistemas externos.


## 3. Especificación de Requisitos No Funcionales

Considerando la arquitectura de gestión de tráfico y planificación para vehículos eléctricos descrita, he definido los siguientes requisitos no funcionales (RNF). Estos están enfocados en asegurar que la infraestructura tecnológica soporte la operación diaria de manera confiable.

- RNF01. Capacidad de Crecimiento (Escalabilidad): La estructura del sistema debe permitir que se agreguen cientos de nuevos sensores y vehículos conectados cada año sin que la velocidad de respuesta disminuya o el sistema deje de funcionar.

- RNF02. Disponibilidad Continua del Servicio: El sistema debe estar operativo las 24 horas del día, los 7 días de la semana, asegurando que los conductores siempre tengan acceso a sus rutas y que los centros de control no pierdan el mando sobre los semáforos o paneles de información.

- RNF03. Facilidad de Integración con Equipos Existentes (Interoperabilidad): La arquitectura debe ser lo suficientemente flexible para "entenderse" con dispositivos de diferentes marcas, permitiendo que sensores, cámaras y paneles de mensaje de diversos fabricantes trabajen juntos bajo un mismo lenguaje común.

- RNF04. Protección de la Información y Privacidad: Se debe garantizar que la información de los trayectos de los usuarios y el control de la infraestructura vial estén protegidos contra accesos no autorizados o ataques informáticos que puedan poner en riesgo la seguridad pública.

- RNF05. Facilidad de Uso para Operadores (Usabilidad): Las plataformas de control y los tableros de visualización deben ser intuitivos, permitiendo que el personal de tránsito gestione incidentes o cambie mensajes en las vías de forma rápida y sin necesidad de conocimientos técnicos avanzados en informática.

- RNF06. Autonomía en Casos de Fallo de Conexión (Resiliencia): En caso de que la conexión a internet se pierda temporalmente, los equipos instalados en las calles (como los controladores de semáforos o paneles) deben tener la capacidad de seguir operando y tomando decisiones básicas de forma independiente para no detener el flujo vehicular.

- RNF07. Veracidad y Confianza de los Datos (Integridad): El sistema debe asegurar que la información mostrada a los ciudadanos (como alertas de accidentes o tiempos de viaje) sea exacta y no haya sido manipulada, utilizando mecanismos que garanticen que los registros de eventos sean inalterables.

- RNF08. Rapidez de Respuesta en Tiempo Real: Las actualizaciones de tráfico y las sugerencias de nuevas rutas deben llegar a los vehículos en cuestión de segundos, garantizando que el conductor reciba la información cuando todavía es útil para su trayecto.


---


# Fase 2. Análisis del Sistema

## Glosario de Siglas y Términos Técnicos

Estas siglas son comunes en sistemas inteligentes de transporte:

- VMS = Variable Message Signs (Son los paneles de mensaje variable que muestran información en las vías).

- EVs =  Electric Vehicles (Varios vehículos eléctricos).

- EV = Electric Vehicle (Vehículo eléctrico).

- BCH = Battery Charge / Battery Capacity (Se refiere al estado o capacidad de carga de la batería).


## 1. Identificación de Actores

- Usuario (Conductor, Peatón, Ciclista): Son los beneficiarios finales del sistema. El conductor recibe información en ruta (a través de VMS) y sugerencias de rutas optimizadas (vía App), especialmente críticas para vehículos eléctricos (EV) que dependen del estado de carga de la batería. El peatón y otros usuarios vulnerables son detectados por el sistema para mejorar la seguridad en intersecciones.

- Sistema de Sensores: Constituye la "capa de percepción" del sistema. Incluye sensores de campo (ultrasónicos para densidad, infrarrojos, radares y cámaras de video) y sensores móviles (GPS en vehículos y dispositivos móviles) que capturan datos de flujo, velocidad e incidentes en tiempo real.

- Centro de Control (CCO / CICOTT): Es el cerebro operativo donde se agrega y procesa la información. Sus funciones incluyen la monitorización de tableros de control, la toma de decisiones sobre el tráfico, la gestión de incidentes y el despliegue de mensajes en la infraestructura.

- Aplicación Móvil: Interfaz de usuario que permite la visualización de condiciones viales, recepción de alertas tempranas, optimización dinámica de rutas y, en el caso de EVs, localización de estaciones de carga.

- Servicios Externos:
  - Mapas: Proveedores como Google o HERE que suministran la cartografía base y formatos estándar.
  - Clima: Servicios meteorológicos que aportan datos sobre condiciones ambientales que afectan la seguridad vial.
  - Energía: Gestión de la infraestructura de carga para vehículos eléctricos.
  

# 2. Definición del Sistema

## Funcionalidades Principales

- Monitoreo y Detección en Tiempo Real: Recolección continua de datos de tráfico (conteo, velocidad, ocupación) y detección automática de incidentes (accidentes, vehículos detenidos, conductores en contravía).

- Planificación de Rutas Optimizadas: Algoritmos que calculan la trayectoria óptima considerando la congestión actual, incidentes reportados y la autonomía energética (BCH) del vehículo.

- Gestión Adaptativa del Tráfico: Ajuste dinámico de los tiempos de semáforos y de la mensajería en paneles variables (VMS) para responder a fluctuaciones de la demanda o emergencias.

- Difusión de Alertas y Mensajes de Interés: Envío simultáneo de información crítica a grupos de equipos VMS y dispositivos móviles en zonas geográficas específicas.

- Análisis Predictivo y Estadístico: Uso de modelos de Machine Learning para predecir cuellos de botella recurrentes y apoyar la planificación urbana a largo plazo.

## Problemas Que Resuelve el Sistema

- Congestión Urbana: Reduce los tiempos de viaje y las demoras mediante la redirección dinámica del tráfico.

- Inseguridad Vial: Minimiza el riesgo de colisiones mediante la alerta temprana de incidentes y la protección de usuarios vulnerables.

- Impacto Ambiental: Disminuye el consumo de combustible y las emisiones de CO₂ al optimizar el flujo vehicular.

- Incertidumbre del Usuario: Provee información veraz, oportuna y estandarizada sobre el estado de la red vial.

- Ansiedad de Autonomía (EV): Resuelve el riesgo de agotamiento de batería al integrar estaciones de carga en la planificación de la ruta.

## Restricciones del Sistema

- Tiempo Real: El procesamiento de datos y la generación de alertas deben ocurrir en milisegundos o segundos para ser efectivos en la prevención de accidentes.

- Disponibilidad y Tolerancia a Fallos: El sistema debe operar 24/7. Se requiere redundancia de hardware, clústeres de servidores y mecanismos de respaldo en la nube para garantizar la continuidad del servicio ante fallas técnicas.

- Ciberseguridad: Protección de la integridad de los datos mediante cifrado (HTTPS/TLS), autenticación de actores estratégicos y defensa contra ataques de denegación de servicio (DoS).

- Interoperabilidad: Obligación de seguir estándares internacionales y protocolos comunes (NTCIP, TCP/IP, Web Services) para que diferentes fabricantes y plataformas puedan intercambiar información.

- Calidad de Datos Geográficos: Las funcionalidades de ubicación dependen estrictamente de la precisión y actualización constante del inventario vial georreferenciado.


---

 
# Fase 3: Construcción de Vistas Arquitectónicas

## 1. Vista de Casos de Uso (Diagrama de Casos de Uso)

![Diagrama](imagenes/Casosdeuso.png)

# Casos de Uso del Sistema

| ID   | Caso de uso                                  | Actor principal                           | Sistemas externos relacionados                  |
|------|----------------------------------------------|-------------------------------------------|-------------------------------------------------|
| CU01 | Monitorear el estado del tráfico             | Sistema de Sensores / Centro de Control   | Cámaras, sensores, GPS                          |
| CU02 | Detectar y verificar incidentes viales       | Centro de Control                         | Cámaras, sensores, usuarios móviles             |
| CU03 | Gestionar semáforos de forma adaptativa      | Centro de Control                         | Controladores semafóricos                       |
| CU04 | Calcular rutas óptimas                       | Usuario / Aplicación Móvil                | Proveedor de mapas, sistema meteorológico       |
| CU05 | Reoptimizar rutas ante cambios               | Aplicación Móvil / Sistema de Rutas       | Datos de tráfico, clima y mapas                 |
| CU06 | Generar y distribuir alertas                 | Sistema de Gestión de Alertas             | VMS, aplicaciones móviles, centros de emergencia|
| CU07 | Gestionar datos y estado de sensores         | Sistema de Sensores                       | Dispositivos IoT y sensores urbanos             |
| CU08 | Consultar información de movilidad           | Usuario / Aplicación Móvil                | APIs del sistema central                        |
| CU09 | Reportar incidentes desde la aplicación      | Usuario                                   | Aplicación Móvil y Centro de Control            |
| CU10 | Planificar rutas para vehículos eléctricos   | Conductor de EV / Aplicación Móvil        | Sistema de mapas, clima y estaciones de carga   |


## CU01. Monitorear el Estado del Tráfico

Objetivo: Obtener y analizar información en tiempo real sobre la movilidad urbana.

Actores:
- Sistema de Sensores.
- Centro de Control.

Flujo principal:
1. Las cámaras, sensores y dispositivos GPS capturan datos.
2. El sistema recibe información sobre velocidad, volumen, ocupación y flujo vehicular.
3. Los datos se validan, filtran y normalizan.
4. El sistema calcula indicadores de tráfico.
5. El Centro de Control visualiza el estado actual de la red vial.

Resultado: Los operadores disponen de una vista actualizada del tráfico.

## CU02. Detectar y Verificar Incidentes Viales

Objetivo: Identificar accidentes, cierres, vehículos detenidos u otras situaciones anormales.

Actores:
- Centro de Control.
- Sistema de Sensores.
- Usuario móvil.

Flujo principal:
1. El sistema recibe información de cámaras, sensores o reportes de usuarios.
2. Analiza los datos para detectar un posible incidente.
3. Determina la ubicación y el tipo de evento.
4. Verifica la información mediante fuentes adicionales.
5. Registra el incidente en el sistema central.
6. Genera una alerta si el evento es confirmado.

Resultado: El incidente queda registrado y disponible para las acciones correspondientes.

## CU03. Gestionar Semáforos de Forma Adaptativa

Objetivo: Ajustar los ciclos semafóricos según las condiciones reales del tráfico.

Actores:
- Centro de Control.
- Sistema de Gestión de Semáforos.
- Controladores semafóricos.

Flujo principal:
1. El sistema analiza los niveles de tráfico en una intersección.
2. Identifica congestión, demoras o cambios en la demanda.
3. Calcula una configuración semafórica adecuada.
4. Envía la instrucción al controlador correspondiente.
5. El controlador aplica los nuevos tiempos.
6. El sistema supervisa el resultado de la modificación.

Resultado: Se optimiza el flujo vehicular y se reducen las detenciones innecesarias.

## CU04. Calcular Rutas Optimas

Objetivo: Proporcionar al usuario una ruta eficiente según las condiciones actuales de la red vial.

Actores:
- Usuario.
- Aplicación Móvil.
- Sistema de Gestión de Rutas.

Sistemas externos:
- Proveedor de mapas.
- Sistema meteorológico.

Flujo principal:
1. El usuario indica su origen y destino.
2. El sistema consulta la cartografía y la red vial.
3. Obtiene información de congestión, incidentes y cierres.
4. Considera las condiciones climáticas disponibles.
5. Calcula una o varias rutas posibles.
6. Selecciona la ruta más adecuada según los criterios definidos.
7. Envía la ruta a la aplicación móvil.

Resultado: El usuario recibe una ruta optimizada y actualizada.

## CU05. Reoptimizar Una Ruta Ante Cambios

Objetivo: Actualizar una ruta cuando cambian las condiciones del tráfico o el vehículo se desvía.

Actores:
- Usuario.
- Aplicación Móvil.
- Sistema de Gestión de Rutas.

Sistemas externos:
- Proveedor de mapas.
- Sistema meteorológico.
- Sistema de tráfico en tiempo real.

Flujo principal:
1. El sistema detecta un incidente, cierre o cambio significativo en la vía.
2. También puede detectar que el vehículo se desvió de la ruta asignada.
3. Consulta nuevamente el estado de la red vial.
4. Calcula rutas alternativas.
5. Compara tiempos, congestión e incidentes.
6. Envía la nueva propuesta a la aplicación móvil.
7. El usuario recibe instrucciones actualizadas.

Resultado: La ruta se mantiene adaptada a las condiciones actuales.

## CU06. Generar y Distribuir Alertas

Objetivo: Informar oportunamente sobre eventos que afectan la movilidad o la seguridad vial.

Actores:
- Sistema de Gestión de Alertas.
- Centro de Control.
- Usuarios finales.

Sistemas externos:
- Paneles VMS.
- Aplicaciones móviles.
- Centros de gestión de emergencias.

Flujo principal:
1. El sistema recibe un evento confirmado.
2. Clasifica la alerta por tipo y gravedad.
3. Determina el área geográfica afectada.
4. Selecciona los canales de comunicación adecuados.
5. Envía la información a los paneles VMS.
6. Envía notificaciones a las aplicaciones móviles.
7. Notifica a los centros de emergencia cuando corresponda.

Resultado: La información llega a los usuarios y entidades responsables.

## CU07. Gestionar Datos y Estado de los Sensores

Objetivo: Garantizar que los sensores funcionen correctamente y proporcionen información confiable.

Actores:
- Sistema de Sensores.
- Administrador del Sistema.

Sistemas externos:
- Sensores IoT.
- Cámaras.
- Radares.
- Lazos inductivos.
- Sensores ambientales.

Flujo principal:
1. El sistema recibe datos desde los dispositivos.
2. Identifica el formato de cada fuente.
3. Normaliza la información.
4. Filtra ruido y datos inconsistentes.
5. Supervisa la comunicación con cada sensor.
6. Detecta fallos o pérdida de conexión.
7. Registra el estado operativo de los dispositivos.

Resultado: El sistema mantiene datos confiables y detecta fallos de infraestructura.

## CU08. Consultar Información de Movilidad

Objetivo: Permitir que una aplicación móvil consulte el estado de la red vial.

Actores:
- Usuario.
- Aplicación Móvil.

Sistema externo:
- API segura del sistema central.

Flujo principal:
1. El usuario abre la aplicación.
2. La aplicación solicita información de tráfico.
3. El sistema valida la solicitud.
4. Consulta congestión, incidentes y tiempos estimados.
5. Devuelve la información mediante una API segura.
6. La aplicación muestra los resultados al usuario.

Resultado: El usuario consulta información actualizada sobre movilidad.

## CU09. Reportar Un Incidente Desde la Aplicación

Objetivo: Permitir que los usuarios informen accidentes, obstáculos o peligros en la vía.

Actores:
- Usuario.
- Aplicación Móvil.
- Centro de Control.

Flujo principal:
1. El usuario registra el tipo de incidente.
2. La aplicación obtiene la ubicación geográfica.
3. El sistema recibe el reporte.
4. Valida los datos básicos del evento.
5. Compara el reporte con sensores y cámaras.
6. Un operador verifica o confirma el incidente.
7. El evento se incorpora al sistema de alertas.

Resultado: La información ciudadana contribuye a la detección de eventos viales.

## CU10. Planificar Rutas Para Vehículos Eléctricos

Objetivo: Calcular una ruta considerando la autonomía energética del vehículo eléctrico.

Actores:
- Conductor de vehículo eléctrico.
- Aplicación Móvil.
- Sistema de Gestión de Rutas.

Sistemas externos:
- Proveedor de mapas.
- Sistema meteorológico.
- Sistema de estaciones de carga.
- Proveedor de información energética.

Flujo principal:
1. El conductor introduce el destino.
2. La aplicación envía la ubicación y el estado de carga o autonomía disponible.
3. El sistema consulta la red vial y las estaciones de carga.
4. Considera congestión, incidentes y condiciones climáticas.
5. Determina si el vehículo puede completar la ruta.
6. Incorpora una estación de carga si es necesario.
7. Devuelve la ruta y las paradas recomendadas.

Resultado: El vehículo eléctrico recibe una ruta compatible con su autonomía y disponibilidad de carga.

## Conclusión

Los casos de uso muestran una cadena lógica:

captura de datos → procesamiento → análisis → decisión → comunicación → respuesta operativa.

Además, el proyecto incluye interacción externa con:

- proveedores de mapas;
- servicios meteorológicos;
- estaciones de carga;
- sensores y dispositivos IoT;
- controladores semafóricos;
- paneles VMS;
- aplicaciones móviles;
- centros de gestión de emergencias.


## 2. Vista lógica (Diagrama de Componentes) 

![Diagrama](imagenes/Vistalogicadecomponentes.png)

### Componentes

- Procesamiento de datos
  - Recibe información de sensores, cámaras, GPS y dispositivos IoT.
  - Valida, filtra, normaliza y consolida los datos.
  - Entrega información confiable a los demás módulos.

- Gestión de tráfico
  - Analiza congestión, velocidad, tiempos de viaje e incidentes.
  - Gestiona rutas óptimas y rutas alternativas.
  - Controla semáforos inteligentes.
  - Genera alertas para usuarios y operadores.

- Interfaz de usuario
  - Aplicación móvil para consultar rutas, recibir alertas y reportar incidentes.
  - Centro de Control para supervisar la red vial.
  - Paneles VMS para informar condiciones del tráfico.

- Integración externa
  - Proveedores de mapas.
  - Servicios meteorológicos.
  - Estaciones de carga para vehículos eléctricos.
  - Centros de emergencia.
  - Controladores semafóricos y dispositivos de campo.

- Análisis predictivo
  - Utiliza datos históricos y actuales.
  - Predice congestiones y posibles incidentes.
  - Proporciona información a la gestión de tráfico para optimizar rutas y semáforos.

### Relaciones Principales

1. Sensores urbanos → Procesamiento de datos: envío de datos brutos.
2. Procesamiento de datos → Gestión de tráfico: entrega de datos validados.
3. Procesamiento de datos → Análisis predictivo: suministro de información histórica y en tiempo real.
4. Análisis predictivo → Gestión de tráfico: recomendaciones y predicciones.
5. Gestión de tráfico → Interfaz de usuario: rutas, alertas, tiempos de viaje y estado vial.
6. Interfaz de usuario → Gestión de tráfico: reportes de incidentes y solicitudes de rutas.
7. Gestión de tráfico ↔ Integración externa: intercambio con mapas, clima, carga EV, semáforos y emergencias.

Flujo lógico principal:  
captura → procesamiento → análisis → decisión → comunicación → respuesta operativa.


## 3. Vista de Procesos (Diagrama de Secuencia)

![Diagrama](imagenes/Diagrama_de_secuencia.png)
 
## Consulta de Ruta Optima en Tiempo Real

### Participantes

- Usuario o conductor de EV
- Aplicación móvil
- API segura
- Gestión de rutas
- Procesamiento de datos
- Gestión de tráfico
- Análisis predictivo
- Integración externa
  - Proveedor de mapas
  - Servicio meteorológico
  - Estaciones de carga

### Flujo Principal

1. El usuario ingresa origen, destino y, si es un EV, el nivel de carga de la batería.
2. La aplicación envía la solicitud a la API segura.
3. La API valida la solicitud y la remite a Gestión de rutas.
4. Gestión de rutas solicita información actualizada a Gestión de tráfico.
5. Gestión de tráfico consulta datos procesados de sensores, incidentes, congestión y cierres viales.
6. Gestión de rutas consulta mapas, clima y estaciones de carga mediante Integración externa.
7. Análisis predictivo aporta estimaciones de congestión y tiempos de viaje.
8. Gestión de rutas calcula y selecciona la ruta más conveniente.
9. La API devuelve la ruta, el tiempo estimado, las condiciones viales y las paradas de carga necesarias.
10. La aplicación muestra la ruta al usuario.

### Escenarios Alternativos

- Si existe un incidente, se calcula una ruta alternativa.
- Si el vehículo eléctrico no tiene autonomía suficiente, se incorpora una estación de carga.
- Si faltan datos de tráfico, se utiliza la información histórica disponible.
- Si la solicitud no es válida, la API devuelve un mensaje de error.

### Resultado Esperado

El usuario recibe una ruta óptima y actualizada en tiempo real, considerando tráfico, incidentes, clima, autonomía del vehículo y estaciones de carga.


## 4. Vista Conceptual (Diagrama Macro)

![Diagrama](imagenes/Diagrama_macro.png)

### 1. Usuarios

Incluye:

- Conductor.
- Conductor de vehículo eléctrico.
- Peatón.
- Ciclista.
- Operador del Centro de Control.

Funciones principales:

- Consultar rutas óptimas.
- Recibir alertas y condiciones del tráfico.
- Reportar incidentes.
- Supervisar y gestionar la movilidad desde el Centro de Control.

### 2. Sensores

Incluye:

- Cámaras.
- Sensores de tráfico.
- GPS.
- Radares.
- Lazos inductivos.
- Sensores ambientales.
- Dispositivos IoT.

Función principal:

- Capturar datos de velocidad, volumen, ocupación, flujo vehicular e incidentes.

### 3. Sistema Central

Representa el núcleo de la solución e incluye:

- Procesamiento de datos.
- Gestión del tráfico.
- Gestión de rutas óptimas.
- Gestión de semáforos.
- Gestión de alertas.
- Análisis predictivo.
- APIs e integración con aplicaciones móviles.
- Administración del sistema.

Funciones principales:

- Validar y normalizar los datos.
- Analizar el estado del tráfico.
- Calcular y actualizar rutas.
- Detectar incidentes.
- Generar alertas.
- Optimizar semáforos.
- Entregar información a usuarios y operadores.

### 4. Servicios Externos

Incluye:

- Provedores de mapas.
- Servicios meteorológicos.
- Estaciones de carga para vehículos eléctricos.
- Centros de gestión de emergencias.
- Controladores semafóricos.
- Paneles VMS.

Funciones principales:

- Proporcionar mapas, clima y disponibilidad de carga.
- Recibir alertas e información de movilidad.
- Ejecutar instrucciones sobre semáforos y paneles.
- Recibir notificaciones de emergencias.

## Relaciones de el Diagrama

1. Usuarios → Sistema central: consultas de rutas, reportes de incidentes y solicitudes de información.
2. Sistema central → Usuarios: rutas óptimas, alertas, tiempos de viaje e instrucciones.
3. Sensores → Sistema central: datos de tráfico, ubicación e incidentes.
4. Sistema central → Sensores: supervisión del estado y comunicación de dispositivos.
5. Sistema central ↔ Servicios externos: intercambio de mapas, clima, carga, alertas y comandos operativos.
6. Servicios externos → Sistema central: información complementaria y estados de infraestructura.
7. Sistema central → Servicios externos: alertas, instrucciones semafóricas y mensajes para paneles VMS.

### Gran Fotografía

- Usuarios y sensores proporcionan información al sistema central.  
- El sistema central procesa, analiza y toma decisiones.  
- Los servicios externos complementan la información y ejecutan acciones operativas.  
- Finalmente, el sistema central devuelve rutas, alertas y resultados a los usuarios.


---


## Fase 4: Análisis Arquitectónico

### ¿Por Qué Son Necesarias Múltiples Vistas?

Porque un sistema inteligente de transporte es grande y tiene diferentes aspectos. Una sola vista no permite mostrar al mismo tiempo los usuarios, procesos, componentes y funcionamiento general.

### ¿Qué Representa Cada Vista?

- Vista de casos de uso: muestra las funciones del sistema y los actores que interactúan con él.
- Vista lógica: muestra los componentes principales y sus relaciones.
- Vista de procesos: muestra el orden de las comunicaciones y actividades durante una operación.
- Vista conceptual: muestra la estructura general del sistema y sus grandes dominios.

### ¿Cómo Se Complementan?

Cada vista explica una parte diferente del mismo sistema:

- Los casos de uso muestran qué hace.
- La vista lógica muestra con qué componentes se construye.
- La vista de procesos muestra cómo funciona paso a paso.
- La vista conceptual muestra cómo se organiza globalmente.

Juntas ofrecen una comprensión completa de la arquitectura.

### ¿Qué Vista Resultó Más Compleja y Por Qué?

La vista de procesos fue la más compleja porque requiere representar el orden exacto de las interacciones entre el usuario, la aplicación móvil, la API, la gestión de rutas, el tráfico, los sensores, el análisis predictivo y los servicios externos. Además, debe considerar escenarios alternativos como incidentes, falta de datos y autonomía insuficiente del vehículo eléctrico.


---


## Análisis Final

El sistema propuesto integra sensores, usuarios, componentes internos y servicios externos para gestionar la movilidad urbana en tiempo real. Las diferentes vistas arquitectónicas permiten comprender sus funciones, estructura, procesos e interacción general.

## Conclusiones

1. El sistema permite mejorar la movilidad mediante el monitoreo del tráfico, la detección de incidentes y el cálculo de rutas óptimas.

2. La integración de sensores, análisis predictivo, semáforos, aplicaciones móviles y servicios externos permite tomar decisiones más rápidas y eficientes.

3. Las vistas arquitectónicas se complementan para representar de forma completa el funcionamiento del sistema, desde la captura de datos hasta la entrega de información y respuesta operativa.

