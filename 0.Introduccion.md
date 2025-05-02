Bienvenido a Workshop-5---Two-levels-controller---IoT-Ecosystem wiki!

Juan David Gomez Calderon
Sebastian Andres Guerra Rodriguez

El propósito de este espacio es documentar, de forma clara y colaborativa, el diseño, la implementación y la validación de un prototipo de controlador de dos capas que supervisa la temperatura ambiental en tiempo real y actúa automáticamente cuando se superan umbrales críticos.

# Objetivos del proyecto

## Monitoreo preciso y continuo
Capturar lecturas de temperatura cada segundo mediante un sensor analógico (TMP36, LM35 o equivalente) y transmitirlas por I²C desde un dispositivo periférico hacia un microcontrolador central.

## Respuesta automática ante sobrecalentamiento
Activar un LED de alerta siempre que la temperatura exceda los 30 °C, garantizando una señal visual inmediata.

## Conectividad IoT y visualización remota
Publicar datos en tiempo real en ThingSpeak para disponer de un panel que muestre la temperatura actual, las alertas y un histórico gráfico que facilite el análisis de tendencias.

## Desarrollo de competencias técnicas y comunicativas
Entregar una Wiki técnica exhaustiva y un video demostrativo de cinco minutos donde cada integrante explique su aporte y se evidencie el funcionamiento completo del sistema.
