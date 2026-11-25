---
title: 'Búho de Decisiones: qué significa guardar bien un ADR'
description: 'Un formulario que guardaba Markdown acabó necesitando pruebas de concurrencia, reservas por número y decisiones sobre errores parciales. Así está evolucionando mi extensión de VS Code.'
pubDate: '2026-10-25'
heroImage: '../../../assets/blog/buho-notas-stock.webp'
heroImageAlt: 'Cuaderno abierto y lápiz junto a un portátil y un teléfono sobre una mesa blanca'
tags: ['web_development', 'devops']
lang: 'es'
updatedDate: '2026-11-26'
---

> **Actualización (26 de noviembre de 2026):** la cascada `muere-con`, el deshacer reemplazo, el escaneo de consistencia, el grafo Mermaid y el CodeLens de ciclo de vida ya están implementados. Las frases de este post que dicen que esas piezas están pendientes describen el estado de octubre. Al final hay un resumen de lo que cambió y de lo que sigue sin estar.

Dos pulsaciones en Guardar podían acabar con dos decisiones distintas usando el mismo número. Y si además compartían título, una podía sobrescribir a la otra sin que nadie se enterara.

Mi extensión de VS Code solo guardaba Markdown. Por eso el fallo era fácil de subestimar: el formulario se cerraba, el archivo existía y todo parecía en orden.

El proyecto se llama **Búho de Decisiones**. Sirve para registrar decisiones técnicas junto al código, guardar notas y volver desde una referencia al documento que explica una elección. Durante el desarrollo he ido resolviendo con Claude Code preguntas que necesitaba entender antes de seguir: por qué una cola no cubría dos ventanas, qué reservaba `wx` o por qué había que releer después de conseguir el candado.

Esta es la historia de ese guardado y de los tests que lo hicieron más preciso. También la del siguiente problema, todavía a medio integrar: qué pasa cuando una decisión nueva reemplaza a otra y hay que tocar varios archivos.

## Para qué sirve guardar una decisión de arquitectura

Un **ADR**, Architecture Decision Record, guarda el contexto de una decisión, la opción elegida, las alternativas que se consideraron y sus consecuencias. El código dice qué se está usando; el documento explica por qué tenía sentido elegirlo y cuándo conviene revisarlo.

En Búho cada decisión es un Markdown numerado dentro de `.decisions/`. El formulario recoge contexto, decisión tomada, alternativas e intención futura, además de título y categoría. Un ejemplo adaptado del propio proyecto sería:

```md
---
id: 0003
categoria: arquitectura
fecha: 2026-10-17
status: decidido
titulo: Reservar el número antes de guardar
---

## Contexto
Dos guardados pueden calcular el mismo número y perder contenido.

## Decisión tomada
Reservar el ID con un archivo creado de forma exclusiva.

## Alternativas consideradas
Una cola en memoria no coordina dos procesos de extensión.

## Intención futura
Probar el recorrido completo con varios procesos y revisar
la colisión de números entre ramas de Git.
```

El bloque entre `---` es el **frontmatter**, los metadatos. Debajo viene el texto que puedo leer y editar como cualquier otro Markdown. El ejemplo resume el ADR real de la reserva, no es una copia literal.

Los archivos se pueden versionar junto al código y siguen siendo legibles aunque algún día deje de usar la extensión. Ese formato también invita a editarlos a mano, así que toca validar lo que leo y convivir con cambios externos.

Cuando hay varias decisiones aparecen otras necesidades: saber cuáles siguen vigentes, cuáles piden revisión y qué documento sustituyó a uno anterior. Búho intenta llevar esas operaciones al editor sin añadir un backend.

### El número también se utiliza desde el código

La extensión reconoce una referencia como esta, con un número de ejemplo:

```ts
// @adr 7
```

**CodeLens** es la función de VS Code que pone un enlace encima de una línea. Búho busca la decisión y ofrece abrirla, o avisa de que no la encuentra. También reconoce `@nota` y `@todo` para capturar texto como nota o tarea.

Por eso un ID duplicado duele más allá del orden de la carpeta: `@adr 3` ya no identifica una sola decisión.

## La carrera entre leer y escribir

El guardado calculaba el siguiente número leyendo los archivos y sumando uno al máximo. Luego escribía el documento:

```text
Leer nombres → calcular máximo + 1 → escribir Markdown
```

Entre esas operaciones había varios `await`. Mientras una lectura espera, otro guardado puede avanzar. No hace falta que dos líneas de JavaScript se ejecuten en el mismo instante para que se intercalen.

Con `0001` y `0002` en la carpeta, el fallo era este:

| Paso | Guardado A | Guardado B |
| --- | --- | --- |
| 1 | Lee máximo 2 | |
| 2 | | Lee máximo 2 |
| 3 | Elige 3 | Elige 3 |
| 4 | Escribe | Escribe |

Si los títulos eran distintos, quedaban `0003-usar-docker.md` y `0003-usar-kafka.md`. Si eran iguales, el nombre completo coincidía y una escritura podía pisar el contenido de la otra.

Le pedí a Claude un ejemplo de esa carrera y después pregunté qué cambiaba entre un proceso y dos ventanas. Cada ventana puede tener su propio proceso de extensión, así que una cola guardada en la memoria de una no coordina a la otra.

Antes de tocar nada había que decidir qué protegía: **el número que comparten los nombres**, además del contenido de cada archivo.

## El test tenía que comprobar que quedaban las dos decisiones

La prueba prepara dos documentos anteriores y lanza dos guardados sin esperar a que termine el primero. El fragmento sale del test del proyecto y necesita su preparación de filesystem simulado, así que no se puede ejecutar suelto:

```ts
await Promise.all([
  saveDecision(buildDecision('Usar Docker', 'contexto A')),
  saveDecision(buildDecision('Usar Docker', 'contexto B'))
]);

expect(files.size).toBe(4);
const contents = [...files.values()].join('\n');
expect(contents).toContain('contexto A');
expect(contents).toContain('contexto B');
```

El éxito consistía en conservar los dos contextos nuevos y los dos documentos antiguos. Si solo hubiera comprobado que la promesa se resolvía, la pérdida habría pasado desapercibida.

Otro caso usa títulos diferentes y exige IDs distintos. Entre los dos quedaban cubiertas las dos formas del fallo: sobrescritura y referencia ambigua.

También pregunté por `Promise.all`. Con dos `await` secuenciales, A termina antes de que B empiece y puede que el test no provoque ninguna carrera. Aquí lo que interesa es solapar operaciones asíncronas. El filesystem simulado cede ejecución en puntos concretos con `setImmediate` y deja avanzar al otro guardado.

<details>
<summary>Una miniatura del fallo que puedes ejecutar sin tocar archivos</summary>

Este ejemplo didáctico usa un `Map` en memoria. Representa dos escrituras al mismo destino, no la extensión entera, y no utiliza su código. Guárdalo como `carrera.mjs` en una carpeta de pruebas y ejecútalo con `node carrera.mjs`:

```js
import assert from 'node:assert/strict';

const files = new Map([[1, 'anterior A'], [2, 'anterior B']]);
const tick = () => new Promise(resolve => setImmediate(resolve));

async function saveUnsafe(context) {
  const id = Math.max(...files.keys()) + 1;
  await tick();
  files.set(id, context);
}

await Promise.all([saveUnsafe('contexto A'), saveUnsafe('contexto B')]);

assert.equal(files.size, 4); // Falla: quedan 3; ambos eligieron el ID 3.
```

Que la aserción falle es el resultado esperado. Para cubrir este riesgo en tu proyecto, fuerza el solape en una prueba aislada y comprueba que sobreviven las dos entradas. Una ejecución secuencial que pasa no ejercita el mismo caso.

</details>

## Por qué reservamos el ID con otro archivo

Elegimos crear una reserva como `.0003.lock` con el modo `wx` de Node: crear el archivo para escribir, de forma exclusiva. Si ya existe, Node devuelve `EEXIST`. La comprobación y la creación ocurren como una sola operación indivisible del filesystem local.

Si hubiéramos aplicado la reserva solo al Markdown, habríamos cubierto los nombres idénticos. Con títulos distintos, los dos nombres completos podían crearse sin colisión. La reserva depende únicamente del ID.

Estas fueron las alternativas reales:

| Opción | Ventaja | Límite para este problema |
| --- | --- | --- |
| Desactivar Guardar | Evita el doble clic normal | No coordina otra ventana |
| Cola en memoria | Ordena guardados de un proceso | Otra ventana tiene otra memoria |
| Creación exclusiva del Markdown | Protege el mismo nombre | Dos títulos pueden compartir ID |
| Reserva por ID | Comparte una exclusión entre escritores | Depende del filesystem y del protocolo común |
| IDs con hash o fecha | Evitan parte de la colisión numérica | Cambian referencias humanas y archivos existentes |

Implementé la reserva y también hice que Guardar se desactive al enviar el formulario. Pedí meter esa defensa del botón en el ADR: elimina una causa del solape, mientras la reserva sigue cubriendo a otros posibles llamadores.

Los números legibles venían bien para `@adr 7`. Si el requisito central fuese coordinar escrituras distribuidas o ramas independientes, habría que replantear esa identidad antes de seguir ampliando el candado local.

## La parte que faltaba: releer con el candado adquirido

Conseguir la reserva todavía dejaba una carrera:

1. B calcula que el siguiente número es 3.
2. A reserva 3, escribe el ADR y libera.
3. B consigue ahora la reserva 3, que vuelve a estar disponible.
4. Si B usa su cálculo antiguo, repite el número.

Por eso **se vuelve a escanear la carpeta bajo la reserva**. Solo se escribe si el candidato sigue libre. Si ya apareció, se libera y se reintenta con otro.

Un test hace aparecer `0003` entre la primera lectura y el reescaneo, y espera una única escritura nueva en `0004`. Otro fuerza veinte intentos fallidos y exige un error claro, sin escribir nada.

De todo esto me quedo con algo más útil que «usa un lock»: hay que mirar qué dato puede haberse quedado viejo incluso después de obtenerlo.

### Cerrar el archivo no elimina la reserva

`fs.promises.open` devuelve un **FileHandle**, un objeto que representa el archivo abierto. `close` libera ese recurso, pero el archivo sigue existiendo. La reserva dura hasta que otra operación la borra.

Pregunté por esa diferencia y por qué `fs.promises.writeFile` con una ruta se encarga de abrir y cerrar, mientras que al conservar un FileHandle esa responsabilidad es mía. La [API de Node](https://nodejs.org/api/fs.html#filehandlewritefiledata-options) muestra el uso con cierre explícito.

La escritura del ADR va en un `try` con liberación en `finally`. Los tests también miran los errores: si el documento se guardó y luego falla la limpieza, el resultado debe conservar que el guardado ocurrió. Si fallan las dos cosas, se mantiene el error de escritura en vez de taparlo con el de liberación.

Las reservas viejas se limpian por edad, con un umbral de 60 segundos. Ese compromiso tiene un límite: la edad no demuestra que el dueño haya muerto. Si un proceso vivo se queda pausado y la limpieza le quita la reserva, el protocolo deja de garantizar la exclusión que buscábamos.

Todos los escritores tienen que respetar la misma reserva. El candado tampoco coordina una edición a mano ni una operación externa que lo ignore.

## Qué prueban un mock, un fake y el disco real

Separé la lógica que entiende el Markdown del acceso a archivos y de los comandos del editor. Así puedo probar numeración y estados sin abrir VS Code. La separación tiene un efecto muy concreto: controlo qué devuelve una lectura y compruebo si debía haber una escritura.

Un **mock** sustituye una dependencia por respuestas controladas y deja observar sus llamadas. Un **fake** implementa una versión pequeña, como los archivos y las reservas en memoria de la prueba concurrente.

En ese fake, comprobar y añadir la reserva ocurre sin un `await` entre los dos pasos. Si metiera ahí otra carrera, dejaría de representar la propiedad que quiere simular.

| Pruebas existentes | Qué comprueban |
| --- | --- |
| Store con dependencias sustituidas | Numeración, formato, transiciones, errores y conservación del texto |
| Guardados solapados con fake | Que las intercalaciones ensayadas conservan ambos contenidos e IDs |
| Primitivas con directorios temporales reales | Semántica de `wx`, liberación y limpieza del filesystem |

La prueba con disco lanza **20 intentos de obtener el mismo candado** y exige exactamente un ganador. Eso comprueba una propiedad que el fake da por supuesta. Sigue siendo una prueba desde un solo proceso: falta integrar el recorrido completo de `saveDecision` entre procesos o ventanas reales.

En workspaces virtuales que no ofrecen esa primitiva local, la extensión avisa y sigue por una ruta sin reserva. Es una garantía más débil, y debe seguir siendo visible para quien use ese entorno.

## La prueba manual que abrió otro problema

Después abrí el editor con varias carpetas de proyecto, un workspace *multi-root*. Me preguntó tres veces dónde guardar: una al abrir y dos al crear.

El refresh inicial consultaba pendientes, el guardado volvía a resolver el destino y el refresh posterior podía preguntar otra vez. Los tests del store comprobaban reglas, pero no el recorrido real del usuario.

Separé la resolución **silenciosa** de la que puede abrir un selector. Una consulta de fondo puede no conocer todavía la carpeta; debe representar ese estado sin abrir un diálogo ni anunciar cero pendientes cuando no lo sabe.

También pasé el destino ya resuelto a las operaciones que lo necesitaban y recordé la elección durante la sesión. Los tests comprueban que se reutilice, que cancelar no la fije y que se pida otra si la carpeta deja de pertenecer al workspace.

Hubo un caso muy concreto: dos carpetas llamadas `api`. El selector trabajaba con etiquetas y luego buscaba la primera coincidencia por nombre, así que podía elegir la equivocada. La opción pasó a guardar el objeto de carpeta completo, sin reconstruir su identidad a partir del texto visible.

Aquí mis preguntas sobre string, `Uri`, `WorkspaceFolder`, `.toString()` y `.fsPath` dejaron de ser una discusión de tipos. Tenían que ver con guardar en el proyecto correcto y con distinguir un recurso virtual de una ruta local. Después de los cambios hice una prueba a mano y confirmé que el selector preguntaba cuando tocaba.

## Stryker obligó a decidir qué hacer con los documentos rotos

Vitest ejecuta las pruebas escritas. **Stryker modifica a propósito pequeñas partes del código** y repite los tests para ver si detectan el cambio. Un mutante que sobrevive puede señalar una comprobación que falta o una modificación equivalente que no altera el comportamiento.

Un commit de agosto documenta una mejora del mutation score del store, del 78,51 % al 97,87 %, y dos decisiones funcionales: avisar de los archivos rotos que antes desaparecían del listado y detectar IDs duplicados sin destruir documentos.

Esos casos importaban porque el Markdown se puede editar a mano. Un archivo con nombre de ADR y el frontmatter roto merece un error visible; una copia con otro nombre puede quedarse fuera del listado. Y un test de cambio de estado comprueba que solo se toca la línea `status` del frontmatter, aunque el mismo texto aparezca en otro campo.

Los últimos registros de desarrollo muestran **222 tests pasando**, lint y compilación correctos, y un 100 % de mutación en el ámbito analizado. Son resultados de aquel momento. El análisis se concentra en store y utilidades, no cubre toda la interfaz. Además, [Stryker cuenta los timeouts como mutantes detectados](https://stryker-mutator.io/docs/mutation-testing-elements/mutant-states-and-metrics/), y en esas ejecuciones había uno.

El fallo de los tres selectores explica ese límite mejor que el porcentaje: todavía hacía falta abrir la extensión y recorrer la acción real.

## Cuando una decisión deja de servir

Búho reconoce `decidido`, `pendiente-revisar`, `revisado`, `obsoleta` y `reemplazada`. Una pendiente sigue en vigor, pero necesita revisión. Una obsoleta ya no aplica; una reemplazada tiene una sustituta concreta. Revisar añade historia al documento y conserva el razonamiento anterior.

Los cambios permitidos están en una tabla común. Marcar obsoleta pide una razón, y reactivar devuelve la decisión a pendiente de revisión. La interfaz ayuda a rellenar bien, y el dominio valida por su cuenta para proteger llamadas que no pasen por el formulario.

Hay un borde pequeño que enseña por qué: al actualizar una relación, un valor con un salto de línea podría introducir otro campo en el frontmatter. Los tests rechazan esos saltos y comprueban que el cuerpo quede intacto. Declarar un tipo TypeScript no valida un archivo escrito a mano.

### Relacionar decisiones sin inventar dependencias

El diseño usa `reemplaza-a`, `reemplazada-por` y `muere-con`. El último declara de forma expresa que una decisión pierde sentido cuando deja de aplicar otra.

Un ejemplo ficticio del diseño: la decisión 10 sustituye a la 3, y la 8 declara `muere-con: 0003`. La intención es marcar la 3 como reemplazada por la 10 y la 8 como obsoleta por la cascada. No se retira cualquier decisión que solo comparta contexto con la 3.

Se eligió un único ID de reemplazo. Admitir listas ampliaba el parser, las validaciones y los fallos parciales. El parser actual trabaja con pares sencillos `clave: valor`, no con toda la sintaxis YAML.

Ese ejemplo describe el alcance acordado. La cascada todavía no está implementada.

## El siguiente límite: crear un archivo y fallar al actualizar otro

Ya existen `planReplacement` y `applyReplacement`. El primero valida el objetivo sin escribir nada, y sus tests distinguen entre ausente, roto, duplicado o con estado incompatible. El segundo puede marcar el objetivo como reemplazado y añadir el puntero y la sección correspondientes.

La aplicación vuelve a leer el estado y, si ya cambió, rechaza la operación. Todavía puede colarse otro cambio entre esa lectura y la escritura: las dos no forman una operación indivisible.

**El formulario y `saveDecision` aún no conectan esos helpers para completar el reemplazo.** Tener las piezas y sus tests no cierra el flujo del usuario.

El diseño completo coordinará al menos dos documentos. Si se guarda el ADR nuevo y falla la actualización del anterior, queda contenido creado y una operación a medias. Ese resultado necesita un mensaje y una recuperación distintos del caso en que no se escribió nada.

Acordamos una fase **Plan**, solo de lectura, para validar el conjunto, y una fase **Apply**, que escribe archivo a archivo. Descartamos un índice JSON paralelo porque el Markdown editable se convertiría en otra fuente de verdad que reconciliar. También descartamos un rollback propio para este alcance: deshacer lo escrito requiere más escrituras que pueden volver a fallar. Git ayuda a recuperar el historial, pero la extensión sigue teniendo que explicar qué ocurrió.

Por eso el escaneo de consistencia entra en la primera versión: tiene que encontrar punteros ausentes, relaciones incompletas y ciclos. La recuperación y la forma de contarla siguen pendientes.

## Qué falta para la primera versión publicable

Al cerrar esta etapa, los cambios descritos estaban confirmados en Git. Ya funcionan crear decisiones y notas, revisar, abrir referencias, reservar números en el filesystem local y recordar la carpeta por sesión. Obsoleta y reactivar también funcionan, aunque sin cascada.

Para completar el MVP, el mínimo producto viable que acordamos, faltan estos hitos:

- Unir creación, formulario y reemplazo, distinguiendo un guardado parcial de una operación completa.
- Implementar `muere-con`, proteger el recorrido frente a ciclos y permitir deshacer reemplazos.
- Añadir el aviso de sustitución en CodeLens y el escaneo de consistencia.
- Probar los fallos parciales, el recorrido entre ventanas y la conservación del formulario al fallar: hoy se cierra incluso con error.

El grafo visual, la renumeración entre ramas y el acceso desde agentes son líneas futuras. Dos ramas todavía pueden crear su `0003` por separado: el candado local no coordina sus historias ni decide a qué ADR pertenecen las referencias después del merge. Y las actualizaciones de notas y estados no han ganado exclusión mutua por compartir helpers.

En una herramienta basada en archivos, «guardar bien» termina incluyendo identidad, conservación del texto y claridad cuando algo falla. Lo que me llevo para otro proyecto es el método: escribir la intercalación, forzarla en un test y comprobar los datos que deben sobrevivir. Después, abrir la aplicación y recorrer el caso que el mock no representa.

El siguiente cambio de Búho va por ahí: el usuario tiene que poder distinguir entre «se creó mi documento» y «terminaron todas las actualizaciones del reemplazo». Hasta cerrar ese recorrido y sus pruebas, la primera versión sigue pendiente.

## Actualización: lo que cambió después de octubre

La primera parte de este post contaba cómo guardar bien un ADR. Esta segunda cuenta qué pasa cuando una decisión deja de servir.

La cascada `muere-con` ya funciona. Una decisión puede declarar que pierde sentido cuando otra deja de aplicar. El sistema calcula el cierre transitivo, rechaza ciclos y escribe un Plan antes de tocar nada. Si un nodo falla, bloquea su subárbol pero no a sus hermanos, y devuelve `applied`, `failed` o `blocked` en lugar de una excepción genérica. No hay rollback: Git es mejor deshacer que un WAL casero, y la operación es idempotente.

También está el deshacer reemplazo. La máquina de estados tenía un estado terminal sin salida, `reemplazada`, y ahora puede volver a `pendiente-revisar`. El comando limpia el back-pointer de la sustituta y restaura la vieja. Si la limpieza falla, la restauración sigue; si la restauración falla, la vieja queda como estaba. No todos los fallos de una operación de escape son fatales.

El escaneo de consistencia encuentra punteros colgantes, back-pointers ausentes o desajustados, `muere-con` hacia un objetivo ya muerto, ciclos y relaciones malformadas. El grafo Mermaid se genera desde el mismo frontmatter: nodos por estado, aristas de reemplazo, aristas `muere-con` punteadas, nodos rojos para lo que no existe, leyenda y sección de avisos. Abre un preview nativo de Markdown y no escribe ningún fichero. Necesita VS Code 1.121 o superior para renderizar Mermaid; en versiones anteriores se ve el bloque como código.

El CodeLens también creció. Si una decisión está reemplazada, muestra `⚠️ Reemplazada por 0010 →` y salta a la sustituta. Si está obsoleta, avisa y abre el motivo. Si una lectura falla, solo esa referencia muestra un error; el resto sigue vivo. Antes, un fichero ilegible apagaba todos los enlaces del documento.

Y `@nota` dejó de duplicar. El `✅ Nota guardada` era solo de sesión; al recargar VS Code, el lens volvía a ofrecer guardar. La solución no fue persistir el estado del lens, sino hacer `saveNote` idempotente: busca la línea exacta dentro de la sección del día y no la repite. La garantía vive en el store, no en la interfaz.

Los números: de 222 tests a 409. El mutation score sigue en el 100 % en `src/store/**` y `src/utils/**`, con 130 de 130 mutantes muertos en el grafo y 5 timeouts que Stryker cuenta como detectados. `workspaceFs`, `commands`, `providers` y `views` quedan fuera de la mutación y se prueban a mano con F5. No es "todo el proyecto al 100 %", es el ámbito que tiene sentido mutar.

### Lo que aprendí de esta segunda parte

**El tamaño del `try/catch` decide el tamaño del fallo.** Aislar por referencia convierte un fallo total en un aviso local.

**La invalidación de caché es parte de la feature.** Si un lens depende de una caché por documento, crear una decisión nueva no cambia el texto y el lens se queda obsoleto. Hay que disparar `onDidChangeCodeLenses` después de cada comando.

**El estado de UI es azúcar; la garantía va en el store.** El `✅` puede desaparecer al recargar. La nota no se duplica porque el store la conoce.

**Cada estado terminal necesita una salida.** Y la salida debe decidir qué fallo es fatal y cuál es solo un aviso.

**"Dominio puro" es una hipótesis que se verifica con `grep`.** El plan del MCP asumía que `store/` se podía importar en un proceso Node aparte. El `grep` dijo 29 usos de `vscode.Uri`, 2 `joinPath` y un `workspaceFs` que mezcla elegir carpeta con hacer I/O. De ahí salieron las opciones de transporte y la decisión de stdio con puertos y adaptadores.

### Lo que sigue sin estar

El servidor MCP está diseñado, no implementado. El ADR 0006 elige stdio, proceso independiente, puertos y adaptadores, `FileRef` como string con una URI y JSON-RPC hecho a mano, sin SDK. La estimación era de unas 10 u 11 horas. No hay código, no hay `AGENTS.md` y no hay adaptador Node. La frase que resume la decisión es esta: un prompt es una sugerencia; una tool es una garantía.

Tampoco están la renumeración entre ramas, el lock para `notas.md`, la exclusión mutua en `markAsReviewed`, la prueba entre procesos reales ni la publicación en el Marketplace. La extensión sigue en 0.0.1.

Cuando el MCP exista, habrá una tercera parte. Hasta entonces, el recorrido de reemplazo ya está cerrado: una decisión no se borra, se reemplaza, y el sistema cuenta qué pasó incluso cuando solo pudo escribir la mitad.

*Foto de portada: [JESHOOTS.COM en Unsplash](https://unsplash.com/photos/an-open-empty-notebook-on-a-white-desk-next-to-an-iphone-and-a-macbook-pUAM5hPaCRI), bajo la [licencia Unsplash](https://unsplash.com/license). Fotografía de archivo sobre la toma de notas; no es una captura de Búho.*
