# Despliegue en AWS Amplify

La aplicación usa TanStack Start con renderizado en servidor y el preset
`aws_amplify` de Nitro. El archivo [amplify.yml](../amplify.yml) construye la
aplicación con `npm run build:ssr` y publica `.amplify-hosting`; no cambies el
build a la variante SPA (`npm run build`), porque omite el servidor.

## Preparar el despliegue

1. En AWS Amplify Hosting, conecta el repositorio y selecciona la rama a
   desplegar. Amplify usará `amplify.yml` desde la raíz del proyecto.
2. En la configuración de variables de entorno de Amplify, agrega las variables
   de Supabase indicadas abajo antes del primer build.
3. Confirma el despliegue. Nitro produce la salida SSR compatible con Amplify y
   Amplify administra el enrutamiento entre contenido estático y funciones SSR.

Node.js 24 está configurado tanto en `nitro.config.ts` como en el build de
Amplify.

## Variables de entorno

Configura en Amplify estas variables con los valores del proyecto Supabase:

| Variable | Uso |
| --- | --- |
| `VITE_SUPABASE_URL` | URL del proyecto, usada por el cliente web durante el build |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Clave publicable, usada por el cliente web durante el build |
| `SUPABASE_URL` | URL del proyecto, usada por el runtime SSR |
| `SUPABASE_PUBLISHABLE_KEY` | Clave publicable, usada por el runtime SSR |

Las variables `VITE_*` quedan visibles en el navegador: solo deben contener la
URL y la clave publicable. Nunca uses una contraseña de PostgreSQL, una clave
`service_role` ni otra credencial secreta como variable `VITE_*`. La clave
`SUPABASE_SERVICE_ROLE_KEY` no es necesaria para el código actual; si en el
futuro se usa desde una función de servidor, guárdala solo como variable de
runtime en Amplify.

## Base de datos

La base de datos sigue alojada en Supabase (PostgreSQL); pgAdmin es un cliente
para administrarla, no una base de datos que se despliegue en Amplify. Si deseas
usar pgAdmin, crea una conexión con los datos de conexión de PostgreSQL que
Supabase muestra en su panel. No guardes la contraseña de la base de datos en
el repositorio ni en las variables del frontend de Amplify.

El build de Amplify no crea ni migra la base de datos. Aplica las migraciones
SQL de `drizzle/migrations` en Supabase antes de publicar y revisa las políticas
de acceso. `LOVABLE_DB_MIGRATION_URL` es para ejecutar migraciones desde un
entorno de confianza; no la configures en el frontend.

## Validación local

```sh
npm ci
npm run build:ssr
```

La salida local para Amplify es `.amplify-hosting/`.
