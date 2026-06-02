# API - Plataforma de Cursos (FastAPI + MongoDB)

API RESTful desarrollada con FastAPI y MongoDB para gestionar una plataforma de cursos.
Permite administrar cursos, estudiantes e inscripciones con operaciones CRUD completas.

---

## Estructura del proyecto

```
proyecto_api/
├── .env.example              # Plantilla de configuración
├── requirements.txt          # Dependencias del proyecto
├── README.md                 # Documentación
└── app/
    ├── main.py               # Punto de entrada de la aplicación
    ├── database.py           # Conexión a MongoDB
    ├── core/
    │   └── config.py         # Configuración desde variables de entorno
    ├── models/
    │   └── pyobjectid.py     # Conversores ObjectId -> str
    ├── schemas/
    │   ├── curso.py          # Modelos Pydantic para cursos
    │   ├── estudiante.py     # Modelos Pydantic para estudiantes
    │   └── inscripcion.py    # Modelos Pydantic para inscripciones
    ├── routes/
    │   ├── cursos.py         # Endpoints de cursos
    │   ├── estudiantes.py    # Endpoints de estudiantes
    │   └── inscripciones.py  # Endpoints de inscripciones
    └── services/
        ├── curso_service.py       # Lógica de negocio de cursos
        ├── estudiante_service.py  # Lógica de negocio de estudiantes
        └── inscripcion_service.py # Lógica de negocio de inscripciones
tests/
├── test_cursos.py
├── test_estudiantes.py
└── test_inscripciones.py
```

## Base de datos (MongoDB)

### Colección `cursos`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `_id` | ObjectId | Identificador único |
| `titulo` | string | Nombre del curso |
| `categoria` | string | Categoría (Ej: Programación, Diseño) |
| `instructor` | string | Nombre del instructor |
| `duracion_horas` | int | Duración en horas |
| `activo` | bool | Si el curso está disponible |

### Colección `estudiantes`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `_id` | ObjectId | Identificador único |
| `nombre` | string | Nombre completo |
| `email` | string | Correo electrónico |
| `telefono` | string | Teléfono (opcional) |
| `fecha_registro` | datetime | Fecha de registro (automática) |

### Colección `inscripciones`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `_id` | ObjectId | Identificador único |
| `estudiante_id` | string | ID del estudiante |
| `curso_id` | string | ID del curso |
| `fecha_inscripcion` | datetime | Fecha de inscripción (automática) |

---

## Requisitos previos

- Python 3.10+
- MongoDB instalado y ejecutándose (local o Atlas)

---

## Instrucciones de ejecución

1. **Clonar el repositorio:**
   ```bash
   git clone <url-del-repositorio>
   cd proyecto_api
   ```

2. **Crear y activar el entorno virtual:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # Linux/Mac
   # venv\Scripts\activate   # Windows
   ```

3. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configurar variables de entorno:**
   ```bash
   cp .env.example .env
   ```
   Editar `.env` si es necesario:
   ```
   MONGO_URI=mongodb://localhost:27017
   MONGO_DB_NAME=plataforma_cursos
   ```

5. **Ejecutar la aplicación:**
   ```bash
   uvicorn app.main:app --reload
   ```

6. **Acceder a la documentación interactiva:**
   - Swagger UI: http://localhost:8000/docs
   - Redoc: http://localhost:8000/redoc

---

## Endpoints disponibles

### Cursos

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/cursos/` | Crear un nuevo curso |
| GET | `/cursos/` | Listar todos los cursos |
| GET | `/cursos/buscar` | Buscar cursos por filtros |
| GET | `/cursos/{id}` | Obtener un curso por ID |
| PUT | `/cursos/{id}` | Actualizar un curso |
| DELETE | `/cursos/{id}` | Eliminar un curso |

**POST /cursos/** — Crear curso
```json
// Request
{
  "titulo": "Introducción a Python",
  "categoria": "Programación",
  "instructor": "Carlos Martínez",
  "duracion_horas": 30,
  "activo": true
}

// Response (201 Created)
{
  "id": "665abc123...",
  "titulo": "Introducción a Python",
  "categoria": "Programación",
  "instructor": "Carlos Martínez",
  "duracion_horas": 30,
  "activo": true
}
```

**GET /cursos/buscar?categoria=Programación&solo_activos=true** — Buscar con filtros

### Estudiantes

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/estudiantes/` | Crear un nuevo estudiante |
| GET | `/estudiantes/` | Listar todos los estudiantes |
| GET | `/estudiantes/{id}` | Obtener un estudiante por ID |
| PUT | `/estudiantes/{id}` | Actualizar un estudiante |
| DELETE | `/estudiantes/{id}` | Eliminar un estudiante |

**POST /estudiantes/** — Crear estudiante
```json
// Request
{
  "nombre": "María García",
  "email": "maria@email.com",
  "telefono": "+54 11 5555-1234"
}

// Response (201 Created)
{
  "id": "665def456...",
  "nombre": "María García",
  "email": "maria@email.com",
  "telefono": "+54 11 5555-1234",
  "fecha_registro": "2026-06-02T12:00:00"
}
```

### Inscripciones

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/inscripciones/` | Inscribir estudiante en un curso |
| GET | `/inscripciones/` | Listar todas las inscripciones |
| GET | `/inscripciones/{id}` | Obtener una inscripción por ID |
| DELETE | `/inscripciones/{id}` | Eliminar una inscripción |

**POST /inscripciones/** — Crear inscripción
```json
// Request
{
  "estudiante_id": "665def456...",
  "curso_id": "665abc123..."
}

// Response (201 Created)
{
  "id": "665ghi789...",
  "estudiante_id": "665def456...",
  "curso_id": "665abc123...",
  "fecha_inscripcion": "2026-06-02T12:00:00"
}
```
> Valida que el estudiante y el curso existan antes de inscribir.

---

## Arquitectura

El proyecto sigue una arquitectura en capas:

```
routes/  →  services/  →  database/
  |             |
  HTTP      Lógica de
  requests   negocio
```

- **routes/** — Define los endpoints y maneja la validación de parámetros
- **services/** — Contiene la lógica de negocio y operaciones con MongoDB
- **database/** — Conexión y referencias a las colecciones

---

## Tecnologías utilizadas

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| FastAPI | 0.136+ | Framework web asíncrono |
| Motor | 3.7+ | Driver asíncrono para MongoDB |
| Pydantic | 2.13+ | Validación de datos y configuración |
| Uvicorn | 0.48+ | Servidor ASGI |
| pytest | 9.0+ | Framework de testing |

---

## Ejecutar tests

```bash
source venv/bin/activate
pytest tests/ -v
```

Los tests usan `unittest.mock` con `AsyncMock` para simular MongoDB, por lo que no requieren una base de datos funcionando.
