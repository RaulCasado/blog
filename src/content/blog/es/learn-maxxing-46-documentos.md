---
title: 'Learn-maxxing: 46 documentos para descubrir que el problema no era el método'
description: 'Pasé semanas investigando cómo se aprende de verdad: 347 fuentes, 16 simulaciones y un tutor socrático. La conclusión no fue la que esperaba: el sistema tenía cero sesiones reales.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/learn-cover.jpg'
heroImageAlt: 'Un libro de metodología de la investigación sobre un escritorio con cuadernos y rotuladores'
tags: ['career', 'artificial_intelligence']
lang: 'es'
---

En 2025 hice un sprint de aprendizaje: Kaggle, CS50, React, un proyecto para organizar mi vida. Escribí una retrospectiva que sonaba muy bien. Un año después me pregunté si todo eso me había enseñado algo o solo me había hecho sentir productivo.

Así que me puse a investigar cómo se aprende. No un libro de autoayuda: 347 fuentes, 46 documentos, 16 simulaciones, 4 evaluaciones ciegas y 2 revisiones externas. Quería rediseñar `pato`, un tutor socrático que tengo para estudiar programación.

La conclusión más importante no fue pedagógica. El sistema tenía cero sesiones reales. Había pasado semanas optimizando algo que no usaba.

## Lo que sí funciona

Si tuviera que quedarme con una idea, sería esta: aprender no es consumir explicaciones. Es recuperar, espaciar y recibir feedback correctivo.

El resto son matices, pero los matices importan.

**Recuperación activa.** Hacerte preguntas antes de releer. Rowland (2014) encontró un efecto medio de 0,50 a favor del testing frente al restudio, y con feedback correctivo subía a 0,73 frente a 0,39. Sin feedback y con menos del 50 % de acierto inicial, el efecto se desvanecía (g=0,03). Traducido: si te preguntas y fallas, necesitas saber por qué. Si no, puede que solo estés practicando el error.

**Práctica espaciada.** Cepeda y compañía (2006) encontraron que el intervalo óptimo ronda el 20-40 % del horizonte que quieres recordar. Para una semana, unos días; para un año, semanas o meses. No es "cuanto más, mejor". Un intervalo demasiado largo también daña.

**Feedback correctivo.** Tiene que ser sobre la tarea o el proceso, no sobre la persona. "Esta condición no cubre el caso vacío" funciona. "Eres malo programando" no. Kluger y DeNisi revisaron décadas de estudios y vieron que más del 38 % del feedback evaluativo empeora el rendimiento.

**Ejemplos resueltos para novatos.** Cuando no sabes nada de un tema, ver un ejemplo completo y luego ir quitando piezas funciona mejor que pelear a ciegas. Pero se invierte con la experiencia: lo que ayuda al novato estorba al experto. Es el efecto de reversión de la expertise.

**Analogías con mapeo activo.** Una analogía contada sin más transfiere poco. Si el alumno tiene que decir dónde encaja y dónde se rompe, funciona bastante mejor. Y no esperes transferencia lejana: una analogía de la música no te enseña a programar.

**Interleaving selectivo.** Mezclar tipos de problemas ayuda cuando se confunden entre sí. Mezclarlo todo perjudica. En palabras sueltas, el efecto era negativo (g=−0,39). No es "hazlo todo aleatorio".

**Entrenamiento con errores.** Un bug plantado, con encuadre y corrección, mejora la transferencia (d=0,56). Un error sin corregir siembra una memoria falsa. La diferencia no es el error, es lo que haces después.

**Sueño.** Dormir antes de aprender y después de aprender ayuda. Pero no sustituye al repaso. La modulación del sueño desaparece cuando hay feedback, que es justo lo que quieres en un tutor.

**Práctica deliberada.** Subgoles, feedback y dificultad al borde de tu capacidad. Las horas solas explican entre el 18 y el 26 % de la varianza en dominios estructurados, el 4 % en educación y menos del 1 % en profesiones. No es cuánto, es cómo.

**Tutores de IA con guardrails.** Bastani y compañía encontraron que la IA sin guardrails empeoraba el aprendizaje un 17 %, y que con un tutor que no daba la respuesta el daño desaparecía. No encontraron una ganancia demostrada. Khanmigo ronda 0,06-0,08 desviaciones estándar al año y se usa un tercio de los días. La promesa honesta de un tutor es "no dañar" y forzar uso sustantivo, no "enseñar más".

## Lo que no funciona

**Los estilos de aprendizaje.** El 89,1 % de los educadores cree que hay alumnos visuales, auditivos y kinestésicos. La evidencia no sostiene la hipótesis de emparejamiento. No adaptes el formato a un estilo inventado. Adapta el método al nivel observado del tema.

**Las 10.000 horas.** La práctica explica una parte de la diferencia entre personas, pero no toda. En dominios estructurados pesa más; en educación y profesiones, mucho menos. Una réplica preregistrada del estudio de los violinistas encontró que los mejores practicaban menos horas solas que los buenos (22,7 frente a 30,7 a la semana). El debate sigue abierto, pero "horas = progreso" no se sostiene.

**La satisfacción.** Sentir que aprendes no es aprender. Deslauriers y compañía encontraron que una clase activa producía más aprendizaje y menos sensación de aprendizaje que una clase expositiva. Uttl revisó la relación entre evaluación docente y resultados y encontró correlaciones cercanas a cero. En mis simulaciones, 13 de 16 estudiantes se pusieron un 4 sobre 5, incluida la peor sesión.

**Releer, subrayar y resumir.** Dunlosky y compañía les dieron utilidad baja. Son cómodos, se sienten productivos y dejan poco poso. Cambia horas de relectura por preguntas.

**La IA que te da la respuesta.** Un ensayo de Anthropic encontró un efecto negativo de −0,738 en una tarea de programación cuando la IA resolvía el problema. Las pistas de los LLM fallan entre el 9 y el 32 % de las veces. La IA que pregunta y te obliga a pensar no es lo mismo que la IA que te escribe el código.

**El 2 sigma de Bloom.** La tutoría humana ronda d=0,79; los sistemas inteligentes paso a paso, 0,76; los sistemas que solo dan la respuesta, 0,31. El 2 sigma no sobrevive a la revisión. No vendas milagros.

**La ceremonia.** En una prueba de estrés, la versión completa del tutor multiplicó los turnos por 5 o 7 y generó más fricción después de la entrega que durante el diseño. El cumplimiento mínimo empezó en el turno 19. La ceremonia mata la adherencia.

**El N-of-1 como juez.** Un experimento personal informa, pero no arbitra. Con un umbral de d≥0,8, el instrumento retiraría todo por construcción. Es una máquina de desmantelar con certificado de rigor.

**El intervalo de confianza con n=3.** "Tres de tres, luego lo domino" es teatro estadístico. El límite inferior de un Wilson con 3/3 es 0,438. No es "dominado".

## Mi historial bajo la lupa

Cuando miras tu propia experiencia con esta lupa, algunas cosas cambian de significado.

**42.** Aprender haciendo, sin clases, con peer-to-peer y C. Conservo el hacer y el feedback de los compañeros. Lo que añadiría es feedback correctivo y repaso espaciado. Y no romantizaría el sufrimiento: el struggle sin feedback y con menos del 50 % de acierto no rinde.

**CS50.** Estructura, fundamentos, un proyecto final. Mi Juego de la Vida tenía MVC, Tkinter y una arquitectura que sobraba para el enunciado. La comunidad me lo dijo y me dolió. La lección no es "no arquitectes", es "entiende el alcance antes de arquitectar". Scope beats complexity.

**Kaggle.** Progresión metódica, pipelines, validación cruzada, data leakage, feature engineering, 50 épocas a 6 minutos. Conservo la progresión y la paciencia. Lo que cambiaría es la métrica: no confundas horas de GPU con progreso.

**Mi primer trabajo.** Código real, bugs que afectan a personas, código heredado, comunicar bloqueos. Ahí aprendí que un cambio mío afectaba a gente que no veía. Conservo la responsabilidad. Lo que faltaba era reflexión: cerrar el día y preguntarme qué he aprendido, no solo qué he entregado.

**La NASA Space Apps.** Intensidad, equipo, deadline y la sensación de aprender más en un fin de semana que en meses. Esa sensación no es una medida. Conservo la intensidad y el proyecto. Lo que mediría es lo que queda una semana después.

**Construir herramientas.** `energylog`, `devflow`, `pato`. Automatizar es útil, pero el cuello de botella es el uso. La herramienta perfecta que no usas vale cero.

## El experimento: un tutor que no me da la respuesta

`pato` nació como un tutor socrático para programar. La idea era simple: no darte la solución, hacerte preguntas, darte pistas graduadas y obligarte a depurar. Si te equivocas, no te valida en falso.

La investigación me dejó una versión mejorada, pero también me enseñó sus fallos.

Hice 16 simulaciones con perfiles de estudiante, 4 evaluaciones ciegas, 4 pruebas de estrés y 2 revisiones externas. Los hallazgos operativos:

- En 12 de 16 sesiones el tutor anticipó la respuesta, negó una hipótesis o se respondió a sí mismo la pregunta que luego usaba como test. El fallo dominante no era el contenido, era el protocolo.
- La confianza numérica no discriminaba. 13 de 16 dijeron 4 sobre 5. La peor sesión empató con las mejores.
- El trabajo propio del estudiante correlacionaba con la retención plausible. Las sesiones con contenido prestado o ensayado tenían peor retención.
- La reversión de la expertise se reprodujo: el mismo ritmo que ayudaba a un novato frustraba a alguien con más nivel. La calibración lo arregló.
- El feedback inmediato mataba los pasos en falso; el diferido producía un eureka propio. No sé cuál es mejor para retener. La evidencia no lo decide.
- La ceremonia completa rompía el flujo: 30 turnos frente a 4-6, y 19 turnos extra después de la entrega.
- El modo rápido funcionaba, pero derivaba al modo por defecto. La gente lo usaba para evitar la fricción.

Las simulaciones no son evidencia de eficacia. Son evidencia operativa. El mismo modelo hacía de tutor y de estudiante. Lo único que puedo defender es lo que vi en el protocolo, no lo que aprendería una persona real.

## Los errores del proceso

Esta es la parte que más me costó escribir.

**46 documentos y cero sesiones.** `repaso.json` tenía 0 preguntas. `Diario/` estaba vacío. El perfil no estaba confirmado. Todo número pedagógico del proyecto era literatura transferida, no medición local. La primera conclusión operativa no era pedagógica: haz que el sistema corra una semana antes de optimizar nada.

**El SM-2 a mano.** El LLM hacía la aritmética, reescribía el JSON entero y el factor de facilidad no tenía tope. Con 10 respuestas de 5, el intervalo se disparó a 258 días en 5 repasos. En el caso extremo, 57.298 días. Sin alarma. La lección: el LLM dialoga, el script computa.

**La consulta que fallaba en silencio.** La fuente "sesiones anteriores" consultaba tablas legacy. El contenido actual vive en otras tablas. Solo 12 de 82 sesiones tenían datos en las viejas. No lanzaba error. Es el peor tipo de bug: el que te hace creer que no hay datos.

**El ejemplo H.** Un ejemplo del tutor negaba un acierto del alumno. El documento estaba enseñando el peor comportamiento posible. No era un bug de código, era un fallo de diseño.

**El juez y parte.** El mismo agente enseñaba, calificaba en secreto, fijaba intervalos y cambiaba niveles. La rúbrica v2 con "con pista = fallo" y el flag determinista son la respuesta, pero el conflicto de intereses era estructural.

**La pregunta de estilo después de cada bloque.** Aprendía satisfacción, no aprendizaje. Sin escape ni decaimiento, el perfil se contaminaba con respuestas mecánicas.

**El diario por bloque.** No escala. 120 notas al mes a 4 bloques al día. En la prueba de estrés, el diario era de 4 palabras.

**El modo repaso sin válvulas.** Producía 5-8 preguntas nuevas al día sin tope, sin leeches y sin redistribuir las vencidas. El fallo diario eterno castigaba la dificultad que el propio sistema entrenaba.

**"Acordado" no es "escrito".** La segunda revisión externa verificó 6 de 6 argumentos honestos, pero 0 de 6 concesiones estaban fusionadas en los ficheros de diseño. `leech`, `spread`, el tope, el `verbatim`, la división de mazos y el sustituto de la confianza solo existían en el documento de respuesta. El proceso confundió "acordado" con "escrito".

**Los 9 errores residuales.** La segunda revisión encontró nueve errores nuevos: la aritmética de las válvulas no cerraba, la alarma contra 0,90 sufría sesgo de selección, el decay resucitaba ítems retirados, la rúbrica se contradecía sobre las pistas y el "coste 0" era falso en tres reglas. El veredicto fue "no listo como paquete; sí tras fusionar siete líneas".

## El plan honesto

Si empezara hoy, haría esto:

1. **Correr el sistema una semana.** Sin perfil, sin diario, sin calibración. Solo usarlo y registrar.
2. **Medir retención a 3-7 días y transferencia.** No satisfacción, no confianza, no "me siento productivo".
3. **Una variable a la vez.** Preregistrar el cambio, fijar el delay y congelar el scheduler.
4. **Primero no dañar.** Guardrails socráticos como cinturón de seguridad, no como motor. El motor es recuperación + espaciado.
5. **El repo como mazo.** Un test que falla es una pregunta que se hace sola: verificable, sin tokens y con feedback inmediato. Es la idea más barata de todo el proyecto.
6. **SM-2 fijo con rúbrica v2 primero.** FSRS-6 solo después de unas 50 repeticiones reales. El benchmark de FSRS es de vocabulario y no es estrictamente justo para código.
7. **Arnés determinista.** El LLM dialoga; el script guarda el log, calcula los intervalos y avisa si el factor de facilidad se desvía.
8. **Ceremonia mínima.** Cierre en 2 turnos, un diario por sesión y un modo rápido con contador de delegaciones.

## Qué me llevo

El mejor sistema de aprendizaje es el que usas. El resto es decoración.

He pasado de acumular cursos y proyectos a intentar diseñar el sistema que me obligue a hacer lo que ya sabía que funcionaba: recuperar, espaciar y recibir feedback. Y descubrí que el problema no era el método. Era que no lo usaba.

No sé si la fricción socrática añade ganancia. Sé que elimina daño. No sé si el feedback inmediato es mejor que el diferido. Sé que sin feedback el testing pierde fuerza. No sé si mi tutor enseña más que un libro. Sé que un sistema sin uso no enseña nada.

Si te queda una idea, que sea esta: antes de optimizar tu forma de estudiar, mide lo que de verdad queda una semana después. Es incómodo. Es la única vara que no se engaña.

## Referencias

- Rowland, C. A. (2014). The effect of testing versus restudy on retention: a meta-analytic review of the testing effect. *Psychological Bulletin*. [DOI](https://doi.org/10.1037/a0037559)
- Cepeda, N. J. et al. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. *Psychological Bulletin*. [DOI](https://doi.org/10.1037/0033-2909.132.3.354)
- Dunlosky, J. et al. (2013). Improving students' learning with effective learning techniques. *Psychological Science in the Public Interest*. [DOI](https://doi.org/10.1177/1529100612453266)
- Kalyuga, S. et al. (2003). The expertise reversal effect. *Educational Psychologist*. [DOI](https://doi.org/10.1207/S15326985EP3801_4)
- Rohrer, D. et al. (2015). Interleaved practice improves mathematics learning. *Journal of Educational Psychology*. [DOI](https://doi.org/10.1037/edu0000001)
- Deslauriers, L. et al. (2019). Measuring actual learning versus feeling of learning. *PNAS*. [DOI](https://doi.org/10.1073/pnas.1821936116)
- Uttl, B. et al. (2017). Meta-analysis of faculty's teaching effectiveness. *Studies in Educational Evaluation*. [DOI](https://doi.org/10.1016/j.stueduc.2016.08.007)
- VanLehn, K. (2011). The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems. *Educational Psychologist*. [DOI](https://doi.org/10.1080/00461520.2011.611369)
- Bastani, H. et al. (2024). Generative AI can harm learning. [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4895486)
- Macnamara, B. N. et al. (2014). Deliberate practice and performance: A meta-analysis. *Psychological Science*. [DOI](https://doi.org/10.1177/0956797614535810)

*Foto de portada: [Yen Vu en Unsplash](https://unsplash.com/photos/research-design-book-on-a-desk-with-notebooks-07d1RdYYRjM), bajo la [licencia Unsplash](https://unsplash.com/license).*
