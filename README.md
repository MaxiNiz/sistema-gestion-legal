# Sistema de Gestión Legal para un sindicato estatal

**Plataforma de gestión legal para un sindicato de trabajadores estatales de Argentina.** El equipo legal sigue expedientes y plazos, el sistema calcula los vencimientos según la ley y avisa antes de que venzan, y cada afiliado consulta el estado de su trámite desde el celular.

En producción desde 2026 · Desarrollado por [Maximiliano Niz](https://www.linkedin.com/in/maximiliano-niz-cyber) · Código privado (sistema de un cliente); este repositorio documenta el proyecto.

![Mi día del abogado](capturas/mi-dia.jpg)

---

## El problema

- Los plazos administrativos y judiciales se contaban a mano, descontando fines de semana, feriados y feria judicial. Un plazo vencido puede hacer perder el reclamo de un afiliado.
- El estado de cada caso quedaba repartido entre carpetas, sistemas del Estado y la memoria de quien lo llevaba.
- Los afiliados tenían que llamar o ir a la sede para saber cómo iba su trámite.

## Qué hace

| Módulo | Detalle |
|---|---|
| **Expedientes** | Historial de movimientos, documentos, abogado a cargo, estados y etapas. Reasignación con registro. |
| **Plazos legales** | Catálogo con artículo y texto de la norma (ley provincial de procedimiento administrativo, régimen de empleo público y Código Procesal Civil y Comercial). Cómputo en días hábiles con feriados, días inhábiles y feria judicial por jurisdicción; plazos en horas y meses; flujos que sugieren el paso siguiente al cumplir uno. |
| **Alertas** | Revisión diaria programada: aviso preventivo, último día y vencido, por correo (Resend) y Telegram (bot propio). Cada aviso se envía una sola vez por etapa. |
| **Portal del afiliado** | Estado del trámite en lenguaje simple, próximos pasos y avisos de movimientos. Nunca ve las notas internas del equipo legal. |
| **Consultas** | Conversación entre el afiliado y el abogado de su expediente; las consultas generales van a una bandeja de administración que las asigna. Avisos por Telegram o correo. |
| **Diario del gremio** | Novedades públicas por categoría; las dirigidas a un ministerio se destacan y notifican a su delegado. |
| **Tablero y auditoría** | Estadísticas para la comisión directiva y registro de actividad (quién abrió o cambió qué, desde dónde), exportable. |

![Panel del delegado](capturas/panel-delegado.jpg)

## Roles

Siete roles con permisos controlados en el servidor: **abogado** (solo sus expedientes), **administrativo**, **comisión directiva** (todo en solo lectura + auditoría), **delegado** (su ministerio, solo lectura), **editor** (solo novedades), **afiliado** (sus trámites) y **superadmin**.

![Expediente en solo lectura (vista de la comisión)](capturas/expediente-lectura.jpg)

![Consulta de un afiliado](capturas/consulta-chat.jpg)

## Seguridad

El sistema trata datos sensibles (afiliación sindical), así que la seguridad fue un requisito de diseño, no un agregado:

- **Autenticación:** Supabase Auth (JWT verificado con JWKS), sesión en cookies HttpOnly con renovación, cierre por 30 minutos de inactividad controlado en el servidor, contraseñas temporales con cambio obligatorio y recuperación por enlace de un solo uso (solo se guarda su hash).
- **Fuerza bruta:** freno por intentos fallidos (por correo y por IP) y Cloudflare Turnstile en ingreso y registro.
- **Autorización:** reglas centralizadas por rol y por relación (un abogado solo accede a lo que tiene asignado); el afiliado y el delegado tienen vistas propias que no exponen la API interna.
- **Base de datos:** Row Level Security en todas las tablas y sin permisos para los roles públicos de la API; un test falla si una tabla nueva queda sin RLS.
- **Navegador:** Content-Security-Policy restrictiva, Subresource Integrity en los recursos de CDN, protección contra clickjacking, HSTS.
- **Archivos:** validación por firma (magic bytes) además de la extensión; documentos en buckets privados con URLs firmadas de corta duración.
- **Auditoría:** registro de ingresos, ingresos fallidos, cambios, accesos a expedientes y documentos, y acciones rechazadas, con retención de 2 años.
- **Respaldo:** copia diaria de la base y semanal de los archivos, cifrada (AES-256), verificada automáticamente y con procedimiento de restauración probado.

![Registro de actividad](capturas/registro-actividad.jpg)

## Stack

**Backend:** Python 3.12, FastAPI, SQLAlchemy 2, Alembic, APScheduler · **Frontend:** Jinja2, Bootstrap 5, HTMX, Chart.js, FullCalendar · **Datos:** PostgreSQL (Supabase), Supabase Storage · **Infraestructura:** Render, Cloudflare (DNS, Turnstile), GitHub Actions (CI, tareas programadas, respaldos) · **Mensajería:** Resend, Telegram Bot API.

## Forma de trabajo

- Una rama y un pull request por cambio; integración continua con PostgreSQL real en cada PR.
- Más de 240 tests automatizados (cómputo de plazos, permisos por rol, alertas, sesión, auditoría, endurecimiento).
- Migraciones versionadas con Alembic, despliegue automático desde `main`.

---

*Las capturas usan datos ficticios.*
