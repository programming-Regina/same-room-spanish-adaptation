# Same Room — Adaptación en español (Argentina) / Spanish adaptation

## Español

Adaptación independiente en español argentino de [Same Room](https://github.com/theunassignedquestion/same-room), un userscript para conversar por voz dentro de un hilo de ChatGPT.

<img width="780" height="482" alt="SAME ROOM - Argento" src="https://github.com/user-attachments/assets/c64c50aa-3444-4269-a03a-648b5d556af6" />


No es una versión oficial ni está mantenida por las personas creadoras de Same Room.

### Instalar

1. Instalá Tampermonkey en Chrome.
2. Abrí [el enlace de instalación](https://raw.githubusercontent.com/programming-Regina/same-room-spanish-adaptation/main/same-room-es-ar.user.js) y confirmá la instalación en Tampermonkey.
3. Recargá una conversación de ChatGPT y abrí el panel del script.
4. Revisá la transcripción antes de enviarla y detené el micrófono cuando termines.

### Funciones

- Mensajes en pantalla en español argentino.
- Usa **Leer en voz alta** de ChatGPT; la voz se elige en ChatGPT. En la prueba se usó Arbor en modo Standard.
- Retrato configurable desde los ajustes del panel.
- Reconoce los nombres en español de los controles de ChatGPT.

El reconocimiento usa las funciones de voz del navegador, y el envío se hace desde el compositor visible de ChatGPT. La disponibilidad y el tratamiento del audio dependen del navegador y de la opción de reconocimiento elegida. El script observa elementos de la página para identificar el turno y los controles; puede dejar de funcionar si ChatGPT cambia su interfaz.

### Prueba reportada

Probé la versión **0.4.3-manu** en varios turnos consecutivos sin incidentes. **Leer en voz alta** mantuvo la voz Arbor en modo Standard, el retrato apareció correctamente y los mensajes en pantalla se mostraron en español.

Entorno de esa prueba: Windows 10 Pro (compilación 19045), Chrome 158.0.8127.108 y Tampermonkey 5.5.1. Es una sola configuración y no garantiza compatibilidad en otros equipos.

## English

An independent Spanish (Argentina) adaptation of [Same Room](https://github.com/theunassignedquestion/same-room), a userscript for hands-free voice conversations inside a ChatGPT thread.

This is not an official release and is not maintained by the Same Room creators.

### Installation

1. Install Tampermonkey in Chrome.
2. Open the [installation link](https://raw.githubusercontent.com/programming-Regina/same-room-spanish-adaptation/main/same-room-es-ar.user.js) and confirm the installation in Tampermonkey.
3. Reload a ChatGPT conversation and open the script panel.
4. Check the transcript before sending it, and stop the microphone when you are done.

### Features

- On-screen status messages in Argentine Spanish.
- Uses ChatGPT's native **Read Aloud** controls; the voice is selected in ChatGPT. Testing used Arbor in Standard mode.
- Configurable portrait in the panel settings.
- Recognizes ChatGPT controls labeled in Spanish.

Speech recognition uses browser speech features, and messages are sent through ChatGPT's visible composer. Audio handling depends on the browser and the selected recognition option. The script reads page elements to identify the current turn and controls; ChatGPT interface changes may affect compatibility.

### Reported test

I tested version **0.4.3-manu** across several consecutive turns without incidents. ChatGPT's native **Read Aloud** kept Arbor in Standard mode, the portrait displayed correctly, and the on-screen messages appeared in Spanish.

Test environment: Windows 10 Pro (build 19045), Chrome 158.0.8127.108, and Tampermonkey 5.5.1. This is one configuration and does not guarantee compatibility on other systems.

## Origin and license

Same Room v0.3.26 RC2 is available in [the original repository](https://github.com/theunassignedquestion/same-room) under the MIT License. This adaptation retains the original notice and license; changes in this adaptation are credited to `programming-Regina`.

Same Room is an independent project and is not affiliated with or endorsed by OpenAI. Review ChatGPT's terms and Same Room's privacy information before installing userscripts that interact with the page.

---

[![LinkedIn: Regina Molares](docs/images/badge-linkedin.svg)](https://www.linkedin.com/in/regina-molares)
