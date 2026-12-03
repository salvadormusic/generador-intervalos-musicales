# Generador de Intervalos Musicales

Aplicación web para crear, resolver y proyectar ejercicios de intervalos musicales hasta la octava justa. Funciona directamente en el navegador y está disponible en español e inglés.

## 🇪🇸 Español

Está diseñada para profesorado y alumnado de lenguaje musical, teoría musical y asignaturas relacionadas.

### Características

- Generador automático de entre 5 y 20 preguntas.
- Constructor manual de ejercicios.
- Selección de clave de Sol, clave de Fa o ambas.
- Intervalos desde la segunda menor hasta la octava justa.
- Dirección ascendente, descendente, armónica o combinación de las tres.
- Soporte para notas naturales, sostenidos, bemoles y dobles alteraciones.
- Motor musical diatónico que mantiene la ortografía correcta de cada intervalo.
- Vista previa de las notas mediante SVG.
- Reproducción de intervalos con la Web Audio API.
- Test interactivo con corrección inmediata o al finalizar.
- Puntuación, nota sobre 10 y calificación del resultado.
- Revisión detallada de aciertos y errores.
- Modo pizarra con temporizador configurable.
- Avisos sonoros y reproducción automática de audio.
- Controles manuales para pausar, navegar y revelar soluciones.
- Hoja final de corrección para el aula.
- Vista de impresión y exportación a PDF.
- Opciones configurables para mostrar u ocultar las respuestas impresas.

### Modos disponibles

#### Creador de Examen

- Define el título del examen y el número de preguntas.
- Elige entre clave de Sol, clave de Fa o ambas.
- Selecciona los intervalos permitidos.
- Configura dirección y alteraciones.
- Decide si la corrección será inmediata o al finalizar.
- Activa o desactiva el audio en el test.
- Añade preguntas manualmente desde la vista previa.
- Escucha, reordena o elimina ejercicios antes de iniciar.

#### Realizar Test

- Responde con opciones tipo test A, B, C y D.
- Consulta una barra de progreso y la puntuación en tiempo real.
- Recibe corrección inmediata o al finalizar.
- Navega entre las preguntas anteriores y siguientes.
- Obtén una nota sobre 10 y una calificación.
- Revisa cada acierto y error al terminar.

#### Modo Pizarra

- Configura el tiempo de cada pregunta.
- Selecciona el comportamiento al agotar el tiempo:
  - pasar automáticamente;
  - mostrar la solución durante tres segundos;
  - pausar y esperar al profesorado.
- Activa la reproducción automática de audio.
- Configura avisos sonoros durante los últimos tres segundos.
- Reproduce, pausa y navega manualmente.
- Revela soluciones individuales.
- Proyecta una hoja final con todas las respuestas correctas.

### Vista de impresión

La herramienta permite personalizar:

- El título impreso.
- El curso o asignatura.
- La hoja final con las respuestas.
- Las opciones A, B, C y D de cada pregunta.

El documento puede imprimirse directamente o guardarse como PDF desde el navegador.

### Requisitos

Solo necesitas un navegador moderno:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

No requiere instalación de paquetes ni servidor backend.

### Uso

1. Descarga o clona el repositorio:

```bash
git clone https://github.com/salvadormusic/generador-intervalos-musicales.git
```

2. Abre `index.html` en el navegador.

3. También puedes publicar el repositorio mediante GitHub Pages.

## 🇬🇧 English

A web application for creating, solving and projecting musical interval exercises up to the perfect octave.

### Features

- Automatic generation of 5 to 20 questions.
- Manual exercise builder.
- Treble clef, bass clef or both.
- Intervals from the minor second to the perfect octave.
- Ascending, descending, harmonic or mixed directions.
- Support for naturals, sharps, flats and double accidentals.
- Diatonic music engine that preserves correct interval spelling.
- Live SVG staff previews.
- Interval playback using the Web Audio API.
- Interactive test with immediate or final feedback.
- Live score, grade out of 10 and overall result.
- Detailed review of correct and incorrect answers.
- Board mode with configurable timer.
- Sound alerts and automatic audio playback.
- Manual controls to pause, navigate and reveal solutions.
- Final answer sheet for classroom use.
- Printable view and PDF export.
- Configurable answer sheet and multiple-choice options.

### Available Modes

#### Exam Creator

- Set the exam title and number of questions.
- Choose treble clef, bass clef or both.
- Select the permitted intervals.
- Configure direction and accidentals.
- Choose immediate or end-of-exam feedback.
- Enable or disable audio in the test.
- Add questions manually using the live preview.
- Preview, reorder or remove exercises.

#### Test Mode

- Answer multiple-choice questions labeled A, B, C and D.
- Follow progress and live score.
- Receive immediate or final feedback.
- Navigate through previous and next questions.
- Get a grade out of 10 and an overall result.
- Review every correct and incorrect answer.

#### Board Mode

- Configure a time limit for each question.
- Choose what happens when time expires:
  - advance automatically;
  - reveal the solution for three seconds;
  - pause and wait for the teacher.
- Enable automatic interval playback.
- Configure sound alerts during the final three seconds.
- Replay audio, pause and navigate manually.
- Reveal individual solutions.
- Display a final correction sheet with every answer.

### Print View

The tool allows you to customize:

- The printed exam title.
- The course or subject.
- The final answer sheet.
- The A, B, C and D options for each question.

The document can be printed directly or saved as PDF from the browser.

### Requirements

You only need a modern web browser:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

No package installation or backend server is required.

### Usage

1. Download or clone the repository:

```bash
git clone https://github.com/salvadormusic/generador-intervalos-musicales.git
```

2. Open `index.html` in your browser.

3. The project can also be published using GitHub Pages.

## 🛠️ Tecnologías / Technologies

- HTML5
- JavaScript
- Tailwind CSS
- Web Audio API
- SVG
- Google Fonts
