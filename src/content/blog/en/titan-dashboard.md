---
title: 'Titan Dashboard: Building My Own "Life OS" with FastAPI and React'
description: 'Why I decided to build a personal dashboard from scratch to unify nutrition, habits, and finances. Tech stack, architecture patterns, design decisions, and the lessons learned along the way.'
pubDate: '2026-02-08'
heroImage: '../../../assets/blog/react.png'
heroImageAlt: 'Titan Dashboard - Life OS'
tags: ['python', 'web_development']
lang: 'en'
---

## The Idea

I've wanted to put several parts of my life in one place for a while: nutrition (recipes, ingredients, costs), habits, finances, the gym, and even notes on stoic philosophy. There are apps for each of those things, but none of them brings everything together or lets me tweak it the way I want.

So I'm building it myself. Titan Dashboard is my personal "Life OS": a full-stack panel where I can manage everything from one interface. So far I have the food module (recipes, ingredients, tags, nutritional and cost calculations) and the authentication system. Habits, finances, and the gym are still on the roadmap.

Here I want to explain why I picked each technology, which architecture patterns I used, the problems I ran into, and what I've learned from it.

## The Tech Stack

### Backend: Python + FastAPI

Why Python? For me it's the most versatile language around: backend, scripting, automation, data science, AI. It's always an option. I already had some experience with Flask from older projects, so the jump to FastAPI was the next step.

And why FastAPI over Flask? Flask was my starting point, but FastAPI gives me a few things I used to set up by hand:

- Automatic validation with Pydantic. In Flask I validated data manually or reached for external libraries; here you define a schema and validation comes with it.
- Automatic docs. Swagger UI and ReDoc generate themselves. In Flask you need flask-swagger or something similar.
- Native async. FastAPI supports `async/await` out of the box, which is handy for heavy I/O.
- Python type hints. FastAPI uses them to validate, serialize, and document. You write modern Python and the framework does the rest.

### Backend Framework Comparison

Before choosing, I looked at the main alternatives. This was my conclusion:

| Framework | Language | Philosophy | Best for |
|-----------|----------|-----------|----------|
| **Express** | Node.js | Minimalist, total freedom | Quick APIs, microservices. Comfortable if you come from JS |
| **Flask** | Python | Micro-framework, you decide everything | Prototypes, small APIs. My starting point |
| **FastAPI** | Python | Modern, type-safe, auto-validation | APIs with great DX, growing projects. **My choice** |
| **Django** | Python | "Batteries included" (ORM, admin, auth) | Large projects with admin panel. Overkill for my case |
| **Laravel** | PHP | Full MVC, Eloquent ORM | Traditional monolithic apps. I know it from work |

Why not Express? I considered it because I already know JavaScript, but FastAPI gives me data validation, docs, and type safety out of the box. With Express I'd have to build all that myself.

Why not Django? It felt too opinionated for a personal project. Django comes with its ORM, its template system, and its admin panel, and I wanted control over every piece so I could build it module by module.

### Frontend: React + TypeScript + Tailwind

Why React? Honestly, it's the only frontend framework I actually like. Beyond personal taste, there's a practical reason: if I ever want a mobile app, React Native lets me reuse a good chunk of the logic, types, and patterns I already have.

### Frontend Framework Comparison

| Framework | Philosophy | Why I didn't choose it |
|-----------|-----------|----------------------|
| **Angular** | Complete framework, opinionated | Too heavy for a personal project. Too much boilerplate |
| **Vue** | Progressive, easy to learn | Good framework, but doesn't offer me the mobile ecosystem of React Native |
| **Astro** | Content-first, islands of interactivity | Perfect for blogs (in fact I use it for this blog), but not for SPAs with lots of state |
| **Svelte** | Compiled, no virtual DOM | Interesting, but smaller ecosystem and no React Native equivalent |

TypeScript because I can't picture working on a project this size without types. It catches mistakes before they reach the browser.

Tailwind CSS because it lets me prototype fast without leaving JSX. No separate CSS files and no inventing class names.

### Database: SQLite

For a personal project, SQLite is perfect: one file, zero configuration, and no service running in the background. If it ever grows, moving to PostgreSQL is trivial because I use SQLModel, which is SQLAlchemy underneath.

### Additional Tools

- SQLModel: an ORM that mixes SQLAlchemy with Pydantic. You define your models once and they work for the database and for validation.
- uv: a Python dependency manager. Fast and modern, it replaces pip + virtualenv.
- Vite: the frontend bundler, with instant hot reload.
- Axios: an HTTP client with interceptors to inject the JWT token automatically.
- React Router: SPA navigation without page reloads.

## Project Architecture

```
Dashboard/
├── backend/
│   └── app/
│       ├── main.py              # FastAPI entry point
│       ├── database.py          # SQLite configuration
│       ├── dependencies.py      # Auth middleware (JWT)
│       ├── models/              # SQLModel models (tables)
│       ├── schemas/             # Pydantic validators (DTOs)
│       ├── routes/              # Endpoints per module
│       ├── repositories/        # Repository Pattern
│       └── utils/               # Security (bcrypt, JWT)
│
└── frontend/
    └── src/
        ├── main.tsx             # React entry point
        ├── App.tsx              # Routes
        ├── context/             # Global state (Auth)
        ├── api/                 # HTTP client + endpoints
        ├── types/               # TypeScript interfaces
        ├── components/          # Layout, Sidebar
        └── pages/               # Views (Dashboard, Recipes...)
```

## Architecture Patterns

### Backend

#### 1. Repository Pattern

Each model has its own repository, and everything that touches the database lives there. Endpoints never call `session.add()` or write SQL directly.

```python
# In the endpoint (clean)
@router.post("/")
def create_recipe(data: RecipeCreate, session: Session = Depends(get_session)):
    repo = RecipeRepository(session)
    return repo.create(data, user_id=current_user.id)

# In the repository (all DB logic)
class RecipeRepository:
    def create(self, data: RecipeCreate, user_id: int) -> Recipe:
        recipe = Recipe(**data.model_dump(exclude={'ingredients', 'tag_ids'}))
        self.session.add(recipe)
        self.session.flush()  # Get ID before commit
        # ... create intermediate relations
        self.session.commit()
        return recipe
```

If I swap SQLite for PostgreSQL tomorrow, I only touch the repositories. The routes stay the same.

#### 2. Dependency Injection

FastAPI injects the database session and the authenticated user into every endpoint:

```python
@router.get("/recipes")
def get_recipes(
    session: Session = Depends(get_session),          # FastAPI injects the DB
    current_user: User = Depends(get_current_user)     # FastAPI injects the user
):
    # No manual session creation or token validation
```

#### 3. DTO Pattern (Schemas)

Pydantic schemas control exactly what goes into and comes out of the API:

```python
# What the user sends (no ID, no timestamps)
class RecipeCreate(BaseModel):
    name: str
    instructions: str
    ingredients: list[RecipeIngredientInput]
    tag_ids: list[int]

# What the API returns (with everything calculated)
class RecipeResponse(BaseModel):
    id: int
    name: str
    total_cost: float           # Automatically calculated
    calories_per_serving: float  # Automatically calculated
```

That stops a user from sending fields they shouldn't, like `id` or `created_at`, and stops the API from returning things it shouldn't, like hashed passwords.

#### 4. Computed Properties

The models have `@property` methods that calculate data on the fly without storing it in the database:

```python
class Recipe(SQLModel, table=True):
    # ... table fields

    @property
    def total_cost(self) -> float:
        """Calculates cost by summing price * quantity of each ingredient"""
        return sum(item.price * item.quantity for item in self.recipe_ingredients)

    @property
    def calories_per_serving(self) -> float:
        """Total calories divided by servings"""
        return self.total_calories / self.servings if self.servings else 0
```

If an ingredient's price goes up, the cost of every recipe updates on its own, because it's recalculated every time.

### Frontend

#### 1. Provider Pattern (Context API)

Authentication state is global. Any component can tell whether the user is logged in without passing props around:

```tsx
// In main.tsx: the provider "sandwich"
<BrowserRouter>
  <AuthProvider>   {/* Needs Router for useNavigate */}
    <App />        {/* Needs Auth for PrivateRoute */}
  </AuthProvider>
</BrowserRouter>
```

Order matters: `AuthProvider` uses `useNavigate` from the Router, so it has to sit inside `BrowserRouter`. That was one of the first errors I had to fix.

#### 2. API Client with Interceptors

One Axios client that does two things:

- It puts the JWT token in every request (request interceptor).
- It sends you to login on a 401 (response interceptor).

```typescript
// Request interceptor: adds the token automatically
client.interceptors.request.use((config) => {
    const token = localStorage.getItem('token');
    if (token) config.headers.Authorization = `Bearer ${token}`;
    return config;
});
```

No component worries about handling tokens.

#### 3. Container/Presenter Pattern

I split complex components into two layers:

- A custom hook (`useIngredients`) with all the logic: API calls, loading states, and errors.
- A visual component that only receives data and renders HTML.

That took a 300-line page down to about 80 readable lines.

## The Food Module in Detail

It was the first module I finished and the most complex one. It includes:

### Tier List System for Ingredients

Every ingredient gets a nutritional quality grade, from F (junk, ultra-processed) to S (superior):

| Tier | Description | Example |
|------|-------------|---------|
| S | Superior | Salmon, free-range eggs |
| A | Excellent | Chicken, brown rice |
| B | Good | Pasta, legumes |
| C | Average | White bread |
| D | Poor | Processed meats |
| E-F | Junk | Ultra-processed foods |

### Many-to-Many Relationships

A recipe has many ingredients, and an ingredient shows up in many recipes. That's handled with junction tables:

```
Recipe <-> RecipeIngredient <-> Ingredient
              (quantity)
Recipe <-> RecipeTag <-> Tag
```

`RecipeIngredient` stores the quantity of each ingredient in the recipe. That's why it has its own model instead of being a plain junction table.

### Automatic Calculations

When you request a recipe, the backend calculates:

- Total cost and cost per serving, using each ingredient's price per kg.
- Total macros: protein, carbs, fat, and calories.
- Macros per serving, divided by the number of servings.

It all comes from `@property`. Nothing is duplicated in the database.

### Eager Loading (Avoiding the N+1 Problem)

The classic ORM performance mistake: you have 100 recipes, and for each one you run a query to fetch its ingredients. That's 201 queries instead of 3.

The fix is `selectinload`, which tells SQLAlchemy to load the relationships in one go:

```python
def _get_query_with_relations(self):
    return select(Recipe).options(
        selectinload(Recipe.recipe_ingredients)
            .selectinload(RecipeIngredient.ingredient),
        selectinload(Recipe.recipe_tags)
            .selectinload(RecipeTag.tag)
    )
```

100 recipes with all their ingredients and tags: 3 queries.

## Security

### JWT Authentication

The flow is simple:

1. The user logs in with email and password.
2. The backend checks the password with bcrypt (salted hash, irreversible).
3. If it matches, it generates a JWT signed with HS256.
4. The frontend stores the token and sends it with every request.
5. The backend validates the signature without querying the database.

### Security Decisions

- Generic error messages: always "Incorrect email or password", never "Email not found". That way an attacker can't figure out which emails are registered (User Enumeration Attack).
- bcrypt with salt: every password gets a different random salt. Even if two users pick the same password, the hashes don't match.
- Environment variables: `SECRET_KEY` isn't in the code. It lives in `.env`.

## Problems I Had and How I Solved Them

### Navigation That Destroyed the App

I started navigating with plain HTML `<a href="/register">` tags. In an SPA like React that reloads the whole page, wipes the state, and feels slow. I switched to `<Link to="/register">` from React Router.

### The Provider Sandwich

When I set up `AuthContext`, I got an error because `AuthProvider` was trying to use `useNavigate`, which comes from the Router, but it was sitting outside `BrowserRouter`. The right order is Router wrapping AuthProvider, and AuthProvider wrapping App.

### The `flush()` vs `commit()` Problem

When I created a recipe, I needed the ID for the `RecipeIngredient` rows. But after `session.add()`, the ID is `None`. I fixed it with `session.flush()`: it writes to the database to get the ID without committing, so I can still roll back if something fails later.

### Silent 401s

At first, when the token expired, requests came back with a 401 and the UI just sat there. I added an Axios interceptor that catches any 401, clears the old token, and redirects to login.

### ESLint Screaming About Context

Vite complained with "Fast refresh only works when a file only exports components" because `AuthContext.tsx` exported both the `AuthProvider` component and the `useAuth` hook. The pragmatic fix: `// eslint-disable-next-line react-refresh/only-export-components`.

## What's Next

The food module is done. Next up:

- Habits module: habit CRUD, streaks, and statistics.
- Finance module: expense and income tracking.
- Gym module: routines, progression, and logs.
- AI integration: using the Gemini API to analyze nutrition automatically and read labels from photos.
- A possible mobile app: React Native, reusing types and logic from the web frontend.

## What I'm Taking Away

This project has taught me more than any tutorial:

- Real software architecture: Repository Pattern, DTOs, Dependency Injection, Computed Properties. Patterns you use in production, not in exercises.
- Thinking about data: designing many-to-many relationships, avoiding N+1, and knowing when to use `flush()` and when to use `commit()`.
- A more professional frontend: Context API, HTTP interceptors, separation of concerns, and strict TypeScript.
- Security from day one: bcrypt, JWTs, generic error messages, and environment variables.

I went from having "code that works" to having software architecture, and it shows.

---

*If you want to see the code or have questions about the architecture, find me on [LinkedIn](https://linkedin.com/in/raul-casado) or [GitHub](https://github.com/RaulCasado).*
