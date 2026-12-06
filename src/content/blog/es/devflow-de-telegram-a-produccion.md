---
title: 'DevFlow: lo que pasa entre pedir un cambio por Telegram y subirlo a producción'
description: 'Construí una cola de tareas para mis proyectos. Así funcionan el relevo entre agentes, los tests de aceptación, el QA visual y la fusión, y así cambiaron después de probarlos en una web real.'
pubDate: '2026-12-06'
heroImage: '../../../assets/blog/laptop-cover.jpg'
heroImageAlt: 'Un portátil con código en pantalla sobre una mesa de trabajo'
tags: ['artificial_intelligence', 'devops', 'web_development']
lang: 'es'
---

Una vez pedí un cambio en la portada de la web de mi padre. El revisor visual dijo que faltaba un bloque. Volví a mirar y el bloque estaba ahí, más abajo. El navegador había capturado la página entera, pero al modelo le habíamos pasado un recorte de 900 píxeles. Con la imagen que tenía delante, el sitio podía terminar justo debajo del titular.

Lo conté de pasada en [el post de la web](/es/blog/ttbike-de-las-rutas-a-un-vps). A mí me sirvió para distinguir dos cosas que en un aviso de Telegram se parecían demasiado: «esto no está hecho» y «desde aquí no lo puedo comprobar». Si las trato igual, mando a otro agente a corregir código que igual estaba bien. Luego vuelvo a compilar, a hacer capturas y a pedirle opinión al revisor. Todo por un bloque que se había quedado fuera de una imagen.

DevFlow empezó como una manera de encargar cambios en mis repositorios sin tener que abrir el portátil para cada cosa. Acabó siendo una cola de trabajo que guarda el estado, separa al que escribe del que comprueba y me deja volver a una tarea horas después con algo mejor que el último mensaje del chat. Lo que más trabajo me dio fue decidir qué evidencia necesita cada paso para poder avanzar.

## El viaje de una tarea

Usaba Agentflow antes. Era una CLI en TypeScript que ejecutaba a mano y me venía bien para probar modelos, pero si se interrumpía una ejecución me tocaba reconstruir lo que había hecho. Tampoco tenía un coste por paso con el que pudiera comparar intentos. Al pasar a DevFlow conservé la idea de separar responsabilidades y puse la cola en un servicio de Python con SQLite.

Telegram es la entrada que más uso. Si escribo una petición en lenguaje normal, Hermes puede identificar el proyecto registrado y proponer un nivel de trabajo. Para consultar una tarea o pedir una acción concreta, el plugin tiene comandos directos que llaman a la misma API local que usa la CLI. Consultar el estado no necesita una llamada al modelo.

En SQLite hay tareas, pasos y eventos. Una tarea guarda en qué fase está y de qué commit salió. También puede quedar a la espera de un plan aprobado o de presupuesto, de modo que no hace falta dejar un proceso corriendo mientras lo decido. Un paso guarda cuánto duró y, si usó un modelo, sus métricas. Los eventos dejan constancia de cosas como un reintento o el motivo por el que rechacé un plan. Los informes de QA y las imágenes se guardan aparte. Si el servicio se reinicia, devuelve la tarea interrumpida a la cola para seguir desde la fase guardada. Según dónde se cortara, puede repetir esa fase. La cola procesa una tarea cada vez.

Antes de tocar código, DevFlow clona en local la rama configurada y abre una rama para la tarea. Si yo tenía cambios sin commit, me avisa de que se han quedado en mi copia. Después instala las dependencias y toma el «antes». El resto depende de cuánto trabajo haya pedido:

| Nivel | Qué encargo ahí | Qué añade el flujo |
| --- | --- | --- |
| 1 | Un cambio puntual que puedo describir en una frase | Implementación directa y QA del proyecto. La revisión visual con modelo tiene un umbral más alto. |
| 2 | Una mejora que necesita entender cómo encaja en el código | Especificación y, cuando conviene, pasos pequeños. La revisión de código entra al superar el umbral de cambios. |
| 3 | Una funcionalidad con decisiones que afectan a varias piezas | Plan, investigación si hace falta y revisión de código. Si el plan pide aprobación, la tarea espera. Puedo devolverlo con un motivo para que lo rehaga en la misma tarea. |

La asignación de modelos vive en la configuración por rol. En la que revisé, DeepSeek Flash hace la implementación habitual, Opus prepara los planes complejos, Codex revisa código y Haiku revisa las imágenes. El worker edita el clon de la tarea en un contenedor. Los roles de revisión reciben herramientas y acceso distintos, según necesiten leer código o imágenes. El planificador, el diagnóstico y los revisores tienen alternativas para problemas de disponibilidad. La investigación es una excepción: si el rol que puede buscar falla, se anota el fallo y se sigue sin esa investigación. Prefiero llevar un hueco visible en el plan a leer una lista de fuentes que nadie abrió.

## El worker se quedaba sin turnos haciendo de explorador

En la [auditoría de tokens](/es/blog/gastaba-tokens-como-si-fueran-gratis) medí las primeras 47 tareas. Dieciséis de los dieciocho fallos del worker chocaban con el mismo límite de turnos. El patrón se repetía: listar el repositorio, buscar las instrucciones, abrir los scripts, comprobar qué había cambiado y, cuando empezaba a faltar tiempo, intentar terminarlo todo en el mismo paso. El directorio conservaba los cambios parciales, pero el QA acababa comprobando una implementación a medias.

Ahora el coordinador prepara un mapa corto del repositorio, los scripts del proyecto y una nota sobre las instrucciones que la herramienta ya ha cargado. Una petición con varias partes puede dividirse también en nivel 2. Si el worker se queda sin turnos o tiempo, se guarda lo hecho en Git y una llamada nueva recibe el objetivo que faltaba, un resumen de lo que ha cambiado y las últimas notas que sí se llegaron a guardar. Solo hay un relevo en la configuración que revisé. Un error de otro tipo sigue siendo un error.

El traspaso entre pasos cabe en 1.500 caracteres. Le pido al worker que deje qué hizo, qué decidió, qué archivos importan y qué queda pendiente. La siguiente llamada empieza limpia. Si el paso que se quedó a medias ni siquiera llegó a escribir una nota, el relevo recibe la del último paso que sí terminó. El diff sigue ahí aunque el modelo haya perdido el hilo.

También dejé la parte estable del prompt al principio y mandé al final el resumen del diff, la subtarea y las observaciones que cambian en cada llamada. Eso le da al proveedor un prefijo que puede reutilizar. Lo de buscar ahorros en cada rincón tiene su gracia hasta que llega el benchmark: bajar el esfuerzo del worker no me dio suficiente motivo para cambiar el ajuste, y reordenar el contexto del revisor efímero tampoco fue una mejora que pudiera demostrar. El ahorro que sí podía explicar era dejar de hacerle recorrer el mismo repositorio al comienzo de cada paso.

## Los tests de aceptación llegaron antes que el cambio

La suite de una web puede estar en verde sin tener una prueba para lo que acabo de pedir. Que siga pasando después del cambio me interesa, pero todavía me queda comprobar la petición. Por eso añadí una fase de aceptación para los niveles 2 y 3 en los proyectos donde la activo.

Un rol distinto recibe la petición y los criterios del plan y escribe las pruebas antes de que el worker implemente nada. Esas pruebas se guardan en su propio commit y se ejecutan contra la base. Si alguna ya pasaba, el informe lo señala: puede estar describiendo algo que ya existía o puede ser demasiado permisiva. Lo que requiere una valoración humana queda como comprobación manual. Luego el QA ejecuta cada fichero por separado, así puedo ver qué criterio se ha quedado rojo sin buscarlo entre toda la salida de la suite.

DevFlow también comprueba qué archivos ha tocado cada rol. Si el que escribe las pruebas se sale de su carpeta, revierte esos cambios. Si la implementación modifica o borra una de las pruebas de aceptación, la restaura desde el commit inicial y lo anota. Es fácil que un agente llegue a una aserción roja, la interprete como un test viejo y la «arregle» sin querer. Conservarla donde estaba me deja ver el desacuerdo.

Hubo dos fallos que hicieron esta fase bastante más útil. En uno, la especificación agotó los turnos explorando y nunca devolvió criterios. La tarea llegó a «lista» sin pruebas de aceptación y sin aviso. Ahora se permite un intento de rescate con los archivos y búsquedas que ya hizo la primera llamada. Si aun así falta la especificación, el rol de aceptación puede deducir criterios de la petición. El informe dice que son deducidos y avisa si ninguno se pudo ejecutar.

El otro lo provocó una aserción sobre HTML. Al fallar, Node imprimía el documento entero en una línea de unos 180 KB. La cola del log se llenaba de etiquetas y perdía el nombre de la prueba. Ahora se recorta cada línea antes de elegir el extracto. La siguiente corrección recibe el nombre del test, el mensaje de la aserción y un trozo legible de la diferencia.

## Qué ve el navegador y qué le llega al revisor

El QA empieza por lo que se puede repetir: los checks que declara el proyecto, por ejemplo el build y las pruebas. Luego, si tiene QA web configurado, Playwright abre las páginas en varios anchos. En esta web eran 390, 768 y 1.440 píxeles. Puede ejecutar acciones antes de medir, como abrir una ficha, y recorrer la página para que se carguen las imágenes perezosas. Guarda capturas completas y registra errores de consola, peticiones, desbordamiento horizontal y problemas de accesibilidad detectados por axe.

Comparo el resultado con el mismo proyecto antes de editar. Si un check ya fallaba, el informe lo dice. Si aparece un fallo nuevo, puede bloquear la tarea. Los contenedores de comprobación suelen ir sin red. Una petición externa fallida se registra aparte como no comprobada en ese entorno. Así no insisto en arreglar internet desde un contenedor al que yo mismo se lo he quitado.

La captura completa y lo que ve el modelo son dos cosas distintas. Para la revisión se preparan tramos de 900 píxeles, se comparan con el antes y se escoge una muestra. Tienen prioridad las páginas que la especificación marcó como afectadas, repartidas entre anchos. La detección cuenta los tramos nuevos y busca el primero que cambia, con la idea de que muchas diferencias por debajo son el mismo contenido desplazado por lo que se añadió arriba. Funciona bien para reducir imágenes repetidas. También puede dejar fuera otro cambio que esté bastante más abajo.

De ahí salió la categoría «no verificable». Si el recorte no enseña la zona, el revisor puede pedir evidencia y el aviso lo deja a la vista sin gastar una corrección. Si la tarea es de rendimiento o SEO y el plan dice expresamente que no cambia la interfaz, ver los mismos píxeles es lo esperable. Las regresiones siguen contando. Y si nadie escribió una especificación, el sistema ya no se inventa que alguien declaró «sin cambio visible».

El revisor de código tiene su propio límite. Ve un diff con contexto y los criterios de aceptación. Se dejan fuera archivos generados y lockfiles, y el informe indica cuándo se ha recortado por tamaño. En la segunda vuelta recibe los bloqueos anteriores para revisar si siguen ahí. Si no pudo concluir, queda escrito. Aprendí que «lista» necesitaba un apellido cuando faltaba una parte de la verificación.

## Lo que gané en tiempo de QA

Medí primero un clon de la web de mi padre con 13 vistas y tres anchos. Eran 39 capturas. Pasar de hacerlas en serie a tres en paralelo bajó ese tramo de 130 a 86 segundos, sin diferencias de píxeles en esa comparación. La suite de pruebas tardaba unos 82 segundos. Probé a subir su concurrencia y no gané tiempo. Tampoco junté los tests y el navegador en paralelo: restablecen los mismos datos de prueba y uno puede cambiarle el suelo al otro en mitad de la ejecución.

La otra mejora fue reutilizar el «antes». En esa medición se pasó de unos 144 segundos a unos 2 para recuperar la referencia y reconstruir lo que hacía falta. La clave incluye proyecto, commit base, configuración efectiva de QA, imagen y recursos del contenedor, script de captura y día. Metí el día porque una página dependía de la fecha y una captura anterior a medianoche podía diferir aunque Git siguiera en el mismo sitio. Si faltan capturas, hubo una interrupción o no se puede reconstruir el build, se vuelve a calcular.

Para los cambios pequeños, DevFlow puede seguir de qué archivos depende cada página configurada. Sigue imports, referencias relativas a imágenes o estilos y algunos patrones de carga. Lo amplié al encontrar dependencias que no pasaban por un import. Un fichero leído en ejecución puede afectar a una página que el grafo no conecta. Si hay una dependencia opaca, un borrado o algo compartido que no se puede acotar con seguridad, se captura todo. El informe dice qué páginas se eligieron y cuáles quedaron fuera.

También se pueden declarar archivos que no afectan a la web de **ese** proyecto. Si todo el diff está en ese conjunto, el «después» conserva build y tests, y omite las capturas. No trasladaría un patrón como «todos los Markdown» al blog que estás leyendo. Aquí un Markdown puede ser una página entera.

## Dos correcciones y una decisión sobre la última

El ciclo normal acepta dos correcciones. Al principio, la última volvía a llamar al mismo worker con otro resumen de lo que fallaba. Ahora, antes de gastar esa última bala, un rol de solo lectura mira el diff, los criterios, los checks y las correcciones anteriores. Puede sugerir un arreglo, recomendar otro enfoque, disputar los hallazgos del revisor o decir que merece la pena parar.

Si propone continuar, el último intento puede usar un modelo más capaz, todavía dentro del entorno del worker y del mismo límite de ciclos. Si dice que se equivoca un revisor, esa opinión solo permite dejar la tarea lista con aviso cuando disputa todos los bloqueos y las comprobaciones automáticas que deben pasar están en verde. Un test rojo sigue siendo rojo. Si el diagnóstico falla o no se puede ejecutar, la corrección sigue por el camino habitual si queda presupuesto.

Un caso me obligó a escribir la regla con más cuidado. Un recorte con un 0 % de píxeles cambiados sirve para cuestionar una regresión visual atribuida a esa imagen. Para dar por aplicado un cambio pedido necesito otra prueba. Si el revisor afirma que el cambio no está, el sistema solo rebaja ese hallazgo por la vía automática cuando tiene criterios de aceptación ejecutados y todos los comprobables han pasado. Si la captura es nueva, o no se puede identificar a cuál se refiere el revisor, esa regla no se aplica.

## Telegram cuando hay que tomar una decisión

Un aviso útil me tiene que decir qué se intentó, qué falló y qué puedo hacer. Esa información sale de los resultados guardados, sin otra llamada a un modelo para redactarla. Un fallo de instalación enseña el extracto de la instalación. Una revisión que no llegó a concluir lo admite. Las observaciones menores van al informe y el aviso muestra unas pocas, sin convertirlas en trabajo obligatorio.

En el chat, una orden con el número separado solo hacía pulsable la primera palabra. Pasé a enviar, por ejemplo, `/fusionar_42`, que el plugin traduce a la orden normal con su número. El envío también pasó a un hilo aparte. Antes podía tardar lo suficiente como para que el cliente se rindiera aunque la tarea ya estuviera en cola. Ese era un mal momento para volver a pulsar «crear tarea».

Hay además un supervisor separado para repartir un encargo largo en tareas pequeñas. Consume los estados y resultados del mismo servicio, valida las decisiones contra el estado de la tarea y se para si se encadenan fallos o necesita que decida algo. Puede gestionar la fusión cuando trabaja en ese modo. La publicación tiene su confirmación aparte. Me interesa poder usar DevFlow desde la CLI o desde Telegram aunque ese supervisor no esté decidiendo qué hacer a continuación.

## Lista, fusionada y publicada

Una tarea «lista» todavía vive en su rama. Al pedir la fusión, DevFlow la ensaya en una copia temporal. Si hay un conflicto, el checkout del proyecto queda como estaba. Si la rama avanzó desde que empezó la tarea, vuelve a ejecutar los checks configurados sobre el resultado combinado. Esa comprobación extra es de build y tests, sin otra ronda de capturas. Si la rama vuelve a avanzar mientras se comprueba, me pide repetir la fusión. Una vez fusionada, puedo revertirla con otro commit.

Para publicar, DevFlow presenta primero el commit de la rama del proyecto y qué entraría. La confirmación va ligada a ese commit. Si otro cambio adelantó la rama desde que miré la vista previa, me devuelve al principio. Empaqueta esa revisión de Git, así que los cambios que alguien tenga sin commit no viajan a producción.

Del lado del despliegue hay una operación restringida que comprueba el paquete, prepara una copia de la base de datos, arranca la versión nueva y la vuelve a cambiar por la anterior si no arranca sana. Tras el arranque hay una prueba de humo que hace peticiones de lectura y comprueba códigos y un texto cuando la ruta lo pide. Puede esperar unos segundos y volver a probar las rutas que aún fallan. Si el humo falla, me avisa y me ofrece volver. Ese paso no restaura la base de datos. Una versión anterior tiene que poder convivir con una migración hecha después.

Lighthouse va por separado. Toma varias mediciones desde el mismo entorno, se queda con la mediana y la compara con la anterior de la misma estrategia. También guarda el valor anterior si una ejecución falla. Me aporta una pista de rendimiento entre despliegues. Un cambio de unos puntos en una sola ejecución puede ser ruido, y un buen Lighthouse tampoco arregla una página que devuelve un error.

## Lo que sale al mirar las tareas, no la demo

En el registro a finales de noviembre había 70 tareas y 653 filas de pasos, entre pasos de modelos y comprobaciones. Había 34 fusionadas, 20 canceladas, 7 fallidas, 6 descartadas y 3 listas. Trece de las fusionadas llegaron sin ciclos de corrección ni eventos de fallo o reintento. Son mis tareas, con sus cambios de idea y sus intentos repetidos. Dividir fusiones por tareas mezclando cancelaciones con fallos da un porcentaje fácil de poner en una portada y difícil de interpretar.

Para comparar cambios del flujo miro otras cosas: cuánto tiempo se va en QA o en esperar al modelo, cuántas llamadas se cortan, cuántas fusiones acabaron en una reversión y cuántos intentos requiere un cambio parecido. Separo tokens nuevos, de caché y de salida. También separo gasto cobrado de coste equivalente a tarifa de lista para los modelos de suscripción. El segundo sirve para comparar roles. El primero es el que cuenta para el presupuesto que puede parar una tarea.

Al preparar este artículo pasaron las 376 pruebas del orquestador y del plugin. Cubren casos como restaurar un test tocado por el worker, negarse a fusionar tras un conflicto, continuar tras un reinicio o avisar de que una captura no prueba un cambio. La suite usa sustitutos para los servicios externos. El proyecto tiene aparte una prueba de extremo a extremo con modelos simulados y un navegador real. Los tiempos de arriba son de las mediciones de QA sobre el clon de la web.

Si vuelvo al bloque de la portada, lo primero que quiero ver es qué ancho y qué zona recibió el revisor. Después abro la captura completa. Si el problema es que el bloque no aparece al pulsar un botón, puedo añadir ese estado a Playwright y darle una prueba que lo reproduzca. Eso me sirve para la siguiente tarea también. Cambiarle el modelo al revisor, con el mismo recorte, me dejaría mirando los mismos 900 píxeles.

*Foto de portada: [Dawit en Unsplash](https://unsplash.com/photos/laptop-displaying-code-on-a-desk-dTmj5aXbKp4), bajo la [licencia Unsplash](https://unsplash.com/license).*
