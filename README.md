<p align="center">
  <img src="assets/banner.jpg" alt="Timón: Mi panel de gestión del negocio" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/En%20uso%20a%20diario-2EE6A6?style=for-the-badge" alt="En uso a diario">
</p>

<p align="center">
  <a href="#para-qué-sirve">Para qué sirve</a> ·
  <a href="#en-vídeo">En vídeo</a> ·
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#cómo-está-organizado">Organización</a> ·
  <a href="#lenguajes-y-tecnologías">Tecnologías</a> ·
  <a href="#cómo-se-trabaja">Cómo se trabaja</a> ·
  <a href="#capturas">Capturas</a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Timón es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Timón en el escritorio y en el móvil" width="94%">
</p>

## Qué es

**Timón** · Mi panel de gestión del negocio. Clientes, proyectos, tareas, facturas, CRM y anuncios en un solo sitio, con lo que hay que hacer hoy.

<table>
  <tr><td><b>Mi papel</b></td><td>Idea, diseño y desarrollo</td></tr>
  <tr><td><b>Cuándo</b></td><td>Noviembre 2026 – hoy</td></tr>
  <tr><td><b>Contexto</b></td><td>Proyecto propio</td></tr>
  <tr><td><b>Estado</b></td><td>En uso a diario</td></tr>
</table>

### El problema

Llevaba clientes, cobros, tareas y anuncios en cinco sitios distintos: hojas de cálculo, notas, el banco y el Administrador de anuncios. Quería abrir una pantalla por la mañana y saber a quién llamar, qué cobrar y qué hacer.

## Para qué sirve

| Quién | Qué hace con él |
| --- | --- |
| **Yo, cada mañana** | Abro «Hoy» y sé a quién cobrar, qué cliente se está enfriando, qué lead está sin contestar y qué tarea vence. |
| **Mis clientes** | Reservan reuniones desde una página pública y rellenan cuestionarios sin tener cuenta. |
| **Las cuentas** | Facturas con registro VeriFactu, gastos con la foto del tique, impuestos del trimestre y banco. |

## En vídeo

<p align="center">
  <img src="assets/recorrido.gif" alt="Recorrido por Timón" width="92%">
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-Timon/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> Todas las capturas usan una cuenta de demostración con clientes y cifras inventados.

## Qué hice

- **«Hoy»:** un motor de avisos que se recalcula cada madrugada (quién debe dinero, qué cliente se ha ido, qué lead está sin contestar) y un resumen cada lunes.
- **Todo el negocio en un sitio:** clientes con su puntuación, proyectos, CRM conectado al formulario de la web, presupuestos, facturas, gastos con foto del ticket y calendario con reservas de reuniones.
- **Tareas conectadas por MCP con mi asistente de IA:** propone crearlas o cerrarlas según lo que hablamos en cada sesión, y yo las acepto o las descarto.
- **Meta Ads:** el estado de cada cuenta con avisos de «pausar, vigilar o escalar», y el envío de facturas a VeriFactu preparado.
- **Seguridad:** acceso con doble factor y la misma seguridad por filas (RLS) que en Reserva360.

## Arquitectura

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

## Cómo está organizado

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

## Lenguajes y tecnologías

<p align="center"><img src="assets/lenguajes.png" alt="Reparto de lenguajes del código" width="100%"></p>

<sub>Los totales y los avisos se calculan igual en SQL y en TypeScript, y hay pruebas que comprueban que coinciden.</sub>

| | |
| --- | --- |
| **Interfaz** | React, TypeScript, Vite, React Router, Tailwind CSS, shadcn/ui, Recharts, PWA instalable |
| **Datos y servidor** | Supabase: PostgreSQL con seguridad por filas, Auth con doble factor, Storage, Vault, Realtime, tareas programadas y Edge Functions en Deno |
| **Integraciones** | Meta Ads y Google Calendar (solo lectura), IA para leer tiques y proponer tareas, servidor MCP propio, Resend para el correo |
| **Facturación** | VeriFactu: huella, QR y XML generados en el propio código; importes siempre en céntimos enteros |
| **Calidad** | Vitest, Playwright con la base de datos simulada y comprobación de accesibilidad, pruebas de las funciones y de las migraciones |
| **Despliegue** | Vercel con cabeceras de seguridad estrictas, GitHub Actions y copia de seguridad cifrada |

<p>
  <img src="https://img.shields.io/badge/React-0E1116?style=for-the-badge&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-0E1116?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-0E1116?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind-0E1116?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/shadcn%20ui-0E1116?style=for-the-badge&logo=shadcnui&logoColor=white" alt="shadcn/ui">
  <img src="https://img.shields.io/badge/Supabase-0E1116?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-0E1116?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Recharts-0E1116?style=for-the-badge" alt="Recharts">
  <img src="https://img.shields.io/badge/Sentry-0E1116?style=for-the-badge&logo=sentry&logoColor=white" alt="Sentry">
  <img src="https://img.shields.io/badge/Vitest-0E1116?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest">
  <img src="https://img.shields.io/badge/Playwright-0E1116?style=for-the-badge" alt="Playwright">
  <img src="https://img.shields.io/badge/MCP-0E1116?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP">
  <img src="https://img.shields.io/badge/Vercel-0E1116?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
</p>

## Cómo se trabaja

- **CI en cada push:** tipos, lint, reglas propias, sintaxis SQL, compilación, pruebas unitarias, ensayo de las migraciones en un Postgres real y pruebas de punta a punta.
- **Las migraciones se ensayan antes de aplicarse:** cada una tiene una guarda para no aplicarse dos veces y una prueba interna que se deshace sola.
- **Ramas con vista previa** en Vercel y paso a producción con pull request.
- **Plan de incidentes, lista de seguridad y registro de errores** en la raíz del proyecto.

### Seguridad

- Registro cerrado y doble factor (TOTP) en el acceso.
- Cada fila tiene dueño y la base de datos lo impone con RLS.
- Las claves de terceros se guardan en Vault, nunca en el navegador ni en el repositorio.
- CSP estricta, HSTS y `noindex`: el panel no aparece en buscadores.

## En cifras

<table>
  <tr>
    <td align="center" width="33%"><h1>71</h1><sub>tablas en Postgres, con la seguridad de Reserva360</sub></td>
    <td align="center" width="33%"><h1>18</h1><sub>Edge Functions: IA, Meta Ads, Google Calendar, VeriFactu…</sub></td>
    <td align="center" width="33%"><h1>24</h1><sub>pruebas de punta a punta con Playwright</sub></td>
  </tr>
</table>

## Capturas

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Pantalla «Hoy»: lo facturado, lo pendiente de cobro, los objetivos y lo urgente"></td><td width="50%"><img src="assets/captura-2.jpg" alt="CRM de leads en columnas, de nuevo a ganado, con WhatsApp y notas en cada tarjeta"></td></tr>
  <tr><td align="center"><sub>Pantalla «Hoy»: lo facturado, lo pendiente de cobro, los objetivos y lo urgente</sub></td><td align="center"><sub>CRM de leads en columnas, de nuevo a ganado, con WhatsApp y notas en cada tarjeta</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="Hoja de cobros del mes con las cuotas previstas, las facturas emitidas y lo ya cobrado"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Tareas de la semana agrupadas por día, con prioridad, cliente y pasos hechos"></td></tr>
  <tr><td align="center"><sub>Hoja de cobros del mes con las cuotas previstas, las facturas emitidas y lo ya cobrado</sub></td><td align="center"><sub>Tareas de la semana agrupadas por día, con prioridad, cliente y pasos hechos</sub></td></tr>
</table>

<p align="center"><img src="assets/movil-5.jpg" alt="La pantalla «Hoy» en el móvil" width="300"><br><sub>La pantalla «Hoy» en el móvil</sub></p>

## Lo que aprendí

> Lo que más valor tiene no es meter datos, sino que el panel los lea solo y te diga qué hacer. Y reutilizar lo que ya funcionaba en Reserva360 me ahorró semanas.

## Licencia

© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).

---

<p align="center">
  <a href="https://portfolio-miguellcruzz.vercel.app"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><b>LinkedIn</b></a> ·
  <a href="https://github.com/MiguellCruzz"><b>GitHub</b></a> ·
  <a href="mailto:miguel.digitaltech.ai@gmail.com"><b>Correo</b></a>
  <br><sub>Hecho por Miguel Cruz Ureña · Ingeniería Informática (Tecnologías de la Información), UCLM</sub>
</p>
