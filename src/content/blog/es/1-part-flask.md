---
title: 'Flask Parte 1: Introducción'
description: 'En esta serie de posts, exploraremos Flask, un microframework web para Python. Comenzaremos con una introducción a sus características principales y cómo configurar un entorno básico.'
pubDate: '2025-09-17'
heroImage: '../../../assets/blog/api-flask-1/python.jpg'
heroImageAlt: 'Python code on a computer screen'
tags: ['python', 'web_development']
lang: 'es'
---

Hola de nuevo. Hoy empiezo una serie de posts sobre Flask, un framework web ligero para Python. A lo largo de la serie veremos sus características principales, cómo montar un entorno básico y cómo construir aplicaciones web sencillas. Más adelante habrá entregas con temas más avanzados; hoy toca lo básico: qué es Flask, por qué usarlo y cómo dar el primer paso. Si ya has tocado Flask, puedes saltarte el post o echarle un ojo por si hay algo que no sabías.

## ¿Qué es una API?

Antes de meternos de lleno con Flask hay que dejar claro qué vamos a construir: una API. Una API (Interfaz de Programación de Aplicaciones) es un conjunto de reglas y protocolos que permiten que diferentes aplicaciones se comuniquen entre sí. Dicho de forma simple, define cómo tienen que interactuar los distintos componentes de software.

Para entenderlo, piensa en el menú de un restaurante. El menú te dice qué platos puedes pedir y qué lleva cada uno. Tú eliges, la cocina (el sistema) prepara el pedido y te lo trae. No necesitas saber cómo se cocina, solo qué hay disponible y cómo pedirlo. Una API funciona igual: te da una lista de operaciones con una descripción de lo que hacen. Al desarrollador no le hace falta saber cómo está implementada por dentro, solo qué operaciones tiene y cómo usarlas.

Otro concepto que hay que tener claro es el de cliente-servidor. El cliente es la aplicación o el dispositivo que pide servicios o recursos, y el servidor es el que los proporciona. Los dos se comunican por una red, normalmente con protocolos estándar como HTTP.

El cliente manda una solicitud, el servidor la procesa y devuelve una respuesta. Así cada parte se ocupa de lo suyo: el cliente se encarga de la interfaz y de la experiencia de usuario, y el servidor del procesamiento de datos y de gestionar los recursos. Una aplicación web es el ejemplo de siempre: el navegador hace de cliente y el servidor web de servidor.

Vale, Raúl, muy bonito, pero ¿por qué tengo que aprender qué es una API o para qué la necesitamos? Pues porque casi todo lo que usas depende de una. Cuando abres una red social en el móvil, esa aplicación se está comunicando con un servidor a través de una API para leer y enviar datos. Pasa lo mismo con una aplicación de mensajería, con una tienda online o con la app donde apuntas tus tareas. Construir y consumir APIs es de esas cosas que acabas necesitando antes o después. Y como decía antes, separar cliente y servidor hace que la aplicación sea más fácil de mantener y de escalar.

## Introducción a Flask

### ¿Qué es Flask?

Flask es un microframework web para Python. Sirve para levantar aplicaciones web sin pelearte media tarde con la estructura del proyecto. Lo creó Armin Ronacher y salió en 2010 dentro del proyecto Pocoo. Se hizo popular entre gente de todos los niveles por lo simple y lo flexible que es, y porque no te obliga a seguir un camino cerrado.

¿Un microqué? Vamos por partes: primero, qué es un framework. Un framework es un conjunto de herramientas, bibliotecas y convenciones que te dan una estructura y soluciones hechas para problemas que aparecen una y otra vez. Así te puedes centrar en la lógica de tu aplicación y no en los detalles técnicos de bajo nivel. Esa es la definición formal. Para entenderlo mejor, piensa en un conjunto de piezas de LEGO: tienes piezas y herramientas para montar estructuras distintas. Un framework hace eso mismo, te da componentes reutilizables para construir de forma más eficiente. Django, que es otro framework de Python, trae de serie cosas para manejar bases de datos, autenticación de usuarios y enrutado de URLs, y eso ayuda cuando la aplicación es compleja. Como diría mi abuelo, si ya está todo hecho, ¿para qué voy a reinventar la rueda? Ahí está la filosofía de los frameworks.

Con eso claro, un microframework es un framework web que te da una estructura mínima y un conjunto básico de herramientas. Los frameworks completos incluyen muchas funcionalidades integradas; los microframeworks se quedan con lo imprescindible y te dejan decidir la arquitectura y las dependencias. Flask es el ejemplo típico. Yo añadiría que va bien para proyectos pequeños y medianos, prototipos rápidos y aplicaciones que necesitan una personalización importante. Flask viene con lo mínimo y luego tú añades las librerías que te hagan falta. Máxima flexibilidad, como decía.

### ¿Por qué Flask para principiantes?

Si estás un poco metido en el mundo de la programación, sabrás que para Python hay muchos frameworks web. Los más conocidos son Flask, Django y FastAPI. Cada uno tiene sus ventajas y sus desventajas, pero Flask es una buena opción para empezar por varias razones:

1. Es simple. La curva de aprendizaje es suave y la sintaxis es sencilla, así que entiendes cómo funciona y en un rato tienes algo levantado.

2. La documentación oficial es extensa y está bien organizada. Encontrar lo que necesitas no se convierte en una búsqueda del tesoro.

3. Eres tú quien elige las herramientas y las bibliotecas. Si algo no te encaja, lo cambias.

4. Hay una comunidad activa detrás, con tutoriales, extensiones y gente respondiendo dudas. Para un principiante, eso se agradece.

No uso Django porque para empezar me parece demasiado complejo: la curva es más pronunciada y trae tantas funcionalidades integradas que abruman.

FastAPI está muy bien para construir APIs rápidas y eficientes, pero para un principiante puede ser un poco más avanzado por el enfoque en el tipado estático y las características asíncronas. Flask, en cambio, tiene un equilibrio entre simplicidad y funcionalidad que lo hace accesible sin quedarse corto. Por eso lo he escogido para este primer post de la serie. Además, los conceptos básicos que veamos aquí te servirán luego en cualquier otro framework o lenguaje, como node.js, Ruby on Rails, etc.

### Instalación y setup

Para empezar a usar Flask no hace falta gran cosa. Primero comprueba que tienes Python instalado:

```bash
python3 --version
```

Nota: en algunos sistemas, sobre todo Windows, puede que tengas que usar `python` en lugar de `python3`. Aun así, yo recomiendo `python3` siempre que se pueda, porque `python` a secas suele apuntar a Python 2, que está obsoleto.

Si por alguna razón no tienes Python, puedes descargarlo:

- **Windows**: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)
- **macOS**: [https://www.python.org/downloads/macos/](https://www.python.org/downloads/macos/)
- **Linux**: usa el gestor de paquetes de tu distribución. En Ubuntu, por ejemplo: `sudo apt-get install python3`

Con Python instalado, el siguiente paso es comprobar que tienes `pip`, el gestor de paquetes de Python. Normalmente viene con Python, pero puedes verificarlo con:

```bash
pip3 --version
```

Si no lo tienes, sigue las instrucciones de aquí: [https://pip.pypa.io/en/stable/installation/](https://pip.pypa.io/en/stable/installation/)

Pero vamos, seguro que lo tienes.

Ahora crea un entorno virtual para el proyecto. Es lo que se hace siempre para aislar las dependencias y no montar un conflicto con otras instalaciones de Python. Si tienes varios proyectos que necesitan versiones distintas de un paquete, esto te salva. Ve a la carpeta donde quieras crear el proyecto y ejecuta:

```bash
python3 -m venv venv
```

El primer venv es el comando para crear el entorno y el segundo es el nombre de la carpeta donde se guarda. Puedes cambiarlo si quieres, pero `venv` es el nombre que se suele usar.

Para activarlo:

- **Windows**:

```bash
venv\Scripts\activate
```

- **macOS/Linux**:

```bash
source venv/bin/activate
```

Con el entorno creado y activado, instala Flask:

```bash
pip install Flask
```

Y ya está. Para comprobar que se ha instalado bien:

```bash
python3 -m flask --version
```

Si todo ha ido bien, verás la versión de Flask que has instalado.

Ahora crea el archivo requirements.txt. En los proyectos de Python es la convención para listar las dependencias, y así en otra máquina las instalas todas con un solo comando:

```bash
pip freeze > requirements.txt
```

También crea un `.gitignore` para no subir el entorno virtual a un repositorio de Git. En la raíz del proyecto, un archivo `.gitignore` con esta línea:

```bash
venv/
```

Y por último crea un `app.py`, que será el archivo principal de la aplicación, en la raíz del proyecto:

```bash
touch app.py
```

Ábrelo con tu editor de código favorito y añade esto al `app.py`:

```python
# Importamos la clase Flask desde el módulo flask
# Esta es la clase principal que usaremos para crear nuestra aplicación web
from flask import Flask

# Creamos una instancia de la aplicación Flask
# __name__ le dice a Flask cuál es el nombre del módulo actual
# Flask usa esto para saber dónde buscar archivos como templates y archivos estáticos
app = Flask(__name__)

# Definimos una ruta usando el decorador @app.route()
# '/' significa que esta función se ejecutará cuando alguien visite la raíz de nuestro sitio
# Por ejemplo: http://localhost:5000/
# Un decorador en Python es una forma de modificar el comportamiento de una función
# Por ejemplo, @app.route('/') le dice a Flask que esta función maneja las solicitudes a la ruta '/'
@app.route('/')
def hello():
    """
    Esta función se llama 'view function' o función de vista
    Se ejecuta cada vez que alguien hace una petición GET a '/'
    Lo que retorne esta función es lo que verá el usuario en su navegador
    """
    return "¡Hola mundo!"

# Esta condición verifica si estamos ejecutando este archivo directamente
# (no importándolo desde otro archivo)
if __name__ == '__main__':
    # Iniciamos el servidor de desarrollo de Flask
    # debug=True significa:
    # - Si hay errores, se mostrarán en el navegador
    # - Si cambias el código, el servidor se reiniciará automáticamente
    # - NUNCA uses debug=True en producción por seguridad
    app.run(debug=True)
```

## 3. Fundamentos HTTP

### Métodos HTTP (GET, POST, PUT, DELETE)

Los métodos HTTP son un conjunto de verbos que dicen qué acción quieres hacer sobre un recurso. Los más comunes son:

- **GET**: se usa para pedir datos de un recurso. Es el método más habitual y sirve para obtener información sin modificarla. Cuando visitas una página web, el navegador manda un GET al servidor para pedir el contenido.

- **POST**: se usa para enviar datos al servidor y crear o actualizar un recurso. A diferencia de GET, puede cambiar el estado del servidor. Cuando envías un formulario en una página, lo normal es que los datos vayan por POST.

- **PUT**: se usa para actualizar un recurso que ya existe, o para crear uno nuevo si no está. A diferencia de POST, que puede crear varios recursos, PUT es idempotente: da igual mandar la misma solicitud una vez que varias veces, el efecto es el mismo. Si actualizas los datos de un usuario en una base de datos, usarías un PUT.

- **DELETE**: se usa para borrar un recurso concreto. Como PUT, también es idempotente. Si quieres eliminar un artículo de un blog, mandas un DELETE al servidor.

### Status codes básicos (200, 201, 404, 500)

Los códigos de estado HTTP son respuestas estándar que los servidores web mandan a los clientes (navegadores o aplicaciones) para indicar cómo ha ido una solicitud. Algunos de los más comunes:

- **200 OK**: la solicitud se ha procesado bien y el servidor devuelve la información pedida. Es el código más habitual y se usa en las solicitudes GET que salen bien.

- **201 Created**: la solicitud se ha procesado bien y se ha creado un recurso nuevo. Se usa sobre todo en respuestas a POST que crean algo en el servidor.

- **404 Not Found**: el servidor no ha encontrado el recurso. Puede ser que la URL esté mal o que el recurso se haya borrado. Es de los códigos más conocidos y sale cuando una página no existe.

- **500 Internal Server Error**: el servidor se ha encontrado con un error inesperado y no ha podido completar la solicitud. Es la señal de que algo ha ido mal en el servidor, pero no te dice qué.

Básicamente, los códigos de estado HTTP se dividen en cinco categorías:

Aunque los 1xx existen, para una API básica como la que vamos a hacer no los vamos a usar.

2xx: éxito, ya sea porque la solicitud se procesó bien o porque se creó un recurso.

3xx: redirección, por ejemplo 301 Moved Permanently o 302 Found. Se suelen usar más en páginas web que en APIs.

4xx: error del cliente, por ejemplo 400 Bad Request, 401 Unauthorized, 403 Forbidden y 404 Not Found.

5xx: error del servidor, por ejemplo 500 Internal Server Error, 502 Bad Gateway y 503 Service Unavailable.

### Headers y Body

Los headers (encabezados) y el body (cuerpo) son dos componentes principales de una solicitud o respuesta HTTP, y entre los dos permiten que clientes y servidores se entiendan.

**Headers (Encabezados)**: son metadatos, información extra sobre la solicitud o la respuesta. Van al principio y son pares de nombre y valor. Ahí van cosas como el tipo de contenido (Content-Type), la longitud (Content-Length), las cookies o la autenticación. Un header típico de una solicitud es "User-Agent", que dice qué navegador o cliente está pidiendo.

**Body (Cuerpo)**: es la parte que lleva los datos de verdad. En una solicitud puede llevar formularios, archivos o JSON, según el método (POST o PUT, por ejemplo). En una respuesta suele llevar el contenido pedido: HTML, JSON, imágenes, etc. En algunas solicitudes es opcional (GET) y en otras es obligatorio (POST).

## 4. JSON como formato de datos

### ¿Qué es JSON?

JSON (JavaScript Object Notation) es un formato de texto ligero para intercambiar datos. Se lee y se escribe fácil para una persona, y para una máquina es fácil de analizar y generar. Su sintaxis es un subconjunto de JavaScript, pero es independiente del lenguaje, así que lo puedes usar en casi cualquier lenguaje de programación.

### Ventajas de JSON

1. Se lee bien. Si está bien formateado y estructurado, cualquiera entiende la estructura, y eso ayuda a trabajar en equipo y a depurar problemas.

2. Pesa poco. La estructura es simple y gasta menos caracteres que otros formatos como XML, así que los datos viajan más ligeros y la aplicación va más rápida.

3. Es compatible con casi todos los lenguajes modernos, lo que facilita usarlo en distintos entornos y plataformas.

4. Aguanta estructuras de datos complejas, como objetos anidados y arrays. Por eso vale para casi cualquier aplicación.

JSON no es la única opción para intercambiar datos, pero sí la más usada en el desarrollo web moderno. Hay XML, YAML y CSV, y aun así JSON se ha quedado como el estándar de facto por las ventajas que acabo de mencionar.

### Estructura básica

JSON se basa en pares de nombre y valor, y soporta varios tipos de datos: objetos, arrays, cadenas de texto, números, booleanos y nulos. Un ejemplo básico:

```json
{
  "nombre": "Juan",
  "edad": 30,
  "esEstudiante": false,
  "direccion": {
    "calle": "Calle Falsa 123",
    "ciudad": "Springfield"
  },
  "telefonos": ["123-456-7890", "987-654-3210"]
}
```

Si lo comparas con XML, que es otro formato habitual, JSON suele ser más compacto y más fácil de leer. El mismo conjunto de datos en XML:

```xml
<persona>
  <nombre>Juan</nombre>
  <edad>30</edad>
  <esEstudiante>false</esEstudiante>
  <direccion>
    <calle>Calle Falsa 123</calle>
    <ciudad>Springfield</ciudad>
  </direccion>
  <telefonos>
    <telefono>123-456-7890</telefono>
    <telefono>987-654-3210</telefono>
  </telefonos>
</persona>
```

Como puedes ver, JSON es más conciso y fácil de leer. Por eso se usa tanto para intercambiar datos en aplicaciones web modernas.

## 5. Rutas y decoradores

### @app.route()

Si has seguido el post, ya has visto un ejemplo de cómo definir una ruta en Flask con el decorador `@app.route()`. Ese decorador enlaza una URL concreta con una función de tu aplicación. Cuando alguien visita esa URL, la función se ejecuta y devuelve una respuesta. Por ejemplo, en el código de antes:

```python
@app.route('/')
def hello():
    return "¡Hola mundo!"
```

Aquí `@app.route('/')` dice que `hello()` se ejecuta cuando alguien visita la raíz del sitio (http://localhost:5000/). La función devuelve el texto "¡Hola mundo!", que es lo que se ve en el navegador.

### Métodos HTTP en rutas

Antes hemos visto los métodos HTTP (GET, POST, PUT, DELETE). En Flask puedes decir qué métodos acepta una ruta con el parámetro `methods` del decorador `@app.route()`. Por defecto, una ruta solo acepta GET. Un ejemplo de una ruta que acepta GET y POST:

```python
@app.route('/tareas', methods=['GET', 'POST'])
def manejar_tareas():
    if request.method == 'GET':
        return "Listar todas las tareas"
    elif request.method == 'POST':
        return "Crear una nueva tarea"
```

La ruta `/tareas` acepta los dos. Dentro de `manejar_tareas()` miramos `request.method` y respondemos según toque. En el ejemplo, si es GET devolvemos un texto y si es POST, otro.

A mí, personalmente, no me gusta meter varios métodos en una misma función. Prefiero una función para cada método, pero eso ya es cuestión de gusto y del proyecto.

### Parámetros en URLs

Vale, hasta aquí hemos visto rutas básicas, pero muchas veces querrás rutas con parámetros dinámicos. Si estás construyendo una API de tareas, querrás poder obtener, actualizar o borrar una tarea concreta por su ID. En Flask, las rutas con parámetros se definen con la sintaxis `<tipo:nombre>`. Un ejemplo:

```python
@app.route('/tareas/<int:id>', methods=['DELETE'])
def eliminar_tarea(id):
    return f"Eliminar la tarea con ID {id}"
```

El parámetro `<int:id>` indica que esperamos un entero en la URL, y ese valor llega a `eliminar_tarea()` como el argumento `id`. Si alguien visita la URL `/tareas/5`, la función se ejecuta con `id` igual a 5.

Obviamente habría que comprobar que la tarea con ese ID existe antes de borrarla, pero eso lo dejamos para posts futuros. Al final del post tienes el código completo de la API de hoy. ¿Te atreves a añadirle comprobaciones y mejoras?

## 7. CRUD completo con datos en memoria

### GET - Listar todas las tareas

Por ahora vamos a guardar las tareas en una lista en memoria. En un proyecto real probablemente usarías una base de datos, pero para mantenerlo simple y centrarnos en Flask, una lista nos vale.

```python
from flask import Flask, request, jsonify
app = Flask(__name__)
tareas = []

@app.route('/tareas', methods=['GET'])
def listar_tareas():
    return jsonify(tareas)
```

Fíjate en `jsonify`: convierte la lista de tareas a JSON para poder mandarla como respuesta. Es por lo que comentaba antes sobre JSON. Además, `jsonify` pone el header `Content-Type` a `application/json`, así el cliente sabe que lo que llega es JSON.

### POST - Crear nueva tarea

```python
@app.route('/tareas', methods=['POST'])
def crear_tarea():
    nueva_tarea = request.json
    nueva_tarea['id'] = len(tareas) + 1  # Asignar ID automáticamente
    tareas.append(nueva_tarea)
    return jsonify(nueva_tarea), 201
```

Aquí `request.json` nos da los datos que vienen en el cuerpo de la solicitud POST. Añadimos la tarea nueva a la lista y devolvemos la tarea creada con un 201 (Created). Habría que comprobar que los datos enviados son válidos, pero eso lo veremos en posts futuros.

### GET by ID - Obtener una tarea

```python
@app.route('/tareas/<int:id>', methods=['GET'])
def obtener_tarea(id):
    for tarea in tareas:
        if tarea['id'] == id:
            return jsonify(tarea)
    return jsonify({"error": "Tarea no encontrada"}), 404
```

Buscamos la tarea por su ID en la lista y la devolvemos si está. Si no, devolvemos un 404 (Not Found).

### PUT - Actualizar tarea

```python
@app.route('/tareas/<int:id>', methods=['PUT'])
def actualizar_tarea(id):
    datos_actualizados = request.json
    for tarea in tareas:
        if tarea['id'] == id:
            tarea.update(datos_actualizados)
            return jsonify(tarea)
    return jsonify({"error": "Tarea no encontrada"}), 404
```

### DELETE - Eliminar tarea

```python
@app.route('/tareas/<int:id>', methods=['DELETE'])
def eliminar_tarea(id):
    for tarea in tareas:
        if tarea['id'] == id:
            tareas.remove(tarea)
            return jsonify({"mensaje": "Tarea eliminada"})
    return jsonify({"error": "Tarea no encontrada"}), 404
```

## 8. Testing con Postman

### Configurar requests

Para probar la API, Postman es de las herramientas más cómodas. Permite crear, compartir, probar y documentar APIs. Le mandas solicitudes HTTP y ves las respuestas, lo que ayuda bastante a la hora de depurar.

También puedes hacerlo con otras herramientas, como curl o requests en Python. Con curl:

```bash
curl -X GET http://localhost:5000/tareas
```

O con requests en Python:

```python
import requests
response = requests.get('http://localhost:5000/tareas')
print(response.json())
```

### Probar cada endpoint

Para probar los endpoints que hemos creado, abre Postman y crea una solicitud para cada método que hemos implementado (GET, POST, PUT, DELETE). Pon bien la URL (por ejemplo, `http://localhost:5000/tareas` para listar todas las tareas) y elige el método HTTP correcto.

En el repositorio de GitHub que dejo al final del post está todo lo que hemos hecho y algunas cosas extra para que lo pruebes directamente. También hay tests.

### Verificar respuestas

En cada solicitud, Postman te muestra la respuesta del servidor: el código de estado, los headers y el body. Comprueba que es lo que esperas. Por ejemplo, si creas una tarea con POST, tienes que recibir un 201 y la tarea creada en el body.

![Postman Example](/api-flask-1/postman.png)

## 9. Conceptos REST básicos

### ¿Qué es REST?

REST (Representational State Transfer) es un estilo de arquitectura para diseñar servicios web, con un conjunto de principios y restricciones. Lo introdujo Roy Fielding en su tesis doctoral en el año 2000. Se usa mucho para construir APIs que permiten la comunicación entre clientes y servidores por HTTP.

La API que hemos hecho hoy es RESTful porque sigue los principios de REST. Estos principios son:

1. **Cliente-Servidor**: hay una separación clara entre cliente y servidor. El cliente se encarga de la interfaz y de la experiencia de usuario, y el servidor del procesamiento de datos y de gestionar los recursos.

2. **Sin Estado (Stateless)**: cada solicitud del cliente tiene que llevar toda la información necesaria para entenderla y procesarla. El servidor no guarda ningún estado del cliente entre solicitudes, así que cada una es independiente y no depende de las anteriores.

3. **Cacheable**: las respuestas del servidor tienen que estar marcadas como cacheables o no cacheables. Si una respuesta se puede cachear, el cliente la guarda y la reutiliza en solicitudes futuras, lo que mejora el rendimiento y reduce la carga del servidor.

4. **Interfaz Uniforme**: REST define una interfaz uniforme entre cliente y servidor, lo que simplifica la arquitectura y mejora la interoperabilidad. Eso incluye recursos identificados por URLs, métodos HTTP estándar (GET, POST, PUT, DELETE) y representar los recursos en formatos estándar como JSON o XML.

5. **Sistema en Capas**: la arquitectura REST puede estar formada por varias capas, y cada una tiene una función. Eso da escalabilidad y flexibilidad al diseño del sistema.

Las APIs se pueden dividir por lo que devuelven (JSON, XML, HTML) y por cómo están diseñadas (REST, SOAP, GraphQL). Hoy hemos visto una API REST que devuelve JSON.

También hay otros estilos de diseño, como SOAP (Simple Object Access Protocol) y GraphQL. SOAP es un protocolo basado en XML que define un conjunto de reglas para la comunicación entre aplicaciones, mientras que GraphQL es un lenguaje de consulta para APIs que permite a los clientes pedir exactamente los datos que necesitan.

Nuestra API es RESTful porque sigue los principios de REST y usa HTTP como protocolo de comunicación. Además, devuelve los datos en JSON, un formato ligero y fácil de usar para intercambiar datos.

### Recursos y URIs

En una API REST, los recursos son las entidades que se exponen a través de la API. Cada recurso tiene que tener una URI (Identificador Uniforme de Recursos) única que lo identifique. En nuestra API de tareas, por ejemplo, podríamos tener estas URIs:

- `/tareas`: para acceder a la colección de tareas.
- `/tareas/{id}`: para acceder a una tarea concreta por su ID.

Al definir las URIs conviene seguir unas cuantas normas. Algunas recomendaciones:

- Utilizar sustantivos en plural para los nombres de los recursos (por ejemplo, `/tareas` en lugar de `/tarea`).
- Utilizar guiones o guiones bajos para separar palabras en las URIs (por ejemplo, `/tareas/completadas` en lugar de `/tareascompletadas`).
- Evitar los verbos en las URIs, porque el método HTTP (GET, POST, PUT, DELETE) ya indica la acción que quieres hacer sobre el recurso.

Y eso es todo por hoy. En el próximo post de la serie tocaré temas más avanzados: validación de datos, manejo de errores y autenticación. Si tienes cualquier pregunta o sugerencia, déjame un comentario. ¡Hasta la próxima!

Por cierto, antes de que se me olvide: aquí tienes el enlace al repositorio de GitHub con todo el código que hemos hecho hoy y algunas cosas extra para que puedas probarlo directamente. Incluidos tests.

[Repositorio de GitHub](https://github.com/RaulCasado/flask-blog-init)
