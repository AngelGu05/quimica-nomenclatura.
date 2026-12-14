---
name: app-de-estudio
description: Construye una app web de estudio (tarjetas para memorizar, resumen de teoría por temas y zona de práctica con corrección y explicación) a partir de las guías, hojas de práctica o apuntes de clase que suba el estudiante, de cualquier materia, y la publica en un link de Claude, un repo de GitHub y Vercel. Úsala siempre que alguien quiera una app, página o herramienta para estudiar, repasar, memorizar o practicar con su material de clase (química, biología, historia, idiomas, matemáticas…), aunque solo diga "hazme algo para estudiar esto", "quiero flashcards de esta guía" o "convierte mi práctica en ejercicios", o cuando pida cambiar, decorar o publicar una app de estudio ya hecha.
---

# App de estudio a partir de guías de clase

Esta skill recoge cómo se hizo una app de nomenclatura química que el estudiante usa a diario: leer sus guías, preguntarle cómo quiere estudiar, construir la app con las reglas **de su profe** y publicarla donde pueda abrirla desde el teléfono. El resultado tiene que servir para estudiar de verdad, así que lo importante es que las respuestas sean correctas según su material y que se use cómodo en el celular.

Habla con el estudiante en su idioma, con palabras simples. Muchos no saben qué es un repo, un commit o un deploy: explícalo en una frase cuando haga falta.

## 1. Leer el material

Lee todos los archivos que suba (Word, PDF, imágenes). Para un `.docx` basta con extraer el texto del XML (`word/document.xml`) y quitar las etiquetas; las tablas salen como líneas sueltas, así que reconstrúyelas con cuidado (por ejemplo, columnas de cargas o de equivalencias).

Mientras lees, separa tres cosas:
- **Lo que hay que memorizar** (listas, símbolos, fechas, vocabulario, fórmulas): será el mazo de tarjetas.
- **Las reglas y procedimientos** (cómo clasificar, cómo resolver, patrones): será la teoría.
- **Los ejercicios de las hojas de práctica**: serán preguntas marcadas "Práctica de clase" y la prueba de que el motor responde bien.

Respeta las convenciones del profe aunque difieran de un libro estándar, porque así lo van a evaluar. Si encuentras un error claro en la guía (cargas que no cuadran, un nombre mal escrito), corrígelo en la app y avísale al estudiante qué cambiaste y por qué. Si la guía es ambigua, elige una interpretación, aplícala de forma consistente y díselo para que lo confirme con su profe. Todo esto se habla en el chat; dentro de la app no se mencionan las fuentes (sección 4).

## 2. Preguntar antes de construir

Después de leer, cuéntale en pocas líneas cómo ves la app (secciones, qué va en cada una) y hazle preguntas concretas. Las que importaron en la app original:
- ¿Dónde la va a usar? (la propuesta por defecto: página web que funcione en el teléfono)
- ¿Cómo quiere responder? Escribir es bueno para respuestas de texto; para fórmulas, símbolos o cosas difíciles de teclear en el celular, ofrece un teclado propio en pantalla con botones (los elementos necesarios mezclados con distractores, números y signos).
- ¿Cada pregunta pide una sola forma de responder o varias, como en sus hojas?
- ¿Ejercicios de sus hojas, inventados, o ambos? (por defecto: cerca de un tercio de sus hojas, el resto generados)
- ¿Quiere guardar su progreso? (en el dispositivo, con localStorage)
- ¿Cómo divide los temas? Respeta la división que él diga (en la app original fueron 3 temas).

Si deja preguntas sin contestar, toma la opción más útil para él, sigue adelante y dile qué elegiste.

## 3. Estructura de la app

Secciones que funcionaron (adáptalas a la materia):
- **Inicio**: qué hay en la app, progreso por sección y "para repasar" con los temas donde más falla.
- **Tarjetas**: mazos separados por grupos lógicos del material, con dirección *A → B*, *B → A* y *mezclado*. Las que no se sabe vuelven a salir unas tarjetas después. Incluye una vista de lista para repasar todo junto.
- **Teoría**: dividida en los temas del estudiante, más una pestaña "Lo básico" con lo que se usa en todos. Para cada concepto: definición, forma general, cómo reconocerlo y una tabla patrón → ejemplo resuelto.
- **Práctica**: elegir tema, modo (por ejemplo nombrar/formular, traducir ida/vuelta) y cantidad. Cada pregunta pide también clasificar (el tipo o grupo), porque así suelen ser las hojas. Al corregir, muestra la respuesta correcta, el razonamiento paso a paso y el patrón aplicado. Botón de pista. Al final: puntaje, lista de aciertos y fallos, y "repetir las que fallé".
- **Secciones extra** cuando el material las tenga (en química fueron los nombres vulgares: tarjetas, quiz de opción múltiple y tabla).

### Un motor, no listas a mano

Si las respuestas siguen reglas (nomenclatura, conjugaciones, conversiones, cálculos), programa las reglas en un motor (`engine.js`, sin DOM) que genere la pregunta y todas sus respuestas válidas. Así las preguntas no se acaban y la teoría puede usar el mismo motor para sus ejemplos, sin contradicciones. Si el material es solo memoria (historia, vocabulario), el "motor" es una lista de datos bien estructurada.

Corrige con tolerancia: ignora mayúsculas, tildes, espacios y signos; acepta variantes válidas (prefijos opcionales, sinónimos, números arábigos en vez de romanos). Lo que sí importa (por ejemplo mayúsculas en símbolos químicos o el orden cuando cambia el significado) compruébalo aparte y explica el error.

### Verificar antes de publicar

Ejecuta el motor en Node con cada ejercicio de las hojas y compara con lo que espera el profe; imprime la tabla completa y revísala. Genera también varios ejercicios aleatorios de cada tipo y léelos. Corrige el motor hasta que todo cuadre. Este paso es el que evita que el estudiante memorice algo mal.

## 4. Textos de la app: tono profesional

La app tiene que verse como un producto terminado, no como una conversación. En la interfaz:
- **No menciones las fuentes.** Nada de notas como "según la página 147 del libro", "ejemplo de la PPT", "como dice la profesora", "según tu guía", "de tu hoja", "Participa 5.18" o un pie de página con las fuentes. El contenido se presenta directo; los ejercicios de las hojas pueden llevar su número (5.61b) para que el estudiante los ubique, pero sin página ni origen. Las fuentes solo van en el README del repo.
- Sin notas ni comentarios hacia el estudiante: nada de "aquí se respeta…", "Nota: …", "tus hojas" ni frases informales como "el tema que faltaba".
- Títulos y descripciones neutros y descriptivos ("Compuestos ternarios", "Incluye sales triples y sistemas combinados").
- Etiquetas formales: los ejercicios de las hojas se marcan "Práctica de clase".
- Las decisiones sobre la guía (errores corregidos, interpretaciones, diferencias con los libros) se explican al estudiante en el chat, nunca dentro de la app.

## 5. Diseño

- **Teléfono primero.** Barra de navegación fija abajo con íconos en pantallas angostas; tablas de teoría convertidas en fichas apiladas; pestañas y chips que se deslizan de lado; botones de al menos 44 px; campos de texto de 16 px o más (en iPhone evita el zoom). Prueba a 360 y 390 px de ancho y comprueba que no haya desplazamiento horizontal.
- **Color con sentido.** Un color por sección y por tema, usado en el menú, botones, encabezados y tablas; versión clara y oscura.
- **Detalles de la materia** como decoración: en química fueron casillas de la tabla periódica con número atómico real y un fondo de átomos que se enlazan.
- **Fondo reactivo (opcional, gustó mucho):** un `<canvas>` detrás del contenido con elementos de la materia que flotan, siguen el dedo y "reaccionan" al tocar el fondo; otro canvas encima solo para los efectos de acierto (verde) y error (rojo), para que se vean sobre las tarjetas. Pausa la animación cuando la página no está visible, respeta "reducir movimiento" y pon un interruptor para apagarla.

## 6. Archivos y publicación

Organiza el código así (plantilla de compilación en `assets/build.py`):

```
src/shell.html   estilos y estructura (con marcadores /*ENGINE*/ /*FX*/ /*APP*/)
src/engine.js    reglas y datos
src/fx.js        fondo animado (opcional)
src/app.js       vistas e interacción
build.py         genera index.html completo + un fragmento para el link de Claude
```

**Siempre envíale el archivo HTML.** Cuando la app esté lista, y después de cada cambio, compila y mándale al estudiante el `index.html` completo (un solo archivo, con todo adentro) como archivo adjunto, para que él mismo lo suba a su página. Esto va además de los links, no en su lugar: no des la app por entregada sin haberle enviado el HTML.

Publica en tres lugares y, en cada cambio posterior, actualiza los tres: link de Claude, commit + push a GitHub y Vercel (que publica solo al recibir el push). Lee `references/publicacion.md` antes de crear el repo o conectar Vercel: ahí están los pasos que tiene que hacer el estudiante y los errores que ya ocurrieron (falta de viewport, Analytics que no contaba, el pull request del Vercel Agent).

## 7. Después de publicar

Pídele que la abra en su teléfono y te mande una captura. Ajusta lo que vea raro. Cada cambio: compila, prueba en tamaño de teléfono, publica en el link de Claude, haz commit con un mensaje que describa el cambio en su idioma y haz push. Al terminar, envíale el `index.html` actualizado como archivo (y `preguntas-ebullo.txt` si cambió el contenido) y dile qué cambió, en qué links ya está y cuánto tarda Vercel.

## 8. Preguntas para Ebullo (portal escolar)

Cuando la app esté lista, genera unas 100 preguntas y respuestas del tema para que el estudiante las cargue en su portal escolar (repo `AngelGu05/aula-ciencias`). Ahí la mascota Ebullo responde las dudas de cada lección comparando lo que escribe el alumno con estas preguntas guardadas (por palabras, sin IA). Se pegan en *Admin → la lección → Preguntas → pegar en bloque*.

Formato exacto (lo lee `leerBloque` en `lib/dudas-match.ts`), con una línea en blanco entre preguntas:

```
P: ¿Qué es la electronegatividad?
O: qué es la EN; definición de electronegatividad
R: Es la capacidad de un átomo para atraer los electrones de un enlace...
```

- `P:` la pregunta como la haría un alumno (máximo 300 caracteres).
- `O:` otras formas de preguntar lo mismo, separadas por `;`. Ponlas siempre: con ellas Ebullo encuentra la pregunta aunque el alumno use otras palabras (sinónimos, abreviaturas como EI o EN, "grupo 7A").
- `R:` la respuesta (máximo 4000 caracteres). Puede seguir en varias líneas (pasos 1., 2., 3. o viñetas •), pero ninguna línea de la respuesta puede empezar con `P:`, `O:` o `R:` (ni con `P.`, `O)`, `R-`), porque se leería como una pregunta nueva.
- Cubre todo: cada definición, cada tendencia (hacia dónde aumenta y por qué), máximos y mínimos, excepciones, "cómo comparo / cómo ordeno" con un ejemplo, diferencias entre conceptos que se confunden, unidades y cómo usar la app. Respuestas cortas y sencillas, en el mismo lenguaje de la app.
- Sin fuentes (regla de la sección 4) y con los mismos datos y criterios que la app, para que no se contradigan.
- El portal acepta hasta 200 por carga. Antes de entregarlo, comprueba con un script que el archivo se lee como `leerBloque`: cuenta las preguntas, revisa que ninguna quede vacía o pase los límites y que no haya repetidas.

Guárdalo como `preguntas-ebullo.txt` en la carpeta de la app, haz commit y push, y **envíaselo como archivo adjunto** junto con el `index.html`, diciéndole dónde pegarlo.
