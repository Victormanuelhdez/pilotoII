# Testing & Normativa Study Lab

Plataforma web estática para estudiar **Norma de Testing BBVA** y **Cumplimiento normativo / resiliencia en Systems Engineering**.

## Incluye

- 10 bloques de estudio derivados de los dos PDFs compartidos.
- 88 tarjetas de recuerdo activo generadas a partir de los conceptos del temario.
- Banco de **214 preguntas** sin preguntas duplicadas por texto.
- Cuestionarios aleatorios de 5, 10, 20 o 48 preguntas.
- Modo práctica con explicación inmediata y modo simulación con revisión al final.
- **4 simuladores completos de 48 preguntas**:
  - Simulacro General A
  - Simulacro General B
  - Simulacro Testing
  - Simulacro Normativa
- Guía rápida con principios, tipos de pruebas, retención de evidencias, Tres Líneas, RCA/TOD/TOE, CVT y siglas.
- Seguimiento local de intentos, errores, temas débiles y tarjetas dominadas mediante `localStorage`.
- Tema claro/oscuro y diseño responsive.

## Importante sobre el examen

El proyecto usa **48 preguntas** como tamaño del examen real porque fue el dato proporcionado para esta versión. Los documentos fuente usados para construir el banco no aportan en el material revisado un umbral oficial de aprobación, así que la interfaz muestra resultados y aciertos sin inventar una calificación mínima oficial.

El temporizador opcional de 75 segundos por reactivo es únicamente una herramienta de práctica y no se presenta como duración oficial del examen.

## Estructura

- `index.html` — interfaz completa.
- `css/styles.css` — estilos responsive.
- `data/topics.js` — 10 bloques de estudio.
- `data/questions.js` — banco de 214 preguntas.
- `data/exam-sets.js` — cuatro simuladores de 48 preguntas.
- `js/app.js` — navegación, tarjetas, quiz, simuladores, progreso y almacenamiento local.

## Ejecutar localmente

Puedes abrir `index.html` directamente o servir la carpeta con un servidor estático. Por ejemplo, en macOS con Python:

```bash
python3 -m http.server 8080
```

Después abre `http://localhost:8080`.
