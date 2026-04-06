# Anexo Avanzado: Entrenamiento Cognitivo 

**Materia:** Paradigmas y Lenguajes de Programación
**Estudiante:** Carlos Abalos
**Lenguaje utilizado:** JavaScript (con HTML)
**Paradigma principal:** Dirigido por Eventos

## Descripción del Proyecto
Este repositorio contiene un ejemplo avanzado para la Actividad de la Semana 3. Consiste en un Mini Juego de Entrenamiento Cognitivo (test de velocidad de reacción y tipeo) diseñado para llevar a la práctica el paradigma dirigido por eventos en un escenario más cercano a una aplicación real.

A diferencia de un script puramente secuencial o de un contador simple, este programa demuestra cómo el *Event Loop* de JavaScript puede manejar múltiples desencadenantes asíncronos en simultáneo sin bloquear la interfaz. Se utilizan tres tipos de eventos que conviven en tiempo real:

1. **Eventos de Hardware (`click`):** Utilizados para controlar el flujo principal de las pantallas y el inicio del juego.
2. **Eventos de Mutación Asíncrona (`input`):** Un *listener* que evalúa la respuesta del usuario carácter por carácter, permitiendo validar la fluidez del tipeo en tiempo real sin obligar al usuario a presionar "Enter".
3. **Eventos de Temporización (`setInterval`):** Un reloj interno automático que dispara un evento cada 1 segundo (1000ms), modificando el estado de la aplicación (restando tiempo) de forma totalmente paralela e independiente a las acciones manuales del usuario.

## Cómo probar el código localmente
Al estar construido íntegramente con tecnologías web estándar, no es necesario instalar ningún compilador ni configurar entornos de desarrollo:

1. Descargá o cloná los archivos de este repositorio en tu computadora.
2. Buscá el archivo `index.html`.
3. Hacé doble clic sobre el archivo para abrirlo con cualquier navegador web (Chrome, Firefox, Edge, etc.).
4. Hacé clic en "Comenzar Test" y preparate para tipear.