# Portal de seguimiento · Mejora NPS WLAN

Portal web de Sipnology para dar seguimiento a las iniciativas de mejora NPS de la red WLAN de BBVA.

- **Inicio de sesión** con usuario y contraseña propios del portal.
- **Tablero ejecutivo**: las 7 iniciativas con métrica inicial, actual y objetivo, estado y tendencia. Incluye modo presentación (pantalla completa, sin controles de edición).
- **Detalle por iniciativa**: gráfica semanal contra el objetivo, valor al negocio, impacto esperado, hitos, bitácora de avances y metodología.
- **Captura semanal** (mDNS): cada ingeniero registra las métricas de la semana con su detalle, sede y enlace de evidencia. Un registro por iniciativa por semana.
- **Captura diaria o por caso**: Homologación de QoS WLAN (solo por archivos), Monitoreo proactivo 2.0, Recorridos proactivos, Rediseño WLAN y Monitoreo proactivo se registran dentro de su iniciativa; su total semanal se calcula solo.
- **Usuarios y roles**: administrador, ingeniero (captura) y solo consulta.
- **Exportación** de todos los avances a CSV.

## Recorridos proactivos (captura diaria)

La iniciativa "Recorridos proactivos" se captura por día en la sección **Recorridos**:

- Cada recorrido lleva fecha, hora (automática y editable), sede, piso, área, SSID y ejecutor (el usuario que inició sesión).
- 20 pruebas por recorrido, cada una con evidencia obligatoria. Con **Carga rápida** se suben varias fotos a la vez: el portal las lee con OCR, identifica la prueba y carga los resultados. Lo que no pueda leer se captura a mano y la evidencia queda guardada.
- Las lecturas dudosas del OCR quedan marcadas como "Revisar lectura" y no dejan completar el recorrido hasta que el ingeniero las confirme o corrija.
- Los resultados se colorean con los umbrales (bueno, regular, alarmante) definidos en `public/js/pruebas.js`.
- Solo el ejecutor o un administrador puede modificar un recorrido. El administrador puede capturar a nombre de otro ingeniero y reasignar el recorrido; todo queda en la trazabilidad.
- Sedes, pisos y áreas se pueden agregar a mano; el portal avisa si ya existe uno igual o parecido.
- El tablero muestra el avance diario, los valores mínimo, promedio y máximo por indicador, y la matriz de recorridos. Se exporta a **PDF** (botón "Exportar a PDF", que usa la impresión del navegador en horizontal) y a **CSV** para Excel.
- El indicador "Recorridos por semana" se calcula con los recorridos completos de cada semana.

**OCR.** Usa Tesseract instalado en el servidor (la imagen de Docker ya lo incluye en español e inglés). Si no está instalado, el portal funciona igual con captura manual. Las evidencias se guardan en `data/evidencias/`: unos 3 MB por recorrido completo. Vigila el espacio del disco y amplíalo cuando haga falta.

**Actualizar desde la versión anterior.** Sube todos los archivos al mismo repositorio; al arrancar se crean las tablas nuevas y el catálogo de sedes y pisos sin tocar usuarios, avances ni hitos existentes.

## Rediseño WLAN (seguimiento diario)

Dentro de la iniciativa "Rediseño WLAN sedes centrales y divisionales" hay un tablero diario de usuarios y utilización de canal por AP:

- **Carga de Excel:** el ingeniero sube el "Reporte de canal de utilización" (.xlsx, una hoja por sede). El portal extrae las lecturas, las valida y muestra un resumen antes de guardar. Se puede subir el archivo completo cada día: solo se agregan las lecturas nuevas y se avisa de las que cambiarían de valor.
- **Plantilla de captura:** `public/descargas/plantilla-rediseno-wlan.xlsx` (se descarga desde el portal). Una fila por AP y hora, con lista de AP, validaciones y colores. El portal también acepta el reporte anterior por sede; las hojas se asocian a su sede por sus AP, aunque cambie el nombre de la hoja.
- **Captura manual:** sede, fecha, hora y los valores de cada AP. Los valores muy por encima de lo habitual piden confirmación.
- **Validación:** usuarios no numéricos o negativos, utilización fuera de 0 a 100%, porcentajes sin formato, fechas futuras o repetidas, bloques sin fecha, AP repetidos o con nombre parecido a uno existente, sedes nuevas.
- **Métrica y colores:** usuarios por AP: bueno menos de 30, regular de 30 a 37, alarmante más de 37 (constante `UMBRALES` en `rediseno.js`). La utilización de canal se muestra pero no forma parte de la métrica.
- **Tablero:** periodo editable (dos semanas por defecto), hallazgos automáticos, estadística general y por sede, tendencias y matriz de pico diario por AP.
- **Exportación:** PDF (impresión del navegador) e imagen PNG por sede.
- **Trazabilidad:** cada carga queda con el ingeniero, la fecha y la hora; un administrador puede deshacerla.
- El indicador semanal de la iniciativa es el promedio de usuarios por AP de todas las lecturas de la semana.

El histórico inicial (`seed-rediseno.json`) se carga solo cuando el portal no tiene lecturas.

## Monitoreo proactivo de indicadores clave (por caso)

Cada usuario o equipo revisado en Meraki es un caso (`mon_casos`, con su historial en `mon_seguimiento`):

- Página por pestañas: **Resumen para BBVA** (métrica del periodo, embudo, resultado por sede, causas y AP, tendencia semanal), **Casos**, **Pendientes de seguimiento** y **Acerca de la iniciativa**. Todo el Resumen respeta los filtros de fecha y sede.
- **Registrar caso** abre un panel lateral para capturar un caso a la vez; también acepta renglones pegados de Meraki, Excel o chat y los presenta uno por uno.
- El estado se propone a partir del comentario (`estadoDe` en `public/js/monitoreo-comun.js`, compartido con el servidor). Los usernames se comparan con los ya registrados para no duplicar personas.
- **Importar histórico** (administrador): carga una sola vez el Excel de seguimiento anterior (una hoja por sede), con vista previa, corrección de fechas y sin duplicar.
- Exportación: PDF del Resumen y CSV de casos.

## Debugging periódico de firmware (retirada en la versión 3.26)

La iniciativa ya no aparece en el portal. Sus tablas (fw_*) y evidencias se conservan en la base.

- **Análisis de firmware:** cada Known Issue de la versión objetivo se registra con su impacto (bajo 1, medio 2, alto 3 puntos; crítico bloquea) y si aplica a nuestros modelos. El portal recomienda *migrar*, *piloto* (un alto aplicable o 5 puntos o más) o *no migrar* (un crítico aplicable). Un administrador puede aprobar el resultado de un piloto.
- **Actualizaciones:** asistente de 5 pasos (datos, antes, durante, después y resumen) con checklist, AP actualizados contra alcance, evidencia de conectividad (imagen o PDF, en `data/firmware/`) e impacto posterior. Requiere un análisis aprobado de la misma sede, modelo y firmware objetivo; sin él, solo un administrador registra una excepción justificada.
- **Reportes de fallos:** tipo, subtipo, patrón, severidad, estado de investigación con historial, impacto y alcance. Con 4 reportes del mismo tipo y patrón en 30 días aparece una advertencia de posible bug. Cada actualización instalada queda 30 días en seguimiento.
- Los indicadores de la iniciativa (defectos activos y % de fallas evaluadas) se calculan solos con los reportes. Catálogo de sedes propio en `public/js/firmware-comun.js`.

## Monitoreo proactivo de indicadores clave 2.0 (conexiones)

- Indicador: % de conexiones exitosas a BBVA_GLOBAL y BBVA = suma de exitosos ÷ suma de dispositivos (ponderado). Inicial 91.3 % (semana del 26 al 30 oct 2026), objetivo 95 %.
- Lecturas diarias por sede y SSID (Torre Reforma, Parques Polanco, Tecnoparque, Murano, Toreo, Guadalajara y Tijuana): dispositivos, exitosos, fallidos e ID Authentication 12303. En investigación = fallidos − 12303.
- Carga por Excel (una hoja por sede, como el ejercicio de Reforma y Polanco) con vista previa, o captura de un día en el portal. Cada carga se puede deshacer.
- El universo en investigación se atiende caso por caso (causa, estado, acción e historial).
- Reporte ejecutivo en PDF (composición, resultado por sede, trazabilidad semanal y foco en investigación) y CSV semanal, diario y de casos.

## Requisitos

- Node.js **22.13 o superior**. No requiere `npm install`: no tiene dependencias externas.
- Los datos se guardan en un archivo SQLite dentro de `data/`.

## Arranque

```bash
cp .env.example .env      # opcional: ajusta puerto y contraseña inicial
npm start
```

Abre `http://localhost:3000`. La primera vez se crea el usuario `admin`; su contraseña temporal aparece **una sola vez en la consola** (o es la que definas en `ADMIN_PASSWORD`). El portal obliga a cambiarla en el primer acceso.

Después, entra a **Usuarios** y da de alta a cada ingeniero con una contraseña temporal; cada quien define la suya al entrar.

### Alta masiva de usuarios

Con un CSV de columnas `usuario,nombre,rol,contrasena_temporal` (roles: `admin`, `ingeniero`, `consulta`):

```bash
npm run usuarios -- usuarios.csv
```

Los usuarios que ya existen se omiten y cada persona debe cambiar su contraseña temporal al entrar. Si lo ejecutas antes del primer arranque, el portal ya no crea el usuario `admin` genérico. Con Docker: `docker cp usuarios.csv portal-nps:/tmp/` y `docker exec portal-nps node --disable-warning=ExperimentalWarning crear-usuarios.js /tmp/usuarios.csv`. Elimina el CSV al terminar.

### Con Docker

```bash
docker build -t portal-nps .
docker run -d --name portal-nps --restart unless-stopped -p 3000:3000 \
  -v portal-nps-data:/app/data -e ADMIN_PASSWORD='cambia-esta-clave' portal-nps
```

### En Render (sin servidor propio)

El archivo `render.yaml` describe el servicio: contenedor Docker, disco persistente de 1 GB en `/app/data` y HTTPS incluido. Sube esta carpeta a un repositorio privado de GitHub (sin `usuarios.csv`), y en Render elige **New > Blueprint**, selecciona el repositorio y define `ADMIN_PASSWORD`. Después entra como `admin` y usa **Usuarios > Alta masiva** para pegar la lista de cuentas.

## Puesta en producción

1. **Usa HTTPS.** Publica el portal detrás de un proxy inverso (Nginx, Caddy o el balanceador de la nube) con certificado, y define `COOKIE_SECURE=1` y `TRUST_PROXY=1`.
2. **Respalda `data/portal.db`** (junto con `portal.db-wal` si existe). Es toda la información del portal.
3. Mantén el servicio activo con systemd, PM2 o Docker.

Ejemplo mínimo para Nginx:

```nginx
location / {
  proxy_pass http://127.0.0.1:3000;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-For $remote_addr;
  proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Variables de entorno

| Variable | Valor por defecto | Uso |
|---|---|---|
| `PORT` | `3000` | Puerto del servidor |
| `HOST` | `0.0.0.0` | Interfaz de escucha |
| `DATA_DIR` | `./data` | Carpeta de la base de datos |
| `ADMIN_USER` | `admin` | Usuario administrador inicial (solo primer arranque) |
| `ADMIN_PASSWORD` | aleatoria | Contraseña temporal del administrador inicial |
| `COOKIE_SECURE` | `0` | `1` para enviar la cookie de sesión solo por HTTPS |
| `TRUST_PROXY` | `0` | `1` si hay un proxy inverso delante |
| `SESSION_HOURS` | `12` | Duración de la sesión |

## Seguridad incluida

- Contraseñas con hash scrypt y sal por usuario; mínimo 10 caracteres.
- Sesión en cookie `HttpOnly` + `SameSite=Strict`; los tokens se guardan con hash.
- Bloqueo de 15 minutos tras 5 intentos fallidos de acceso.
- Permisos validados en el servidor en cada operación.
- Bitácora de auditoría (tabla `audit`): accesos, capturas, ediciones, cambios de metas y de usuarios, con el valor anterior.
- Cabeceras CSP, `X-Frame-Options` y `nosniff`. Sin recursos de terceros: funciona en redes sin salida a internet.

Antes de exponerlo a internet conviene una revisión de seguridad propia, como con cualquier aplicación nueva.

## Cómo se calculan los estados

| Estado | Regla |
|---|---|
| Objetivo cumplido | El valor actual cumple la métrica objetivo |
| En progreso | Hay objetivo, aún no se cumple y el valor mejora respecto al inicial |
| Requiere atención | Hay objetivo y el valor no mejora respecto al inicial |
| Dentro de criterio / Evaluar rediseño | Indicadores con umbral en lugar de objetivo (usuarios por AP: 37) |
| Mejora vs. inicial | Indicadores sin objetivo numérico que mejoran respecto al inicial |

## Datos iniciales

`seed.js` contiene las 6 iniciativas originales tal como aparecen en la presentación "Actividades Mejora WLAN - NPS" (octubre 2026): métricas inicial y objetivo, textos, hitos y un primer registro con la "métrica actual" del documento, asignado a la semana del 28 de septiembre de 2026. Solo se carga cuando la base está vacía; Monitoreo proactivo 2.0 se agrega al arrancar si no existe (y queda primera); Encuestas a usuarios finales quedó retirada en la versión 3.24 (sus datos siguen en la tabla enc_encuestas). Las métricas inicial y objetivo se editan después desde el portal (administrador, en el detalle de cada iniciativa).

Para agregar una iniciativa nueva, añade su definición en `seed.js` antes del primer arranque, o inserta la fila en la tabla `initiatives`.

## Estructura

```
server.js            servidor, API, sesiones y base de datos
recorridos.js        recorridos diarios, evidencias y OCR
rediseno.js          rediseño WLAN: lecturas diarias, carga de Excel y validación
rediseno-formato.js  lectura del reporte de Excel de rediseño
xlsx-lite.js         lector mínimo de archivos .xlsx (rediseño y monitoreo)
monitoreo.js         monitoreo proactivo: casos, seguimiento, pendientes e importación
conexiones.js        monitoreo proactivo 2.0: lecturas diarias de conexiones, carga de Excel y casos en investigación
qos.js               homologación de QoS WLAN: lectura de respaldos (.zip, .txt, .xlsx), cortes, objetivos y exportaciones
firmware.js          debugging de firmware (iniciativa retirada; se conserva para no perder datos)
seed.js              definición inicial de iniciativas
seed-rediseno.json   histórico inicial de rediseño
crear-usuarios.js    alta masiva de usuarios desde CSV (npm run usuarios)
public/              login, aplicación, estilos, gráficas, imágenes y plantilla
  js/app.js          tablero, iniciativas, captura semanal, usuarios
  js/*-comun.js      reglas compartidas entre navegador y servidor
data/                base de datos y evidencias (se crea al arrancar; no se sube a GitHub)
```

### Reportes de detalle Abaton e ISE (v3.25)

En Monitoreo 2.0 → Registro diario → «Cargar reportes Abaton / ISE» se suben uno o varios .xlsx a la vez; el portal reconoce el formato, la sede y el día:

- **Abaton (equipos sin conexión, `Polanco_26102026.xlsx`)**: un renglón por dispositivo con falla. Valida contra los fallidos y 12303 de la lectura diaria, separa 12303 del universo en investigación y crea o actualiza un caso por sede+MAC con prioridad (alta, media o baja), categoría, días y fallos. Al recargar el mismo día se reemplaza el detalle y los casos conservan su seguimiento.
- **ISE (RADIUS Authentications, `REPORTE_ISE_26_Octubre_Polanco.xlsx`)**: eventos fallidos resumidos por código, piso y AP. ISE corta a las 21:00, así que el archivo de un día trae eventos de la noche anterior.

El reporte ejecutivo agrega la sección «Análisis de detalle» (composición, recurrencia, códigos de ISE, pisos y AP). Tablas nuevas: cx_dispositivos, cx_ise_codigo y cx_ise_lugar (aditivas).

## Homologación de QoS WLAN (v3.26)

Primera iniciativa del tablero. Mide la pérdida de paquetes en las interfaces de switch que conectan a un AP, con la política `2P2Q1T_APs` (Voice, Video, Signaling y class-default).

- **Indicador:** % de interfaces hacia AP sin pérdida en Voice, Video ni Signaling, con cero tolerancia (cualquier byte descartado cuenta). class-default se muestra como referencia.
- **Métrica inicial:** sale de la línea base (archivos tomados antes de QoS): % de interfaces sin ningún drop. **Objetivos mensuales** editables por el administrador (Acerca de la iniciativa → Editar objetivos) y **seguimiento semanal**.
- **Solo por archivos:** botón «Cargar archivos». Acepta el .zip completo de respaldos, .txt (`Backup_QoS_IP_HOSTNAME.txt` o salida de consola con `show platform hardware fed [switch] active qos queue stats interface X`) y .xlsx (Hostname, Interfaz y Salida FED; o una hoja por sede con AP, Puerto y Drops, solo para la línea base). Se revisa antes de guardar y se elige la fecha de corte y el tipo (línea base o seguimiento semanal).
- **Cálculo semanal:** si el contador del switch no se reinició, la pérdida de la semana es el contador actual menos el de la carga anterior; si se reinició (baja algún contador de drops o más de una cola), el contador actual. Los contadores de enqueue del FED dan la vuelta en 2^36 bytes (≈ 68.7 GB): si solo baja una cola, se suma la vuelta y no se toma como reinicio (v3.26.1).
- **Validaciones al cargar (v3.26.1):** se rechaza el archivo cuyo prompt es de otro switch (falló el salto desde el pivote), el que repite un switch desde otra IP, y en un seguimiento las capturas con más de 4 días de antigüedad respecto a la fecha de corte. Una nueva captura de un switch reemplaza lo que ese switch tenía en el corte.
- **Sede** por el nombre del switch (TF, CO, MURANO, TOREO, Tecno, GDL, MTY, PUEBLA, LEON, TIJUANA). Las sedes sin pérdida se muestran primero.
- **Exportar:** presentación ejecutiva en PowerPoint (.pptx) y PDF, reporte en PDF y dos CSV (semanal por sede e interfaces del corte). El PowerPoint se genera en el navegador con PptxGenJS (`public/js/vendor/pptxgen.bundle.js`, licencia MIT).
- Tablas nuevas: qos_cortes, qos_lecturas, qos_cargas y qos_objetivos (aditivas). La iniciativa anterior «Homologación QoS en bancas remotas» se reemplaza; sus registros semanales dejan de mostrarse.

### Esquema de resultados en porcentaje (v3.27)

- **Indicador principal: reducción de la pérdida.** Se calculan los bytes perdidos por cada millón cursado (las cuatro colas, solo interfaces con dato de tráfico) y se comparan contra la línea base: `1 − (tasa del corte ÷ tasa antes de QoS)`. 0 % = igual que antes de QoS; 100 % = sin pérdida. Pesa por volumen: una interfaz que pierde 1 KB casi no lo mueve y una que pierde 9 MB sí.
- **Objetivos mensuales** de reducción en la tabla nueva `qos_metas` (semilla: 99 % al 31 dic 2026 y 99.5 % al 31 ene 2027, editables). `qos_objetivos` conserva los del indicador anterior y ya no se usa.
- **Indicadores de apoyo:** % de interfaces sin pérdida relevante (ninguna cola pierde 0.01 % o más); interfaces con pérdida en Voice, Video o Signaling (cero tolerancia) con su severidad (alta ≥ 0.1 %, media 0.01–0.1 %, mínima < 0.01 %) y recurrencia (también con pérdida en el corte anterior); sedes sin pérdida.
- **Por sede** la reducción solo se calcula si la línea base de la sede trae el tráfico cursado (las hojas de AP, puerto y drops no lo traen).
- La iniciativa pasa a la versión de definición `qos-wlan-2`: el tablero general muestra la reducción como KPI principal.

## Almacenamiento (v3.26.3)

Las evidencias de recorridos y de firmware y la base de datos viven en el disco de Render (`/app/data`). Si se llena, no se pueden guardar evidencias ni resultados.

- Cuando el disco está lleno, el portal responde «El almacenamiento del portal está lleno…» (HTTP 507) en lugar del error genérico, y lo registra en los logs como `ALMACENAMIENTO LLENO`.
- El administrador ve en el tablero un aviso cuando el disco pasa de 80 % (uso total y lo que ocupa cada parte). `GET /api/almacenamiento` (solo administrador) da el detalle.
- Para ampliarlo: en Render, el servicio → Disks → aumentar el tamaño (solo se puede aumentar). `render.yaml` ya propone 5 GB para servicios nuevos.
