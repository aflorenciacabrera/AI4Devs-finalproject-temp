# Firmadoc

## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**
Andrea Florencia Cabrera

### **0.2. Nombre del proyecto:**
Firmadoc

### **0.3. Descripción breve del proyecto:**
Firmadoc es un **servicio de firma digital institucional**: un único componente, mantenido por el área de sistemas de un organismo público, que cualquier aplicación del organismo consume para firmar documentos PDF sin salir de su propia interfaz (mediante un widget embebible y una API). Elimina el flujo manual actual de "descargar el documento → firmarlo afuera con el token → volver a subirlo al sistema". Su modo principal es la **firma con el token criptográfico que los funcionarios ya tienen**, con certificado de una Autoridad Certificante licenciada (firma digital con presunción legal, Ley 25.506), mediante un agente local y **firma diferida**: el servidor prepara el PDF y calcula el hash, el token firma solo ese hash y el servidor incrusta la firma, de modo que el documento nunca viaja a la PC del usuario y la clave privada nunca toca el servidor. Además ofrece firma remota (ej. FirmAR/SIU) y un motor propio de firma electrónica para demostraciones, detrás de la misma interfaz.

### **0.4. URL del proyecto:**
_Sin URL pública: el despliegue público no se hizo (FIRDOC-42 sigue abierto)._ La evidencia de funcionamiento de la entrega final es:

- **Capturas del sistema en ejecución** (no del mockup): el recorrido de firma, el lote, la custodia y los integradores, en [1.3](#13-diseño-y-experiencia-de-usuario) (`docs/img/01` a `08`).
- **Ejecución en local con un solo comando** (`python -m firmadoc.demo`, ver [1.4](#14-instrucciones-de-instalación)) o en contenedores (`make image-run`), con las credenciales de prueba y la lista de flujos de [1.5](#15-credenciales-de-prueba-y-flujos-a-probar). No hace falta un token USB para probarlo.
- **Pruebas automáticas** de cada flujo, incluidas las de punta a punta en Chrome real ([2.6](#26-tests)).

### 0.5. URL o archivo comprimido del repositorio
https://github.com/aflorenciacabrera/AI4Devs-finalproject-temp (fork de `LIDR-academy-temp/AI4Devs-finalproject`). Ramas: `feature/entrega-1-AFC` (documentación), `feature/entrega-2-AFC` (código funcional) y `final-project-AFC` (entrega final: une las dos anteriores). El historial incluye los commits del repositorio de desarrollo, cada uno con su ticket `FIRDOC-N`.

---

## 1. Descripción general del producto

### **1.1. Objetivo:**

Que un organismo público tenga **un solo servicio de firma digital**, reutilizable por todos sus sistemas, en lugar de que cada aplicación implemente (o contrate) su propio firmador. Hoy, en muchos organismos, los funcionarios ya tienen un token con certificado de una AC licenciada, pero el sistema documental no tiene forma de invocar la firma: el usuario descarga el documento, lo firma por fuera y lo vuelve a subir. Esto es lento, propenso a errores y deja la validación de la firma (cadena de confianza, vigencia, revocación) librada a cada sistema.

Firmadoc resuelve esto con un **widget embebible** (diseñado para integrarse también en sistemas Angular, un framework frecuente en organismos públicos; la integración con una página Angular de prueba es un criterio de aceptación del Ticket 2) y un **backend con proveedores de firma intercambiables**: la firma con el token USB del usuario (a través de un agente local, porque un navegador o un servidor no pueden acceder al token), la delegación en servicios de firma remota y un motor propio de firma electrónica para pruebas y demostraciones.

**A quién aporta valor:**
- **Usuarios finales (funcionarios)**: firman sin salir del sistema que ya usan, con su token, ingresando el PIN una sola vez aun para un lote de documentos.
- **Equipos de desarrollo de los sistemas del organismo**: integran firma digital sin construir un firmador propio ni gestionar drivers, tokens ni validación de certificados.
- **Área de sistemas y auditoría**: concentran en un solo lugar la validación de las firmas, la política de confianza y la trazabilidad de quién firmó qué, cuándo y con qué certificado.

### **1.2. Características y funcionalidades principales:**

- **Firma digital con token mediante agente local (modo principal, `token`)**: una aplicación liviana instalada en la PC del usuario (Firmadoc Agent) accede al token por PKCS#11, muestra un diálogo de confirmación con el nombre del documento, pide el PIN localmente y firma únicamente los hashes que recibe. El PIN y la clave privada nunca salen del token ni de esa PC.
- **Firma diferida**: el servidor prepara el PDF (reserva el espacio de la firma, calcula el hash de los atributos firmados) y, cuando el token devuelve la firma, la incrusta. El PDF no viaja a la PC; la clave privada no toca el servidor.
- **Validación en el servidor**: antes y después de firmar se verifica la cadena de confianza hasta la AC Raíz, la vigencia, la revocación (CRL/OCSP), que el CUIL del certificado coincida con el del usuario y que el hash devuelto corresponda a un desafío vigente de esa sesión.
- **PAdES con sello de tiempo y revocación embebida (nivel B-LT)**: para que la firma siga siendo verificable a largo plazo (requiere un servicio de sellado de tiempo; ver 2.7).
- **Firmas múltiples sobre un mismo documento**: cada firma nueva se agrega como actualización incremental del PDF, sin invalidar las anteriores.
- **Widget de firma embebible**: se integra vía `<iframe>` (mecanismo principal, sin acoplarse al framework del sistema host) o vía Web Component, en cualquier sistema cliente.
- **Motor de firma propio (`local`)**: firma el PDF con certificados propios (autofirmados o de una CA de demostración) usando `pyHanko`. Produce firma electrónica (no firma digital con presunción legal) y permite demostrar y evaluar todos los flujos sin token físico.
- **Adaptador de servicio de firma remota (`firmar`, simulado)**: replica el contrato de integración de FirmAR/SIU (OAuth + envío de documento + callback con OTP/PIN en el servicio remoto), para usuarios que firman con certificado remoto y no con token USB.
- **Arquitectura de proveedores intercambiable**: agregar un nuevo proveedor de firma no requiere tocar el resto del sistema (patrón adapter/strategy).
- **Carga de PDF desde el navegador**: en general la firma **parte de cargar un PDF** en la sección «Firmar documento» del panel (uno o varios; con varios se firman en lote). El PDF queda guardado como versión original (v1) y se firma con el widget embebido en esa misma página.
- **Vinculación de documentos existentes (camino por sistema integrador)**: el sistema integrador envía el PDF (o referencia un documento que Firmadoc ya conoce, por su ID) y recibe una `signing_url` embebible; sigue existiendo junto a la carga desde el navegador.
- **Descarga y versionado del resultado**: al completar la firma, el documento firmado queda **siempre** disponible para descarga directa, con el nombre original del archivo (`download_url` / base64) **y, al mismo tiempo**, registrado como una **nueva versión** del documento original — sin sobrescribir la versión anterior, pero marcada como la vigente, para seguir operando sobre ese documento. No son dos caminos alternativos: ambas cosas ocurren en toda firma completada.
- **Estados del documento y fecha límite**: cada documento recorre `borrador → pendiente de firma (con fecha límite opcional) → firmado`, de modo que el sistema integrador puede mostrar y filtrar qué está pendiente de firma.
- **Listado de firmantes por documento**: quién firmó, cuándo y con qué certificado, consultable desde la API y el panel.
- **Notificación por webhook**: el sistema integrador recibe un aviso automático cuando el documento queda firmado.
- **Panel de administración y auditoría**: listado de documentos con su origen (individual o lote), versión y vencimiento; detalle de cada documento como **cadena de custodia** (línea de tiempo, versiones descargables y datos técnicos); gestión de anclas de confianza, del certificado propio y de **sistemas integradores y sus claves**.
- **Autenticación de sistemas integradores**: cada sistema que usa Firmadoc se registra y opera con su propia API key / credenciales OAuth2 client-credentials.
- **Firma en lote**: firmar varios documentos con una sola confirmación. Con el agente de token, el certificado se elige y valida una vez, todos los hashes se envían en una única llamada y el PIN se pide una sola vez; el resultado puede ser parcial («2 de 3 firmados»), con descarga de los firmados (ZIP) y reintento de los fallidos. La firma remota **no** se admite por lote en esta versión (según un relevamiento previo, el servicio limita la cantidad de documentos por operación; valor a verificar).
- **Verificación de firmas**: endpoint para validar la integridad y la cadena de confianza de un documento firmado (`POST /api/v1/documents/{id}/verify`).
- **Modo demostración**: `python -m firmadoc.demo` levanta todo listo para firmar sin token USB (ver 1.4).

**Ejemplo de integración desde un sistema host (ej. Angular):** no requiere instalar ningún paquete de Firmadoc — el sistema integrador solo consume la `signing_url` que devuelve la API.

```html
<!-- Opción 1: iframe (recomendada) -->
<iframe [src]="signingUrl | safe" title="Firma de documento (Firmadoc)" width="480" height="760"
  allow="local-network-access; local-network; loopback-network"
  sandbox="allow-scripts allow-same-origin allow-downloads allow-popups allow-popups-to-escape-sandbox"
  referrerpolicy="no-referrer"></iframe>
```
El atributo `allow` es **necesario**: delega al iframe el permiso de acceso a la red local para que el widget pueda hablar con el agente en `127.0.0.1` desde Chrome/Edge 142+ (sin él, el navegador bloquea la llamada aunque la política empresarial ya permita el origen). Los nombres de la política cambiaron entre versiones del navegador, por eso se listan varios. Si el sistema host sanea el HTML (algunos gestores de contenido eliminan `allow`), hay que verificarlo en el DOM ya renderizado. La guía completa para Angular está en `widget/README.md`.

**Opción 3: ventana emergente (alternativa implementada):** abrir la `signing_url` con `window.open` en un gesto del usuario. Firmadoc pasa a ser la página principal de esa ventana, así que el permiso de red local se le pide a su propio origen, sin delegarlo con `allow` ni depender de que el anfitrión conserve el atributo, y no queda un módulo dentro de un diálogo; el widget avisa al anfitrión por `window.opener` con los mismos mensajes. Cuesta abrirla en un clic (si no, el navegador la bloquea), salir momentáneamente de la aplicación y que la dirección de la firma quede visible en la barra del navegador (sin el token, que el widget borra antes de dibujar). Por eso el panel de Firmadoc usa el iframe en un diálogo, con el widget sin marco propio y con el tema del panel (`?theme=`); detalle y ejemplo Angular en `widget/README.md`. En cualquier caso el resultado confiable lo consulta el backend del integrador con su API key.
```html
<!-- Opción 2: Web Component in-page -->
<script src="https://firmadoc.example.org/widget.js"></script> <!-- una sola vez -->
<firmadoc-widget signing-url="https://firmadoc.example.org/sign/b3f1c2e0-...#t=eyJ..."></firmadoc-widget> <!-- usa la signing_url que devuelve la API; requiere CUSTOM_ELEMENTS_SCHEMA en el módulo Angular -->
```

### **1.3. Diseño y experiencia de usuario:**

La firma **parte, en general, de cargar un PDF** en la sección «Firmar documento» del panel y se completa con el widget embebido en esa misma página. Los sistemas integradores usan el mismo widget dentro de su propia interfaz, con la `signing_url` que devuelve la API. El diseño visual está en `design/mockup/` (canvas con las pantallas) y las capturas de abajo son del **producto real** con datos ficticios (se regeneran con `python docs/img/generar.py`).

Mockup de referencia (previo al código; flujo de firma individual y en lote, con la ventana del agente):

![Mockup: firma individual con token](docs/img/00-mockup-firma.png)
![Mockup: agente no detectado y firma en lote](docs/img/00-mockup-lote.png)

1. **Cargar el PDF.** Se arrastra o se elige uno o varios PDF; con varios se arma la lista (se puede quitar alguno) y se firman en lote con un solo PIN. El original queda como versión v1.

   ![Sección Firmar documento](docs/img/01-firmar-documento.png)

2. **Elegir el método de firma.** Tarjetas con su validez: **firma con token** (firma digital; el widget indica si Firmadoc Agent y el token están conectados), **firma remota** (redirige al servicio) y **firma propia** (demostración, inmediata, firma electrónica sin la presunción legal de la firma digital). Se ve el documento (nombre, páginas, tamaño, estado y vencimiento).

   ![Elección del método de firma](docs/img/02-widget-metodo.png)

3. **Validar el certificado antes del PIN.** Con el token se elige el certificado (los vencidos aparecen deshabilitados) y Firmadoc valida la cadena de confianza, la vigencia, la revocación y que el CUIL coincida con el del firmante; si algo falla lo informa **antes** de pedir el PIN. El agente muestra una ventana con el nombre del o los documentos y pide el PIN **una sola vez**, aunque sea un lote.

4. **Firmado.** El widget muestra el resultado, avisa al sistema integrador (`postMessage` y webhook) y el documento queda descargable y como nueva versión vigente, sin descargar ni subir nada a mano.

   ![Documento firmado](docs/img/03-widget-firmado.png)

5. **Firma en lote.** Lista de documentos, un solo certificado y un solo PIN; si algún documento falla el resultado es parcial, con descarga de los firmados y reintento de los fallidos.

   ![Lote: elección](docs/img/04-widget-lote.png) ![Lote: resultado](docs/img/05-widget-resultado-lote.png)

6. **Panel de administración.** Documentos con su origen (individual o lote), versión y vencimiento; detalle como cadena de custodia con línea de tiempo, versiones descargables y datos técnicos; y gestión de sistemas integradores.

   ![Documentos](docs/img/06-documentos.png)
   ![Detalle de custodia](docs/img/07-detalle-custodia.png)
   ![Integradores](docs/img/08-integradores.png)

### **1.4. Instrucciones de instalación:**

**Requisitos:** Python 3.11 o superior, Node 20 o superior (para compilar el widget) y Chrome/Edge (desde la versión 142 una página pública que llama a `127.0.0.1` pide permiso de acceso a la red local; en equipos administrados se evita con la política `LocalNetworkAccessAllowedForUrls`, ver `agent/README.md`). Docker solo si se quiere PostgreSQL. El agente local solo hace falta para firmar con token.

**La forma más rápida: modo demostración (sin token USB).**

```bash
python -m venv .venv && source .venv/bin/activate        # en Windows: .venv\Scripts\activate
pip install -e ".[dev]"
(cd widget && npm install && npm run build)               # compila el widget que se embebe en el panel
python -m firmadoc.demo                                   # prepara data/demo/ y arranca en http://localhost:8000
```

El comando crea una base y carpetas propias en `data/demo/` (no toca tu configuración), aplica las migraciones, carga el seed, muestra la URL del panel (`/admin`), el token de acceso y la API key de demostración. Los PDF quedan dentro de la base de la demo (tabla `stored_blob`), como en una instalación real. Ofrece los tres métodos de firma: «Firma propia», «Firma con token» (token de software o físico, con el agente) y «Firma remota» contra el servicio simulado del mismo servidor (OTP `123456`, PIN `1234`). Opciones: `--port`, `--reset`, `--prepare-only`, `--database-url` (la misma demo sobre PostgreSQL: `docker compose up -d postgres` y `--database-url postgresql+psycopg://firmadoc:firmadoc@localhost:5432/firmadoc`). Detalle en `docs/demo.md`.

**Instalación manual (desarrollo).**

```bash
cp .env.example .env                  # configuración; por defecto SQLite local y administración deshabilitada
alembic upgrade head                  # esquema, restricciones y triggers de inmutabilidad
python -m firmadoc.seed               # sistema integrador de demostración
uvicorn firmadoc.main:app             # http://localhost:8000
```

Para habilitar el panel hay que definir `FIRMADOC_ADMIN_TOKEN` (32 caracteres o más) y `FIRMADOC_SIGNING_SECRET` (secreto de los enlaces del widget); `FIRMADOC_PUBLIC_BASE_URL` debe coincidir con el origen con el que se abre el panel. El resto de las variables `FIRMADOC_*` figura en `.env.example`.

- **PostgreSQL con los PDF en la base:** `docker compose up -d postgres` y las variables de `docs/database.md` (incluye cómo conectarse con DBeaver y migrar a la base institucional).
- **Carpeta de confianza (`backend/trust/`):** certificados raíz y de AC en formato `.crt`, descargados de la fuente oficial de la AC; el panel («Confianza») muestra la huella SHA-256 de cada ancla para confirmarla por un canal independiente.
- **Modo real (token físico, sin demostración):** `docs/real-mode.md`.
- **Sello de tiempo (TSA), webhooks y firma remota simulada:** `docs/timestamping.md`, `docs/webhooks.md` y `docs/firmar.md`.
- **Agente local (solo para firmar con token):** se compila con PyInstaller (`agent/packaging/build.ps1`) y se instala en la PC del firmante con `agent/packaging/install.ps1`, también por política de dominio; requiere el middleware PKCS#11 del fabricante del token, de la misma arquitectura (32/64 bits) que el agente. En desarrollo se usa SoftHSM en lugar de un token físico. `firmadoc-agent diagnose` lista los certificados del token y verifica que la biblioteca cargue, sin pedir el PIN. Todo en `agent/README.md`.

**Con Docker, sin instalar Python ni Node:** `make image` construye la imagen del servidor (API, widget y panel; `Dockerfile` multietapa, usuario sin privilegios, sin configuración adentro) y `make image-run` levanta PostgreSQL y Firmadoc en modo demostración en contenedores (`docker compose --profile demo up -d`) y muestra el token de acceso; `make image-stop` los detiene. Detalle en `docs/ci.md`. **Demo pública:** `render.yaml` describe su despliegue en Render (plan gratuito, la misma imagen, modo demostración con `--public-base-url`); pasos y límites en `docs/deploy.md` (FIRDOC-42).

### **1.5. Credenciales de prueba y flujos a probar:**

**Credenciales (solo de demostración, nunca reales):**

| Qué | Valor |
|---|---|
| Panel de administración | `http://localhost:8000/admin` con el **token que imprime `python -m firmadoc.demo`** (se genera una vez y queda en `data/demo/demo.json`) |
| Integrador de prueba | sistema «Sistema de demostración», API key `firmadoc-demo-key` (cabecera `X-API-Key`) |
| Firmante de prueba | Juan Pérez, CUIL `20123456789` (el que usan las pruebas automáticas) |

**Cómo correr todo en limpio:** `python -m firmadoc.demo --reset` (borra y recrea `data/demo/`). Con PostgreSQL: `docker compose up -d postgres` y `python -m firmadoc.demo --database-url postgresql+psycopg://firmadoc:firmadoc@localhost:5432/firmadoc` (para vaciar esa base: `docker compose down -v`); sin la demo, `alembic upgrade head` y `python -m firmadoc.seed` con las variables de `docs/database.md`. Suite completa: `pytest` (las pruebas en navegador real necesitan Chrome y el widget compilado; con `FIRMADOC_E2E_BROWSER=msedge` corren en Edge; las de PostgreSQL, `FIRMADOC_TEST_PG_URL`).

**Flujos a probar** (a mano en el panel, y la prueba automática que cada uno tiene):

| Flujo | Cómo probarlo | Resultado esperado | Prueba automática |
|---|---|---|---|
| **Firma electrónica de demostración** | Panel → «Firmar documento» → cargar un PDF → «Firma propia» → «Firmar» | «Documento firmado correctamente»; aparece como v2 vigente en «Documentos»; la v1 original se conserva | `tests/e2e/test_panel_sign_e2e.py::test_cargar_y_firmar_con_el_widget_embebido` |
| **Firma individual con token de software** | Con la demo arriba, en otra terminal `firmadoc-agent run --software-token data/demo/token/firmante.pem --origin http://localhost:8000` (lo imprime la demo); en el panel cargar un PDF → «Firma con token» → certificado → PIN `1234` en la ventana del agente (`docs/demo.md`) | Firma digital PAdES verificable contra la AC de prueba; el PIN solo se ingresó en el agente | `tests/e2e/test_widget_e2e.py::test_firma_con_token_dentro_del_iframe` (token de software en memoria), `agent/tests/test_agent_software_token.py` y `agent/tests/test_agent_pkcs11.py` (SoftHSM real; ver `agent/README.md`) |
| **Firma con el token físico** | Middleware del fabricante instalado y `%APPDATA%\FirmadocAgent\config.json` con su DLL; `python -m firmadoc_agent --config ... diagnose` para comprobar que lista el certificado; `python -m firmadoc.demo` (opcional `--cuil <CUIL> --nombre "<Titular>"` para mostrar al titular como firmante del panel); en otra terminal `python -m firmadoc_agent --config ... run --origin http://localhost:8000`; en el panel «Firma con token» → PIN del token en la ventana del agente (`docs/demo.md`, «Firma con el token físico desde la demo») | Firma digital PAdES cuya cadena llega a la AC Raíz de la República Argentina (anclas en `backend/trust/`) | `tests/test_trust_repo.py` (anclas y cadena), `tests/test_demo.py` (firmante real); la firma con el PIN es manual (`agent/README.md`) |
| **Firma remota con el servicio simulado** | Panel → «Firmar documento» → cargar un PDF → «Firma remota» → «Firmar» → «Continuar en el servicio de firma» (se abre la página del simulado en una ventana emergente) → OTP `123456` y PIN `1234` → «Firmar» (`docs/demo.md`, «Firma remota con el servicio simulado») | La ventana del simulado se cierra sola y el widget pasa a «Documento firmado»; v2 firmada por la AC del simulado, verificable en «Documentos»; con «Rechazar» la solicitud queda fallida (`remote_rejected`) | `tests/test_demo.py::test_firma_remota_de_punta_a_punta_desde_el_panel_de_la_demo` y `tests/test_firmar.py` (página de autorización, bloqueo, rechazo) |
| **Firma en una ventana propia (sin iframe, para integradores)** | `widget/examples/host.html#signing_url=...&mode=popup` → «Abrir la firma en una ventana» | La página anfitriona recibe los mensajes; «Cerrar» cierra la ventana | `tests/e2e/test_widget_e2e.py::test_firma_local_en_ventana_emergente` |
| **Widget integrado al panel como una tarjeta** | Panel Angular (`/panel`) → «Firmar documento» → cargar un PDF, en modo claro y en modo oscuro | El widget aparece en una tarjeta al lado de la del documento (debajo en pantallas angostas), sin diálogo: sin barra «Firmadoc», sin borde ni fondo propios, con los colores y el acento del panel, y el alto ajustado a su contenido | `frontend/src/app/sections/widget-frame.spec.ts` y `sign.spec.ts` (tema y acento en la URL, tarjeta en la página), `widget/tests/bootstrap.test.ts` (`applyTheme`, `applyAccent`) |
| **Firma en lote con fallo parcial** | Cargar 3 PDF → «Firmar 3 documentos» (un solo PIN); si uno falla: «Descargar firmados» y «Reintentar» | «2 de 3 documentos firmados»; ZIP solo con los firmados; el reintento crea otro lote con el fallido | `tests/e2e/test_batch_e2e.py::test_exito_parcial_zip_y_reintento` |
| **Certificado rechazado antes del PIN** | Con un certificado revocado, vencido o de una AC no confiable → «Validar y continuar». El CUIL del certificado **no** se coteja con el del firmante salvo con `FIRMADOC_REQUIRE_CUIL_MATCH=true` (entonces un certificado de otra persona da `cuil_mismatch`) | Mensaje con el motivo y **sin** pedido de PIN | `tests/e2e/test_widget_e2e.py::test_certificado_revocado_se_rechaza_antes_del_pin` y `tests/test_token_flow.py` |
| **Agente no detectado** | Elegir «Firma con token» con el agente apagado | «No detectamos Firmadoc Agent» con las comprobaciones y opción de elegir otro método o reintentar | `tests/e2e/test_widget_e2e.py::test_agente_ausente_y_reintento_de_deteccion` |
| **Verificación de un documento firmado** | `POST /api/v1/documents/{id}/verify` con la API key del integrador | `valid: true`, hash íntegro y cada firma `intact`/`trusted` | `tests/test_documents_api.py::test_verificar_documento_local` y `::test_verificacion_coincide_con_openssl` |
| **Webhook al integrador** | Crear la solicitud con `callback_url` y firmar | El integrador recibe el aviso firmado (HMAC) con reintentos; se ve en «Auditoría» | `tests/test_webhooks.py` |
| **Gestión de integradores** | Panel → «Integradores» → crear, rotar la API key, deshabilitar | Credenciales mostradas una sola vez; la clave rotada o deshabilitada deja de autenticar | `tests/e2e/test_panel_views_e2e.py` |

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

```mermaid
flowchart TB
    subgraph Cliente["Sistema integrador (ej. gestor documental institucional - Angular)"]
        HostApp["Aplicación host"]
    end

    subgraph PC["PC del usuario"]
        Widget["Widget de firma\n(React, embebido vía iframe / Web Component)"]
        Agent["Firmadoc Agent\n(127.0.0.1, PKCS#11)"]
        USB["Token USB"]
    end

    subgraph Firmadoc["Firmadoc (servicio de firma institucional)"]
        API["Firmadoc API\n(FastAPI)"]
        Auth["Auth de sistemas integradores\n(API key / OAuth2 client-credentials)"]
        Providers["Capa de adaptadores\n(interfaz SignatureProvider)"]
        TokenP["TokenAgentProvider\n(firma diferida: hash → agente → firma)"]
        Local["LocalPAdESProvider\n(firma electrónica, clave en el servidor)"]
        FirmAR["FirmARProvider\n(mock de firma remota)"]
        Engine["Motor PAdES\n(pyHanko: preparar / completar)"]
        Valid["Validación de confianza\n(cadena, vigencia, CRL/OCSP, CUIL)"]
        Audit["Servicio de auditoría\n(append-only)"]
        Webhook["Despachador de webhooks"]
        Admin["Panel de administración\n(Angular + PrimeNG)"]
        DB[("PostgreSQL")]
    end

    subgraph Externos["Servicios externos"]
        TSA["Servicio de sello de tiempo (TSA)"]
        FirmARReal["FirmAR / firmar.gob.ar\n(futuro, requiere convenio)"]
    end

    HostApp -- "embebe" --> Widget
    Widget -- "REST: preparar / completar" --> API
    Widget -- "hashes a firmar / firmas (localhost)" --> Agent
    Agent -- "PIN local" --> USB
    API --> Auth
    API --> Providers
    Providers --> TokenP
    Providers --> Local
    Providers --> FirmAR
    TokenP --> Engine
    Local --> Engine
    Engine --> Valid
    Engine -- "sello de tiempo" --> TSA
    FirmAR -. "credenciales reales futuras" .-> FirmARReal
    API --> Audit
    API --> Webhook
    Webhook -- "notifica" --> HostApp
    API --> DB
    Admin --> API
```

**Flujo de firma diferida (proveedor `token`):**
1. El widget lista los certificados del token consultando al agente local y envía el elegido a `prepare`.
2. Firmadoc valida el certificado (cadena, vigencia, revocación, CUIL = usuario), prepara el PDF con un espacio reservado para la firma, calcula el hash de los atributos firmados y lo guarda como **desafío** de un solo uso, atado a la sesión y con vencimiento.
3. El widget pasa los hashes al agente; el agente muestra la confirmación, pide el PIN una vez y firma cada hash con el token.
4. El widget envía las firmas a `complete`; Firmadoc comprueba que cada una corresponda a un desafío vigente, la incrusta como actualización incremental, agrega sello de tiempo y datos de revocación (B-LT), verifica el resultado, registra la nueva versión del documento y dispara el webhook.

El navegador solo transporta mensajes entre ambos lados: **el agente no tiene credenciales ni conexión propia con el servidor**.

**Patrón elegido:** arquitectura por capas con un núcleo de **puertos y adaptadores (hexagonal)** para el mecanismo de firma. El núcleo de la API solo conoce la interfaz `SignatureProvider`, que distingue dos familias: proveedores que **firman un hash** (`token`, `local`: comparten el mismo motor PAdES de preparar/completar, difieren en quién tiene la clave) y proveedores que **reciben el documento completo** (`firmar`: el servicio remoto firma y devuelve el PDF por callback).

**Por qué esta arquitectura:** el requisito central es que Firmadoc sea "un firmador institucional, pero compatible con lo que ya usan todos" (el token USB que los usuarios ya tienen, o un servicio remoto tipo FirmAR). Aislar el mecanismo de firma detrás de un puerto permite:
- Agregar proveedores nuevos sin tocar el núcleo (ej. otro servicio de firma remota en el futuro).
- Testear el núcleo con un proveedor fake y con SoftHSM, sin credenciales reales ni token físico.
- Reemplazar el mock de FirmAR por el servicio real el día que el organismo obtenga el convenio de integración, sin rediseñar nada.

**Costo aceptado:** una capa de abstracción adicional que, para un MVP con un único proveedor, sería sobreingeniería (acá hay tres) y un componente más para instalar y mantener (el agente local), a cambio de poder firmar con el token que ya existe.

**Por qué un agente local para el token:** los navegadores corren en un sandbox que les impide acceder a dispositivos conectados a la PC (como un token USB), y un servidor tampoco puede alcanzarlo; las alternativas históricas (applets Java, extensiones atadas a un navegador) fueron discontinuadas o son frágiles. La solución viable es una aplicación local que accede al token por PKCS#11 y se coordina con el sistema web. Esta es la conclusión a la que llega la literatura: Villanueva y Molinari (2021), *Plataforma de Firma Digital para Aplicaciones Web del Poder Judicial de Río Negro* (JAIIO 50 – SIE), describen un módulo integrador + una API de archivos temporales + un firmador de escritorio Java que firma cientos de documentos con un único PIN. Firmadoc toma ese enfoque y lo generaliza en dos sentidos: es un servicio independiente del sistema y de la tecnología del integrador, con proveedores intercambiables y versionado de documentos; y usa **firma diferida**, de modo que el agente solo firma hashes (superficie mínima, sin descargar documentos a la PC) y toda la validación queda en el servidor.

**Por qué el agente es una aplicación local en Python y no React/Electron:** el agente casi no tiene interfaz (un diálogo de confirmación y el campo de PIN); lo difícil es el acceso al token y los controles de seguridad. La ventana de React solo aportaría peso (un runtime de más de 100 MB) sin resolver eso; se reevaluaría si el agente creciera (bandeja de firmas, historial, actualizaciones automáticas).

### **2.2. Descripción de componentes principales:**

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Firmadoc API | Python 3.12 + FastAPI | Expone la API REST, orquesta solicitudes de firma, autentica sistemas integradores |
| Motor PAdES | `pyHanko` (firma interrumpida: preparar y completar) | Prepara el PDF con espacio reservado, calcula el hash a firmar, incrusta la firma como actualización incremental, agrega sello de tiempo y revocación |
| Validación de confianza | Python (`pyHanko`/`asn1crypto`) | Verifica cadena hasta las anclas de confianza, vigencia, revocación (CRL/OCSP) y CUIL del certificado |
| Capa de adaptadores | Python (Protocol/ABC) | Interfaz `SignatureProvider` con `TokenAgentProvider`, `LocalPAdESProvider` y `FirmARProvider` (mock) |
| Firmadoc Agent | Python + biblioteca PKCS#11, empaquetado como app local | Corre en la PC del usuario, escucha solo en `127.0.0.1`; expone dos operaciones (listar certificados y firmar hashes), muestra confirmación y pide el PIN |
| Servicio de auditoría | FastAPI + PostgreSQL | Registra cada evento del ciclo de vida de una firma, de forma inmutable (append-only) |
| Despachador de webhooks | FastAPI (background tasks) | Notifica de forma asíncrona al sistema integrador cuando cambia el estado de una solicitud |
| Widget embebible | React (+ wrapper Web Component) | UI de firma: lista certificados, coordina servidor y agente, muestra el estado |
| Panel de administración | Angular 21 + PrimeNG 21 (`frontend/`), servido por el backend en `/panel`; además una versión estática sin dependencias en `/admin` | Carga de PDF y widget embebido, consulta de auditoría, gestión de sistemas integradores/API keys, certificados y confianza |
| Base de datos | PostgreSQL | Persistencia relacional de todo el dominio |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

```
firmadoc/
├── backend/
│   ├── app/
│   │   ├── api/              # routers FastAPI (signature_requests, documents, providers, admin)
│   │   ├── core/              # config, seguridad, dependencias
│   │   ├── providers/         # capa de adaptadores
│   │   │   ├── base.py        # interfaz SignatureProvider
│   │   │   ├── token_agent.py # firma diferida con el agente local
│   │   │   ├── local_pades.py # firma electrónica con clave del servidor
│   │   │   └── firmar_mock.py # adaptador FirmAR (mock)
│   │   ├── models/            # modelos SQLAlchemy
│   │   ├── schemas/            # esquemas Pydantic (request/response)
│   │   ├── services/           # pades (preparar/completar), validación, sello de tiempo, auditoría, webhooks
│   │   └── main.py
│   ├── trust/                  # certificados raíz/AC oficiales (.crt) usados como anclas de confianza
│   ├── tests/                  # unitarios + integración
│   ├── alembic/                 # migraciones
│   └── requirements.txt
├── agent/                       # Firmadoc Agent: app local para firmar hashes con token (PKCS#11)
│   ├── firmadoc_agent/
│   ├── diagnostico.py           # lista certificados y verifica la biblioteca PKCS#11 sin pedir PIN
│   └── pyproject.toml
├── widget/                      # widget de firma embebible (React)
│   ├── src/
│   └── package.json
├── frontend/                    # panel de administración/auditoría (Angular + PrimeNG)
│   ├── src/
│   └── package.json
├── docker-compose.yml
├── README.md
└── prompts.md                   # registro de uso de IA (raíz del repo, formato oficial)
```

Sigue una separación clásica por capas dentro de `backend/` (API / dominio / infraestructura), con `providers/` aislado explícitamente porque es el punto de extensión más importante del sistema. `widget/` (React) y `frontend/` (Angular + PrimeNG) son dos frontends independientes porque tienen ciclos de vida y audiencias distintas (uno se embebe en sistemas de terceros, el otro es de uso interno); el panel Angular es además el ejemplo de referencia de cómo una aplicación Angular embebe el widget. `agent/` es un proyecto aparte porque se instala en las PC de los usuarios, no en el servidor.

### **2.4. Infraestructura y despliegue**

```mermaid
flowchart LR
    Dev["Entorno local\n(docker-compose)"] --> CI["CI (GitHub Actions)\ntests + build de imágenes"]
    CI --> Registry["Registro de imágenes"]
    Registry --> Demo["Despliegue de demo pública\n(PaaS de contenedores, ej. Render/Fly.io)"]
    Registry -.-> OnPrem["Despliegue institucional\n(infraestructura propia del organismo adoptante)\na validar en cada caso"]
    Demo --> DBcloud[("PostgreSQL gestionado")]
    CI -.-> AgentPkg["Instalador del agente (Windows)\ndistribuido por política de dominio"]
```

Para la entrega del máster: **hoy** hay una imagen del servidor (`Dockerfile` multietapa), un `docker-compose.yml` con PostgreSQL y, en el perfil `demo`, toda la aplicación en contenedores, y un pipeline de GitHub Actions con un trabajo por pregunta (suite del backend contra PostgreSQL, agente con SoftHSM y en Windows, widget, panel, recorridos en Chrome, construcción de la imagen y validación de los propios workflows), con permisos mínimos y acciones fijadas a un commit. `docs/ci.md` dice qué garantiza cada trabajo, **qué no comprueba** y qué secretos existen. **Demo pública** (FIRDOC-42): `render.yaml` despliega esa misma imagen en Render (plan gratuito), que la construye desde el repositorio en cada push a la rama; corre el modo demostración con la dirección pública (`--public-base-url`) y un token de acceso generado por la plataforma, sin secretos en el repositorio. Ofrece la firma propia y la firma remota simulada; la firma con token necesita el agente en la PC y se recorre con la demo local. Los datos son de prueba y se pierden en cada reinicio (`docs/deploy.md`). **A futuro**: publicar la imagen en un registro con una etiqueta por versión. Para un uso institucional real, dado que se procesan documentos sensibles, el objetivo sería un despliegue **on-premise o en infraestructura propia** del organismo adoptante, donde además el agente se distribuye junto con el middleware del token mediante política de dominio — a validar en cada caso.

### **2.5. Seguridad**

- **Autenticación de sistemas integradores**: cada sistema que use Firmadoc se registra y opera con API key / OAuth2 client-credentials; el widget no acepta solicitudes de un sistema no registrado.
- **Aislamiento del iframe**: cabecera `Content-Security-Policy: frame-ancestors` con lista explícita de orígenes permitidos por sistema integrador (evita clickjacking); atributos `sandbox` y `referrerpolicy="no-referrer"` en el iframe; `postMessage` siempre con `targetOrigin` explícito (nunca `"*"`) y validación del emisor en la página anfitriona.
- **Sin dependencia de cookies de terceros**: Safari las bloquea y Firefox las particiona, así que el widget no usa cookies para identificar a la persona. La `signing_url` lleva un token de corta duración, acotado a esa solicitud, en el fragmento (`#t=`), que el navegador no envía al servidor; el widget lo guarda solo en memoria y lo quita de la barra de direcciones.
- **Firma diferida**: el PDF no viaja a la PC del usuario y la clave privada del token nunca toca el servidor.
- **Validación de confianza en el servidor**, al firmar y al recibir documentos de terceros: cadena hasta las anclas de `backend/trust/`, vigencia, revocación (CRL/OCSP) e integridad. Las anclas se descargan siempre de la fuente oficial de la AC y su huella SHA-256 se confirma por un canal independiente (una raíz de origen dudoso invalidaría toda la validación).
- **Vinculación de identidad**: el CUIL del certificado debe coincidir con el del usuario autenticado en el sistema integrador.
- **Desafíos de un solo uso**: el hash que devuelve el token solo se acepta si corresponde a un desafío vigente, no consumido y de esa misma sesión y solicitud.
- **Seguridad del agente local**: escucha únicamente en `127.0.0.1`; acepta pedidos solo de la lista de orígenes permitidos; expone solo dos operaciones (listar certificados y firmar hashes); muestra una confirmación con el nombre del documento antes de firmar; el PIN se ingresa solo en la PC del usuario y el agente nunca lo reintenta por su cuenta (el token se bloquea tras una cantidad de intentos fallidos).
- **Cifrado de claves privadas en reposo**: el keystore del proveedor `local` se cifra (variable de entorno en desarrollo, KMS o equivalente en producción).
- **TLS obligatorio** en tránsito para la API, el widget y los callbacks.
- **Validación estricta del PDF de entrada** (tipo MIME, tamaño máximo, sanitización) para mitigar archivos maliciosos.
- **Auditoría inmutable (append-only)**: la tabla de eventos de auditoría no admite `UPDATE`/`DELETE`, dando trazabilidad de quién firmó qué y cuándo.
- **Rate limiting** por sistema integrador y **principio de menor privilegio**: cada sistema solo ve sus propias solicitudes de firma.
- **Nota de diseño sobre el valor legal (explícita, no un pendiente oculto):** bajo la Ley 25.506 (Argentina), solo una firma hecha con un certificado de una Autoridad Certificante licenciada es **firma digital** con presunción de autoría e integridad. El proveedor `token`, con certificados de una AC licenciada validados contra su cadena, produce firma digital. El proveedor `local` (certificados autofirmados) produce **firma electrónica**, válida pero sin esa presunción: es una decisión consciente para pruebas y demostraciones, no para actos que exijan firma digital.

**Registros y SLO.** El servidor escribe una línea JSON por pedido y por evento de auditoría, unidas por un identificador de pedido que vuelve en la cabecera `X-Request-ID` (y que un integrador puede mandar para unir sus registros con los de Firmadoc). Los registros llevan identificadores: nunca el PIN, tokens, claves, contenido de documentos ni datos personales del firmante (`docs/observability.md`). Sobre esos registros se define un SLO de firma (99 % de los pedidos de `prepare` y `complete` sin error del servidor y en 3 segundos o menos, en 28 días) que se mide con `python -m firmadoc.slo` (`docs/slo/api.md`); los valores son iniciales, a calibrar con uso real. El pipeline revisa además las dependencias de ejecución contra vulnerabilidades publicadas (`docs/ci.md`).

### **2.6. Tests**

**La pirámide, por lo que cada prueba arranca** (no por la carpeta en la que está; `conftest.py` de la raíz clasifica cada test y ninguno queda sin nivel):

| Nivel | Qué arranca | Pruebas | Cómo se corre |
|---|---|---:|---|
| Unitario | Nada: una regla sola, con sus bordes | 171 | `make test-unit` (unos 10 segundos) |
| Funcional | La aplicación, una base (SQLite y PostgreSQL), un servidor HTTP o SoftHSM | 1.003 | `make test-backend`, `make test-agent` |
| Navegador | Chrome real contra el servidor, el agente y una página anfitriona | 86 | `make test-e2e` |
| Widget (Vitest) | Componentes React en jsdom, con accesibilidad (axe) | 234 | `npm test` en `widget/` |
| Panel (Vitest) | Componentes Angular en jsdom, con accesibilidad (axe) pantalla por pantalla | 42 | `npm test` en `frontend/` |

Los recuentos de Python incluyen las variantes por motor de base; las de PostgreSQL y SoftHSM se omiten en una PC que no los tiene y corren en el pipeline. La pirámide está invertida respecto del dibujo clásico a propósito: casi todas las reglas de este sistema (desafíos, versiones, auditoría) viven en la base y en el flujo HTTP, y ahí se prueban entrando por donde entra el cliente; el nivel unitario cubre lo que tiene bordes propios (validación de certificados, tokens del widget, nombres de archivo, política de PIN, medición del SLO).

**Cobertura: se lee, no se persigue** (`make coverage`). Lectura del 18/11/2026: 93 % de las líneas con los niveles unitario y funcional (54 % solo con el unitario). No hay ningún archivo sin pruebas; los dos más bajos en esa medición —la ventana de PIN del agente y el acceso PKCS#11— lo están porque se midió en un contenedor sin interfaz gráfica ni SoftHSM, y sus pruebas corren en el pipeline. No hay un mínimo que bloquee: un porcentaje como meta deja de medir.

- **Unitarios**: lógica de cada `SignatureProvider` de forma aislada; motor PAdES (preparar/completar); validación de confianza con certificados de prueba (raíz, AC y firmante con CUIL, sin valor legal).
- **Casos de rechazo de la validación**: certificado revocado, de otra AC, vencido, con CUIL que no coincide con el usuario, firma hecha con otra clave y desafío vencido, reutilizado o de otra sesión.
- **Verificación independiente**: el PDF firmado se valida con una herramienta ajena a pyHanko (OpenSSL) y se comprueba que dos firmas sucesivas sobre el mismo PDF no se invalidan entre sí.
- **Integración**: API + PostgreSQL real (un contenedor de servicio en el pipeline; `docker compose up -d postgres` en una PC), flujo completo crear solicitud → preparar → completar → versión nueva → auditoría → webhook.
- **Agente sin hardware**: pruebas del agente y del `TokenAgentProvider` con SoftHSM (PKCS#11 por software), ejecutables en CI.
- **End-to-end**: un sistema integrador de prueba embebe el widget, firma un documento (con SoftHSM) y recibe el webhook de confirmación.
- **Prueba manual documentada** con un token criptográfico USB de referencia (`agent/README.md`): carga de la biblioteca PKCS#11, lectura del certificado, firma de un lote con un solo PIN. **Ejecutado en parte:** con el token físico la biblioteca carga, `diagnose` lista el certificado y se firmaron documentos individuales desde el panel de la demo (FIRDOC-49). Esa prueba destapó un error real: la lista de revocación de la AC pesa 9 MB y cada validación la descargaba de nuevo, lo que hacía vencer la espera del widget en un lote; se corrigió con una caché de CRL (FIRDOC-52). **Falta repetir con el dispositivo** la firma en lote después de esa corrección y la consulta de revocación en modo estricto.

### **2.7. Supuestos y puntos a confirmar**

Decisiones que dependen de datos del organismo o que no pude verificar en fuentes oficiales; se documentan para no darlas por sentadas:
1. **Servicio de sellado de tiempo (TSA):** no está definido cuál se usaría. Sin TSA la firma queda en nivel B-B (válida, sin prueba de fecha); con TSA llega a B-LT.
2. **Ubicación del CUIL en el certificado:** el diseño supone que está en el atributo `serialNumber` con formato "CUIL 20123456789"; se confirma con un certificado real mediante el script de diagnóstico.
3. **Qué AC emitió los certificados de los firmantes** y por tanto qué raíz y AC intermedia hay que cargar como anclas de confianza (existen varias).
4. **Reglas de negocio:** quién firma cada tipo de acto, si hay firma múltiple o secuencial, y qué documentos admiten firma electrónica en lugar de digital.
5. **Firma remota:** requiere un convenio de integración con la autoridad nacional y las credenciales no son de acceso público; el límite de documentos por operación citado en el relevamiento previo no está verificado.
6. **Hardware:** la política de la AC exige dispositivos criptográficos FIPS 140-2 nivel 2 o superior; el agente debe probarse contra los modelos de token realmente entregados. La biblioteca PKCS#11 del fabricante debe coincidir en arquitectura con el Python del agente.
7. **Compatibilidad del iframe con el agente local:** el atributo `allow` de delegación del permiso de red local y sus nombres de política cambiaron entre versiones de Chrome/Edge, y se conoce por fuentes secundarias (no por documentación oficial verificada) que algunas plataformas lo eliminan al sanear el HTML. Se verifica con el navegador instalado en los equipos del organismo. Se verificó en Chrome y en Edge (la suite en navegador real corre en ambos con `FIRMADOC_E2E_BROWSER`); el comportamiento en Firefox y Safari al llamar a `127.0.0.1` no está verificado. La alternativa de ventana emergente (ver 1.2) está implementada para integradores; el panel usa el iframe porque en la ventana la dirección queda visible.
8. **Componentes existentes:** si el organismo ya cuenta con un firmador invocable desde otras aplicaciones, convendría evaluarlo; Firmadoc se propone justamente como servicio neutral y reutilizable por cualquier sistema.

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

```mermaid
erDiagram
    INTEGRATING_SYSTEM ||--o{ DOCUMENT : "posee"
    INTEGRATING_SYSTEM ||--o{ SIGNATURE_REQUEST : "origina"
    INTEGRATING_SYSTEM ||--o{ SIGNATURE_BATCH : "origina"
    DOCUMENT ||--o{ DOCUMENT_VERSION : "tiene versiones"
    DOCUMENT |o--o| DOCUMENT_VERSION : "versión vigente"
    DOCUMENT ||--o{ SIGNATURE_REQUEST : "se firma mediante"
    SIGNATURE_REQUEST |o--o| DOCUMENT_VERSION : "produce"
    SIGNATURE_REQUEST ||--o{ SIGNING_CHALLENGE : "genera"
    CERTIFICATE |o--o{ SIGNING_CHALLENGE : "se usa en"
    SIGNER ||--o{ SIGNATURE_REQUEST : "firma"
    SIGNER ||--o{ SIGNATURE_BATCH : "firma"
    SIGNER |o--o{ CERTIFICATE : "posee"
    SIGNATURE_REQUEST |o--o{ AUDIT_EVENT : "genera"
    SIGNATURE_REQUEST ||--o{ WEBHOOK_DELIVERY : "notifica via"
    SIGNATURE_REQUEST }o--o| CERTIFICATE : "firmado con"
    SIGNATURE_BATCH |o--o{ SIGNATURE_REQUEST : "agrupa"
    SIGNATURE_BATCH |o--o{ AUDIT_EVENT : "genera"

    INTEGRATING_SYSTEM {
        uuid id PK
        string name
        string api_key_hash
        string allowed_origins "lista separada por comas"
        datetime created_at
    }

    DOCUMENT {
        uuid id PK
        uuid integrating_system_id FK
        string external_document_id "nullable, ID propio del sistema integrador"
        uuid current_version_id FK "nullable, versión vigente"
        enum signing_status "draft | pending_signature | signed"
        datetime signature_deadline "nullable, solo si pending_signature"
        datetime created_at
    }

    DOCUMENT_VERSION {
        uuid id PK
        uuid document_id FK
        int version_number
        enum origin "uploaded | signed"
        uuid signature_request_id FK "nullable, solo si origin=signed"
        enum signature_level "nullable: B-B | B-T | B-LT | B-LTA"
        string storage_ref "clave del binario en el almacenamiento configurado"
        string document_hash
        datetime created_at
    }

    SIGNATURE_REQUEST {
        uuid id PK
        uuid document_id FK
        uuid integrating_system_id FK
        uuid signer_id FK
        uuid certificate_id FK "nullable"
        uuid batch_id FK "nullable, si forma parte de un lote"
        enum provider "local | token | firmar"
        enum status "pending | signing | signed | failed"
        datetime created_at
        datetime signed_at "nullable"
    }

    SIGNING_CHALLENGE {
        uuid id PK
        uuid signature_request_id FK
        uuid certificate_id FK
        string hash_to_sign
        string hash_algorithm "SHA-256"
        string session_ref "sesión del firmante"
        datetime expires_at
        datetime consumed_at "nullable, un solo uso"
        datetime created_at
    }

    SIGNATURE_BATCH {
        uuid id PK
        uuid integrating_system_id FK
        uuid signer_id FK
        enum provider "local | token | firmar"
        enum status "pending | signing | completed | partial_failure | failed"
        datetime created_at
        datetime completed_at "nullable"
    }

    SIGNER {
        uuid id PK
        string full_name
        string identifier "CUIL"
        string email
    }

    CERTIFICATE {
        uuid id PK
        uuid signer_id FK "nullable"
        string subject
        string issuer_subject
        string cuil "nullable"
        string serial_number UK
        enum provider "local | token | firmar"
        enum revocation_status "good | revoked | unknown"
        datetime issued_at
        datetime expires_at
    }

    AUDIT_EVENT {
        uuid id PK
        uuid signature_request_id FK "nullable, exactamente uno de los dos"
        uuid batch_id FK "nullable, exactamente uno de los dos"
        string event_type
        jsonb payload
        datetime created_at
    }

    WEBHOOK_DELIVERY {
        uuid id PK
        uuid signature_request_id FK
        string url
        enum status "pending | delivered | failed"
        int attempts
        datetime last_attempt_at "nullable"
    }
```

### **3.2. Descripción de entidades principales:**

- **IntegratingSystem**: sistema tercero que consume Firmadoc (ej. un gestor documental institucional). `api_key_hash` (not null, único) — nunca se guarda la key en texto plano. `allowed_origins` — orígenes permitidos para embeber el widget y para que el agente acepte pedidos (usado en `frame-ancestors`).
- **Document**: identidad lógica de un documento a lo largo de toda su vida (puede firmarse varias veces). `external_document_id` (nullable) permite correlacionarlo con el ID que ya usa el sistema integrador. `current_version_id` apunta siempre a la versión vigente — se actualiza (no se borra ni pisa nada) cada vez que se genera una nueva versión. `signing_status` refleja el ciclo de vida de cara a la firma: `draft` (aún no se puede firmar) → `pending_signature` (listo, opcionalmente con `signature_deadline`) → `signed` (tiene al menos una firma completada). Al vencer el plazo se registra un evento de auditoría y el documento deja de figurar como pendiente (el comportamiento exacto se define con cada sistema integrador). El listado de quiénes firmaron un documento no es un campo propio: se obtiene de sus `SignatureRequest` en estado `signed`.
- **DocumentVersion**: cada versión de un documento, **inmutable y append-only**. `origin` distingue la versión original subida (`uploaded`) de una generada por una firma (`signed`, con `signature_request_id`). `signature_level` indica el nivel PAdES alcanzado (B-LT si hubo sello de tiempo y revocación embebida). `storage_ref` es la clave del binario en el almacenamiento configurado (`FIRMADOC_STORAGE_BACKEND`): una carpeta en disco (`files`, por defecto en desarrollo) o la tabla `stored_blob` de la misma base (`database`, lo que usan la demo y la instalación con PostgreSQL; ver `docs/database.md`). No hay almacenamiento de objetos externo. Nunca se sobrescribe una versión: solo se agregan nuevas y se actualiza el puntero `Document.current_version_id`.
- **SignatureRequest**: núcleo del flujo de firma. FK a `document_id` (not null) — toda solicitud opera sobre un `Document` (si el integrador no manda un `document_id`, Firmadoc crea el `Document` y su primera `DocumentVersion` `uploaded`). `status` transiciona `pending → signing → signed|failed`. `certificate_id` queda nulo hasta que se elige el certificado; `batch_id` se completa si la solicitud forma parte de un lote. Al pasar a `signed`, dispara la creación de la `DocumentVersion` resultante, también dentro de un lote.
- **SigningChallenge**: el hash que debe firmar el token para una solicitud, preparado por el servidor. Es de **un solo uso** (`consumed_at`), vence (`expires_at`) y está atado a la sesión del firmante (`session_ref`) y al certificado validado; así `complete` solo acepta firmas que corresponden a lo que el servidor preparó.
- **SignatureBatch**: agrupa N `SignatureRequest` que se firman con una sola confirmación (ej. un solo PIN cubre los N documentos). `status` resume el estado conjunto, pero cada solicitud mantiene el suyo — un lote puede terminar en `partial_failure`.
- **Signer**: persona que firma. `identifier` (CUIL, not null) se contrasta con el CUIL del certificado y con el del usuario autenticado.
- **Certificate**: certificado usado en una firma: propio (`local`), el del token del usuario (`token`; Firmadoc solo registra datos públicos) o del servicio remoto (`firmar`). `cuil` se extrae del certificado; `revocation_status` guarda el resultado de la última consulta de revocación; `serial_number` único.
- **AuditEvent**: tabla append-only con cada evento del ciclo de vida de una `SignatureRequest` o de un `SignatureBatch` (exactamente uno de los dos FK está presente). `payload` en `jsonb` guarda el detalle de cada tipo de evento (incluido el resultado de la validación de confianza).
- **WebhookDelivery**: registro de cada intento de notificación al sistema integrador, con reintentos (`attempts`).

**Restricciones que la base garantiza** (migración `backend/migrations/versions/0001_esquema_inicial.py`, probadas en `tests/test_schema.py`):

- **Referencia circular `document` ↔ `document_version`**: `document_version.document_id` es una FK normal; `document.current_version_id` es nullable y su FK (`fk_document_current_version`) se crea **después** de ambas tablas (`use_alter` en el modelo, `batch_alter_table` en la migración). Un documento nace sin versión vigente, se inserta su v1 y recién entonces se actualiza el puntero, dentro de la misma transacción.
- **Desafío de un solo uso**: no alcanza con la columna `consumed_at`. `complete` lo consume con una actualización atómica condicionada (`UPDATE signing_challenge SET consumed_at = :now WHERE id = :id AND consumed_at IS NULL AND expires_at > :now`) y exige que afecte exactamente una fila; de dos pedidos simultáneos uno recibe `409`. Además, un trigger (`signing_challenge_single_use`, en SQLite y en PostgreSQL) impide volver a modificar un desafío ya consumido. Prueba de concurrencia: `tests/test_flow.py::test_desafio_reutilizado`.
- **Evento de auditoría de una solicitud o de un lote, nunca de ambos**: `CHECK ((signature_request_id IS NULL) <> (batch_id IS NULL))` (`ck_audit_event_exactly_one_ref`).
- **Inmutabilidad**: triggers que rechazan `UPDATE`/`DELETE` sobre `audit_event` y `document_version`; índice único `(document_id, version_number)`.

---

## 4. Especificación de la API

Firmadoc expone una API REST (FastAPI). El **contrato OpenAPI completo** está versionado en [`docs/openapi.json`](docs/openapi.json) (se regenera con `python docs/openapi.py`; una prueba, `tests/test_openapi_contract.py`, falla si queda atrás de las rutas reales) y, con el servidor levantado, se sirve en `/openapi.json` y se navega en `/docs`.

**Quién llama y cómo se autentica** (son cuatro superficies distintas):

| Superficie | Rutas | Autenticación |
|---|---|---|
| Sistema integrador (servidor a servidor) | `/api/v1/signature-requests`, `/api/v1/signature-batches`, `/api/v1/documents` | Cabecera `X-API-Key` del integrador. La API key **nunca** llega al navegador. |
| Widget (navegador del firmante) | `/api/v1/widget/requests/{id}/...`, `/api/v1/widget/batches/{id}/...` | `Authorization: Bearer <token de la solicitud>`: un token firmado por el servidor, acotado a **esa** solicitud y con vencimiento (`FIRMADOC_SIGNING_TOKEN_TTL_SECONDS`). Viaja en el fragmento de la `signing_url` (`#t=...`), que el navegador no envía al servidor ni deja en los registros; el widget lo lee, lo borra de la barra de direcciones y lo guarda solo en memoria. |
| Panel de administración | `/api/v1/admin/...` | `Authorization: Bearer <FIRMADOC_ADMIN_TOKEN>`. Sin token configurado, estas rutas no existen (`404`). |
| Servicio de firma remota | `POST /api/v1/providers/firmar/callback` | Cabecera `X-Firmar-Signature: sha256=<HMAC-SHA256 del cuerpo crudo>` con el secreto `FIRMADOC_FIRMAR_CALLBACK_SECRET`; sin firma válida se rechaza. Es el esquema del servicio simulado; el del servicio real está por confirmar (2.7). |

Los endpoints `prepare` y `complete` existen en las dos primeras superficies con el mismo cuerpo y la misma respuesta: el integrador puede orquestar la firma desde su servidor con la API key, y el widget hace lo mismo desde el navegador con el token de la solicitud. Se detallan los 3 endpoints del flujo principal de firma diferida y la carga desde el panel:

### `POST /api/v1/signature-requests`
Crea una solicitud de firma sobre un documento (existente o nuevo) y devuelve la URL para embeber el widget.

**Request**
```json
{
  "document_base64": "JVBERi0xLjQK...",
  "external_document_id": "expediente-2026-00981/doc-7",
  "signer": { "full_name": "Juan Pérez", "identifier": "20-12345678-9", "email": "jperez@example.org" },
  "provider": "token",
  "callback_url": "https://gestor-documental.example.org/webhooks/firmadoc"
}
```
`external_document_id` es opcional (correlaciona con el ID del documento en el sistema integrador). Si el integrador ya le había mandado antes ese documento a Firmadoc, puede omitir `document_base64` y enviar el campo opcional `document_id` que Firmadoc devolvió la primera vez, para firmar una nueva versión del mismo documento sin subirlo de nuevo. `provider` admite `token`, `local` o `firmar`.

**Response `201 Created`**
```json
{
  "id": "b3f1c2e0-...",
  "document_id": "d4a2e9f1-...",
  "status": "pending",
  "signing_url": "https://firmadoc.example.org/sign/b3f1c2e0-...#t=eyJ...",
  "created_at": "2026-09-02T18:00:00Z"
}
```
La `signing_url` ya incluye, en el fragmento `#t=`, el token de la solicitud con el que el widget se autentica (ver la tabla de arriba). El integrador la entrega tal cual al navegador (iframe, Web Component o ventana).

### `POST /api/v1/signature-requests/{id}/prepare`
Primer paso de la firma diferida. Recibe el certificado elegido del token (solo la parte pública), lo valida y devuelve el hash que el token debe firmar.

**Request**
```json
{ "certificate_pem": "-----BEGIN CERTIFICATE-----\nMIIF...\n-----END CERTIFICATE-----" }
```

**Response `200 OK`**
```json
{
  "challenges": [
    {
      "challenge_id": "c9e1a7b4-...",
      "document_name": "resolucion-0457.pdf",
      "hash_algorithm": "SHA-256",
      "hash_to_sign": "q1w2e3r4t5y6...=="
    }
  ],
  "expires_at": "2026-09-02T18:05:00Z"
}
```
**Errores:** `401` integrador no autenticado; `403` el CUIL del certificado no coincide con el del firmante (solo con `FIRMADOC_REQUIRE_CUIL_MATCH=true`; por defecto no se coteja: firma quien tiene el token y su PIN, y la firma registra el certificado usado); `422` certificado vencido, revocado o de una cadena no confiable (con el motivo en el cuerpo; se informa antes de que el usuario ingrese el PIN).

### `POST /api/v1/signature-requests/{id}/complete`
Segundo paso. Recibe las firmas producidas por el token, las incrusta en el PDF, valida el resultado y registra la nueva versión.

**Request**
```json
{ "signatures": [ { "challenge_id": "c9e1a7b4-...", "signature_base64": "MIIB...==" } ] }
```

**Response `200 OK`**
```json
{
  "id": "b3f1c2e0-...",
  "status": "signed",
  "provider": "token",
  "certificate": { "subject": "CN=Juan Pérez", "serial_number": "..." },
  "document": {
    "id": "d4a2e9f1-...",
    "external_document_id": "expediente-2026-00981/doc-7",
    "version_number": 2,
    "is_active_version": true,
    "signing_status": "signed",
    "signature_level": "B-LT",
    "download_url": "https://firmadoc.example.org/documents/d4a2e9f1-.../versions/2/download",
    "signed_document_base64": "JVBERi0xLjQK..."
  }
}
```
**Errores:** `409` el desafío venció, ya fue usado o no pertenece a esa sesión; `422` la firma no verifica contra el hash preparado.

Toda firma completada deja el documento **descargable** (`download_url` / `signed_document_base64`) **y, a la vez, versionado** (`document_id` + `version_number` + `is_active_version: true`), sin que Firmadoc borre ni modifique la versión anterior. El webhook que Firmadoc envía al `callback_url` del integrador lleva este mismo bloque `document`, para que pueda reaccionar sin hacer un `GET` adicional.

### `POST /api/v1/admin/signing-uploads`
Carga de un PDF desde la sección «Firmar documento» del panel (HU1). Guarda el PDF como versión original (v1), crea la solicitud de firma a nombre del integrador interno del panel y devuelve la URL del widget. Autenticación: token de administración.

**Request**
```json
{
  "filename": "resolucion-0457.pdf",
  "document_base64": "JVBERi0xLjQK...",
  "signer": { "full_name": "Juan Pérez", "identifier": "20123456789", "email": "jperez@example.org" }
}
```
`signer` es opcional; si falta, se usa el firmante configurado para el panel (`FIRMADOC_PANEL_SIGNER_*`).

**Response `201 Created`**
```json
{
  "request_id": "b3f1c2e0-...",
  "document_id": "d4a2e9f1-...",
  "signing_url": "https://firmadoc.example.org/sign/b3f1c2e0-...#t=eyJ...",
  "filename": "resolucion-0457.pdf",
  "page_count": 3,
  "size_bytes": 184320,
  "document_hash": "9f2c..."
}
```
**Errores:** `401` token de administración inválido o ausente (`404` si la administración está deshabilitada); `422` el archivo no es un PDF válido o excede `FIRMADOC_MAX_DOCUMENT_BYTES` (no se guarda nada). Para varios PDF, `POST /api/v1/admin/signing-batch-uploads` recibe `documents: [{filename, document_base64}]` y devuelve `batch_id`, `signing_url` del lote y el detalle de cada documento.

### Endpoints adicionales (fuera de los detallados, por el límite recomendado de la plantilla)

- `GET /api/v1/signature-requests/{id}`: estado de la solicitud, con el mismo bloque `document` de `complete` cuando ya está firmada, más el historial de eventos de auditoría.
- `POST /api/v1/signature-batches`: recibe un array de documentos (misma forma que `POST /signature-requests`) más un `signer` y `provider` comunes y crea un `SignatureBatch`. `prepare` y `complete` del lote (`/api/v1/signature-batches/{id}/prepare|complete`) devuelven y reciben N hashes/firmas, de modo que el agente firma todos en una sola llamada con un único PIN. `GET /api/v1/signature-batches/{id}` desglosa el estado de cada solicitud (un lote puede terminar en `partial_failure`).
- `PATCH /api/v1/documents/{id}`: cambia `signing_status` (`draft` ↔ `pending_signature`) y fija `signature_deadline`. `GET /api/v1/documents/{id}/signatures`: listado de firmantes (nombre, fecha, certificado, proveedor). `POST /api/v1/documents/{id}/verify`: verifica integridad y cadena de confianza de un documento firmado.
- `POST /api/v1/providers/firmar/callback`: lo consume el servicio de firma remota (simulado en el MVP) para notificar que el usuario firmó con su certificado remoto (OTP + PIN en el servicio); replica el contrato de integración de FirmAR/SIU. Se autentica con la firma HMAC del cuerpo (`X-Firmar-Signature`, ver la tabla de autenticación y `docs/firmar.md`).

**Contrato del agente local** (no es parte de la API de Firmadoc; lo consume el widget en `http://127.0.0.1:{puerto}`): `GET /certificates` lista los certificados públicos del token; `POST /sign` recibe los hashes y los nombres de los documentos, muestra la confirmación, pide el PIN una vez y devuelve las firmas. Solo acepta pedidos de los orígenes permitidos.

---

## 5. Historias de Usuario

**Historia de Usuario 1 (must-have)**

> Como **funcionario**, quiero **cargar un PDF desde mi navegador y firmarlo en la misma pantalla**, para firmar un documento sin depender de que otro sistema me lo entregue ni descargarlo, firmarlo afuera y volver a subirlo.

Criterios de aceptación:
- **Dado** un administrador autenticado en el panel, **cuando** carga un PDF válido en «Firmar documento», **entonces** se guarda como versión original (v1), se crea la solicitud de firma y se muestra el widget embebido con el nombre, las páginas y el tamaño del documento.
- **Dado** que carga varios PDF, **cuando** confirma, **entonces** se crea un lote y se firman con un solo certificado y un solo PIN.
- **Dado** un archivo que no es un PDF válido o que excede el tamaño máximo, **cuando** lo carga, **entonces** se rechaza con un mensaje claro y no se guarda nada (`422` en la API).
- **Dado** que firma, **cuando** termina, **entonces** el documento queda descargable y como nueva versión vigente (v2), y la v1 original se conserva.
- **Dado** un token de administración inválido o ausente, **cuando** se invoca `POST /api/v1/admin/signing-uploads`, **entonces** la respuesta es `401`.

**Variante por sistema integrador (HU 1b, must-have)**

> Como **sistema integrador** (ej. un gestor documental institucional), quiero **enviar un documento PDF ya existente en mi propia base de datos a Firmadoc y recibir una URL de firma embebible**, para ofrecer firma digital a mis usuarios sin salir de mi propia aplicación.

Criterios de aceptación:
- **Dado** un sistema integrador autenticado, **cuando** envía `POST /api/v1/signature-requests` con el PDF y su `external_document_id`, **entonces** recibe `201` con `signing_url`, `document_id` y `status: pending`.
- **Dado** un `document_id` que Firmadoc ya conoce de una firma anterior, **cuando** el integrador crea una nueva solicitud con ese ID, **entonces** esta opera sobre el mismo `Document` sin reenviar el binario.
- **Dado** una API key inválida o ausente, **cuando** se invoca el endpoint, **entonces** la respuesta es `401`.
- **Dado** un archivo que no es un PDF válido o excede el tamaño máximo, **cuando** se invoca el endpoint, **entonces** la respuesta es `422` con el detalle.

**Historia de Usuario 2 (must-have)**

> Como **funcionario con un token de firma digital**, quiero **firmar un documento desde el sistema web con mi token, ingresando el PIN en mi PC**, para firmar con validez de firma digital sin descargar el documento, firmarlo afuera y volver a subirlo.

Criterios de aceptación:
- **Dado** un firmante con el agente instalado y su token conectado, **cuando** abre la `signing_url` y elige su certificado, **entonces** Firmadoc valida la cadena de confianza, la vigencia, la revocación y que el CUIL del certificado coincida con el del firmante, y si algo falla lo informa **antes** de pedir el PIN.
- **Dado** un certificado válido, **cuando** el firmante confirma en el diálogo del agente (que muestra el nombre del titular del certificado; los documentos se ven en el widget) e ingresa el PIN, **entonces** el agente firma solo el hash recibido y el servidor incrusta la firma PAdES; el PDF nunca viaja a la PC ni la clave sale del token.
- **Dado** un hash firmado que no corresponde a un desafío vigente (vencido, ya usado o de otra sesión), **cuando** se intenta completar la firma, **entonces** se rechaza con `409`.
- **Dado** una firma completada, **cuando** el servidor la valida, **entonces** se crea una nueva `DocumentVersion` (`origin: signed`) marcada como vigente, la versión anterior **no se modifica ni se elimina**, y el documento queda descargable inmediatamente (`download_url` o `signed_document_base64`).
- **Dado** un PDF que ya tiene la firma de otra persona, **cuando** un segundo funcionario lo firma, **entonces** su firma se agrega como actualización incremental y la anterior sigue siendo válida.

**Historia de Usuario 3 (must-have)**

> Como **sistema integrador**, quiero **recibir una notificación (webhook) cuando el documento fue firmado**, para actualizar mi propio registro automáticamente sin tener que consultar el estado manualmente.

Criterios de aceptación:
- **Dado** una `SignatureRequest` que pasa a `signed` o `failed`, **cuando** cambia el estado, **entonces** Firmadoc invoca el `callback_url` registrado con el resultado y el bloque `document` (descarga y versión).
- **Dado** que el integrador no responde `2xx`, **cuando** falla la entrega, **entonces** Firmadoc reintenta con backoff y lo registra en `WebhookDelivery.attempts`.
- **Dado** cualquier intento de entrega, **cuando** ocurre, **entonces** queda registrado y consultable desde el panel de administración.

**Resto del backlog (documentado, prioridad must/should):**

| # | Historia | Prioridad |
|---|---|---|
| 4 | Como administrador, quiero ver un historial auditable de todas las firmas (quién, cuándo, con qué certificado y con qué resultado de validación) | Must-have |
| 5 | Como evaluador o usuario sin token físico, quiero firmar con el motor propio (firma electrónica) y con un token de software, para recorrer todos los flujos sin hardware | Must-have |
| 6 | Como usuario firmante, quiero firmar varios documentos en un solo lote con una única confirmación y un solo PIN, en vez de repetir el flujo por cada documento | Should-have |
| 7 | Como usuario firmante con certificado remoto, quiero delegar la firma en un servicio de firma remota (ej. FirmAR) desde el mismo widget | Should-have |
| 8 | Como firmante, quiero ver nombre y fecha de cada firmante en el documento firmado por varias personas | Should-have |
| 9 | Como sistema integrador, quiero marcar un documento como pendiente de firma (con fecha límite opcional) y consultar el listado de quiénes lo firmaron | Should-have |
| 10 | Como sistema integrador, quiero verificar la validez de un documento ya firmado mediante un endpoint dedicado | Should-have |
| 11 | Como administrador, quiero gestionar las anclas de confianza y rotar el certificado propio de firma ante un compromiso de seguridad | Should-have |

**Núcleo del MVP y ampliaciones (ajuste tras la revisión de la Entrega 1).** La revisión recomendó recortar el alcance a un núcleo demostrable. El núcleo, que es lo que debe funcionar sin errores para dar por cumplido el MVP, es: **motor propio con firma diferida y desafíos de un solo uso (HU5), agente local probado con SoftHSM y token de software (HU2), widget embebible, carga de PDF y versionado (HU1) y aviso por webhook (HU3)**, con la auditoría básica (HU4). Todo lo demás —firma en lote (HU6), firma remota simulada (HU7), sello de tiempo y nivel B-LT, y el panel Angular completo— son **ampliaciones**: ya están implementadas y con pruebas, pero no forman parte del camino crítico, cada una vive en su propio cambio de OpenSpec y se puede desactivar por configuración (`allowed_providers` por integrador, `FIRMADOC_TSA_URL` vacío, `FIRMADOC_FIRMAR_BASE_URL` vacío) sin afectar al núcleo. Con el sello de tiempo desactivado la firma es PAdES B-B, verificable. Los flujos de 1.5 indican cuál prueba cada cosa; para evaluar el núcleo alcanzan los dos primeros («Firma electrónica de demostración» y «Firma individual con token de software»), el de certificado rechazado y el de webhook.

**Priorización y dependencias:** el versionado (nueva versión vigente sin pisar la anterior) y la descarga son parte de los criterios de aceptación de HU2 y se comparten con todos los proveedores. HU1 es prerequisito de todo (no hay solicitud sin `Document`). HU2 y HU5 comparten el mismo motor de preparar/completar y difieren en quién tiene la clave (el token del usuario o el servidor), por lo que HU5 se construye primero y habilita la demostración y los tests de HU2. HU2 es la de mayor riesgo técnico (agente local, PKCS#11, validación de confianza): se desarrolla con SoftHSM antes de validar con un token físico. HU3 depende de que exista al menos un proveedor funcionando; HU4 depende de los eventos generados por HU1-HU3. Del conjunto de *should-have* (HU6-HU11), que quedan documentados como backlog, solo se implementarán los que alcance el tiempo del MVP, priorizando HU6 por su sinergia con el token (un solo PIN para todo el lote).

---

## 6. Tickets de Trabajo

**Backlog en Jira (fuente de los tickets).** Todo el trabajo se planificó y se siguió en el proyecto `FIRDOC` de Jira ([tablero](https://aflorenciacabrera.atlassian.net/jira/software/projects/FIRDOC/boards/35/backlog), privado): 8 épicas y 61 historias, tareas y errores. Cada cambio de OpenSpec y cada commit citan la clave `FIRDOC-N` que implementan (tabla de la sección 7). Estado en Jira al 19/11/2026: 58 de 61 en «Listo».

| Épica | Tickets | Estado en Jira |
|---|---|---|
| FIRDOC-1 · Motor PAdES y firma diferida | 6, 7, 8, 29 | Listo |
| FIRDOC-2 · Firma remota simulada | 9, 10 | Listo |
| FIRDOC-3 · Widget de firma embebible | 11, 12, 13, 30, 34, 35 | Listo |
| FIRDOC-4 · Panel de administración y auditoría | 14, 15, 27, 36, 37, 38, 47, 64, 68, 69 · 39 | Listo, salvo 39 (pantallas del panel que faltan en el mockup) |
| FIRDOC-18 · Proveedor token y Firmadoc Agent | 20, 21, 22, 49, 50, 51, 52 | Listo |
| FIRDOC-19 · API de integración y versionado | 23, 24, 25, 26, 28, 61, 66 | Listo |
| FIRDOC-33 · Carga de PDF y sección «Firmar documento» | 44, 45 | Listo |
| FIRDOC-5 · Documentación y entrega académica | 16, 17, 40, 41, 48, 53 a 60, 62, 63, 65, 67 · 42, 43 | Abierta: falta el despliegue público (42) y sigue abierto en Jira el trámite de la Entrega 1 (43) |
| Sin épica | 31 (PostgreSQL), 32 (modo real), 46 (modo demostración) | Listo |

De ese backlog, la plantilla pide detallar tres tickets (backend, frontend y base de datos); se agrega el del agente local.

_Estado al 08/10/2026: los tres tickets están **implementados** (Jira: FIRDOC-29, FIRDOC-30 y FIRDOC-28; el agente, FIRDOC-21) y se detallan los commits en la sección 7. Las estimaciones son las originales, hechas para el núcleo; la revisión de la Entrega 1 las señaló como optimistas y lo fueron: el backend, además del flujo `create`/`prepare`/`complete`, terminó repartido en varios cambios propios (validación de certificados FIRDOC-20, webhooks FIRDOC-24, sello de tiempo FIRDOC-7, base PostgreSQL FIRDOC-31), cada uno con su ticket en Jira._

**Ticket 1 — Backend: flujo de firma diferida (`create` / `prepare` / `complete`)**

- **Descripción**: implementar los endpoints del flujo principal con el motor PAdES de `pyHanko` (firma interrumpida), la validación de confianza y la creación/vinculación de `Document` y `DocumentVersion`.
- **Tareas**:
  - Modelos `Document`, `DocumentVersion`, `SignatureRequest` y `SigningChallenge` + migración Alembic.
  - Resolución de documento: si llega `document_id`, reutiliza el `Document`; si llega `document_base64` (+ `external_document_id`), crea `Document` y su `DocumentVersion` inicial (`origin: uploaded`).
  - Interfaz `SignatureProvider` (Protocol) y clases `TokenAgentProvider` y `LocalPAdESProvider`, compartiendo el servicio de preparar/completar.
  - Servicio de validación: cadena hasta las anclas de `backend/trust/`, vigencia, revocación (CRL/OCSP) y CUIL del certificado.
  - `prepare`: reservar espacio de firma (16–32 KB), calcular el hash de los atributos firmados con la API de firma externa de pyHanko y guardar el desafío (un solo uso, con vencimiento, atado a la sesión).
  - `complete`: verificar el desafío, incrustar la firma como actualización incremental, agregar sello de tiempo y revocación (B-LT si hay TSA configurada), verificar el resultado, crear la `DocumentVersion` `signed`, actualizar `Document.current_version_id` y exponer `download_url`.
  - Registro de eventos de auditoría (`created`, `prepared`, `signed`, `failed`) y envío del webhook.
- **Criterios de aceptación**: dado un PDF válido, `create` devuelve `201`; con un certificado de prueba válido `prepare` devuelve el hash y con uno revocado, de otra AC o con otro CUIL lo rechaza; `complete` produce un PDF con firma PAdES verificable por una herramienta independiente, descargable y registrado como nueva versión vigente sin alterar la anterior; reutilizar un desafío devuelve `409`.
- **Estimación**: 14h.

**Ticket 2 — Frontend: widget embebible de firma (React, iframe)**

- **Descripción**: construir la SPA React que se sirve en `signing_url` y que un sistema integrador embebe vía `<iframe>`, y que coordina el servidor con el agente local.
- **Tareas**:
  - Pantalla de selección de método y de certificado (consulta `GET /certificates` al agente), con estados de error claros (agente no instalado, token ausente).
  - Orquestación: `prepare` → agente `/sign` → `complete`, con estados "validando", "firmando", "firmado", "error".
  - Comunicación `postMessage` con la ventana padre al completar.
  - Cabeceras de seguridad (`frame-ancestors`) validadas contra `allowed_origins` del integrador.
  - Ejemplo de iframe con `allow` (red local), `sandbox` y `referrerpolicy`, con prueba que verifica los atributos.
- **Criterios de aceptación**: embebido en una página Angular de prueba, el flujo completo (elegir certificado → confirmar → estado firmado) funciona dentro del iframe sin recargar la página padre, usando un token de software.
- **Estimación**: 10h.

**Ticket 3 — Base de datos: esquema inicial con Alembic**

- **Descripción**: modelar y migrar el esquema relacional inicial (`IntegratingSystem`, `Document`, `DocumentVersion`, `SignatureRequest`, `SigningChallenge`, `SignatureBatch`, `Signer`, `Certificate`, `AuditEvent`, `WebhookDelivery`), incluyendo `Document.signing_status` y `signature_deadline`.
- **Tareas**:
  - Definir modelos SQLAlchemy con las relaciones y restricciones de la sección 3.
  - Migración inicial Alembic + script de seed (un sistema integrador de prueba, un documento con dos versiones de ejemplo, un certificado demo).
  - Restricción a nivel de base de datos que impida `UPDATE`/`DELETE` sobre `audit_event` y `document_version` (trigger o rol de aplicación sin esos permisos).
  - Índice único por `(document_id, version_number)` en `document_version` y restricción de un solo uso sobre `signing_challenge.consumed_at` (trigger; el consumo atómico lo hace `complete`, Ticket 1).
  - Referencia circular `document.current_version_id` ↔ `document_version.document_id`: la FK del puntero se crea después de ambas tablas (`use_alter`) y la columna es nullable.
  - `CHECK` para que cada `audit_event` referencie una solicitud o un lote, pero no ambos.
- **Criterios de aceptación**: `alembic upgrade head` crea el esquema completo; un intento de `UPDATE`/`DELETE` sobre `audit_event` o `document_version` falla explícitamente; actualizar `Document.current_version_id` no requiere tocar ninguna fila de `document_version`.
- **Estimación**: 7h.

**Ticket 4 — Agente local (Firmadoc Agent)** _(detallado tras la revisión de la Entrega 1: el criterio de aceptación del Ticket 2 depende de él)_

- **Descripción**: aplicación Python que corre en la PC del firmante y es la única pieza que habla con el token; no se conecta al servidor (el widget hace de intermediario). Contrato en `docs/agent-contract.md`.
- **Tareas**:
  - Servidor HTTP que escucha **solo** en `127.0.0.1`, valida la cabecera `Origin` contra `allowed_origins` y responde las cabeceras de acceso a red local que exige Chrome/Edge 142+.
  - `GET /certificates`: lista los certificados públicos del token (PKCS#11 con `python-pkcs11`), sin pedir el PIN.
  - `POST /sign`: recibe los hashes y los nombres de los documentos, muestra la ventana de confirmación (tkinter), pide el PIN **una sola vez** aunque sea un lote, firma solo los hashes y devuelve las firmas. Un PIN incorrecto no se reintenta solo (para no bloquear el token) ni se registra.
  - Token de software (`--software-token`) para desarrollo y demostración sin hardware.
  - `diagnose`: comprueba que la biblioteca PKCS#11 carga y lista los certificados, sin PIN.
  - Empaquetado para Windows con PyInstaller e instalación por script (`agent/packaging/`).
- **Criterios de aceptación**: con SoftHSM, `GET /certificates` devuelve el certificado de prueba y `POST /sign` devuelve una firma que el servidor incrusta y verifica (`agent/tests/test_agent_pkcs11.py`, `tests/test_agent_e2e.py`); un pedido desde un origen no permitido se rechaza; cancelar la ventana o errar el PIN no firma nada; el flujo completo dentro del iframe funciona con el token de software (`tests/e2e/test_widget_e2e.py::test_firma_con_token_dentro_del_iframe`), que es el criterio del Ticket 2.
- **Orden**: después del Ticket 1 (necesita `prepare`/`complete`) y antes de cerrar el Ticket 2. La prueba con token físico y la firma del instalador quedan fuera del criterio de aceptación.
- **Estimación**: 12h.

---

## 7. Pull Requests

Todo el trabajo se hizo con OpenSpec (propuesta, especificación, diseño y tareas por cambio, archivados en `openspec/changes/archive/`) y se registró en Jira (proyecto FIRDOC). La entrega no usa pull request: se envía el enlace a la rama (`final-project-AFC` para la entrega final), que conserva el historial completo. Estos son los cambios con su commit:

| Cambio | Jira | Commit |
|---|---|---|
| Esquema inicial de la base y estructura del backend | FIRDOC-28 | `88b98dc` |
| Flujo de firma diferida con proveedor propio | FIRDOC-29, 6, 23 | `c0e5ecb` |
| Proveedor token, validación de certificados y contrato con el agente | FIRDOC-20 | `d3612ee` |
| Firmadoc Agent (PKCS#11) | FIRDOC-21 | `dc6f29b` |
| Widget de firma embebible (React) | FIRDOC-30 | `6b92c35`, `3f1f73c` |
| Webhooks al integrador | FIRDOC-24 | `5e75c0d` |
| Firma en lote (servidor) | FIRDOC-22 | `604ba67` |
| Estados, firmantes y verificación de documentos | FIRDOC-25, 26, 13 | `672f00f` |
| Panel de administración, anclas de confianza y rotación de certificado | FIRDOC-14, 15, 27 | `1cb10cc` |
| Sello de tiempo PAdES con TSA configurable | FIRDOC-7 | `6dd475f` |
| Firma remota con servicio simulado | FIRDOC-9, 10 | `2bb8854` |
| Elección del método de firma desde el widget | FIRDOC-12 | `effd440` |
| Base de datos real PostgreSQL con los PDF en la base | FIRDOC-31 | `4a96c1a` |
| Modo real para operar con token físico | FIRDOC-32 | `bf8c107` |
| Carga de PDF y sección «Firmar documento» | FIRDOC-44, 45 | `f045048` |
| Firma en lote y selección de método en el widget | FIRDOC-34, 35 | `9325430` |
| Modo demostración | FIRDOC-46 | `de0ec36` |
| Panel: origen, custodia como historia e integradores | FIRDOC-36, 37, 38 | `2ee61d0` |
| README alineado con el código, capturas y flujos a probar | FIRDOC-40, 41 | `2d4668a` |
| Panel en Angular + PrimeNG servido en `/panel` | FIRDOC-47 | `8eabc11`, `75eb5a6` |
| Firma con token de prueba en la demo y ventana de PIN mínima | FIRDOC-48, 51 | `3c2d4df`, `923636c` |
| Firma con el token físico desde la demo | FIRDOC-49, 50 | `63d30df`, `1d2b051` |
| Caché de CRL en la validación de certificados | FIRDOC-52 | `f2295e6` |
| Descarga con el nombre original y PDF de la demo en la base | FIRDOC-53, 54, 55 | `1fe0c08`, `9d380d7`, `dcefd18` |
| Firma remota simulada en la demo, en ventana emergente | FIRDOC-56, 59 | `c92655a`, `794705e` |
| Ventana emergente como modo alternativo del widget | FIRDOC-57 | `fb4f275` |
| Widget integrado al diálogo del panel | FIRDOC-58 | `3a02b32`, `ef00c6f` |
| Migración del código al repositorio de entrega (Entrega 2) | FIRDOC-60 | `628b5c4`, `31ba622` |
| Contrato OpenAPI versionado y prueba de cobertura de rutas | FIRDOC-61 | `9776fbc` |
| README y prompts.md: ajustes tras la revisión de la Entrega 1 y backlog de Jira | FIRDOC-62 | `9776fbc`, `c52b205`, `ec63ad1` |
| Panel Angular: menú lateral responsive, tablas y widget de firma como tarjeta | FIRDOC-64 | `8dee0ad` |
| Imagen Docker del servidor, demo en contenedores y pipeline endurecido | FIRDOC-65 | `61cd53c`, `fed3a26` |
| Registros estructurados, SLO de firma y auditoría de dependencias | FIRDOC-66 | `b1feb10` |
| Niveles de la suite y lectura de cobertura; accesibilidad del panel y catálogo de interfaz | FIRDOC-67, 68 | `71e90a3` |
| Panel Angular: paleta azul, logo de firma y avisos como advertencia | FIRDOC-69 | `04bcc96` |
