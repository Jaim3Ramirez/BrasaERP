# Despliegue estático en S3, CloudFront o Amplify

El frontend es una SPA de React/Vite con rutas del lado del cliente. El build
produce archivos estáticos en `dist/`, que pueden servirse desde S3/CloudFront o
AWS Amplify Hosting.

## Generar y subir el sitio

1. Define las variables públicas de Supabase descritas abajo.
2. Ejecuta `npm ci` y `npm run build`.
3. Sube el contenido de `dist/` a un bucket S3 configurado para hosting estático.
4. Configura CloudFront o el hosting para que las rutas desconocidas respondan
   con `/index.html` y código HTTP 200; esto permite que TanStack Router resuelva
   rutas como `/caja` en el navegador.

Para Amplify, conecta el repositorio y usa [amplify.yml](../amplify.yml). El
build publica `dist/` y aplica una regla de fallback para las rutas de la SPA.

## Variables de entorno

Las variables se incorporan al bundle del navegador durante el build:

| Variable | Uso |
| --- | --- |
| `VITE_SUPABASE_URL` | URL del proyecto; incluida en el cliente web |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Clave publicable; incluida en el cliente web |

Las variables `VITE_*` se incorporan durante el build y son visibles en el
navegador. Solo deben contener valores públicos, nunca claves secretas.
No incluyas claves secretas en el frontend. La SPA no ejecuta código de servidor.

## Base de datos

El despliegue web no crea ni migra la base de datos de Supabase. Aplica las
migraciones SQL del directorio `drizzle/migrations` a tu proyecto Supabase
(por ejemplo, desde el SQL Editor) y revisa las políticas de acceso antes de
publicar.

## Validación local

```sh
npm ci
npm run build
```

El directorio listo para publicar es `dist/`. Para probarlo localmente, ejecuta
`npm run preview`.
