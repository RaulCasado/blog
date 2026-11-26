---
title: 'Por qué gastaba tokens como si fueran gratis'
description: 'Auditoría de 155 sesiones de Claude Code y 47 tareas de devflow: el 64 % del consumo estaba en un proyecto, el 37 % en contexto que no se usaba y el 83 % en 20 sesiones de más de 150k tokens. Esto es lo que cambié.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/tokens-cover.jpg'
heroImageAlt: 'Una calculadora, un cuaderno y unas gafas sobre una mesa, como una auditoría de gastos'
tags: ['artificial_intelligence', 'devops']
lang: 'es'
---

Tengo una suscripción a Claude. No pago por token, así que durante meses viví en una mentira cómoda: si no veo una factura, no estoy gastando. Hasta que un día abrí los transcripts y sumé.

No fue un ejercicio de contabilidad. Fue una auditoría para entender por qué algunas sesiones se sentían lentas, por qué el contexto se volvía tonto a las tres horas y por qué devflow parecía caro. Spoiler: devflow no era el problema.

## Lo que medí

Analicé 155 transcripts de Claude Code, unos 400 MB, de 71 sesiones principales y 83 subagentes, entre el 12 de octubre y el 1 de noviembre. También miré las métricas de devflow en el servidor: 370 pasos y 47 tareas.

Para comparar peras con peras, ponderé los tokens por tipo y por modelo:

- Entrada normal: 1.
- Escritura de caché de 5 minutos: 1,25.
- Escritura de caché de 1 hora: 2.
- Lectura de caché: 0,1.
- Salida: 5.
- Opus: 1. Sonnet: 0,6. Haiku: 0,2.

No es una factura exacta, porque voy con suscripción. Es una medida de cuota y de tiempo. Para lo que quería saber, sobraba.

## La sorpresa: el dinero no estaba donde creía

DeepSeek, el modelo que usa devflow, había costado 2,88 € en 47 tareas. Menos que un café.

Lo caro eran mis sesiones interactivas en el portátil. Sobre todo las del proyecto del servidor, que se llevaban el 64 % de todo el consumo. El 13 % era un proyecto de diseño, el 8 % el portátil, el 5 % la extensión de VS Code y el resto migas.

Durante semanas pensé que devflow era el agujero. El agujero era yo, abriendo una sesión para cada cosa y dejándola viva durante días.

## Las tres fugas

### 1. El contexto que nunca se limpiaba

El 37 % del coste estaba en contexto arrastrado que ya no se usaba. El 83 % del coste se concentraba en 20 sesiones que pasaron de 150k tokens. La sesión más larga llegó a 668k.

¿Y cuántas veces había usado `/clear`? Tres veces en 71 sesiones. Una compactación en total.

Claude Code reenvía todo el historial en cada turno. Con caché, lo que ya estaba se relee a 0,1x, pero sigue ocupando sitio y sigue costando. Una sesión de 600k tokens cuesta unos 60k tokens base por turno solo por existir, aunque escribas "ok".

### 2. La ventana de 1M

El 38 % del coste estaba en llamadas de más de 300k tokens. Con la ventana de 1M, la autocompactación casi nunca saltaba: podías llegar a 950k sin que el sistema te obligara a parar. Yo lo veía como una función. Era una barra libre.

### 3. Las sesiones de ocho horas y el café de después

El 25 % del coste estaba en siete sesiones de más de ocho horas. Otra vez, sesiones que dejaba abiertas mientras hacía otras cosas. Y un 6 % extra venía de volver después de más de una hora: la caché de 1 hora caduca, se reescribe entera y se paga a 2x.

También había un 15 % de la salida en Opus con esfuerzo `xhigh` por defecto, y 344 de 560 lecturas eran imágenes que se reenviaban en cada turno hasta que hacía `/clear`.

## Lo que cambié

### Una tarea, una sesión

Ahora hago `/clear` al cambiar de tema. Si necesito continuidad, escribo lo decidido en el `.md` del proyecto y empiezo limpio. Si de verdad necesito el hilo, uso `/compact` diciendo qué conservar.

No es una técnica de productividad. Es contabilidad. Una sesión que dura tres días no es una sesión, es una habitación llena de cosas que ya no necesitas.

### Tope duro de contexto

Desactivé la ventana de 1M con `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`. La autocompactación vuelve a saltar sobre los 160k. Si un día necesito 1M para algo concreto, quito la variable para esa sesión y la vuelvo a poner.

### Prefijo estable

No cambio de modelo dentro de una sesión. Cada `/model` invalida la caché. Tampoco edito el `CLAUDE.md` ni la configuración de MCP con la sesión abierta. Si cambia el prefijo, se paga otra vez.

### Cerrar después de una hora

Si voy a estar más de una hora fuera, cierro la sesión o hago `/clear` al volver. Puse un hook, `context-guard.py`, que me avisa cuando el contexto se está poniendo gordo o cuando llevo mucho rato sin actividad.

### Subagentes para lo que no necesito leer

Los logs, los JSONL y las páginas web van a un subagente. Solo vuelve el resumen. Las capturas las analiza un subagente Haiku y yo hago `/clear` después. No necesito tener 20 imágenes en el contexto para saber que un botón está desalineado.

### Modelo por defecto, no por inercia

Puse Sonnet como modelo por defecto y Opus solo cuando voy a planificar algo gordo. El esfuerzo global pasó de `xhigh` a `high`. Los subagentes que no especifican modelo van a Haiku.

### Menos skills y menos MCP

El prefijo fijo de cada sesión era de unos 41k tokens, con una mediana de 41k y un p90 de 43k. Va cacheado a 0,1x, así que no era el grueso del problema, pero tampoco era gratis.

Quité `cv-mirror`, que fallaba en cada arranque. Pasé `openings-mcp`, con 40 herramientas que no había usado nunca, al ámbito del proyecto donde busco empleo. Desactivé `agent-reach`, que añadía unos 350 tokens por petición y lo había usado una vez en tres semanas. Dejé solo `chrome-devtools`, que era el único MCP con uso real. La recomendación era fijar su versión en lugar de `@latest`, que hace que `npx` consulte la red en cada arranque, pero eso quedó pendiente.

Nada de esto bajó la factura de forma apreciable. Lo hizo más limpio. La diferencia grande estaba en el contexto.

## Lo que cambié en devflow

Devflow tenía su propia fuga, y no era la que yo pensaba.

El worker chocaba contra `max_turns=60`. 16 de sus 18 fallos acababan exactamente en 61 turnos y 60 llamadas. Eso suponía el 39 % del gasto de DeepSeek. El trabajo no se perdía, porque los cambios quedaban en el directorio y pasaban al QA, pero llegaba a medias y forzaba ciclos de corrección. Había tareas con el worker lanzado hasta siete veces.

Los cambios:

- Si el worker termina por `error_max_turns`, no se trata como un fallo total: se pasa a QA lo que haya y se lanza una continuación con un prompt corto, en lugar de reintentar desde cero.
- El planner divide cualquier petición N3 con más de una funcionalidad en subpasos de 35 turnos como máximo.
- Probé a bajar el worker a esfuerzo `medium`, pero el benchmark daba prácticamente lo mismo y se quedó en `high`. La salida era lo más caro, pero el ahorro no compensaba el riesgo.
- La revisión visual monta una sola imagen comparativa por ancho en lugar de leer las capturas de una en una.
- El QA "antes" se guarda por commit base y proyecto, para no repetirlo en cada reintento.

El cambio de orden del prompt del reviewer para mejorar la caché no funcionó: Codex corre con `--ephemeral` y una sesión nueva por llamada, así que no hay prefijo común entre llamadas. Lo descarté. No todo lo que suena a optimización lo es.

## Lo que aprendí

**El contexto es el producto.** El modelo no recuerda nada entre turnos: se lo tienes que dar todo cada vez. Cuanto más metes, más pagas y más se diluye la señal.

**La caché es la palanca.** Un prefijo estable, un modelo estable y unas instrucciones estables hacen que el 97-99 % de lo que ya estaba se lea a 0,1x. Cambiar de modelo o editar el `CLAUDE.md` a mitad de sesión rompe esa barra.

**El modelo caro no siempre es el problema.** Opus con `xhigh` pesaba, pero el contexto arrastrado pesaba más. Si tienes que elegir, limpia antes de bajar de modelo.

**Mide antes de optimizar.** Yo estaba convencido de que devflow era el agujero. Devflow costaba 2,88 €. El agujero era mi forma de trabajar.

**Una tarea por sesión.** Es la norma que más me ha cambiado el día a día. No porque sea elegante, sino porque me obliga a decidir cuándo termina una tarea. Y cuando termina, se cierra.

No he vuelto a mirar la factura. Miro los transcripts cada mes. Es la única forma de saber si la mentira cómoda ha vuelto.

*Foto de portada: [Cht Gsml en Unsplash](https://unsplash.com/photos/desk-with-calculator-notebook-pencil-and-glasses-amZGVqf0cGw), bajo la [licencia Unsplash](https://unsplash.com/license).*
