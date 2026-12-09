# Same Room — Adaptación en español (Argentina)

Adaptación independiente en español argentino de [Same Room](https://github.com/theunassignedquestion/same-room), el userscript de conversación manos libres para ChatGPT.

No es una versión oficial ni está mantenida por las personas creadoras de Same Room.

## Instalar

1. Instalá Tampermonkey en Chrome.
2. Abrí [el enlace de instalación](https://raw.githubusercontent.com/programming-Regina/same-room-spanish-adaptation/main/same-room-es-ar.user.js) y confirmá la instalación en Tampermonkey.
3. Recargá una conversación de ChatGPT y abrí el panel del script.
4. Revisá la transcripción antes de enviarla y detené el micrófono cuando termines.

## Qué incluye esta adaptación

- Mensajes del panel en español argentino, con el tono de Manu.
- Uso de los controles nativos de ChatGPT, incluido **Leer en voz alta**, para conservar la voz elegida allí (en las pruebas, Arbor).
- Retrato configurable desde los ajustes del panel.
- Detección de los nombres en español de los controles de ChatGPT.

La adaptación reconoce la voz mediante las funciones de voz del navegador y usa el compositor visible de ChatGPT para enviar lo transcripto. La disponibilidad y el tratamiento del audio dependen del navegador y de la opción de reconocimiento elegida. El script accede a elementos de la página para identificar el turno y los controles; puede dejar de funcionar si ChatGPT cambia su interfaz.

## Prueba reportada

La usuaria probó la versión **0.4.3-manu** en varios turnos consecutivos sin incidentes, con la voz Arbor de **Leer en voz alta**, el retrato visible y los mensajes del panel en español.

Entorno de esa prueba: Windows 10 Pro (compilación 19045), Chrome 158.0.8127.108 y Tampermonkey 5.5.1. Esto describe una sola configuración y no garantiza compatibilidad en otros equipos.

## Origen y licencia

El código original de Same Room v0.3.26 RC2 está disponible en [su repositorio](https://github.com/theunassignedquestion/same-room) y está publicado bajo la licencia MIT. Esta adaptación conserva ese aviso y la licencia; las modificaciones de esta adaptación se atribuyen a `programming-Regina`.

Same Room es un proyecto independiente y no está afiliado ni avalado por OpenAI. Revisá las condiciones de uso de ChatGPT y la información de privacidad de Same Room antes de instalar userscripts que interactúan con la página.
