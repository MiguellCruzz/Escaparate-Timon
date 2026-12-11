<p align="center">
  <img src="assets/banner.jpg" alt="Timón: Mi panel de gestión del negocio" width="100%">
</p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-estado-oscuro.png"><img src="assets/ui-estado-claro.png" alt="Estado: En uso a diario" height="44"></picture>
&nbsp;
<a href="https://miguellcruzz.github.io/Escaparate-Timon/assets/recorrido.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-video-oscuro.png"><img src="assets/ui-boton-video-claro.png" alt="Ver el vídeo" height="44"></picture></a>
&nbsp;
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-oscuro.png"><img src="assets/ui-boton-portfolio-claro.png" alt="Portfolio" height="44"></picture></a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Timón es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Timón en el escritorio y en el móvil" width="100%">
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-que-oscuro.png"><img src="assets/ui-titulo-que-claro.png" alt="Qué es" width="100%"></picture>

**Timón** · Mi panel de gestión del negocio. Clientes, proyectos, tareas, facturas, CRM y anuncios en un solo sitio, con lo que hay que hacer hoy.

<img src="assets/ui-ficha.png" alt="Mi papel: Idea, diseño y desarrollo. Cuándo: Noviembre 2026 – hoy. Contexto: Proyecto propio. Estado: En uso a diario." width="100%">

**El problema.** Llevaba clientes, cobros, tareas y anuncios en cinco sitios distintos: hojas de cálculo, notas, el banco y el Administrador de anuncios. Quería abrir una pantalla por la mañana y saber a quién llamar, qué cobrar y qué hacer.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-para-oscuro.png"><img src="assets/ui-titulo-para-claro.png" alt="Para qué sirve" width="100%"></picture>

<img src="assets/ui-para-que.png" alt="Yo, cada mañana: Abro «Hoy» y sé a quién cobrar, qué cliente se está enfriando, qué lead está sin contestar y qué tarea vence. Mis clientes: Reservan reuniones desde una página pública y rellenan cuestionarios sin tener cuenta. Las cuentas: Facturas con registro VeriFactu, gastos con la foto del tique, impuestos del trimestre y banco." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-video-oscuro.png"><img src="assets/ui-titulo-video-claro.png" alt="En vídeo" width="100%"></picture>

<p align="center">
  <a href="https://miguellcruzz.github.io/Escaparate-Timon/assets/recorrido.mp4"><img src="assets/recorrido.gif" alt="Recorrido por Timón" width="100%"></a>
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-Timon/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> Todas las capturas usan una cuenta de demostración con clientes y cifras inventados.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-hice-oscuro.png"><img src="assets/ui-titulo-hice-claro.png" alt="Qué hice" width="100%"></picture>

- **«Hoy»:** un motor de avisos que se recalcula cada madrugada (quién debe dinero, qué cliente se ha ido, qué lead está sin contestar) y un resumen cada lunes.
- **Todo el negocio en un sitio:** clientes con su puntuación, proyectos, CRM conectado al formulario de la web, presupuestos, facturas, gastos con foto del ticket y calendario con reservas de reuniones.
- **Tareas conectadas por MCP con mi asistente de IA:** propone crearlas o cerrarlas según lo que hablamos en cada sesión, y yo las acepto o las descarto.
- **Meta Ads:** el estado de cada cuenta con avisos de «pausar, vigilar o escalar», y el envío de facturas a VeriFactu preparado.
- **Seguridad:** acceso con doble factor y la misma seguridad por filas (RLS) que en Reserva360.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-arq-oscuro.png"><img src="assets/ui-titulo-arq-claro.png" alt="Arquitectura" width="100%"></picture>

```mermaid
flowchart LR
    F["Formulario<br/>de la web"] --> DB
    M["Asistente de IA<br/>por MCP"] <--> T["Tareas"]
    T --> DB
    A["App React + TypeScript<br/>en Vercel"] <--> DB[("PostgreSQL<br/>71 tablas · RLS")]
    CR["Tarea nocturna"] --> AV["Motor de avisos<br/>«Hoy»"]
    AV --> DB
    DB --> EF["18 Edge Functions"]
    EF --> X["Meta Ads · Google Calendar<br/>IA · VeriFactu"]
```

- **La pantalla «Hoy» no la escribo yo:** cada madrugada una tarea revisa facturas, clientes y leads y deja preparados los avisos del día.
- **Las tareas se conectan por MCP con mi asistente de IA:** propone crear o cerrar tareas y yo decido.
- **Reutiliza la base de Reserva360:** el mismo modelo de seguridad por filas y el acceso con doble factor.
- **Las integraciones viven en el servidor,** en Edge Functions, con las claves fuera del navegador.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-org-oscuro.png"><img src="assets/ui-titulo-org-claro.png" alt="Cómo está organizado" width="100%"></picture>

```text
src/modules/<sección>/   una carpeta por sección: páginas, componentes, lógica y acceso a datos
  finanzas/              dinero, IVA, numeración y totales
  verifactu/             huella, QR y XML de las facturas
  shared/                kit de interfaz, diseño, tema y cliente de la base
e2e/                     pruebas de Playwright y simulador de la base de datos
supabase/
  migrations/            esquema, seguridad por filas, funciones y tareas programadas
  functions/             Edge Functions, cada una con sus pruebas
  tests/                 pruebas SQL: aislamiento entre dueños, totales y avisos
  herramientas/          validar, ensayar y aplicar migraciones
integraciones/           conexión con el asistente de IA y formulario de leads para una web
```

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-tec-oscuro.png"><img src="assets/ui-titulo-tec-claro.png" alt="Tecnologías" width="100%"></picture>

<img src="assets/lenguajes.png" alt="Lenguajes del código: TypeScript 75,2 %, SQL 22,1 %, JavaScript 1,5 %, Python 0,6 %, Otros 0,6 %" width="100%">

<sub>Los totales y los avisos se calculan igual en SQL y en TypeScript, y hay pruebas que comprueban que coinciden.</sub>

<img src="assets/ui-tecnologias.png" alt="Con qué está hecho: React, TypeScript, Vite, Tailwind, shadcn/ui, Supabase, PostgreSQL, Recharts, Sentry, Vitest, Playwright, MCP, Vercel. Interfaz: React, TypeScript, Vite, React Router, Tailwind CSS, shadcn/ui, Recharts, PWA instalable. Datos y servidor: Supabase: PostgreSQL con seguridad por filas, Auth con doble factor, Storage, Vault, Realtime, tareas programadas y Edge Functions en Deno. Integraciones: Meta Ads y Google Calendar (solo lectura), IA para leer tiques y proponer tareas, servidor MCP propio, Resend para el correo. Facturación: VeriFactu: huella, QR y XML generados en el propio código; importes siempre en céntimos enteros. Calidad: Vitest, Playwright con la base de datos simulada y comprobación de accesibilidad, pruebas de las funciones y de las migraciones. Despliegue: Vercel con cabeceras de seguridad estrictas, GitHub Actions y copia de seguridad cifrada." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-trabajo-oscuro.png"><img src="assets/ui-titulo-trabajo-claro.png" alt="Cómo se trabaja" width="100%"></picture>

- **CI en cada push:** tipos, lint, reglas propias, sintaxis SQL, compilación, pruebas unitarias, ensayo de las migraciones en un Postgres real y pruebas de punta a punta.
- **Las migraciones se ensayan antes de aplicarse:** cada una tiene una guarda para no aplicarse dos veces y una prueba interna que se deshace sola.
- **Ramas con vista previa** en Vercel y paso a producción con pull request.
- **Plan de incidentes, lista de seguridad y registro de errores** en la raíz del proyecto.

**Seguridad**

- Registro cerrado y doble factor (TOTP) en el acceso.
- Cada fila tiene dueño y la base de datos lo impone con RLS.
- Las claves de terceros se guardan en Vault, nunca en el navegador ni en el repositorio.
- CSP estricta, HSTS y `noindex`: el panel no aparece en buscadores.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-cifras-oscuro.png"><img src="assets/ui-titulo-cifras-claro.png" alt="En cifras" width="100%"></picture>

<img src="assets/ui-cifras.png" alt="71 tablas en Postgres, con la seguridad de Reserva360 · 18 Edge Functions: IA, Meta Ads, Google Calendar, VeriFactu… · 24 pruebas de punta a punta con Playwright" width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-capturas-oscuro.png"><img src="assets/ui-titulo-capturas-claro.png" alt="Capturas" width="100%"></picture>

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Pantalla «Hoy»: lo facturado, lo pendiente de cobro, los objetivos y lo urgente"></td><td width="50%"><img src="assets/captura-2.jpg" alt="CRM de leads en columnas, de nuevo a ganado, con WhatsApp y notas en cada tarjeta"></td></tr>
  <tr><td align="center"><sub>Pantalla «Hoy»: lo facturado, lo pendiente de cobro, los objetivos y lo urgente</sub></td><td align="center"><sub>CRM de leads en columnas, de nuevo a ganado, con WhatsApp y notas en cada tarjeta</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="Hoja de cobros del mes con las cuotas previstas, las facturas emitidas y lo ya cobrado"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Tareas de la semana agrupadas por día, con prioridad, cliente y pasos hechos"></td></tr>
  <tr><td align="center"><sub>Hoja de cobros del mes con las cuotas previstas, las facturas emitidas y lo ya cobrado</sub></td><td align="center"><sub>Tareas de la semana agrupadas por día, con prioridad, cliente y pasos hechos</sub></td></tr>
  <tr><td width="50%"><img src="assets/ui-movil.jpg" alt="La pantalla «Hoy» en el móvil"></td><td width="50%"><a href="https://miguellcruzz.github.io/Escaparate-Timon/assets/recorrido.mp4"><img src="assets/ui-video.jpg" alt="El recorrido completo, en vídeo"></a></td></tr>
  <tr><td align="center"><sub>La pantalla «Hoy» en el móvil</sub></td><td align="center"><sub>El recorrido completo, en vídeo</sub></td></tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-aprendi-oscuro.png"><img src="assets/ui-titulo-aprendi-claro.png" alt="Lo que aprendí" width="100%"></picture>

<img src="assets/ui-aprendi.png" alt="Lo que aprendí: Lo que más valor tiene no es meter datos, sino que el panel los lea solo y te diga qué hacer. Y reutilizar lo que ya funcionaba en Reserva360 me ahorró semanas." width="100%">

<br>

<a href="https://portfolio-miguellcruzz.vercel.app"><img src="assets/ui-pie.png" alt="Miguel Cruz · Escaparate de Timón · miguel.digitaltech.ai@gmail.com" width="100%"></a>

<p align="center">
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-lleno-oscuro.png"><img src="assets/ui-boton-portfolio-lleno-claro.png" alt="Portfolio" height="44"></picture></a>
&nbsp;
<a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-linkedin-oscuro.png"><img src="assets/ui-boton-linkedin-claro.png" alt="LinkedIn" height="44"></picture></a>
&nbsp;
<a href="https://github.com/MiguellCruzz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-github-oscuro.png"><img src="assets/ui-boton-github-claro.png" alt="GitHub" height="44"></picture></a>
&nbsp;
<a href="mailto:miguel.digitaltech.ai@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-correo-oscuro.png"><img src="assets/ui-boton-correo-claro.png" alt="Correo" height="44"></picture></a>
</p>

<div align="center">

<sub>© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).</sub>

</div>
