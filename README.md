# GranReserva · Servicios web (API REST)

**Evidencia:** GA7-220501096-AA5-EV03 · Diseño y desarrollo de servicios web – proyecto
**Programa:** Análisis y Desarrollo de Software · Ficha 3336047
**Aprendiz:** Juan David Sandoval Rodríguez

API REST de GranReserva, la plataforma para reservar salones de eventos. Tiene tres grupos de servicios: usuarios (registro y sesión), salones y reservas. Está hecha con Node.js, Express y MongoDB (Mongoose), y protege las rutas con tokens JWT.

La documentación completa de cada servicio está en `docs/GA7-220501096-AA5-EV03_Documentacion_Servicios.pdf`.

## Cómo ponerla a andar

Necesitas Node.js 18 o superior y un clúster gratuito de MongoDB Atlas.

```bash
npm install
cp .env.example .env      # en PowerShell: copy .env.example .env
```

Abre `.env` y completa tus valores (cadena de conexión de Atlas, clave JWT, etc.). Luego:

```bash
npm run dev     # se reinicia solo al guardar
# o
npm start
```

Si todo va bien verás `MongoDB conectado exitosamente` y `Servidor escuchando en http://localhost:4000`. Prueba rápida: `GET http://localhost:4000/api/salud`.

> El archivo `.env` tiene credenciales y no se sube al repositorio (está en `.gitignore`).

## Servicios

| ID | Método | Ruta | Acceso |
|---|---|---|---|
| SV-01 | POST | `/api/auth/registro` | Público |
| SV-02 | POST | `/api/auth/login` | Público |
| SV-03 | POST | `/api/auth/recuperar` | Público |
| SV-04 | GET | `/api/salones` | Público |
| SV-05 | GET | `/api/salones/:id` | Público |
| SV-06 | GET | `/api/salones/mis-salones` | Anfitrión |
| SV-07 | POST | `/api/salones` | Anfitrión |
| SV-08 | PUT | `/api/salones/:id` | Anfitrión dueño |
| SV-09 | DELETE | `/api/salones/:id` | Anfitrión dueño |
| SV-10 | POST | `/api/reservas` | Cliente |
| SV-11 | GET | `/api/reservas/cliente` | Cliente |
| SV-12 | GET | `/api/reservas/anfitrion` | Anfitrión |
| SV-13 | PATCH | `/api/reservas/:id/estado` | Anfitrión dueño |
| SV-14 | POST | `/api/reservas/:id/mensajes` | Cliente o anfitrión de la reserva |
| SV-15 | GET | `/api/salud` | Público |

Las rutas protegidas piden el encabezado `Authorization: Bearer <token>`. El token se obtiene en `SV-02`.
Todas las respuestas tienen la forma `{ "ok": true|false, "mensaje": "...", ... }`.

## Validaciones

Los datos que llegan se revisan en el servidor (`src/utils/validaciones.js`), no solo en el navegador: formato de correo, contraseña segura, rol permitido, capacidad y precio válidos, máximo 5 fotos por salón, fecha futura, invitados dentro de la capacidad, mensajes de máximo 500 caracteres e identificadores con formato correcto.

Para verificarlas sin necesidad de base de datos:

```bash
npm test
```

## Estructura

```
server.js                      Punto de entrada
src/
  app.js                       Express: CORS, JSON, rutas y errores
  config/database.js           Conexión a MongoDB
  models/                      Usuario, Salon, Reserva (Mongoose)
  controllers/                 authController, salonController, reservaController
  routes/                      authRoutes, salonRoutes, reservaRoutes
  middlewares/                 autenticacion (JWT y roles), manejoErrores
  utils/validaciones.js        Validaciones de los datos de entrada
test/validaciones.test.js      Pruebas de las validaciones
docs/                          Documentación de los servicios (PDF)
```

## Estándar de codificación

Nombres de variables y funciones en camelCase (en español, como el dominio del proyecto), modelos en PascalCase, un archivo por responsabilidad y comentarios que explican el porqué de cada función.
