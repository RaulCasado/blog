---
title: "Ciberseguridad Web: Conceptos Básicos"
description: "Una introducción a los conceptos fundamentales de la ciberseguridad web, incluyendo amenazas comunes, mejores prácticas y herramientas esenciales."
pubDate: "2025-08-12"
heroImage: '../../../assets/blog/cibersecurity-basic/logo.jpg'
tags: ['security', 'web_development']
featured: false
---

## 1. Introducción

La ciberseguridad es uno de esos temas que se aprenden a base de sustos. De ella dependen los datos que guardas y la confianza de la gente que usa tu aplicación. En este artículo voy a repasar los conceptos básicos de la seguridad web, desde las amenazas de siempre hasta las prácticas que evitan más problemas. Me centro en aplicaciones web, aunque muchos de estos conceptos valen también para otro tipo de software.

Si estáis metidos en el mundo del desarrollo, seguro que os suena el caso de Tea App, una aplicación donde mujeres compartían sus experiencias en citas sobre hombres. Un usuario de 4chan no encontró una vulnerabilidad al uso: la base de datos de Firebase estaba totalmente expuesta. ¿El resultado? Más de 70.000 mujeres expuestas, con sus nombres, fotos y experiencias personales. Un desastre que se podría haber evitado con unas buenas prácticas de seguridad. En este caso concreto, con una base de datos bien configurada habría bastado, porque estaba abierta de par en par.
Y casos así son más comunes de lo que pensamos. Por eso conviene entender lo básico.

## 2. Vulnerabilidades más comunes

Vamos primero con las vulnerabilidades que más aparecen en las aplicaciones web. Estas son las que más me preocupan:

### 2.1 SQL Injection

Creo que todos sabemos a qué me refiero con SQL Injection, pero por si acaso: es una técnica de ataque que permite a un atacante ejecutar código SQL malicioso en una base de datos a través de una entrada no validada. Si tienes un formulario de inicio de sesión que no valida bien los datos, el atacante puede inyectar SQL y llegar a información sensible.

Un ejemplo vulnerable sería:

```sql
SELECT * FROM users WHERE username = '$username' AND password = '$password';
```
Si `$username` o `$password` llevan código SQL malicioso, el atacante puede manipular la consulta para entrar sin permiso en la base de datos. Un clásico es colar un 1=1, que siempre se cumple.
La solución es usar **prepared statements** o un ORM (Object-Relational Mapping) que se encargue de sanear los datos. Así la consulta no se construye pegando trozos de texto.

Una sentencia segura sería:

```sql
SELECT * FROM users WHERE username = ? AND password = ?;
```
De esta forma los datos van como parámetros y nunca como parte del código SQL, y la inyección no cuela.

### 2.2 XSS (Cross-Site Scripting)

XSS es una vulnerabilidad que deja a un atacante inyectar scripts maliciosos en páginas que ven otros usuarios. Con eso puede robar cookies y sesiones, o redirigirte a un sitio malicioso. Y es peligroso porque, con tu cookie de sesión, el atacante se hace pasar por ti: se salta el login y entra en tu cuenta sin problema.

Hay varios tipos. Stored XSS, donde el script se guarda en el servidor y se ejecuta cada vez que alguien visita la página. Reflected XSS, donde el script se refleja en la URL y se ejecuta al momento. Y DOM-based XSS, donde el script se ejecuta en el navegador del usuario sin pasar por el servidor.

Por ejemplo, si un usuario publicase un comentario con un script malicioso:

```html
<script>alert('Guardando datos');</script>
```

Ese script se ejecutaría en el navegador de cualquiera que viese el comentario, y su seguridad quedaría comprometida.

### 2.3 Diferencia innerHTML vs textContent

Si has trabajado con JavaScript, seguro que has oído hablar de `innerHTML` y `textContent`. La diferencia entre los dos importa, y mucho, para la seguridad:

Como hemos dicho, meter HTML sin sanearlo puede llevar a XSS. Por ejemplo, si usas `innerHTML` para insertar contenido en una página:

```javascript
document.getElementById('output').innerHTML = userComment;
```

Si userComment contiene HTML malicioso, se ejecutará en el navegador del usuario y la hemos liado.

Por otro lado, `textContent` trata el contenido como texto plano, así que cualquier HTML se muestra como texto y no se ejecuta:

```javascript
document.getElementById('output').textContent = userComment;
```

Esto es mucho más seguro, porque evita que se ejecuten scripts maliciosos.
La diferencia principal está en que innerHTML interpreta el contenido como HTML. Si tenemos

```html
<div id="output"></div>
```
y luego hacemos
```javascript
document.getElementById('output').innerHTML = '<script>alert("XSS")</script>';
```
se ejecutará el script y saldrá una alerta. En cambio, con `textContent`:
```javascript
document.getElementById('output').textContent = '<script>alert("XSS")</script>';
```
veremos el texto `<script>alert("XSS")</script>` tal cual, sin ejecutarlo. Así que, siempre que puedas, usa `textContent` en lugar de `innerHTML` y te ahorras un buen montón de vulnerabilidades XSS.

## 3. Buenas prácticas de saneamiento

Ya lo hemos dicho en los puntos anteriores: hay que validar y sanear los datos de entrada antes de procesarlos. Algunas buenas prácticas:

Por ejemplo, si tienes un formulario de registro, valida el formato del correo electrónico y sanea cualquier entrada de texto para evitar inyecciones de código.

También evita concatenar HTML o SQL directamente. Usa funciones de saneamiento que eliminen o escapen caracteres peligrosos, como `<`, `>`, `&`, etc. Con eso te quitas de encima buena parte de las inyecciones y del XSS.

## 4. Capas extra de protección (Defensa en profundidad)

### 4.1 Content Security Policy (CSP)

CSP sirve para prevenir XSS y otras inyecciones de código. Te deja definir qué fuentes de contenido son seguras y cuáles no. Por ejemplo, puedes permitir solo scripts de tu propio dominio y bloquear cualquier script externo. Es una capa extra que ayuda a mitigar el riesgo de XSS y de otras vulnerabilidades de inyección.

Y también sirve por si las medidas anteriores fallan. CSP actúa como segunda línea de defensa: bloquea el contenido no autorizado antes de que se ejecute en el navegador.

Bueno, ¿y cómo lo implemento?

Lo primero es configurar CSP bien en tu servidor web. En Apache o Nginx, por ejemplo, puedes añadir una cabecera HTTP con tu política:

```apache
Header set Content-Security-Policy "default-src 'self'; script-src 'self' https://apis.google.com; object-src 'none';"
```

Con esto solo se cargan scripts del mismo origen y de `https://apis.google.com`, y se bloquean todos los objetos externos. También puedes usar [CSP Evaluator](https://csp-evaluator.withgoogle.com/) para comprobar si tu política sirve de algo.

### 4.2 Cookies seguras: HttpOnly y Secure

Las cookies están en el centro de la autenticación y del manejo de sesiones. Hay dos atributos que conviene conocer:

- **HttpOnly**: evita que las cookies sean accesibles desde JavaScript, y con eso ayuda a prevenir el XSS. Si una cookie lleva `HttpOnly`, los scripts del lado del cliente no pueden leerla, así que robar la sesión es más difícil.

Es decir, desde JavaScript no la ves, pero desde el servidor sí. El otro atributo es `Secure`: la cookie solo se envía por HTTPS, y así se protege de los ataques de tipo "man-in-the-middle".

Ejemplo en PHP:

```php
setcookie("session", "value", [
    "httponly" => true,
    "secure" => true,
    "samesite" => "Strict" // Esto puede tener otros valores como Lax o None
    "expires" => time() + 3600, // En 1 hora
]);
```

Ojo, que no todas las cookies deben ser `HttpOnly`. Si necesitas leer una cookie desde JavaScript para alguna funcionalidad concreta, no la marques como `HttpOnly`. Pero para las de sesión o autenticación, es lo suyo.

### 4.3 Uso de frameworks y templating engines

Los frameworks modernos ayudan a prevenir XSS y CSRF (Cross-Site Request Forgery) con mecanismos de seguridad integrados. Muchos usan templating engines que escapan los datos automáticamente antes de renderizarlos en el HTML, y eso reduce el riesgo de inyección de scripts.

Para evitar XSS, por ejemplo en React:

```javascript
const userComment = "<script>alert('XSS');</script>";
return <div>{userComment}</div>; // Esto es seguro, React escapa el contenido
```

Así cualquier contenido peligroso se escapa y no se ejecuta como código, que es justo lo que quieres.

Una explicación breve de CSRF:
CSRF es un ataque en el que un atacante engaña a un usuario autenticado para que haga algo que no quiere en una aplicación web. Si el usuario está autenticado en un sitio y visita un enlace malicioso, el atacante puede conseguir que transfiera dinero o cambie su contraseña sin darse cuenta.
Para prevenirlo, muchos frameworks generan tokens CSRF que van en los formularios y se verifican en el servidor. Son únicos para cada sesión y se envían con cada solicitud, así que la petición tiene que venir de una fuente legítima y no de alguien que intenta engañar al usuario.

Imagínate que estás en tu banco (banco.com) con la sesión abierta. Visitas un sitio malicioso (malicious.com) que intenta hacer una transferencia a la cuenta del atacante. El navegador manda las cookies de sesión de tu banco con la solicitud, y el atacante podría hacer la transferencia sin tu permiso.

En Laravel, por ejemplo, puedes usar @csrf para generar un token CSRF en tus formularios:

```blade
<form method="POST" action="/transfer">
    @csrf
    <input type="hidden" name="amount" value="100">
    <button type="submit">Transferir</button>
</form>
```

## 5. Seguridad en la comunicación y autenticación

### 5.1 Gestión de contraseñas: Hashing vs Encriptación

Esto es un concepto que suele traer confusión, incluso lo he tenido que mirar varias veces para explicarlo bien. La diferencia entre hashing y encriptación importa mucho cuando guardas contraseñas:

Con el hashing, los datos se transforman en un valor de longitud fija que no se puede revertir. O sea, que de ahí no sacas la contraseña original. Si usas bcrypt o Argon2, el resultado es un hash único que representa la contraseña, pero no hay vuelta atrás.

```php
$hashedPassword = password_hash($password, PASSWORD_BCRYPT);
// no hay un password_dehash o algo así, solamente es unidireccional
```

En cambio, la encriptación es reversible. Cifras los datos y luego los descifras para recuperar la información original. Viene bien cuando necesitas recuperar datos sensibles, como contraseñas olvidadas, pero también tiene riesgo si las llaves de cifrado se comprometen.

Por ejemplo, si usas AES para encriptar una contraseña, puedes desencriptarla más tarde si hace falta:

```php
$encryptedPassword = openssl_encrypt($password, 'aes-256-cbc', $key, 0, $iv);
// Para desencriptar
$decryptedPassword = openssl_decrypt($encryptedPassword, 'aes-256-cbc', $key, 0, $iv);
```

Vale, ¿y para qué sirve cada una?
El hashing es lo suyo para almacenar contraseñas: no necesitas recuperar la original, solo comprobar si el hash coincide con el de la contraseña que mete el usuario. La encriptación sirve para datos que sí vas a necesitar recuperar más tarde, como información sensible que debe estar protegida pero accesible.

Otro concepto que sale cuando hablamos de hashes es el "salting". El salting añade un valor aleatorio (el "salt") a la contraseña antes de hashearla. Así te proteges de ataques de diccionario y de rainbow tables, porque aunque dos usuarios tengan la misma contraseña, sus hashes serán distintos gracias al salt único.

```php
$salt = bin2hex(random_bytes(16)); // Genera un salt aleatorio
$hashedPassword = password_hash($salt . $password, PASSWORD_BCRYPT);
```

Con esto, dos usuarios con la misma contraseña acaban con hashes diferentes, y los ataques de fuerza bruta lo tienen más complicado. La seguridad del sistema sale ganando.

### 5.2 Llaves públicas y privadas (Criptografía asimétrica)

Las llaves son la base de la criptografía asimétrica, que se usa para proteger la comunicación y la autenticación. Cada usuario tiene un par: una llave pública y una privada.

Puedes generarlas muy fácil. Por ejemplo, para un par de llaves RSA:

```bash
ssh-keygen -t rsa -b 2048 -f mykey
```

La pública se puede compartir sin problema. La privada se queda contigo. Con la criptografía asimétrica cifras con la pública y descifras con la privada, de modo que solo el dueño de la privada puede leer los datos.

Una comparación sencilla: una caja fuerte con dos llaves. Una la puede usar cualquiera para cerrar la caja (la pública) y la otra solo la tienes tú para abrirla (la privada). Así solo tú puedes ver lo que hay dentro.

Una cosa que no hemos explicado es la diferencia entre criptografía simétrica y asimétrica. En la simétrica se usa la misma llave para cifrar y descifrar, o sea que las dos partes comparten la misma llave secreta. Eso es un problema si la llave se filtra. Por eso la asimétrica es más segura: cada usuario tiene su llave privada y no la comparte con nadie.

Estas llaves también se usan en protocolos como SSL/TLS para proteger la comunicación entre servidores y clientes. Cuando visitas un sitio HTTPS, el servidor manda su llave pública al navegador, y el navegador la usa para cifrar los datos que le envía. Solo el servidor puede descifrarlos con su llave privada.

También se usan en la firma digital: el mensaje se firma con la llave privada del remitente y se verifica con su llave pública. Así sabes que el mensaje es auténtico y que no lo han tocado por el camino.

Y, por último, sirven para entrar en tus servidores de forma segura. Si tienes un servidor SSH, puedes configurar la autenticación por llaves y entrar sin contraseña. Es más seguro y más cómodo, porque no tienes que recordar contraseñas complejas.

## 6. Configuración segura del servidor

### 6.1 CORS (Cross-Origin Resource Sharing)

CORS es un mecanismo de seguridad con el que los servidores deciden qué dominios pueden acceder a sus recursos. Por defecto, los navegadores bloquean las solicitudes de origen cruzado (cross-origin requests) para proteger al usuario. Pero a veces necesitas que ciertos dominios accedan a tus recursos.

Un ejemplo de mala configuración es permitir todos los orígenes:

```http
Access-Control-Allow-Origin: *
```

Con eso, cualquier sitio puede acceder a tus recursos, y si no lo controlas es un riesgo. Vale si tu API es pública o si estás desarrollando una aplicación que necesita recursos de varios dominios. Pero si tu API es privada o sensible, restringe los orígenes.

```http
Access-Control-Allow-Origin: https://example.com
```

Aquí solo permitimos que `https://example.com` acceda a nuestros recursos, que es mucho más seguro. Solo se aceptan las solicitudes de `https://example.com`; el resto las bloquea el navegador.

Por ejemplo, si hacemos un fetch desde otro dominio:

```javascript
fetch('https://api.example.com/data')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

Si CORS no permite el origen desde el que se hace la solicitud, el navegador la bloquea y te suelta un error en la consola. Es una medida para que los sitios maliciosos no accedan a tus recursos sin permiso.

### 6.2 Permisos y privilegios mínimos

Ahora toca hablar de permisos y privilegios mínimos. Esto no tiene tanto que ver con la seguridad web, pero tu web tiene que estar alojada en algún sitio, y el servidor también hay que configurarlo bien.
El principio de permisos y privilegios mínimos dice que cada usuario o proceso debe tener solo los permisos que necesita para hacer su tarea. Así reduces el riesgo de que un atacante llegue a recursos sensibles o haga de las suyas en el sistema.

Primero, las herramientas más comunes para gestionar permisos en Unix/Linux:

Con ls puedes ver los permisos de un archivo:

```bash
ls -l archivo.txt
```

Esto muestra algo como:

```
-rw-r--r-- 1 user group 0 Aug 10 12:00 archivo.txt
```

Aquí los permisos se dividen en tres grupos: propietario, grupo y otros. Cada grupo tiene lectura (r), escritura (w) y ejecución (x). En el ejemplo, el propietario tiene lectura y escritura, el grupo tiene lectura y los demás también tienen lectura.

Para cambiar los permisos de un archivo tienes chmod:

```bash
chmod 644 archivo.txt
```

Se puede usar la notación octal o la simbólica. En este caso, 644 significa que el propietario tiene lectura y escritura, y el grupo y los demás tienen lectura.

Cada número de la notación octal representa un conjunto de permisos:
- 4: Lectura (r)
- 2: Escritura (w)
- 1: Ejecución (x)
- 0: Sin permisos

Para cambiar el propietario tienes chown:

```bash
chown user:group archivo.txt
```

Esto pone `user` como propietario y `group` como grupo. Conviene revisar que los archivos y directorios tengan el dueño y el grupo correctos para que nadie entre donde no debe.

Como digo, esto importa especialmente en servidores web, donde los archivos y directorios tienen que tener los permisos adecuados para que un usuario no autorizado no llegue a información sensible ni haga estropicios.

Algunos archivos con los que hay que tener especial cuidado:
- Archivos de configuración del servidor (como `nginx.conf` o `.htaccess`)
- Archivos de base de datos (como `config.php` o `database.yml`)
- Archivos de registro (logs) que pueden contener información sensible
- Archivos con contraseñas o claves API como `.env` o `config.json`
- Scripts de administración o mantenimiento que no deberían ser accesibles al público

## 7. Cosas a tener en cuenta

Otras cosas a tener en cuenta:

- **Actualizaciones regulares**: mantén el software y las dependencias al día para no comerte vulnerabilidades conocidas.
- **Contratar a expertos en seguridad**: si tu aplicación maneja datos sensibles, piensa en contratar a alguien que haga auditorías y pruebas de penetración.
- **Educación continua**: la ciberseguridad no se queda quieta. Hay que seguir las amenazas y las prácticas nuevas. Ve a conferencias, lee blogs y sigue a gente que se dedica a esto para enterarte de las vulnerabilidades y técnicas de defensa que van saliendo.
- **Actualizaciones de paquetes y dependencias**: usa herramientas como `npm audit` o `pip-audit` para localizar y actualizar dependencias vulnerables. Si usas GitHub, muchas veces te avisa de las vulnerabilidades de tus dependencias y te da una solución.
- **SSH**: ya hemos hablado de permisos y de llaves públicas y privadas, pero SSH también merece un apartado. Es la herramienta para administrar servidores de forma segura. Usa autenticación por llaves y desactiva el acceso por contraseña. Una configuración sana también incluye desactivar el acceso directo como root y cambiar el puerto por defecto (22) por uno personalizado, para reducir los ataques automatizados.

## 8. Conclusión y recursos

La ciberseguridad web es un tema complejo, y no se aprende en una tarde. Con entender las vulnerabilidades de siempre, sanear lo que entra y usar bien las herramientas ya te quitas de encima muchos ataques.

Algunos recursos para seguir por tu cuenta:
- [OWASP Top 10](https://owasp.org/www-project-top-ten/): la lista de las vulnerabilidades más críticas en aplicaciones web.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/): para evaluar cómo de efectiva es tu política de Content Security Policy (CSP).
- [Curso de ciberseguridad en Udemy](https://www.udemy.com/course/cybersecurity-for-beginners/): un curso introductorio con los conceptos básicos de seguridad web y cómo proteger tus aplicaciones.
- [Curso de ciberseguridad en Platzi](https://platzi.com/cursos/ciberseguridad/): uno más avanzado, con técnicas de defensa y ataques comunes en aplicaciones web.

Si te interesa la otra cara, la privacidad personal, me hice un OSINT a mí mismo y conté lo que encontré, lo que borré y lo que no se puede borrar: [Me hice un OSINT a mí mismo](/es/blog/osint-de-mi-mismo).
