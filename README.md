..

Página 3 de 10
• ACTIVE: Operación completa mientras la sesión de acceso permanezca abierta (accessActive == true). Los
sensores se leen con alta frecuencia (a través de SamplingScheduler con constantes que respetan
MINIMUM_SAMPLING_INTERVAL_IN_MILLISECONDS) y la telemetría se transmite de forma activa.
• STAND_BY: Se activa de forma explícita con el evento de fin de sesión (EndAccessButton presionado,
accessActive == false) o por la condición inicial de arranque en reposo. Se apaga la retroiluminación de la
pantalla (Backlight) y se disminuye la tasa de lectura de sensores (mediante SamplingScheduler respetando los
intervalos mínimos permitidos) para reducir el consumo de energía sin interrumpir la evaluación de eventos
y sensores ni el envío periódico de telemetría.
Todo cambio de modo o de estado debe encauzarse mediante Events, Commands y Command Handlers dentro del flujo
CQRS del Device ejecutado en la tarea de muestreo (sampler task), dejando la lógica de red/MQTT aislada en la tarea
de red y evitando lógica de comportamiento o bloqueos en loop().
System States
El VaultSentinel Edge Monitor funciona como una máquina de estados determinista, estrictamente guiada por
eventos (event-driven). El software debe implementar transiciones explícitas entre los estados siguientes y
respetar las reglas de precedencia:
Estado Descripción Transición / Disparador basado en Eventos
ACTIVE Dispositivo plenamente operativo
durante un acceso autorizado o una
vigilancia activa de la bóveda.
Disparado por el evento de pulsación en
StartAccessButton (accessActive = true); restablece
Backlight = ON (salvo que una alerta activa ya lo
mantenga encendido) y actualiza de inmediato el
estado y la pantalla.
STAND_BY Modo operativo de bajo consumo. Disparado por el evento de pulsación en
EndAccessButton (accessActive = false) o por el estado
inicial de reposo; disminuye la frecuencia de lectura y
apaga Backlight (siempre que no exista un
evento/condición activa de FAULT o ERROR).
FAULT Anomalía de cierre/ventilación detectada
(puerta o compuerta del ducto abierta o
desajustada) o riesgo severo de moho
por condensación. El sistema continúa
monitoreando.
Disparado por el evento de lectura cuando
UltrasonicSensor (puerta de la bóveda o compuerta del
ducto) > 45 cm, o cuando humidityPct > 60.0 con
temperatureC > 22.0. Vuelve al estado operativo
(ACTIVE/STAND_BY) al desaparecer ambas
condiciones.
ERROR Condición crítica de temperatura o falla
simultánea de sellado y ambiente
interior. Se activa el RelayModule de
respaldo/enclavamiento.
Disparado por el evento de lectura cuando
temperatureC > 26.0 o temperatureC < 10.0, o cuando se
presenta la condición compuesta simultánea de
puerta o compuerta abierta (UltrasonicSensor > 45 cm
en cualquiera de las dos unidades) y
humedad/temperatura elevadas (humidityPct > 60.0 &&
temperatureC > 22.0).
(Nota de precedencia y visibilidad:
ERROR prevalece sobre
FAULT, y
FAULT prevalece sobre
ACTIVE/
STAND_BY
mientras persista el evento/condición disparadora. Al procesar el evento de paso a STAND_BY, si existe una
condición activa de
FAULT o ERROR, se prioriza la señalización/alerta crítica y se mantiene
Backlight = ON para
garantizar visibilidad).
Página 4 de 10
Telemetry
Para la integración con el WMS (Warehouse Management System) y Iron Mountain InSight DXP, el dispositivo
publica un JSON mediante MqttGatewayClient (por medio de TelemetryPackage y la tarea de red, sin bloquear la
sampler task) cada 15 segundos:
deviceMacAddress, operationMode, accessActive, archiveEnvironmentIndex, systemState, relayEngaged, createdAt
donde createdAt corresponde a la fecha y hora actuales y relayEngaged señala si el RelayModule se encuentra
energizado.
Logic and Display Invariants
• Cálculo del Archive Environment Index (AEI, escala 0–100):
Se fija la temperatura nominal de conservación del archivo en 18.0 ∘C y se aplica una penalización adicional por
humedad elevada cuando humidityPct > 50.0:
baseScore =
100.
0 − |temperatureC −
18.
0|
8.
0 ⋅
100.
0
humidityPenalty = max(
0.
0, (humidityPct −
50.
0) ⋅
0.
5)
AEI = clamp
0..
100(baseScore − humidityPenalty)
(Si |temperatureC − 18.0| ≥ 8.0 ∘C, baseScore = 0; si temperatureC = 18.0 ∘C y humidityPct ≤ 50.0, AEI = 100).
• Invariantes de Display:
o Cuando está en ACTIVE (sin FAULT ni ERROR): la Línea 1 muestra "ACCESS ON | [AEI]%" y Backlight
= ON.
o Cuando está en STAND_BY (sin FAULT ni ERROR activos): Backlight = OFF. Si hay FAULT o ERROR
activo, se conserva Backlight = ON para garantizar la visibilidad de la alerta.
o Cuando está en FAULT (sin ERROR): la Línea 2 muestra "ALERT: VAULT OPEN" (si el disparo fue
por UltrasonicSensor > 45 cm) o "ALERT: MOLD RISK" (si el disparo fue por condensación humidityPct
> 60.0 && temperatureC > 22.0), conservando Backlight = ON.
o Cuando está en ERROR: la Línea 1 muestra "!! CRIT CLIMATE !!" (si el disparo fue por temperatura
fuera del rango 10.0..26.0 °C) o "!! VAULT FAIL !!" (si fue por la falla compuesta simultánea), con
Backlight = ON, y RelayModule energizado (relayEngaged == true). Al salir de ERROR hacia un
estado no crítico, RelayModule se desenergiza (relayEngaged == false).
Solution Technical constraints
Technical constraints:
• El prototipo debe elaborarse con Wokwi y la programación debe ser con Arduino sketch (C++) aplicando
Object-Oriented Programming y basado en Modest IoT Nano Framework para el Embedded Application,
creando clases y objetos para representar el estado y comportamiento de los diversos tipos de sensors y
actuators (solo para el caso de sensors o actuators que no existen aún en el Nano Framework) en el
device.
• El contenido de sketch.ino debería enfocarse en la generación de instancia de un objeto de tipo Device e
invocar al comportamiento correspondiente en los métodos setup() y loop() (no debería haber lógica de
comportamiento en loop, solo la instrucción para inhibir el loop, tal como se ha realizado en ejemplos de
clase).
• Aplique convenciones de nomenclatura en inglés, con principios, patrones y buenas prácticas de diseño
de software orientado a objetos.
• Declare constantes para evitar los magic string y magic number anti-patterns.
Página 5 de 10
• Documente con comentarios en inglés sus archivos de código fuente con las convenciones de Doxygen
(ver Doxygen: Documenting the code en referencias).
• El MAC Address debe ser personalizado, utilizando un generador aleatorio de MAC Address donde el MAC
Address Prefix sean los 4 últimos dígitos de su código de estudiante (ver utilidad en línea en referencias
adicionales). El simulador de ESP32 cuenta con el atributo macAddress para asignar un valor
personalizado (ver ESP32 Simulator | Changing the MAC address en referencias adicionales).
• Aplique convenciones de nomenclatura en inglés, con principios, patrones y buenas prácticas de diseño
de software orientado a objetos, aplicando el approach de ModestIoT incluyendo descendientes de
Sensor, Actuator según se requiera, con Commands, Events, Command Handlers, Query Handlers.
• Documente con comentarios en inglés cada uno de sus archivos de código fuente. Además incluya title
blocks (ver lo referente a Explanation of Code en el Arduino Style Guide for Writing Content en la sección
de Referencias).
• Al inicio de la ejecución debe mostrarse en consola la información de la empresa, así como sus nombres y
apellidos como developer miembro del equipo de la empresa del caso. Considere en su sketch el código
necesario para describir y demostrar los modos de operación y actualización de estado requeridos en el
IoT Device.
• Exporte el proyecto de Wokwi y empaquete el mismo como un archivo .zip. (único formato válido) con el
nombre eb<NRC>u<código-estudiante>.zip (por ejemplo, eb8733u201621873.zip).
• Suba dos archivos: El archivo upc-pre-202620-1asi0572-examen-final-file_v1.pptx con sus respuestas
(renombrado como eb<NRC>u<código-estudiante>-file.pptx, por ejemplo eb8733u201621873-file.pptx,
sin empaquetar) y el archivo .zip con el proyecto de solución de Wokwi, en la Actividad indicada para el
Examen final.
En Wokwi, el archivo libraries.txt debe contener:
# Wokwi Library List
# See https://docs.wokwi.com/guides/libraries
MQTT
Modest-IoT-Nano-Framework
Nota: Cree su proyecto. No se permite refactoring de proyectos previos salvo el caso en que la evaluación
incluya un proyecto base. Solo se considerará aptas para revisión y calificación soluciones con archivos creados
integramente durante el horario de la evaluación. Solo se permite el uso del asistente para completar
instrucciones durante la edición del IDE de Arduino, JetBrains CLion, o el editor integrado de Wokwi. No se
permite AI Agentic Development de ningún tipo. Debe cumplir las indicaciones sobre Control de Versiones y
Autoría.
En base al caso:
Pregunta 1 (5 p.).
Bajo el marco de los 12 pasos del IoT System Design Steps (ver Anexo A), elabore el Definition of application service
layer requirements (requisitos relacionados con la capa de servicio de la aplicación). Aquí considere a) Definición
de la interfaz de usuario para cada servicio prestado (dependiendo del servicio la aplicación para dicho servicio
podría requerir una interfaz gráfica para web, móvil, o tablet, o desktop, o consola, o más de un tipo).
Pregunta 2 (15 p.)
Cree un nuevo proyecto en Wokwi y desarrolle un prototipo que satisfaga los requisitos planteados y technical
constraints para el Embedded Application del IoT Device solicitado en el caso.
Página 6 de 10
Referencias
Wokwi Parts:
https://docs.wokwi.com/guides/esp32
https://docs.wokwi.com/guides/esp32-wifi
https://docs.wokwi.com/parts/wokwi-hc-sr04
https://docs.wokwi.com/parts/wokwi-lcd1602
https://docs.wokwi.com/parts/wokwi-pushbutton-6mm
https://docs.wokwi.com/parts/wokwi-led
https://docs.wokwi.com/parts/wokwi-ds1307
https://docs.wokwi.com/parts/wokwi-relay-module
Wokwi projects de referencia:
https://wokwi.com/projects/446774674467841025
https://wokwi.com/projects/448245330791044097
https://wokwi.com/projects/377396146936355841
https://wokwi.com/projects/367800078553330689
Wokwi Libraries (buscar por nombre en Wokwi Library Manager):
Referencias adicionales:
Modest IoT Nano Framework
https://github.com/modest-iot/modest-iot-nano-framework
Modest IoT Nano Framework | Examples
https://github.com/modest-iot/modest-iot-nano-framework/tree/main/examples
MAC Address Generator
https://dnschecker.org/mac-address-generator.php
ESP32 Simulator | Changing the MAC address
https://docs.wokwi.com/guides/esp32#changing-the-mac-address
ESP32: Guide for DS1307 Real Time Clock (RTC) Module (Arduino IDE)
https://randomnerdtutorials.com/esp32-ds1307-real-time-clock-rtc-arduino/
Getting Date and Time with ESP32 on Arduino IDE (NTP Client)
https://randomnerdtutorials.com/esp32-ntp-client-date-time-arduino-ide/
Doxygen: Documenting the code
https://www.doxygen.nl/manual/docblocks.html
Página 7 de 10
Rúbrica de calificación
Criterio de
Calificación
Sobresaliente (S) Esperado (E) Necesita Mejorar (M) Insuficiente (I) Calificación
C01. Definition
of application
service layer
requirements
Define de forma clara y
completa los requisitos
relacionados con la capa de
servicio de la aplicación, en
términos de definición de la
interfaz de usuario para cada
servicio prestado, estando
en todos los casos alineados
con las necesidades de la
solución de IoT.
Define de forma clara y
completa la mayoría de los
requisitos relacionados con la
capa de servicio de la
aplicación, en términos de
definición de la interfaz de
usuario para cada servicio
prestado, estando en todos
los casos alineados con las
necesidades de la solución de
IoT.
Define algunos de los
requisitos relacionados con la
capa de servicio de la
aplicación, en términos de
definición de la interfaz de
usuario para cada servicio
prestado, o en varios casos
estos no están alineados con
las necesidades de la
solución de IoT.
No brinda
respuesta o lo
especificado no
tiene relación
con el caso.
5.0 puntos 3.5 puntos 1.5 punto 0 puntos
C02. IoT Device
Design
El diseño de prototipo de
dispositivo cumple de forma
completa con la
configuración solicitada.
El diseño del prototipo de
dispositivo cumple con la
mayoría de los requisitos
sobre configuración.
El diseño del prototipo de
dispositivo cumple con
algunos de los requisitos
sobre configuración.
No diseña
prototipo de
dispositivo o
este no cumple
con la mayoría
de requisitos
sobre
configuración.
5.0 puntos 3.5 punto 1.5 puntos 0 puntos
C03. Software
Features
Se evidencia la funcionalidad
de las operaciones
solicitadas, proporcionando
en cada caso los valores
esperados y respondiendo
adecuadamente ante las
excepciones.
Se evidencia parcialmente la
funcionalidad de las
operaciones solicitadas,
proporcionando en algunos
casos los valores esperados y
respondiendo de forma
parcialmente adecuada ante
las excepciones.
La ejecución no cumple con
las funcionalidades
solicitadas.
No implementa
comportamiento
para el
dispositivo.
5.0 puntos 3.5 punto 1.5 puntos 0 puntos
C04. Quality
Attributes
Utiliza el lenguaje de
programación Arduino
Sketch C++. En todos los
casos Incluye información de
propósito y autoría como
comentarios. La codificación
tiene un estilo claro,
indentando los bloques de
código según los estándares
de programación
correspondientes al
lenguaje, aplicando una
lógica consistente en los
métodos, condicionales sin
escenarios no
contemplados, uso
adecuado de reutilización de
código para evitar
redundancia. Aplica patrones
de arquitectura y patrones
de diseño. Cumple de forma
completa con los technical
constraints.
Utiliza el lenguaje de
programación Arduino Sketch
C++. En la mayoría de los
casos Incluye información de
propósito y autoría como
comentarios. La codificación
es funcional, aplica en la
mayoría de casos los
estándares de indentación de
bloques de código, ó existen
algunas ineficiencias en la
codificación: redundancia ó
inconsistencias en la lógica
de programación. Aplica
parcialmente patrones de
arquitectura y patrones de
diseño. Cumple con la
mayoría de technical
constraints.
Utiliza el lenguaje de
programación Arduino Sketch
C++. En algunos casos
Incluye información de
propósito y autoría como
comentarios. La codificación
es funcional, pero solo aplica
algunos de los estándares de
indentación de bloques de
código, ó existen muchas
ineficiencias en la
codificación: redundancia ó
inconsistencias en la lógica
de programación. Aplica
algunos patrones de
arquitectura y patrones de
diseño. Cumple con solo
algunos de los technical
constraints.
No utiliza el
lenguaje de
programación
Arduino Sketch
C++, ó la
codificación es
funcional pero
no se evidencia
aplicación de
estándares ó
criterios de
eficiencia en la
codificación, con
ausencia de
comentarios, ó
no aplica
patrones de
arquitectura ni
patrones de
diseño, o la
codificación no
es funcional.
3.0 puntos 2.0 punto 1.0 puntos 0 puntos
C05. Naming
standards
El desarrollador aplica en
todos los nombres de
objetos de programación y
base de datos como
paquetes, componentes,
interfaces, clases, objetos,
variables, constantes,
métodos, la nomenclatura en
inglés y la nomenclatura
estándar para identificadores
de clases, objetos, miembros
de programación, así como
los recursos.
El desarrollador aplica en la
mayoría de casos la
nomenclatura en inglés y la
nomenclatura estándar para
identificadores de clases,
objetos, miembros de
programación, así como los
recursos.
El desarrollador aplica en
muy pocos casos la
nomenclatura en inglés y la
nomenclatura estándar para
identificadores de clases,
objetos, miembros de
programación, así como los
recursos.
El desarrollador
no aplica
nomenclatura en
inglés para los
objetos de
programación ó
recursos.
2.0 puntos 1.0 punto 0.5 puntos 0 puntos
Total 20 puntos 13.5 puntos 7.0 puntos 0 puntos
Lima, 11 de diciembre del 2026
Página 8 de 10
Anexo A. IoT System Design Steps
Como se trató en clase, los ingenieros Eulalia Balestrieri, Luca De Vito, Francesco Lamonaca, Francesco Picariello,
Sergio Rapuano y Ioan Tudosa de la Universidad de Sannio en Italia, proponen un conjunto de design guidelines
para IoT System Design, sintetizados en 12 steps.
