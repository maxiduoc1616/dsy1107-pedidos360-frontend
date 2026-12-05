# Pedidos360 — Frontend (DSY1107)

SPA en Angular 21 que inicia sesión con **Microsoft Entra ID** (OAuth 2.0 / OpenID Connect,
flujo Authorization Code + PKCE con MSAL) y consume los microservicios de Pedidos360 a través
del **AWS API Gateway**, enviando el Access Token (JWT) en cada llamada.

El backend (microservicios, RabbitMQ, Kafka e infraestructura) está en el repositorio
`dsy1107-pedidos360-backend`.

```
Navegador (Angular + MSAL) ──login──► Entra ID (tenant)  ──► Access Token (JWT)
          │
          └── Authorization: Bearer <JWT> ──► API Gateway (JWT Authorizer) ──► pedidos-api / catalogo-api
```

## Vistas

| Ruta | Vista | Protección |
|---|---|---|
| `/login` | Inicio de sesión con Entra ID | pública |
| `/dashboard` | Resumen del usuario, rol y pedidos | `MsalGuard` |
| `/orders` | Listado, creación y cambio de estado de pedidos (según rol) | `MsalGuard` |
| `/catalog` | Catálogo de productos y stock; edición para `Admin` | `MsalGuard` |

El rol (`Admin`, `Operador` o `Cliente`) se lee del claim `roles` del token y define qué
acciones muestra cada vista. El backend vuelve a validar el rol en cada endpoint.

## Autenticación

- `src/app/msal-config.ts`: instancia MSAL, guard (redirect) e interceptor.
- `MsalInterceptor` agrega el token con el scope `api://<API>/Pedidos.Read` a toda llamada
  cuyo destino sea `apiBaseUrl` o `catalogoBaseUrl`.
- Los valores del tenant, el client ID de la SPA y el scope están en `src/environments/`.
  Son identificadores públicos: la SPA no usa client secret.

## Requisitos

- Node.js 22 o superior y npm.
- Backend corriendo en local (`pedidos-api` en 8080 y `catalogo-api` en 8081) o el
  Invoke URL del API Gateway.

## Ejecutar en local

```bash
npm install
npm start          # http://localhost:4200
```

`src/environments/environment.ts` apunta a `http://localhost:8080` y `http://localhost:8081`.
Para probar contra AWS, reemplace ambas URLs por el Invoke URL del API Gateway.

## Compilar y probar

```bash
npm run build      # producción: usa environment.prod.ts (URL del API Gateway)
npm test           # pruebas con Vitest
```

## Despliegue (Vercel)

`vercel.json` define el build, la carpeta de salida `dist/dsy1107-msal-angular/browser` y el
reenvío de rutas a `index.html`. Para publicar:

1. Completar `environment.prod.ts` con el Invoke URL del API Gateway y el dominio de Vercel.
2. Registrar el dominio como Redirect URI (*Single-page application*) en la App Registration
   del frontend en Entra ID.
3. Agregar el dominio a `CORS_ORIGINS` de los servicios y a la configuración CORS del
   API Gateway.
