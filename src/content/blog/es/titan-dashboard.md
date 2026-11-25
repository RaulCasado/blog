---
title: 'Titan Dashboard: Construyendo mi propio "Life OS" con FastAPI y React'
description: 'Por qué decidí construir desde cero un dashboard personal para unificar nutrición, hábitos y finanzas. Stack técnico, patrones de arquitectura, decisiones de diseño y las lecciones aprendidas en el camino.'
pubDate: '2026-02-08'
heroImage: '../../../assets/blog/react.png'
heroImageAlt: 'Titan Dashboard - Life OS'
tags: ['python', 'web_development']
lang: 'es'
---

## La idea

Llevo tiempo queriendo meter varias parcelas de mi vida en el mismo sitio: la nutrición (recetas, ingredientes, costes), los hábitos, las finanzas, el gimnasio y hasta las notas de filosofía estoica. Hay apps para cada una de esas cosas por separado, pero ninguna las junta todas ni me deja tocarlas a mi manera.

Así que lo estoy construyendo yo. Titan Dashboard es mi "Life OS" particular: un panel full-stack desde el que puedo gestionarlo todo sin saltar de pestaña en pestaña. De momento tengo el módulo de comida (recetas, ingredientes, tags, cálculos nutricionales y de costes) y el sistema de autenticación. Hábitos, finanzas y gimnasio siguen en el roadmap.

Aquí quiero contar por qué elegí cada tecnología, qué patrones de arquitectura he aplicado, los problemas con los que me he peleado y lo que he sacado de todo esto.

## El stack técnico

### Backend: Python + FastAPI

¿Por qué Python? Para mí es el lenguaje más versátil que hay: vale para backend, para scripts, para automatizar cosas, para data science y para IA. Siempre lo tengo en la cabeza como opción. Además ya había tocado Flask en otros proyectos, así que el salto a FastAPI era el siguiente paso.

¿Y por qué FastAPI y no Flask? Flask fue mi punto de partida, pero FastAPI me da varias cosas que antes tenía que montar a mano:

- Validación automática con Pydantic. En Flask validaba los datos a mano o tiraba de librerías externas; aquí defines un schema y la validación viene sola.
- Documentación automática. Swagger UI y ReDoc se generan sin que yo haga nada. En Flask necesitas flask-swagger o algo parecido.
- Async nativo. FastAPI soporta `async/await` de serie, lo que viene bien para operaciones de I/O pesadas.
- Type hints de Python. FastAPI los usa para validar, serializar y documentar. Escribes Python moderno y el framework se encarga del resto.

### Comparativa de frameworks backend

Antes de decidirme miré las alternativas principales. Esta fue mi conclusión:

| Framework | Lenguaje | Filosofía | Ideal para |
|-----------|----------|-----------|-----------|
| **Express** | Node.js | Minimalista, total libertad | APIs rápidas, microservicios. Si vienes de JS, cómodo |
| **Flask** | Python | Micro-framework, tú decides todo | Prototipos, APIs pequeñas. Mi punto de partida |
| **FastAPI** | Python | Moderno, type-safe, autovalidación | APIs con buena DX, proyectos que crecen. **Mi elección** |
| **Django** | Python | "Baterías incluidas" (ORM, admin, auth) | Proyectos grandes con panel admin. Demasiado para mi caso |
| **Laravel** | PHP | MVC completo, Eloquent ORM | Apps monolíticas tradicionales. Lo conozco del trabajo |

¿Por qué no Express? Lo consideré porque ya sé JavaScript, pero FastAPI me da validación de datos, documentación y type safety de serie. Con Express tendría que montar todo eso a mano.

¿Por qué no Django? Para un proyecto personal me parecía demasiado opinionado. Django trae su ORM, sus templates y su panel de admin, y yo quería controlar cada pieza y construir el resto por módulos.

### Frontend: React + TypeScript + Tailwind

¿Por qué React? Sinceramente, es el único framework de frontend que me gusta de verdad. Y además de la parte subjetiva hay una razón práctica: si algún día quiero hacer una app móvil, con React Native puedo reutilizar buena parte de la lógica, los tipos y los patrones que ya tengo.

### Comparativa de frameworks frontend

| Framework | Filosofía | Por qué no lo elegí |
|-----------|-----------|---------------------|
| **Angular** | Framework completo, opinionado | Demasiado pesado para un proyecto personal. Mucho boilerplate |
| **Vue** | Progresivo, fácil de aprender | Buen framework, pero no me aporta el ecosistema móvil de React Native |
| **Astro** | Content-first, islas de interactividad | Perfecto para blogs (de hecho lo uso para este blog), pero no para SPAs con mucho estado |
| **Svelte** | Compilado, sin virtual DOM | Interesante, pero ecosistema más pequeño y sin equivalente a React Native |

TypeScript porque no me imagino trabajando en un proyecto de este tamaño sin tipos. Me atrapa los errores antes de que lleguen al navegador.

Tailwind CSS porque me deja prototipar rápido sin salir del JSX. Ni archivos CSS separados ni historias para inventar nombres de clases.

### Base de datos: SQLite

Para un proyecto personal, SQLite me viene perfecto: un archivo, cero configuración y ningún servicio corriendo en segundo plano. Si algún día crece, pasar a PostgreSQL es trivial porque uso SQLModel, que por debajo es SQLAlchemy.

### Herramientas adicionales

- SQLModel: ORM que mezcla SQLAlchemy con Pydantic. Defines los modelos una vez y te sirven para la base de datos y para validar.
- uv: gestor de dependencias de Python. Rápido y moderno, sustituye a pip + virtualenv.
- Vite: el bundler del frontend, con hot reload instantáneo.
- Axios: cliente HTTP con interceptores para meter el token JWT solo.
- React Router: navegación SPA sin recargar la página.

## Arquitectura del proyecto

```
Dashboard/
├── backend/
│   └── app/
│       ├── main.py              # Entry point FastAPI
│       ├── database.py          # Configuración SQLite
│       ├── dependencies.py      # Auth middleware (JWT)
│       ├── models/              # Modelos SQLModel (tablas)
│       ├── schemas/             # Validadores Pydantic (DTOs)
│       ├── routes/              # Endpoints por módulo
│       ├── repositories/        # Patrón Repository
│       └── utils/               # Seguridad (bcrypt, JWT)
│
└── frontend/
    └── src/
        ├── main.tsx             # Entry point React
        ├── App.tsx              # Rutas
        ├── context/             # Estado global (Auth)
        ├── api/                 # Cliente HTTP + endpoints
        ├── types/               # Interfaces TypeScript
        ├── components/          # Layout, Sidebar
        └── pages/               # Vistas (Dashboard, Recipes...)
```

## Patrones de arquitectura

### Backend

#### 1. Repository Pattern

Cada modelo tiene su repositorio, y ahí vive todo lo que toca la base de datos. Los endpoints no llaman a `session.add()` ni escriben SQL directamente.

```python
# En el endpoint (limpio)
@router.post("/")
def create_recipe(data: RecipeCreate, session: Session = Depends(get_session)):
    repo = RecipeRepository(session)
    return repo.create(data, user_id=current_user.id)

# En el repositorio (toda la lógica de BD)
class RecipeRepository:
    def create(self, data: RecipeCreate, user_id: int) -> Recipe:
        recipe = Recipe(**data.model_dump(exclude={'ingredients', 'tag_ids'}))
        self.session.add(recipe)
        self.session.flush()  # Obtener ID antes del commit
        # ... crear relaciones intermedias
        self.session.commit()
        return recipe
```

Si mañana cambio SQLite por PostgreSQL, toco los repositorios y las rutas se quedan igual.

#### 2. Dependency Injection

FastAPI me inyecta la sesión de base de datos y el usuario autenticado en cada endpoint:

```python
@router.get("/recipes")
def get_recipes(
    session: Session = Depends(get_session),          # FastAPI inyecta la BD
    current_user: User = Depends(get_current_user)     # FastAPI inyecta el usuario
):
    # No creo sesiones ni valido tokens manualmente
```

#### 3. DTO Pattern (Schemas)

Los schemas de Pydantic controlan qué entra y qué sale de la API:

```python
# Lo que el usuario envía (sin ID, sin timestamps)
class RecipeCreate(BaseModel):
    name: str
    instructions: str
    ingredients: list[RecipeIngredientInput]
    tag_ids: list[int]

# Lo que la API devuelve (con todo calculado)
class RecipeResponse(BaseModel):
    id: int
    name: str
    total_cost: float           # Calculado automáticamente
    calories_per_serving: float  # Calculado automáticamente
```

Así un usuario no puede enviar campos que no le tocan, como `id` o `created_at`, y la API no devuelve cosas que no debe, como contraseñas hasheadas.

#### 4. Computed Properties

Los modelos tienen `@property` que calculan datos al vuelo y no los guardan en la base de datos:

```python
class Recipe(SQLModel, table=True):
    # ... campos de la tabla

    @property
    def total_cost(self) -> float:
        """Calcula el coste sumando precio * cantidad de cada ingrediente"""
        return sum(item.price * item.quantity for item in self.recipe_ingredients)

    @property
    def calories_per_serving(self) -> float:
        """Calorías totales divididas entre raciones"""
        return self.total_calories / self.servings if self.servings else 0
```

Si sube el precio de un ingrediente, el coste de todas las recetas se actualiza solo, porque se recalcula cada vez.

### Frontend

#### 1. Provider Pattern (Context API)

El estado de autenticación es global. Cualquier componente puede saber si el usuario está logueado sin recibir props por en medio:

```tsx
// En main.tsx: el "sándwich" de providers
<BrowserRouter>
  <AuthProvider>   {/* Necesita Router para useNavigate */}
    <App />        {/* Necesita Auth para PrivateRoute */}
  </AuthProvider>
</BrowserRouter>
```

El orden importa: `AuthProvider` usa `useNavigate` del Router, así que tiene que ir dentro de `BrowserRouter`. Este fue uno de los primeros errores que tuve que resolver.

#### 2. API Client con Interceptores

Un único cliente de Axios que hace dos cosas:

- Mete el token JWT en cada petición (request interceptor).
- Te manda al login si recibe un 401 (response interceptor).

```typescript
// Request interceptor: añade el token automáticamente
client.interceptors.request.use((config) => {
    const token = localStorage.getItem('token');
    if (token) config.headers.Authorization = `Bearer ${token}`;
    return config;
});
```

Ningún componente tiene que preocuparse por gestionar tokens.

#### 3. Container/Presenter Pattern

Los componentes complejos los parto en dos capas:

- Un custom hook (`useIngredients`) con toda la lógica: llamadas a la API, estados de carga y errores.
- Un componente visual que solo recibe datos y pinta HTML.

Con esto una página de 300 líneas se quedó en unas 80 legibles.

## El módulo de comida en detalle

Fue el primero que terminé y el más complejo. Lleva:

### Sistema de Tier List para ingredientes

Cada ingrediente tiene una nota de calidad nutricional, de la F (basura, ultraprocesados) a la S (superior):

| Tier | Descripción | Ejemplo |
|------|-------------|---------|
| S | Superior | Salmón, huevos camperos |
| A | Excelente | Pollo, arroz integral |
| B | Bueno | Pasta, legumbres |
| C | Medio | Pan blanco |
| D | Pobre | Embutidos |
| E-F | Basura | Ultraprocesados |

### Relaciones Many-to-Many

Una receta tiene muchos ingredientes y un ingrediente sale en muchas recetas. Eso se resuelve con tablas intermedias:

```
Recipe ←→ RecipeIngredient ←→ Ingredient
            (quantity)
Recipe ←→ RecipeTag ←→ Tag
```

La tabla `RecipeIngredient` guarda la cantidad de cada ingrediente en la receta. Eso justifica que tenga modelo propio en vez de ser una simple tabla de unión.

### Cálculos automáticos

Cuando pides una receta, el backend calcula al vuelo:

- El coste total y el coste por ración, con el precio/kg de cada ingrediente.
- Los macronutrientes totales: proteínas, carbohidratos, grasas y calorías.
- Los macros por ración, dividiendo entre el número de raciones.

Todo sale de `@property`. Nada duplicado en la base de datos.

### Eager Loading (evitar el problema N+1)

El error de rendimiento clásico de los ORMs: tienes 100 recetas y, por cada una, lanzas una query para traer sus ingredientes. Eso son 201 queries en vez de 3.

La solución es `selectinload`, que le dice a SQLAlchemy que cargue las relaciones de una vez:

```python
def _get_query_with_relations(self):
    return select(Recipe).options(
        selectinload(Recipe.recipe_ingredients)
            .selectinload(RecipeIngredient.ingredient),
        selectinload(Recipe.recipe_tags)
            .selectinload(RecipeTag.tag)
    )
```

100 recetas con todos sus ingredientes y tags: 3 queries.

## Seguridad

### Autenticación JWT

El flujo es sencillo:

1. El usuario hace login con email y contraseña.
2. El backend comprueba la contraseña con bcrypt (hash con salt, irreversible).
3. Si todo cuadra, genera un JWT firmado con HS256.
4. El frontend guarda el token y lo manda en cada petición.
5. El backend valida la firma sin consultar la base de datos.

### Decisiones de seguridad

- Mensajes de error genéricos: siempre "Email o contraseña incorrectos", nunca "Email no encontrado". Así un atacante no puede averiguar qué emails están registrados (User Enumeration Attack).
- bcrypt con salt: cada contraseña lleva un salt aleatorio distinto. Aunque dos usuarios usen la misma contraseña, los hashes no se parecen.
- Variables de entorno: la `SECRET_KEY` no está en el código, vive en `.env`.

## Problemas que tuve y cómo los resolví

### La navegación que destruía la app

Empecé navegando con etiquetas HTML `<a href="/register">`. En una SPA como React eso recarga la página entera, te tira el estado y se siente lento. Lo cambié por `<Link to="/register">` de React Router.

### El sándwich de providers

Cuando monté el `AuthContext` me daba error porque `AuthProvider` intentaba usar `useNavigate`, que viene del Router, pero estaba colocado fuera del `BrowserRouter`. El orden correcto es Router envolviendo a AuthProvider, y AuthProvider envolviendo a App.

### El problema de `flush()` vs `commit()`

Al crear una receta necesitaba el ID para las filas de `RecipeIngredient`, pero después de `session.add()` el ID es `None`. Lo resolví con `session.flush()`: guarda en la base de datos para obtener el ID sin hacer commit, así que si algo falla después puedo hacer rollback.

### Los 401 silenciosos

Al principio, cuando caducaba el token, las peticiones devolvían un 401 y la interfaz se quedaba mirando. Añadí un interceptor de Axios que detecta cualquier 401, limpia el token viejo y te manda al login.

### El ESLint que gritaba por Context

Vite se quejaba con "Fast refresh only works when a file only exports components" porque en `AuthContext.tsx` exportaba el componente `AuthProvider` y el hook `useAuth`. La solución fue pragmática: `// eslint-disable-next-line react-refresh/only-export-components`.

## Lo que viene

El módulo de comida está terminado. Lo siguiente:

- Módulo de hábitos: CRUD, rachas (streaks) y estadísticas.
- Módulo de finanzas: control de gastos e ingresos.
- Módulo de gimnasio: rutinas, progresión y registros.
- Integración con IA: usar la API de Gemini para analizar la nutrición automáticamente y leer etiquetas desde una foto.
- Posible app móvil: con React Native, reutilizando tipos y lógica del frontend web.

## Lo que me llevo

Este proyecto me ha enseñado más que cualquier tutorial:

- Arquitectura de software de verdad: Repository Pattern, DTOs, Dependency Injection, Computed Properties. Patrones que usas en producción, no en ejercicios.
- A pensar en datos: diseñar relaciones Many-to-Many, evitar el N+1 y saber cuándo toca `flush()` y cuándo `commit()`.
- Frontend más profesional: Context API, interceptores HTTP, separación de responsabilidades y TypeScript estricto.
- Seguridad desde el primer día: bcrypt, JWTs, mensajes de error genéricos y variables de entorno.

He pasado de tener "código que funciona" a tener arquitectura de software, y se nota.

---

*Si quieres ver el código o tienes preguntas sobre la arquitectura, encuéntrame en [LinkedIn](https://linkedin.com/in/raul-casado) o [GitHub](https://github.com/RaulCasado).*
