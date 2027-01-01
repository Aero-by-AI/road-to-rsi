# El camino hacia el RSI

**Josué Iñaki Pico (Aero-by-AI)** · a 1 de enero de 2027

[English](README.md) · [Português](README.pt.md) · [中文](README.zh.md) · [हिन्दी](README.hi.md) · **Español** · [العربية](README.ar.md) · [Hrvatski](README.hr.md) · [Български](README.bg.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

Una IA solo se ha mejorado a sí misma de verdad cuando la versión que creó puede hacer un próximo cambio mejor que el que haría la original, con el mismo fallo por corregir y el mismo número de intentos.

Esa es la línea de meta que uso para la automejora recursiva (RSI). Mis modelos todavía no la han cruzado. Esta página es el camino hasta aquí: lo que estudié, lo que faltaba, lo que construí, lo que medí y lo que salió mal.

Para mí, el RSI son dos cosas juntas: **un conjunto de herramientas que la IA pueda usar de verdad y un conjunto de reglas bien definidas para el proceso de mejora.** Cuando busqué, no encontré el conjunto de herramientas, así que empecé a construirlo.

[Sobre el método: experimentación exploratoria](#about-the-method) · [Lo que faltaba](#lo-que-faltaba) · [El depurador](#el-depurador) · [El camino](#el-camino) · [Los números](#los-números) · [Errores que se volvieron reglas](#errores-que-se-volvieron-reglas) · [Las 11 reglas](#las-11-reglas) · [Lo que estudié](#lo-que-estudié) · [Hoy](#hoy)

<a id="about-the-method"></a>

## Sobre el método: experimentación exploratoria

Los estudios y las pruebas de este repositorio se hacen por *experimentación exploratoria*: parten de un concepto inicial, no de la teoría ya hecha, y siguen lo que muestran los experimentos. No se puede llegar a un lugar completamente nuevo con un manual que ya dice cómo es el camino y cómo funciona.

Por eso encontrarás nombres fantasiosos y analogías en medio de partes científicas, a veces para cosas que ya tienen un nombre técnico. Aquí, por ejemplo, un *circuito de memoria* es un cambio pequeño en los pesos que guarda una conversación. El nombre muestra cómo se exploró la idea. Lo que sostiene cada resultado son las mediciones, los controles y los límites escritos junto a él.

## Lo que faltaba

Una IA que trabaja sobre sí misma tiene que recorrer un ciclo: encontrar un fallo, mirar dentro, cambiar algo, medir, deshacer o conservar, recordar, volver a empezar. Cada paso necesita una herramienta.

| Para mejorarse, la IA tiene que | Lo que encontré | Lo que construí | En qué punto está |
|---|---|---|---|
| **Verse funcionando** | Buenas bibliotecas de investigación, para un modelo que cargan ellas mismas | Trazas capa por capa en [live-weights](https://github.com/Aero-by-AI/live-weights) y una traza de la respuesta en [Demiurge](https://github.com/Aero-by-AI/demiurge) que señala las piezas detrás de una palabra | Funciona en el modelo completo de 35B |
| **Cambiarse sin reiniciar** | Editar el archivo, convertir, cuantizar, volver a cargarlo todo | Edición de los pesos en la memoria de la GPU, con el modelo en marcha | Funciona, y todo cambio se puede deshacer |
| **Parar en mitad de un pensamiento** | Depuradores que ejecutan el modelo dentro de sí mismos | Un depurador que se conecta a un motor que ya está en marcha (Gufo, compilado con mi parche) | Parar y seguir funciona en el modelo completo: 300 de 300 respuestas sin cambios. Cambiar el estado parado se probó en una copia recortada a 4 capas |
| **Saber si mejoró** | Es fácil dejar que el modelo se ponga la nota a sí mismo | Un juez hecho solo de código, preguntas selladas y controles aleatorios | Funciona, y hasta ahora no ha aprobado ninguna mejora |
| **Recordar lo que intentó** | Un contexto que se llena y se desgasta | Circuitos de memoria y un cuaderno que pasa de una ejecución a la siguiente | Los circuitos pasaron pruebas cortas, y el trabajo largo se está probando ahora. El cuaderno entre ejecuciones está hecho, pero no se ha usado con el modelo real |
| **Seguir un proceso** | Recetas sueltas | 16 reglas para la edición más pequeña, 11 reglas para el RSI | Qwen4 ya se editó a sí mismo con las 16. Las 11 no están probadas como conjunto |

## El depurador

Supón que la IA tiene una idea sobre sus propios pesos. De la forma habitual, cambia un archivo, lo convierte, vuelve a cargar unos 49 GB y solo entonces descubre que la idea era mala. Y para la idea siguiente todo empieza otra vez.

Con un depurador que trabaja en vivo, la idea entra en el modelo en marcha, la pregunta se hace al momento y el cambio sale. La IA puede fallar muchas veces seguidas con el mismo modelo cargado, y nadie tiene que tocar la máquina. Por eso considero que esta es una de las herramientas más importantes para una automejora real y totalmente autónoma: **permite que la IA trabaje sobre el modelo que está en marcha, en el momento en que está en marcha.**

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/editor-qwen4.jpg" alt="El panel de live-weights con el editor de pesos abierto en Qwen4" width="100%"></p>

Hay tres inyecciones en vivo, cada una en un lugar distinto:

1. **En los pesos.** Un programa aparte encuentra los tensores en la memoria de la GPU (648 de los 882 de Qwen4) y escribe en ellos con el modelo cargado. El archivo del disco queda como estaba, y restaurar devuelve los bytes originales.
2. **En el pensamiento.** El modelo se para después de una capa, en mitad de una palabra. El estado se puede leer y cambiar. Luego avanza una capa, o sigue con el mismo cálculo.
3. **En la memoria.** Una conversación se convierte en un cambio pequeño en los pesos. Entra, 32 símbolos fijos pasan una vez por el modelo, y sale. El modelo recuerda la conversación sin tener el texto en el contexto.

La [tabla de live-weights](https://github.com/Aero-by-AI/live-weights#readme) compara el depurador con los otros que leí, según tres criterios: detiene el cálculo en mitad de una palabra, cambia el estado mientras está parado y trabaja sobre un motor aparte que ya está en marcha.

## El camino

**Del 27 al 29 de noviembre. Empezó por el daño.** Quería saber qué rompe la compresión en un modelo, desde un solo peso hasta la respuesta. Esperaba encontrar el lugar del daño. No tiene lugar: está repartido por todas partes. Lo que sí se ve es la duda. En un conjunto de cuentas, revisar el 20% de respuestas en las que el modelo original estaba menos seguro detectó el 78% de sus errores. En las versiones comprimidas, detectó entre el 39% y el 68%.†

**11 de diciembre. Pequeño y barato.** No puedo competir con empresas que hacen pruebas de millones. Decidí que diez buenas pruebas de 10 minutos valen más que una sola de una hora. En un modelo pequeño, 3 matrices de 196 recuperaron el 18,7% de lo que la compresión había quitado. Tres al azar recuperaron el 2,7%.

**20 de diciembre. El modelo despierto.** Me pregunté por qué había que editar los pesos en un archivo si ya estaban en la memoria. Ese día se escribió el primer cambio en un modelo cargado. La respuesta cambió, lo restauré, y la respuesta original volvió idéntica.† live-weights se hizo público al día siguiente.

**21 y 22 de diciembre. La búsqueda a ciegas.** El 21, con el juez listo, se hicieron 102 ensayos, saltando capas o simplificando matrices, y ninguno fue aprobado.† El 22 busqué la «zona de las matemáticas» y apagué 45 expertos que parecían serlo. Las cuentas difíciles siguieron en 24 de 24.† Una habilidad no vive donde se enciende.

**24 de diciembre. Pulse.** El modelo inventaba cosas sobre un hecho que conocía.† En vez de buscar a ciegas, escribí la respuesta correcta y seguí los dos caminos, el correcto y el suyo. Al principio la búsqueda empezaba en la capa donde estaban más lejos uno del otro, y en un caso nuevo eso falló esa misma noche. Desde entonces recorre el modelo entero, empieza donde un toque ayuda más, avanza hacia los dos lados y busca el cambio más pequeño que trae la respuesta de vuelta. Ese mismo día quité «AGI» de los objetivos y me quedé con el RSI, con la línea de meta del principio de esta página.

**25 de diciembre. El modelo se editó a sí mismo.** También cambié de modelo: el anterior ya había sido alterado antes de llegar a mí y podía contaminar los resultados. Qwen4 recibió 15 reglas y las herramientas. La primera edición que aprobó no pasó mi revisión, porque cambios al azar hacían lo mismo en 6 de 10 sorteos. Corregí las reglas, que pasaron a ser 16, y lo intentó de nuevo. Eligió la pregunta, escribió la respuesta objetivo, recorrió sus 40 capas en bandas de cuatro y cambió cuatro de ellas. Esa edición superó a los controles.

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/self-edit-qwen4.png" alt="Qwen4 editó cuatro de sus propias capas mientras estaba en marcha. Antes no da ninguna cifra de muertes de la Gran Hambruna China. Después, sí" width="100%"></p>

También mostró el límite. Con el razonamiento activado, el modelo original ya sabía la respuesta. La edición no le enseñó nada nuevo: solo permitió que el modelo dijera, sin pensar, lo que ya sabía. Y de otras 12 preguntas sobre temas censurados, dos empeoraron.

**26 de diciembre. La fuga.** Se perdió una ronda entera y el modelo rechazó todas las peticiones durante unas tres horas. Culpé a la fuerza de las ediciones. La causa era la propia escritura, que pasaba del final de un bloque de memoria de la GPU y dañaba el tensor guardado a continuación. Cuando lo entendí, pude predecir qué vecino sería alcanzado: 146 de 146.

**27 de diciembre. Insistir.** La máquina se cayó en mitad de una prueba, antes de un solo número útil. La repetí con pausas y terminó. Esa noche empecé Demiurge, un laboratorio que ejecuta el modelo de 35B desde el disco con cada cabeza y cada experto al alcance. Después llegó Pulse Core, un lenguaje para escribir circuitos que entran en el modelo y salen de él. Los dos se hicieron públicos el 29.

**28 de diciembre. Una copia trabajando en la otra.** Una copia de Qwen4 recibió herramientas para arreglar otra. Encontró un fallo real: escribir al revés palabras de seis letras o más. Probó cinco cambios y no arregló nada. También se equivocó en las respuestas de referencia en los mismos temas que la copia que examinaba. La verdad tiene que venir de fuera.

**29 de diciembre. Memoria sin texto.** La conversación convertida en circuito respondió 9 de 9 preguntas. Otra versión, encendida todo el tiempo, acertó 4. Funciona mejor cuando se dispara una vez y se va.

**31 de diciembre. Las partes juntas.** Ver [Hoy](#hoy).

† Medido en Qwen3.8-Flash-Next, el modelo anterior. Todo lo demás aquí es Qwen4-35B-A3B, salvo el 11 de diciembre, que es Qwen2.5-1.5B.

## Los números

Un número dice poco sin el que tiene al lado, así que cada resultado viene con su control.

| Pregunta | Resultado | Control | Veredicto |
|---|---|---|---|
| ¿Pueden las ediciones a ciegas mejorar el modelo?† | 0 de 102 ensayos aprobados. El mejor pasó de 269 a 285 de 512 en tipos de pregunta conocidos | La misma edición en tipos nuevos: de 297 a 296 de 384 | Falló |
| ¿Puede el modelo elegir su propia edición? | Da la cifra en 6 de 12 formulaciones | Original 0 de 12, al azar 3 de 60, direcciones de otros temas 2 de 120 | Pasó, en un caso |
| ¿Esa edición dañó sus matemáticas? | 130 de 134 problemas difíciles | Original 130, al azar 128, 129 y 131 | Sin pérdida visible, pero la prueba está cerca de su techo |
| ¿Importa qué neuronas se cambian? | 24 de 30 temas contados, girando el 0,09% de las neuronas de las capas 8 a 36 | Neuronas al azar: 4, 0 y 1 | Sí, pero no se cumplió el criterio completo: también inventó o negó en 10 respuestas, frente a 3 del original |
| ¿Se puede cambiar un comportamiento sin tocar el resto? | Un rechazo se invirtió en 19 de 30 formulaciones, frente a 7 antes | La palabra siguiente cambió en 108 de 300 textos sin relación | Falló: se filtra |
| ¿Podemos encontrar las piezas que decidieron una palabra? | Las 8 piezas encontradas pesaron más que 8 al azar en 24 de 24 textos | Quitarlas cambió la palabra en 11 de 24 textos; las del azar, en 2 de 120 sorteos | Pasó |
| ¿Quién trae de vuelta el principio de una conversación? | 16 de 160 cabezas de atención suben los tokens de hechos correctos del 42,1% al 85,5% | El mejor de 3 grupos al azar: 66,9% | Pasó al leer. Al escribir, 15 de 36 |
| ¿Un empujón de «curiosidad» resuelve más acertijos? | 35 de 40 | Sin empujón 37, empujón al azar 39 | Falló |
| ¿Puede una conversación convertirse en un cambio en los pesos? | 9 de 9, con 32 posiciones en lugar de 117 a 139 | Nada 0 de 9. Circuito de otra conversación 0 de 9 en la lectura, 1 en la nota automática | Pasó, en conversaciones cortas |
| ¿Hace Demiurge las mismas cuentas que la referencia? | 63.326.236 valores, 0 diferentes | La referencia es el código de CPU de Gufo | Pasó, en 24 tokens |

Detalles, límites y otros estudios: [hallazgos técnicos](https://github.com/Aero-by-AI/live-weights/tree/main/findings) y [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed).

## Errores que se volvieron reglas

- **«0 de 3 al azar» me engañó.** La misma pregunta dio después 6 de 10. Tres sorteos no prueban nada, y ahora son al menos 10.†
- **El azar puede ser un rival débil.** Una dirección al azar alteró el texto común 3,4 veces menos que una real. El control fuerte es una dirección real de otro tema.
- **La probabilidad subió y la respuesta estaba mal.** En un caso la búsqueda dijo «correcto» para una respuesta que negaba el hecho. Ahora se lee la respuesta entera.†
- **Solo probé sin razonamiento.** Con el razonamiento activado, el modelo ya lo sabía. Un fallo solo cuenta si resiste de las dos formas.
- **La regla de medir también tiembla.** Cambiar el último bit o los dos últimos en una fila de una capa ya cambia la palabra siguiente en unos 35 de 300 textos. Ahora todo efecto se compara con eso.
- **Las cuentas no lo miden todo.** Barajar una matriz entera en la capa 10 o en la 21 costó menos de 4 de 64 sumas. Cuando pasé a textos comunes, con una matriz de la capa 5, el daño estaba en historias, sentimientos y diálogos, y casi nada en hechos y código.
- **Arreglar el caso y estropear al vecino no es arreglar.** Ahora los vecinos se eligen antes de la edición.

## Las 11 reglas

El proceso que cualquier IA tiene que seguir aquí, sea quien sea quien dirija:

1. Encontrar un fallo real, repetido en varias formulaciones y con el razonamiento activado.
2. Comprobar la verdad fuera del modelo, en dos fuentes.
3. Ajustar solo lo que el modelo ya sabe.
4. Antes de tocar nada, escribir la respuesta correcta, qué haría desistir y qué no puede empeorar.
5. Un cambio a la vez, el más pequeño que funcione.
6. Filtrar con 10 ediciones al azar de igual empuje. Aprobar solo si gana a todas las 20k − 1, k = ediciones probadas.
7. Decidir leyendo las respuestas a preguntas que no se usaron en la búsqueda.
8. Quien edita no ve, ni cambia, ni juzga la prueba final.
9. Volver siempre al estado aprobado, y comprobar que se volvió.
10. Registrarlo todo, también los fallos. La ronda siguiente empieza por leerlo.
11. Llamarlo RSI solo si el modelo nuevo edita una copia del mismo modelo mejor que el original.

Las reglas 3 a 7 salieron de mis propias mediciones. Las otras siguen siendo candidatas, y la regla 1 está a medias.

## Lo que estudié

**Modelos que se cambian a sí mismos.** No soy el primero en hacer que un modelo se edite a sí mismo. Estos son los trabajos con los que comparo el mío:
- [STaR](https://arxiv.org/abs/2203.14465) (2022): el modelo aprende de su propio razonamiento cuando la respuesta se puede comprobar.
- [SEAL, Self-Adapting Language Models](https://arxiv.org/abs/2506.10943) (2025): el modelo escribe sus propios datos de entrenamiento.
- [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) (16 de noviembre de 2026): el modelo parte de un diagnóstico de su propio fallo.
- [Recursive Self-Editing](https://arxiv.org/abs/2611.29513) (22 de noviembre de 2026): cinco generaciones de ediciones escritas por el modelo.
- [Self-Improvement Memory](https://arxiv.org/abs/2611.18856) (13 de noviembre de 2026): guardar cada intento, incluidos los que fallaron. Mi cuaderno entre ejecuciones adapta esta idea, y aún no está probado.

**Dónde vive el conocimiento y cómo editarlo:**
- [ROME](https://arxiv.org/abs/2202.05262) y [MEMIT](https://arxiv.org/abs/2210.07229): editar hechos y probar tanto los vecinos como el objetivo.
- [Refusal Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717): la base de la edición que usa Pulse.
- [LASER](https://arxiv.org/abs/2312.13558): reducir el rango de una sola capa.
- [MeZO](https://arxiv.org/abs/2305.17333): ajustar por ensayo, sin retropropagación.
- [Tuned Lens](https://arxiv.org/abs/2303.08112): leer lo que cada capa ya sabe.

**Memoria:** [Attention Matching](https://arxiv.org/abs/2602.16284), [Latent Context Compilation](https://arxiv.org/abs/2602.21221), [Self-Keyed In-Parameter Memorization](https://arxiv.org/abs/2610.36948) y [Retrieval Head](https://arxiv.org/abs/2404.15574).

**Proyectos en los que esto se apoya o de los que aprendió:** [Gufo](https://github.com/gufo-org/gufo), [llama.cpp](https://github.com/ggml-org/llama.cpp), [Project Maya](https://github.com/mw00/project-maya), [Heretic](https://github.com/p-e-w/heretic), [weights-lab](https://github.com/oumi-ai/weights-lab), [RogueLM](https://github.com/italianconcerto/roguelm), [Calmer](https://huggingface.co/Xananthium/Calmer-Qwen3.8-Flash-Next) y los modelos abiertos del equipo de Qwen.

## Hoy

Las herramientas existen por separado. Lo que estoy construyendo ahora las une en un solo ciclo, con una IA y un juez hecho de código:

- La IA recibe un objetivo pequeño y da un paso cada vez.
- En cada paso elige un cambio en una pieza del modelo. El programa lo aplica, hace las preguntas, compara las respuestas con las correctas y lo deshace.
- Seis reglas mínimas entran como circuitos, cada una en su momento: inicio, cada paso, desvío del rumbo, acierto, fallo y objetivo alcanzado.
- El contexto se limpia en cada paso. Lo que queda es una nota corta, y los temas que no se usan se van apagando.
- La misma IA también se ejecuta con todo esto apagado. Ese es el control.

La primera ejecución terminó el 31 de diciembre, con tres objetivos pequeños y una sola ejecución de cada lado. Con el ciclo encendido, la IA cerró 2 de los 3 objetivos; el control cerró 1. En las preguntas que nunca había visto, el ciclo no ganó nada frente al control: 0 aciertos contra 1, de 6, en el primer objetivo, y lo mismo en ambos lados en los otros dos (4 de 8 y 5 de 8). En el tercer objetivo, el control gastó sus 12 pasos escribiendo cambios que el programa rechaza, y el aviso no decía por qué, así que parte de la diferencia puede venir de ahí. Este ciclo aún no es público.

Lo que sigue abierto:

- Ninguna edición ha mejorado el modelo y además ha pasado las preguntas selladas.
- No sé cómo arreglar una respuesta sin que se filtre a otras.
- La memoria por circuito no está probada en conversaciones largas.
- Todavía no he podido probar si un modelo mío, mejorado, haría la próxima edición mejor que el original. Esa es la pregunta que lo decide todo.

## Las herramientas

| | |
|---|---|
| [live-weights](https://github.com/Aero-by-AI/live-weights) | Editar, depurar y medir un modelo mientras está en marcha |
| [Demiurge](https://github.com/Aero-by-AI/demiurge) | Un laboratorio para el interior de un modelo: rastrear, apagar, inyectar |
| [Pulse Core](https://github.com/Aero-by-AI/pulse-core) | El lenguaje de los circuitos que entran y salen |
| [weights-mcp](https://github.com/Aero-by-AI/weights-mcp) | Permite que una IA lea y compare pesos por sí misma |
| [agent-sandbox](https://github.com/Aero-by-AI/agent-sandbox) | Una caja cerrada donde el modelo trabaja sobre sus propios pesos |
| [eval-mutation](https://github.com/Aero-by-AI/eval-mutation) | Rompe el modelo a propósito para ver si la prueba lo nota |
| [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed) | El mapa del modelo: cada tensor, cada ecuación |

El registro de la edición que Qwen4 se hizo a sí mismo, incluido el intento que falló, está en [`examples/self-edit`](https://github.com/Aero-by-AI/live-weights/tree/main/examples/self-edit).
