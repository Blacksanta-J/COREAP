# COREAP

Portal COREAP — a static web portal for the GCBA "Dirección de Carrera Docente" (teacher career management). It is a collection of self-contained HTML pages with no build step, no package manager, and no server-side code.

## Structure

- `index.html` — portal home; navigation hub linking to the module pages below.
- `login.html` — login (email `@bue.edu.ar` + DNI against preloaded users).
- `admin-usuarios.html` — admin panel to preload users and assign roles.
- `admin-roles.html` — admin panel to choose which modules each role can see.
- `auth.js` — client-side auth, roles, and permissions.
- `actopublico_final.html` — "Acto Público" module (rules/priorities/escalafones).
- `seguimiento_final.html` — "Seguimiento" module (expediente tracking).
- `clasificacion_final.html` — "Clasificación" module (scoring/listados).
- `Elevador.html` — "Eleves Acto Publico".
- `Elevador-Control.html` — "Eleves Concursos" (client-side spreadsheet processor titled "Procesador de Vacantes").
- `Control-POF.html` — "Control POF": cruzá archivo POF (filtro CARACTER=TITULAR) con un segundo listado de docentes por documento, cargo y asignatura (sin ID PLAN / COD ESPECIALIDAD); Excel de coincidencias / no coincidencias en formato POF.
- `Impactar-Memos.html` — "Impactar Memos": cruzá una base de datos con un listado de memos por DNI y cargo; actualizá los campos mapeados y descargá un Excel en formato de base (hoja Modificados + hoja Memos sin coincidencia).
- `Listados-Disponibles.html` — "Listados de disponibles": horas disponibles renombra el listado cargado (Documento→DNI, Area→AREA, Codigo de Cargo→Codigo de Cargo, Cargo→DESCRIPCION DE CARGO, Turno→Turno, HS→horas, Codigo de Establecimiento→ID ESTABLECIMIENTO). El panel Disponibles cruza ese archivo con el listado de titulares por DNI y código de cargo: deja solo los titulares que coinciden y, si falta alguno, agrega el registro con DNI y código de cargo copiados y el resto de columnas en 1.
- `Listados-Secundaria-Aprende.html` — "Listados Secundaria Aprende": el primer archivo trae DNI, CARGO y NOMBRE. Se cruza con el listado de titulares por DNI y código de cargo (la columna CARGO del primer archivo). El Excel sale con las columnas del listado de titulares y solo las filas que coinciden; si falta un par, se agrega el registro con DNI, cargo y nombre copiados y el resto de columnas en 1. Si la persona está, se conserva el nombre del listado de titulares.
- `Procedimientos.html` — "Procedimientos": calendario de tareas por equipo. Un admin configura tipos (Concurso, Listado), subtipos (Traslado, Acumulación, Ingreso, Secundaria Aprende) y el paso a paso de cada uno, con el rol responsable. Al crear un evento se copian esos pasos, se puede asignar una persona y se cargan fecha de inicio y fecha de fin: el procedimiento aparece en el calendario todos los días de ese período. Uno que ya tenía una sola fecha sigue en ese día. Se pueden encadenar al crearlas o relacionando dos que ya existen: la siguiente empieza N días después del fin de la anterior, se corre sola si esa fecha se atrasa, y sus pasos se habilitan recién cuando la anterior tiene todos los pasos marcados. En el tablero cada equipo marca sus pasos y ve el estado de los demás sin poder cambiarlos. Si el paso está asignado a una persona, lo marca esa persona. Un admin puede marcar cualquiera; con Ver el portal como ve el tablero de ese equipo. El catálogo se guarda en Firestore `config/procedimientos_catalog` y los eventos en `procedimientos_eventos` (hay que publicar `firestore.rules`). Cada variante de Concurso (Traslado, Acumulación, Ingreso, Secundaria Aprende, y las que se agreguen después) viene con el mismo recorrido: APEL arma el listado y las vacantes, Legales saca la nota y Concursos carga los movimientos. Si una variante de Concurso quedó sin pasos, se completa al abrir la página. Arriba hay un resumen (en curso, vencidos, en espera, próximos, completos y pasos para marcar) que lleva al tablero filtrado. Calendario y tablero comparten filtros (búsqueda, tipo, solo con pasos para marcar). En el calendario cada procedimiento es una barra continua con el color de su variante (máximo 3 por día, el resto en "+N más"), y al tocar un día se ve la lista de ese día. El tablero agrupa por estado (Vencido = pasó la fecha de fin sin completar), muestra el próximo paso, pliega los completos y descarga un CSV para Excel con un renglón por paso. Un admin edita un procedimiento ya creado con **Editar pasos, tipo y variante**: agrega, quita, ordena y cambia texto, equipo y persona de cada paso, cambia tipo y variante (al cambiar de variante toma sus pasos y conserva lo marcado si el paso queda en la misma posición y es del mismo equipo), trae los cambios de la guía y corrige si un paso está hecho, quién lo marcó y la fecha. En Configuración, **Aplicar a los ya creados** pasa los pasos de la variante a los procedimientos de esa variante que no están completos: actualiza texto y equipo, agrega los nuevos, quita los que no están marcados y deja los marcados. Los pasos se emparejan por id y, si no coincide, por posición y equipo.
- `Formato-Horarios-IDPOF.html` — "Formato Horarios x IDPOF": agrupá filas con el mismo Id. POF (columna L día, M desde, N hasta) en una sola celda `LU-18:15-23:15|MA-18:15-23:15|…`.
- `Base-Dotacion-Cobertura.html` — "BASE DOTACION - COBERTURA": limpiá la base (sacá las 2 primeras filas, filtrá AREA ESCOLAR, descartá terciaria, BEDEL e IFTS, y filas duplicadas).

Each page is fully self-contained: CSS lives in inline `<style>` blocks and JS in inline `<script>` blocks (except shared `auth.js`). Third-party libraries (e.g. `xlsx`, Google Fonts) load from CDNs at runtime, so an internet connection is needed for full functionality of the processor pages.

## Auth & roles

- Login with Google (same pattern as https://actopublico.bue.edu.ar/login): button **Ingresá con tu cuenta @bue.edu.ar**.
- Only preloaded users with `@bue.edu.ar` email can enter after Google auth.
- Configure `googleClientId` in `auth-config.js` (Google Cloud OAuth Web Client ID; add the portal URL as authorized JavaScript origin).
- Roles: **Admin**, **APEL**, **Concursos**, **Listados**, **Legales**, **Usuarios**. Defaults: Admin (all + manage users/roles), APEL (Eleves Acto Público, POF APEL, Impactar Memos, Procedimientos + Manuales), Concursos (Eleves Concursos, Formato Horarios x IDPOF, BASE DOTACION - COBERTURA, Procedimientos + Manuales), Listados (Control POF, Impactar Memos, Formato Horarios x IDPOF, BASE DOTACION - COBERTURA, Listados de disponibles, Listados Secundaria Aprende, Procedimientos + Manuales), Legales (Procedimientos + Manuales), Usuarios (Manuales only).
- An Admin can change which modules each role sees from **Permisos de roles** (`admin-roles.html`). The matrix is stored in `localStorage` and in Firestore `config/role_permissions` (requires published rules). Admin modules (Usuarios, Permisos de roles, Log) stay locked to Admin.
- Manuales = Acto Público, Clasificación, Estatuto, Cronograma.
- Seed admin: `jonathanalejandro.perez@bue.edu.ar` / DNI `00000000` (DNI is for the user registry; change from Usuarios panel).
- An Admin can preview the portal as another role from the user menu (**Ver el portal como**). The choice is stored in `portal-role-preview-v1` and only changes what that browser shows; the account stays Admin and logout clears the preview.
- User store and session live in browser storage (`localStorage` / `sessionStorage`) — suitable for an internal static portal; not a hardened server-side auth system.

## Cursor Cloud specific instructions

- There are no dependencies to install and nothing to build — this is a pure static HTML site. There is no lint/test/build tooling in the repo.
- To run it, serve the repo root with any static file server and open `index.html`. Example: `python3 -m http.server 8000` (run from the repo root), then browse `http://localhost:8000/index.html`. Opening the files via `file://` also works, but a server is closer to the real deployment and avoids any path/CORS surprises.
- The `Elevador.html`, `Elevador-Control.html`, `Control-POF.html`, `Impactar-Memos.html`, `Formato-Horarios-IDPOF.html`, `Base-Dotacion-Cobertura.html`, `Listados-Disponibles.html` and `Listados-Secundaria-Aprende.html` processors load the `xlsx` library from a CDN and process user-uploaded `.csv`/`.xls`/`.xlsx` files entirely in the browser; testing their full flow requires uploading a spreadsheet.
