# Despliegue de la demo pública

Publica el **modo demostración** (`demo.md`) en una dirección de internet para que quien revise el proyecto lo
recorra sin instalar nada. **No es una instalación para operar**: para eso están `real-mode.md` y `database.md`.

El destino elegido es [Render](https://render.com), plan gratuito, con la imagen del `Dockerfile` del
repositorio. Lo describe `render.yaml` (un «Blueprint»), en la raíz.

## Qué cambia respecto de la demo en una PC

| | En una PC | Desplegada |
|---|---|---|
| Dirección | `http://localhost:8000` | la que asigna Render (`https://<nombre>.onrender.com`), pasada con `--public-base-url` |
| Token de acceso | se genera y queda en `data/demo/demo.json` | lo genera Render una vez (`FIRMADOC_DEMO_ADMIN_TOKEN`) y no cambia entre reinicios |
| Datos | quedan en `data/demo/` | **se pierden en cada reinicio**: el plan gratuito no tiene disco persistente, y la demo vuelve al seed |
| Tamaño máximo de PDF | 20 MB | 5 MB |

`--public-base-url` hace falta porque de esa dirección salen los enlaces de firma, el origen desde el que se puede
embeber el widget (`frame-ancestors`) y la dirección del servicio de firma remota simulado. Debe ser solo el origen
(`https://host`), sin ruta. `FIRMADOC_DEMO_ADMIN_TOKEN` (32 caracteres o más) fija el token de acceso desde el
entorno; no se escribe en disco. Sin esa variable, cada reinicio generaría un token distinto.

## Pasos

1. Publicar la rama `final-project-AFC` en GitHub (con `render.yaml`).
2. En Render: **New → Blueprint**, elegir el repositorio y la rama `final-project-AFC`. Render lee `render.yaml`,
   construye la imagen y arranca el servicio `firmadoc-demo`.
3. Cuando el servicio esté «Live», copiar su dirección y, en **Environment**, el valor de
   `FIRMADOC_DEMO_ADMIN_TOKEN`: es el token para entrar al panel (`<dirección>/panel`).
4. Comprobar: `<dirección>/health` responde `{"status":"ok"}`; en el panel, «Firmar documento» → cargar un PDF →
   «Firma propia» → «Firmar».

Cada push a la rama vuelve a desplegar (`autoDeployTrigger: commit`).

## Qué se puede probar y qué no

- **Firma propia** y **Firma remota** (servicio simulado, OTP `123456`, PIN `1234`): funcionan tal cual.
- **Firma con token**: necesita Firmadoc Agent en la PC de quien firma, con un certificado en el que el servidor
  confíe. El certificado de prueba de la demo se genera **dentro** del servidor desplegado y no se distribuye, así
  que este método no se recorre contra la demo pública: el widget muestra «No detectamos Firmadoc Agent» y deja
  elegir otro. Para verlo funcionar, la demo en una PC (`demo.md`, «Firma con token de prueba»).

## Límites que conviene saber

- **Se duerme** tras 15 minutos sin tráfico; el primer pedido después tarda alrededor de un minuto.
- **Es pública.** Cualquiera con el token de acceso entra al panel, y la API de integradores acepta la API key de
  demostración, que está escrita en el repositorio. Solo hay datos de prueba y se borran en cada reinicio; no
  cargar documentos reales.
- El token de acceso aparece en el registro de arranque del servicio (visible solo para la cuenta de Render).
- La base es SQLite dentro del contenedor. Una demo con datos que perduren necesitaría PostgreSQL
  (`--database-url`) y otro plan.
- 512 MB de memoria y 0,1 CPU: alcanza para recorrer los flujos, no para medir rendimiento.

## Estado

`render.yaml` y los cambios de la demo están probados en una PC (la demo arranca con una dirección pública que no
es `localhost`, sirve el panel y acepta solo el token fijado). **La construcción en Render y el servicio en línea
no están verificados hasta ejecutar los pasos de arriba** (FIRDOC-42).
