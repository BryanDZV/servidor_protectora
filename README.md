# Backend - Protectora de Animales (BFF)

Servidor **Backend for Frontend (BFF)** para una aplicación de adopciones.
El frontend es Angular 21 ([repositorio](https://github.com/BryanDZV/Protectora) · [demo](https://protectora-orcin.vercel.app)).

Sigue el principio de **única fuente de verdad**:

- **RescueGroups.org** es la única fuente de los **animales** (y de sus fotos).
- **MongoDB** es la única fuente de los **usuarios** y los **formularios**.

El frontend nunca llama a RescueGroups directamente: pide a esta API, que se
encarga de llamar a RescueGroups, normalizar la respuesta y cruzarla con los
datos locales (favoritos, formularios, adopciones).

## Vista general

```mermaid
flowchart LR
    U["Usuario"] --> F["Frontend Angular 21"]
    F -->|"HTTP + cookie jwt"| B["API Express (este repo)"]
    B -->|"animales y fotos"| R[("RescueGroups.org")]
    B -->|"usuarios y formularios"| M[("MongoDB")]
```

**En una frase:** los animales vienen de fuera, lo que hacen los usuarios se guarda en MongoDB y la API junta las dos cosas.

> **¿Vuelves al proyecto después de un tiempo?** Mira este diagrama, luego [Recorrido de una petición](#recorrido-de-una-petición) y por último [Flujos principales](#flujos-principales).

## Tecnologías

- **Node.js** + **Express** para el servidor
- **MongoDB** + **Mongoose** para usuarios y formularios
- **RescueGroups.org API v2** como fuente de animales
- **JWT** para autenticación de usuarios
- **bcryptjs** para hashear contraseñas (JS puro, sin compilación nativa; ideal en serverless)
- **CORS** habilitado para conectar con el frontend
- **Swagger / OpenAPI** para documentar la API (`swagger-jsdoc` + `swagger-ui-express`)
- Preparado para desplegar en **Vercel** (Node 24.x)

## Qué puede hacer la API

### Animales (fuente: RescueGroups)
- Listar animales **paginados** con filtros (especie, género, edad, tamaño, nombre).
- Ver el detalle de un animal por su ID externo.
- Si llega un token válido, cada animal se enriquece con:
  - `isFavorite`: si está en los favoritos del usuario.
  - `localAdoptionStatus`: estado local derivado de Mongo (`Reservado` si tiene
    formulario, `Adoptado` si está en `pets`, `null` si no hay datos locales).

### Usuarios (fuente: MongoDB)
- Registro y login con email y contraseña.
- Guardar favoritos (`favPets`) y animales en proceso (`inProcessPets`) como IDs externos.
- Ver el perfil con sus solicitudes de adopción.

### Formularios de adopción (fuente: MongoDB)
- Crear un formulario (el usuario sale del token; el animal es un ID externo).
- Consultar, actualizar y eliminar formularios.

### Autenticación
- Al hacer **login o registro** se establece una **cookie `httpOnly`** (`jwt`) con el token.
- El token **no** viaja en el cuerpo ni se guarda en `localStorage` (evita robo por XSS).
- La API también acepta `Authorization: Bearer <token>` como fallback (Swagger/Postman).
- `isAuth` protege las rutas privadas; `isAuthOptional` permite personalizar rutas
  públicas (`GET /animales`) cuando hay sesión.
- `POST /user/logout` elimina la cookie.

## Documentación de la API (Swagger)

Con el servidor arrancado:

- **Swagger UI:** `http://localhost:5002/api-docs`
- **OpenAPI en JSON:** `http://localhost:5002/api-docs.json` (para Postman/Insomnia)

Los endpoints se documentan con comentarios `@openapi` encima de cada ruta y la
configuración (esquemas, seguridad JWT...) está en `docs/swagger.js`.

La autenticación principal es la **cookie `httpOnly`**. Además, la API acepta el
token en `Authorization: Bearer <token>` como **fallback**, pensado para Swagger UI,
Postman o apps móviles.

- **Angular**: se autentica con la cookie (necesita `withCredentials: true`).
- **Swagger/Postman**: pueden usar Bearer. Como el login ya **no** devuelve el token
  en el cuerpo (por seguridad), el token se obtiene del valor de la cookie `jwt`
  (visible en las cabeceras `Set-Cookie` de la respuesta). Pulsa **Authorize** y
  pégalo en el esquema `bearerAuth`.

## Endpoints principales

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/animales` | Opcional | Lista animales de RescueGroups (`?page=&limit=` + filtros) |
| GET | `/animales/:id` | Opcional | Detalle de un animal de RescueGroups |
| POST | `/user/register` | No | Registro (abre sesión con cookie) |
| POST | `/user/login` | No | Login (establece la cookie `jwt`) |
| POST | `/user/logout` | No | Cierra sesión (borra la cookie) |
| GET | `/user/:id` | Sí | Perfil propio (admin: cualquiera) |
| POST | `/user/checksession` | Sí | Devuelve el usuario de la sesión |
| POST | `/user/addfav` | Sí | Actualiza los favoritos del usuario |
| POST | `/user/addAdoption` | Sí | Actualiza los animales en proceso |
| GET | `/form` | Sí | Lista los formularios del usuario (admin: todos) |
| GET | `/form/:id` | Sí | Detalle de un formulario (solo dueño/admin) |
| POST | `/form` | Sí | Crea un formulario (usuario de la sesión) |
| PUT | `/form/:id` | Sí | Actualiza un formulario (solo dueño/admin) |
| DELETE | `/form/:id` | Sí | Elimina un formulario (solo dueño/admin) |
| GET | `/` | No | Comprueba que la API responde |

`GET /animales` devuelve un objeto paginado con cada animal ya normalizado:

```json
{
  "data": [
    {
      "id": "12345",
      "nombre": "Rex",
      "especie": "Perro",
      "genero": "Macho",
      "rangoEdad": "Joven",
      "size": "Mediano",
      "foto": "https://.../rex.jpg",
      "imagenes": ["https://.../rex.jpg"],
      "estadoAdopcion": "Disponible",
      "isFavorite": true,
      "localAdoptionStatus": null
    }
  ],
  "pagination": { "totalItems": 42, "currentPage": 1, "totalPages": 5, "limit": 10 }
}
```

## Recorrido de una petición

```mermaid
flowchart LR
    P["Petición"] --> C["CORS, JSON y cookies"]
    C --> RT["routes/"]
    RT --> A{"¿Ruta protegida?"}
    A -->|"obligatoria"| IA["isAuth"]
    A -->|"opcional"| IO["isAuthOptional"]
    A -->|"no"| CT["controllers/"]
    IA --> CT
    IO --> CT
    CT --> SV["services/"]
    SV --> D[("MongoDB / RescueGroups")]
    CT -.->|"error"| EH["errorHandler"]
```

## Flujos principales

### Login y sesión

```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Angular
    participant A as API
    participant M as MongoDB
    U->>F: email y contraseña
    F->>A: POST /user/login
    A->>M: busca el usuario por email
    A->>A: compara con bcrypt
    alt credenciales correctas
        A-->>F: 200 con el usuario y cookie jwt httpOnly
    else incorrectas
        A-->>F: 401
    end
    F->>A: POST /user/checksession (envía la cookie)
    A-->>F: usuario de la sesión
```

### Listar animales

```mermaid
sequenceDiagram
    participant F as Angular
    participant A as API
    participant R as RescueGroups
    participant M as MongoDB
    F->>A: GET /animales
    opt hay sesión válida
        A->>M: carga el usuario y sus favoritos
    end
    A->>R: pide la página de animales
    R-->>A: datos externos
    A->>M: formularios y adopciones de esos IDs
    A->>A: normaliza y añade isFavorite y localAdoptionStatus
    A-->>F: data + pagination
```

### Solicitar una adopción

```mermaid
sequenceDiagram
    participant F as Angular
    participant A as API
    participant M as MongoDB
    F->>A: POST /form (con cookie)
    A->>A: isAuth identifica al usuario
    alt falta animalExternalId
        A-->>F: 400
    else datos correctos
        A->>M: transacción: crea el formulario y actualiza el usuario
        A-->>F: formulario creado
    end
```

> ⚠️ `POST /form` usa una **transacción**, así que MongoDB tiene que ser un *replica set* (Atlas lo es). Con un MongoDB local suelto, fallará.

### Estado de un animal

El estado local no se guarda, se calcula en cada consulta:

```mermaid
flowchart TD
    I["ID del animal"] --> P{"¿Está en pets de algún usuario?"}
    P -->|"sí"| AD["Adoptado"]
    P -->|"no"| Q{"¿Tiene algún formulario?"}
    Q -->|"sí"| RE["Reservado"]
    Q -->|"no"| NU["null: se mantiene el estado de RescueGroups"]
```

## Modelo de datos

```mermaid
erDiagram
    USER ||--o{ ADOPTIONFORM : envia
    USER {
        string name
        string email
        string password
        string role
        array favPets
        array inProcessPets
        array pets
        array info
    }
    ADOPTIONFORM {
        objectId user
        string animalExternalId
        string telf
        string dni
        string city
        string tipoVivienda
    }
```

El diagrama de `ADOPTIONFORM` muestra solo los campos principales. Los animales no tienen colección: se referencian por su ID de RescueGroups.

## Cómo está organizado

```
├── config/         # Configuración centralizada (env.js, db.js)
├── models/         # Esquemas de Mongoose (User.js, AdoptionForm.js)
├── controllers/    # Entrada/salida HTTP (animals, users, forms)
├── routes/         # Rutas + documentación Swagger
├── services/       # Lógica de negocio
│   ├── rescueGroups.service.js  # Cliente de la API externa + normalización (DTO)
│   ├── animals.service.js       # Merge BFF (RescueGroups + Mongo)
│   ├── user.service.js
│   └── form.service.js
├── middleware/     # auth (isAuth), isAuthOptional, cors, notFound, errorHandler
├── docs/           # Configuración de Swagger/OpenAPI
├── jwt/            # Generación y verificación de tokens
├── validators/     # Validaciones de email y contraseña
├── utils/          # AppError, catchAsync, seed.utils
├── Data/           # Datos de ejemplo usados por el seed
├── app.js          # Configuración de Express (app reutilizable)
├── seed.js         # Script para poblar usuarios y formularios de prueba
└── script.js       # Punto de entrada (conecta a Mongo y levanta el servidor)
```

Los controllers son finos: solo traducen HTTP ↔ servicio. La lógica vive en los
services. Los errores se lanzan con `AppError` y los centraliza un único
middleware de errores.

## Cómo arrancarlo

Requisitos: **Node.js 24.x** (lo exige `package.json` → `engines`) y una base de
datos MongoDB (local o Atlas).

1. Clonar el repo
2. Crear el `.env` a partir del ejemplo:
   ```bash
   cp .env.example .env
   ```
   Contenido (ver `.env.example`):
   ```
   DB_URL=tu_url_de_mongodb
   JWT_KEY=una_clave_secreta
   PORT=5002
   NODE_ENV=development

   # CORS: origin del frontend (Angular). NO es la URL de la API.
   CORS_ORIGINS=http://localhost:4200,https://protectora-orcin.vercel.app

   # Cookie de sesión
   # En local (mismo sitio) vale "strict"; en producción cross-site usa "none" + HTTPS.
   COOKIE_SAMESITE=strict
   JWT_EXPIRES_IN=1d

   # Fuente de animales (RescueGroups API v2)
   RESCUEGROUPS_APIKEY=tu_api_key
   RESCUEGROUPS_API_URL=https://api.rescuegroups.org/http/v2.json
   ```
   > `DB_URL` y `JWT_KEY` son obligatorias. Las de RescueGroups son necesarias
   > para que funcionen los endpoints de animales.
3. Instalar dependencias:
   ```bash
   npm install
   ```
4. Poblar la base de datos con datos de prueba:
   ```bash
   npm run seed
   ```
5. Arrancar en desarrollo:
   ```bash
   npm run dev
   ```
   o en producción:
   ```bash
   npm start
   ```

La app se levanta por defecto en el puerto 5002, o en el que indique `PORT`.

## Sobre los datos de prueba

El seed crea **usuarios y formularios** (los animales no se guardan en Mongo, se
leen de RescueGroups):

- `npm run seed` - genera datos nuevos
- `npm run seed:reset` - limpia las colecciones y vuelve a generar
- `npm run seed:drop` - borra toda la base de datos

Los formularios de prueba apuntan a IDs externos ficticios.

## Despliegue en Vercel

El backend funciona como **función serverless**: `vercel.json` enruta todo a
`script.js` y, cuando `VERCEL=1`, no se ejecuta `app.listen` (lo gestiona Vercel).

Configura las variables en **Vercel → Settings → Environment Variables** (no subas el `.env`):

| Variable | Valor |
|---|---|
| `DB_URL` | cadena de MongoDB (Atlas) |
| `JWT_KEY` | secreto de firma de tokens |
| `NODE_ENV` | `production` (activar `secure` en la cookie) |
| `COOKIE_SAMESITE` | `none` (obligatorio si front y back están en dominios distintos) |
| `CORS_ORIGINS` | `https://<tu-front>.vercel.app` |
| `RESCUEGROUPS_APIKEY` | tu clave de RescueGroups |
| `RESCUEGROUPS_API_URL` | `https://api.rescuegroups.org/http/v2.json` |

Notas:
- En Vercel **no** hace falta `PORT`.
- El frontend y el backend suelen estar en dominios distintos (`*.vercel.app`), así
  que la cookie de sesión necesita **`SameSite=None` + `Secure`**: por eso hay que
  poner `COOKIE_SAMESITE=none` **y** `NODE_ENV=production`.
- Tras cambiar variables de entorno, **redespliega**: los cambios no se aplican a un
  deploy ya existente.
- Node **24.x** viene fijado por `engines` en `package.json`.

## Notas

- Las contraseñas se hashean con **bcryptjs** (compatible con hashes `bcrypt`).
- **Animales no viven en Mongo:** se consultan a RescueGroups en cada petición.
  La API key queda solo en el servidor (el frontend nunca la ve).
- `favPets`, `inProcessPets` y `pets` del usuario son **IDs externos** (String), no ObjectIds.
- `AdoptionForm.animalExternalId` es el ID del animal en RescueGroups; tiene índice.
- El **estado local** del animal no se guarda: se **deriva** de los formularios
  (Reservado) y de los `pets` de los usuarios (Adoptado).
- `POST /form` toma el usuario de la **sesión** (cookie), no del cuerpo.
- Los formularios son **privados**: `GET/PUT/DELETE /form/:id` exigen ser el dueño
  (o admin) y devuelven `403` si no lo eres; `GET /form` solo devuelve los tuyos.
- El perfil (`GET /user/:id`) también es privado: solo el propio usuario o un admin
  (evita el IDOR de usuarios).
- **Sesión por cookie `httpOnly`** (`jwt`): el JWT no viaja en el cuerpo ni en
  `localStorage`. Como **fallback** también se acepta `Authorization: Bearer <token>`.
  `app.js` usa `cookie-parser` y CORS con `credentials: true`.
- ⚠️ **Producción cross-site:** si el frontend y el backend están en dominios
  distintos (p. ej. dos subdominios de `vercel.app`), hay que usar
  `COOKIE_SAMESITE=none` **con HTTPS** (`secure`), o el navegador no enviará la cookie.
- Al borrar un formulario se limpian las referencias en `User.info` e `inProcessPets`.
- Los errores se lanzan con `AppError(message, statusCode)` y los traduce
  `middleware/errorHandler.js` (incluye errores de Mongoose). Las rutas no
  encontradas pasan por `middleware/notFound.js`.
- `app.js` configura Express y exporta la app; `script.js` conecta a Mongo y
  levanta el servidor (los tests pueden importar `app.js` sin arrancarlo).
- La configuración está centralizada en `config/`; ningún otro módulo lee `process.env`.

## Pendiente

- [ ] Pruebas automatizadas de autenticación, permisos y formularios.
