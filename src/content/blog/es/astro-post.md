---
title: 'Astro y por qué lo escogí'
description: 'Explorando por qué elegí Astro para mi blog, sus ventajas, cuándo brilla y sus consideraciones frente a otros frameworks.'
pubDate: '2025-06-04'
heroImage: '../../../assets/blog/blog-placeholder-1.jpg'
heroImageAlt: 'Astro placeholder'
tags: ['astro', 'web_development']
lang: 'es'
---

## Introducción

Cuando me puse a montar este blog, me pasé un buen rato mirando frameworks. Había tantas opciones que elegir una se convirtió casi en otro proyecto. Al final me quedé con Astro, y aquí te quiero contar por qué. También te diré en qué casos creo que no merece la pena, porque no todo son ventajas.

No voy a decidir por ti. Cada proyecto tiene sus manías, y lo que a mí me sirvió puede no encajarte. Pero si estás en esa fase de comparar herramientas, igual te ahorro unas horas de pestañas abiertas.

## ¿Qué es Astro?

Astro es otro framework para la web, sí. La diferencia está en cómo entiende la página: por islas. Imagina que cada componente interactivo es una isla pequeña de JavaScript, separada del resto del contenido. El resto es HTML y CSS que llegan al navegador tal cual. Así solo se descarga el JavaScript de las islas, no el de la página entera.

En un blog eso se nota. La página carga rápido, la lectura no se atasca y la interactividad sigue ahí cuando hace falta. Astro prioriza mandar HTML puro y reservar el JavaScript para lo imprescindible. Para blogs y sitios estáticos me parece una opción muy sensata.

### Diferencias en la Sintaxis de Componentes

Una de las cosas que más me atrajo fue lo limpio que queda el código. Mira un componente de Astro y el mismo en React:

**Componente en Astro:**
```astro
---
// Tu JavaScript/TypeScript va aquí (sección de script)
const saludo = "Hola Mundo";
const items = ["Item 1", "Item 2", "Item 3"];
---

<!-- Tu HTML/Plantilla va aquí -->
<div>
  <h1>{saludo}</h1>
  <ul>
    {items.map(item => <li>{item}</li>)}
  </ul>
</div>

<style>
  /* Tu CSS va aquí - está encapsulado automáticamente */
  h1 {
    color: blue;
  }
</style>
```

**Mismo componente en React:**
```jsx
import React from 'react';
import './EstilosComponente.css'; // CSS importado por separado

function MiComponente() {
  const saludo = "Hola Mundo";
  const items = ["Item 1", "Item 2", "Item 3"];

  return (
    <div>
      <h1>{saludo}</h1>
      <ul>
        {items.map((item, index) => <li key={index}>{item}</li>)}
      </ul>
    </div>
  );
}

export default MiComponente;
```

En Astro tienes el JavaScript, el HTML y el CSS en el mismo fichero, cada uno en su bloque. Se lee de arriba abajo, sin saltar de un archivo a otro. Y el CSS del componente se encapsula automáticamente, así que no necesitas configurar nada ni tirar de una librería de CSS-in-JS.

### Markdown (MD) vs. MDX: Contenido más allá del texto

En un blog, la forma de manejar el contenido importa casi tanto como el framework. Astro acepta Markdown y MDX, y la diferencia entre ambos se entiende en un minuto.

**Markdown (.md)**: es un lenguaje de marcado ligero que te deja formatear texto plano de manera sencilla y legible. Va bien para contenido basado en texto, como la mayoría de los artículos de un blog. Se aprende rápido, se escribe rápido y genera HTML simple.

```markdown
# Mi Título de Artículo

Esto es un párrafo en **negrita** y *cursiva*.

- Lista de elementos
- Otro elemento
```

**MDX (.mdx)**: MDX es Markdown con JSX dentro. Puedes importar y usar componentes interactivos (de React, Vue, Svelte, etc.) directamente en el contenido, como si fueran etiquetas HTML personalizadas. Eso te da bastante margen sin montar la página entera con otro framework.

```jsx
import MyInteractiveComponent from '../components/MyInteractiveComponent.astro';
import AnotherReactComponent from '../components/AnotherReactComponent.jsx';

# Mi Título con Componentes

Esto es un párrafo. Aquí puedo incluir mi componente de Astro:
<MyInteractiveComponent client:load />

Y aquí puedo usar un componente de React dentro de mi MDX:
<AnotherReactComponent greeting="Hola desde React" />

Continúo con el contenido de mi blog.
```

Para un blog como el mío, esa flexibilidad me viene de perlas. Escribo casi todo en Markdown, pero si un día necesito una calculadora interactiva, un gráfico o un carrusel de imágenes dentro de un artículo, meto el componente justo donde lo quiero y no reconstruyo la página entera con React. El resto sigue siendo estático y solo la isla carga su JavaScript.

## Renderizado en el Servidor (SSR) con Astro: Una Perspectiva Única

El Renderizado en el Servidor (SSR) consiste en generar el HTML en el servidor y mandarlo completo al navegador. El usuario ve el contenido antes de que se ejecute JavaScript, lo que ayuda al SEO y a la primera carga.

Next.js, Nuxt.js y SvelteKit ofrecen SSR. Astro también, pero lo enfoca de otra manera.

### SSR Tradicional en Otros Frameworks

En Next.js, por ejemplo, la página entera se hidrata. Cuando el HTML está cargado, el JavaScript del cliente se activa y toma el control de los elementos interactivos. Aunque solo necesites interacción en un botón, el JavaScript de toda la página viaja y se ejecuta. Eso puede retrasar el arranque y la interactividad.

### SSR y la Arquitectura de "Islas" de Astro

Astro también puede generar páginas completamente en el servidor. Lo distinto es lo que pasa después: cuando el HTML llega al navegador, Astro hidrata solo los componentes que has marcado para el cliente (client:load, client:visible, etc.), y nada más.

- El contenido no interactivo (texto, imágenes estáticas) se renderiza en el servidor y llega como HTML puro. Carga al instante y el SEO lo agradece.
- Del JavaScript, solo se envía el de las islas. Si un componente no es interactivo, no sale nada hacia el cliente.
- No hay hidratación global. Astro se salta ese coste enorme, así que la página responde casi desde el primer segundo.

Al final se queda con lo bueno del SSR (carga inicial, SEO) y le añade las islas. El resultado es mucho menos JavaScript en el cliente y una sensación de velocidad que se nota.

## ¿Cómo logra Astro esa velocidad?

La base es "Zero JavaScript by Default": por defecto no se envía JavaScript, solo el de los componentes que lo necesitan. A eso se suman varias cosas:

- **Generación de HTML estático:** los componentes se compilan a HTML puro y el navegador recibe lo justo para pintar la página, sin esperar a JavaScript que no hace falta.
- **Arquitectura de islas:** solo se hidratan los componentes interactivos, aislados del resto. El resto de la página carga sin esperar.
- **Tree-shaking eficiente:** Astro elimina el código muerto y envía solo lo que se usa.

### Comparación de rendimiento

Para que veas la diferencia, aquí van unos números aproximados de sitios simples parecidos a un blog:

| Framework | Tiempo de carga inicial | Tamaño JS enviado | Tiempo de compilación | Puntuación Lighthouse |
|-----------|-------------------------|-------------------|------------------------|----------------------|
| Astro     | ~0.5s                   | ~30KB             | ~1.5s                  | 95-100               |
| Next.js   | ~1.2s                   | ~90KB             | ~3s                    | 85-95                |
| Gatsby    | ~1.0s                   | ~120KB            | ~5s                    | 80-95                |
| Plain HTML| ~0.4s                   | 0KB               | N/A                    | 95-100               |

*Nota: Estos números son aproximados y pueden variar según la complejidad del proyecto, la optimización y el hosting. Basados en pruebas de sitios simples similares a un blog con contenido estático y mínima interactividad.*

Astro se queda cerca del HTML puro, pero con las comodidades de un framework. Esa mezcla es lo que me hizo decidirme.

## Ventajas de usar Astro

Vale, ¿y por qué lo elegí para este blog? Estas son las razones que más peso tuvieron:

1. **Rendimiento**: Astro genera sitios estáticos ligeros y rápidos. En un blog, la velocidad de carga se nota en la experiencia. A nadie le gusta esperar a que una página termine de cargar.

2. **Flexibilidad de frameworks**: puedes usar React, Vue, Svelte o ninguno, y elegir la herramienta para cada tarea. Eso sí, cuidado: si acabas metiendo demasiados frameworks y la mayoría de componentes son de React, igual te habría salido mejor usar React directamente. Me lo he planteado más de una vez.

3. **Simplicidad**: la configuración es corta y no tienes que pelearte con el framework para empezar. Si lo que quieres es escribir, eso ayuda. Crear un blog es bastante directo, y te quedan más horas para escribir e investigar.

4. **Buen SEO**: al generar HTML estático, los buscadores indexan el contenido sin problemas. Si nadie te encuentra, el blog no sirve de mucho.

5. **Comunidad y ecosistema**: Astro es relativamente nuevo, pero la comunidad crece y hay ejemplos para casi todo. Cuando me he atascado, he encontrado respuestas con relativa facilidad.

## ¿Cuándo deberías considerar usar Astro?

Astro brilla cuando el contenido y la velocidad mandan. Algunos ejemplos:

- **Blogs y sitios de contenido:** como este mismo blog.
- **Sitios web corporativos y landing pages:** donde la primera impresión y la velocidad de carga importan.
- **E-commerce estáticos:** con el carrito o el checkout en servicios externos.
- **Portafolios y páginas personales:** para mostrar tu trabajo de forma rápida y profesional, como el mío.
- **Documentación y sitios de referencia:** por el peso del contenido.

Mi blog cae en dos de estas categorías (blog y portafolio). Si el tuyo encaja en alguna, Astro es una opción a considerar.

## ¿Cuándo deberías evitar Astro?

Astro no es la solución para todo. Hay casos en los que otro framework encaja mejor:

- **Aplicaciones muy interactivas (SPAs complejas):** si tu proyecto es una Aplicación de Página Única con muchísima interactividad en el cliente, estado complejo y actualizaciones constantes, Astro no es la opción más eficiente.
- **Dashboards y herramientas administrativas:** para interfaces con muchos gráficos interactivos, tablas dinámicas y entrada de datos constante, un framework más centrado en el cliente podría encajar mejor.
- **Proyectos con requerimientos de tiempo real:** si necesitas actualizaciones al instante, como chats o notificaciones, Astro no es la mejor opción.

Para proyectos así, React, Vue o Svelte probablemente encajen mejor. Astro puede hacer algo de interactividad, pero su terreno son los sitios estáticos, no las aplicaciones muy dinámicas. Y no pasa nada: no todas las tecnologías sirven para todos los proyectos.

## Mi experiencia con Astro

Montar este blog y el portafolio con Astro ha sido bastante tranquilo. La documentación está bien y hay ejemplos por un tubo, así que la curva de aprendizaje se hace corta. La comunidad también responde cuando preguntas.

Lo que más me ha sorprendido es lo fácil que es meter contenido en Markdown. Puedo centrarme en escribir y olvidarme de la parte técnica. El enrutamiento por ficheros también me pareció muy intuitivo: creas el archivo en el directorio de páginas y Astro genera la ruta.

La optimización de imágenes integrada me ha venido bien para el rendimiento. Reduce el peso sin que se note en la calidad visual.

Todavía no he metido plugins ni integraciones complejas. Aun así, la flexibilidad de Astro me da margen para escalar el proyecto si algún día lo necesito. Por ahora estoy contento con la decisión.

## Consideraciones adicionales: pnpm y la gestión de dependencias

Aunque no es exclusivo de Astro, mi experiencia ha mejorado bastante desde que uso pnpm para las dependencias. ¿Qué es pnpm y por qué viene al caso?

pnpm es un gestor de paquetes de Node.js que se apoya en un almacén de contenido direccionable global. npm y yarn instalan una copia completa de cada dependencia en cada node_modules; pnpm guarda una sola copia y luego crea enlaces simbólicos desde cada proyecto. Eso significa dos cosas:

- **Ahorro de espacio:** si varios proyectos usan la misma versión de una dependencia, solo se descarga una vez. Puede ahorrarte gigas de disco.
- **Instalaciones más rápidas:** no repites la misma descarga una y otra vez, y en proyectos con muchas dependencias se nota.

Astro no te obliga a usar pnpm, pero la combinación va fina. Para mí ha sido el complemento perfecto para mantener el entorno ligero, en la línea de Astro.

## Conclusión

Elegí Astro por el rendimiento, por la flexibilidad de mezclar frameworks y porque me deja centrarme en el contenido. Las islas y el SSR le dan una forma de trabajar que encaja con un blog, y MDX me cubre si algún día quiero algo interactivo.

Si estás pensando en usarlo, prueba primero con un proyecto pequeño. Cada proyecto es distinto y lo que a mí me funciona puede no encajarte. Investiga, compara y elige lo que te deje dormir tranquilo.

¿Y tú? ¿Has usado Astro o tienes pensado probarlo? Cuéntamelo en los comentarios, que me gusta leer experiencias.

## Recursos adicionales

- [Documentación Oficial de Astro](https://astro.build/docs)
- [Ejemplos de Proyectos Construidos con Astro](https://astro.build/examples)
- [Sitio Web Oficial de pnpm](https://pnpm.io/)
- [Documentación de MDX](https://mdxjs.com/)
