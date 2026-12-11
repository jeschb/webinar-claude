# Día 2. Automatización y Agentes de IA

| Dato | Detalle |
|---|---|
| Curso | Claude IA y Agentes de IA |
| Autor e instructor | Ing. Jesús A. Chávez Becerra ([LinkedIn](https://www.linkedin.com/in/jeschb7/)) |
| Organiza | Formativa S.A.C. |
| Cliente | Sygno |
| Versión | 1.0, diciembre de 2026 |

## 1. De qué trata la sesión

Sygno opera la mesa de ayuda de TI de Manufacturas del Norte y, como vimos el Día 1, presentó la propuesta para su WMS (Warehouse Management System, sistema de gestión de almacenes) en Java sobre AWS. Hoy nos ocupamos de la mesa de ayuda. En esta sesión vemos primero qué le falta a un chat sin documentos y después usamos Claude Code, que trabaja sobre una carpeta de tu computadora: lee los documentos de la mesa de ayuda, crea un archivo con la clasificación de ocho tickets y sigue las reglas que le guardas en CLAUDE.md. Todo con situaciones del día a día.

## 2. Archivos de esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `prompts/` | Los prompts de la sesión, uno por archivo .txt y numerados en el orden de la clase (`01_…` a `07_…`). El nombre dice el ejercicio y para qué sirve: abres el que toca, copias todo y lo pegas en Claude. Empieza por aquí |
| `slides-dia2.html` | Diapositivas. Se abren en el navegador |
| `proyecto-mesa-ayuda/catalogo-servicios-sla.pdf` | El contrato de la mesa de ayuda: prioridades P1 a P4 y plazos (capítulo 4, hojas 1 y 2) |
| `proyecto-mesa-ayuda/procedimientos-n1.pdf` | Los procedimientos PR-01 a PR-07 (PR-04, hoja 1, trae la impresora de respaldo) |
| `proyecto-mesa-ayuda/tickets-lunes.csv` | 8 tickets de un lunes para clasificar (ejercicio 2.3) |

La carpeta `proyecto-mesa-ayuda/` es la que copias a tu sandbox y abres en Claude Code. El archivo `CLAUDE.md` no viene incluido: lo crea Claude Code en el ejercicio 2.4.

## 3. Antes de empezar

- Del ejercicio 2.2 al 2.4 trabajas en Claude Code, la pestaña **Code** de la app de escritorio de Claude (requiere un plan de pago, como Pro). Antes, crea la carpeta `sandbox` dentro de Descargas y copia ahí la carpeta `proyecto-mesa-ayuda/` (queda `Descargas\sandbox\proyecto-mesa-ayuda\`, con 3 archivos). En Claude abre la pestaña **Code**, elige esa carpeta y déjalo en modo **Manual**: Claude te pregunta antes de cada acción y tú apruebas.
- `CLAUDE.md` son las reglas que Claude Code lee solo al empezar cada sesión; lo creas en el ejercicio 2.4. La memoria (`MEMORY.md`) son notas que Claude guarda solo sobre ti; se ven con `/memory`. Regla del trabajo, igual para todos: CLAUDE.md. Preferencia tuya que Claude notó: memoria.
- Si no puedes usar Claude Code, haz los mismos ejercicios en un proyecto de chat de Claude: sube los 2 PDF y el CSV como conocimiento. Cowork, que antes se pedía en un lugar aparte, desde el 16 de septiembre de 2026 es parte de Claude (se pide desde cualquier chat) ([anuncio](https://claude.com/blog/cowork-is-now-claude), [registro de cambios](https://claude.com/changelog/cowork-and-chat-are-one-claude)).

Todos los datos de esta carpeta son ficticios.

---

Ing. Jesús A. Chávez Becerra. Diciembre de 2026.
