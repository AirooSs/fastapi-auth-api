# FastAPI + JWT + MySQL

API REST sencilla construida con FastAPI que implementa autenticación mediante JWT y un CRUD de productos sobre una base de datos MySQL.

## Características

- Documentación interactiva automática con Swagger (`/docs`) y ReDoc (`/redoc`)
- Login con JWT usando `OAuth2PasswordRequestForm`
- Endpoints protegidos mediante `Depends(get_current_user)`
- CRUD completo de productos (crear, listar, obtener, actualizar, eliminar)
- Persistencia con SQLAlchemy sobre MySQL
- Hash de contraseñas con bcrypt (Passlib)

## Estructura del proyecto

```
FAST_API/
├── main.py        # Punto de entrada de la app y endpoints de productos
├── auth.py        # Endpoint de login
├── security.py     # Hash de contraseñas, creación y validación de tokens JWT
├── deps.py        # Dependencia para extraer el usuario autenticado del token
├── db.py          # Configuración de la conexión a MySQL y sesión de SQLAlchemy
├── models.py       # Modelo SQLAlchemy de Producto
└── README.md
```

## Requisitos previos

- Python 3.11 o superior
- MySQL en ejecución (en el código de ejemplo, en `localhost:3307`)
- Una base de datos creada, por ejemplo `fastapi_db`

## Instalación

1. Clona el repositorio y entra en la carpeta del proyecto:

```bash
git clone <url-del-repositorio>
cd FAST_API
```

2. Crea y activa un entorno virtual:

```bash
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate    # Linux / macOS
```

3. Instala las dependencias:

```bash
pip install fastapi uvicorn sqlalchemy pymysql python-jose passlib[bcrypt] python-multipart
```

## Configuración

La cadena de conexión a la base de datos se define en `db.py`:

```python
DATABASE_URL = "mysql+pymysql://root:ChuckNorris2025@localhost:3307/fastapi_db"
```

Ajusta usuario, contraseña, host, puerto y nombre de la base de datos según tu entorno. Se recomienda mover estos valores a variables de entorno o a un archivo `.env` en lugar de dejarlos en el código fuente.

Lo mismo aplica para `SECRET_KEY` en `security.py`, que debe sustituirse por un valor seguro y secreto antes de pasar a producción.

## Ejecución

```bash
uvicorn main:app --reload
```

La API quedará disponible en `http://127.0.0.1:8000` y la documentación interactiva en `http://127.0.0.1:8000/docs`.

## Autenticación

El usuario de prueba está definido en `auth.py`:

- **Usuario:** `admin`
- **Contraseña:** `ChuckNorris2026`

Para obtener un token, haz una petición `POST` a `/login` con estas credenciales en formato `form-data` (campos `username` y `password`). La respuesta incluye el `access_token` que debe enviarse en la cabecera `Authorization: Bearer <token>` para acceder a los endpoints protegidos.

## Endpoints

| Método | Ruta                     | Descripción                              | Requiere token |
|--------|--------------------------|-------------------------------------------|-----------------|
| POST   | `/login`                 | Login y obtención del token JWT           | No              |
| GET    | `/`                      | Comprobación de estado de la API          | No              |
| GET    | `/privado`               | Endpoint de ejemplo protegido             | Sí              |
| GET    | `/nombre`                | Devuelve el usuario autenticado           | Sí              |
| GET    | `/productos`             | Lista todos los productos                 | No              |
| GET    | `/productos/{id}`        | Obtiene un producto por su id             | No              |
| POST   | `/productos`             | Crea un nuevo producto                    | Sí              |
| PUT    | `/productos/{id}`        | Actualiza un producto existente           | Sí              |
| DELETE | `/productos/{id}`        | Elimina un producto                       | Sí              |

### Modelo de producto

```json
{
  "id": 1,
  "nombre": "Teclado mecánico",
  "precio": 49.99,
  "stock": 10
}
```

## Notas

- Este proyecto tiene fines educativos: el usuario está hardcodeado y las claves están en texto plano en el código. Antes de usarlo en producción conviene mover los secretos a variables de entorno y conectar el login a una tabla de usuarios real en la base de datos.
- Las tablas de SQLAlchemy no se crean automáticamente; si la base de datos está vacía, hay que generar la tabla `productos` (por ejemplo con `Base.metadata.create_all(engine)` o con una migración de Alembic).