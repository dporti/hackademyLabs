# Estado del proyecto — bitabit Academy (+ Tutor247)

> Documento vivo. Se actualiza al cerrar cada tarea o fase.
> Última actualización: 2026-12-10.

## 1. Resumen
Tutor247 es una plataforma web de FP de informática (SMX, ASIR/ASIX, DAM, DAW) que
no vende clases sueltas sino "te sacamos el módulo": catálogo por módulo oficial →
diagnóstico (Mapa de Dominio por RA) → plan inverso → mentor verificado → seguimiento
hasta el examen. Monetiza con créditos (ledger inmutable) y suscripciones (IA "Bit" y
acompañamiento a familias).
**Fase actual del roadmap: Fase 2 (consumo).** Fase 1 (MVP base) cerrada: F1.1–F1.5,
identidad visual, familias, informes y web vendible. Hecha F2.1 (tickets y reservas) y política de cancelación.
**"Fusión del diseño"** (Checkpoint Academy) cerrada: fases 0–9, incluido el backend nuevo
(Mapa guardado, tutor, logros, Bit en el panel, referidos, aula integrada y PWA).
**Agenda y emparejamiento** (2026-10-12): fases A–D hechas y verificadas (agenda del mentor, disponibilidad del
alumno y «Mentores para ti», avisos + «Avísame» + demanda, ofertas de hueco). Falta la fase E (email y push).
También hechos (2026-10-12): bloque de familias con TDAH/dislexia/TEA, páginas legales, SEO técnico (sitemap,
robots, hreflang, Open Graph, JSON-LD) y reseñas verificadas de mentores (con 10 reseñas de EJEMPLO cargadas).
Migraciones 7–9 aplicadas y verificadas (2026-10-11). **Bloqueo:** la cuenta de Anthropic no tiene saldo
(Bit, quiz y resumen devuelven «credit balance is too low»).

## 2. Hecho
- **Fase 0 — Scaffold** · 2026-10-06 · `9a5d25e`
  Next.js 16 (App Router, Turbopack) + TS + React 19 + Tailwind v4 + shadcn (Base UI),
  i18n next-intl (es por defecto, ca preparado), clientes Supabase (browser/server/admin),
  home inicial, CLAUDE.md, patch next-intl (@swc/core lazy por Windows App Control).
- **F1.1 — Esquema + seed** · 2026-10-06 · `b7c3577`, aplicado/verificado `97f62a0`
  5 migraciones (enums, perfiles/roles, catálogo, ledger inmutable, scaffolding futuro) +
  seed (4 ciclos, 31 módulos, RA de 0485/0484, equivalencias catalán de ejemplo, 4 packs,
  4 planes, 3 mentores). Aplicado a Supabase cloud y verificado (`scripts/verify-db.mjs`).
- **F1.2 — Web pública** · 2026-10-06 · `f94681d`
  Catálogo Ciclos→Módulos, ficha de módulo SEO (RA, equivalencia, mentores) con 64 páginas
  prerenderizadas, buscador, listado/perfil de mentores (vista `mentor_public` sin PII),
  precios. Capa de datos `src/lib/catalog.ts` (anon cookieless + `use cache`).
- **F1.3 — Auth + onboarding** · 2026-10-06 · `9f2d642`
  Registro con rol (trigger crea profile), onboarding por rol (alumno/familia/mentor con
  self-insert bajo RLS), login/logout, sesión SSR (proxy refresca cookies), panel stub.
  Verificado end-to-end (`scripts/verify-auth.mjs` + navegador).
- **Identidad visual "HUD Terminal"** · 2026-10-06 · `75c7168` (tokens + /styleguide) y
  `ed3131d` (aplicada a públicas)
  Dos temas por `data-theme` (student oscuro neón cian/violeta; family claro sobrio),
  semáforo RA verde/ámbar/rojo con AA, fuentes Space Grotesk/Inter/JetBrains Mono,
  componentes `MapaDominio`, `RaBadge`, `ModuleCard`, `MentorCard`, página `/styleguide`,
  home/catálogo/fichas/mentores/precios rediseñados.
- **F1.4 — Panel del alumno** · 2026-10-07 · `8025898`
  Saldo calculado (RPC `my_credit_balance`), compra mock de packs (`buyPackAction`: el
  servidor lee el pack de BD e inserta `compra_pack` con service role, caducidad 12 meses),
  historial del ledger (50 últimos), "módulos que preparas" con fecha de examen (tabla
  `student_modulo`, RLS del dueño, aplicada en Supabase). Verificado con
  `scripts/verify-credits.mjs` (15/15) y en navegador (es + ca). Arreglado de paso el aviso
  "unstable value Date.now()" del panel (`connection()` en `getSessionUser`).
- **F1.5 — Panel del mentor + admin mínimo + guardas de rol** · 2026-10-07 · `dc22cdd`
  Mentor: estado de verificación/nivel y edición de perfil (titular, bio, vídeo https,
  idiomas, módulos que imparte). Admin: lista de mentores (pendientes primero), verificar /
  rechazar / volver a pendiente y nivel. Datos públicos de mentores con `cacheTag` →
  cambios visibles al momento. **Seguridad**: migración `20261007090200_role_guards.sql`
  (aplicada) cierra 3 escaladas de privilegios del esquema inicial (auto-ascenso a admin,
  signUp con rol admin, alta de mentor ya verificado / auto-subida de nivel); comprobado
  que no se habían usado. Verificado con `scripts/verify-roles.mjs` (18/18), sin regresión
  en `verify-auth`/`verify-credits`, y en navegador (mentor y admin, ca).
- **Header con sesión** · 2026-10-07 · `93b54c3`
  "Mi panel"/"Entrar" según sesión en un hueco `<Suspense>` (públicas pasan de ○ a ◐:
  shell estático + hueco dinámico; contenido SEO sigue prerenderizado). `/entrar` y
  `/registro` con sesión → `/panel` (arregla "Comprar" de precios). Probado en navegador.
- **Pantallas de acceso HUD** · 2026-10-07 · `14cc665`
  `AuthShell` en entrar/registro/onboarding, rol del registro en tarjetas, errores de auth
  en i18n (es/ca) y valores conservados tras error (sin contraseña). Arreglado bug: tras el
  onboarding el usuario volvía a `/onboarding` (redirección de Server Component cacheada en
  el router del cliente) → el panel renderiza el onboarding en vez de redirigir.
  Probado en navegador; verify-auth/roles/credits OK.
- **Confirmación de email** · 2026-10-07 · `cef1f34`
  Registro con `emailRedirectTo` → `/api/auth/confirm` (PKCE `code` o `token_hash`) → sesión
  → onboarding; enlace inválido → `/entrar?error=link`; `next` sin open redirect; mensaje
  propio para "email sin confirmar". Verificado con `scripts/verify-confirm.mjs` (11/11).
- **Landing de familias** · 2026-10-07 · `4dd6a17`
  `/familias` en tema claro (estática): informe semanal de ejemplo, qué incluye, cómo funciona,
  planes Familia desde BD, confianza y límites, FAQ. Enlazada desde header y home. De paso:
  `loading.tsx` en fichas de módulo/mentor (aviso de navegación no instantánea de Next 16).
- **Panel de familia + vinculación** · 2026-10-07 · `1cb6178`
  Código de invitación que confirma el alumno; consentimiento en BD (menor → visible; mayor →
  solo si consiente, revocable, registrado en `consent`); panel de familia en tema claro
  (hijos, módulos, saldo, último informe); sección Familia en el panel del alumno. Migración
  `20261007090300_family_link.sql` aplicada. Arreglado: `wr_family` ignoraba el
  consentimiento. Verificado: `verify-family` 21/21, UI por HTTP 10/10, resto de verify OK.
- **Informes semanales** · 2026-10-07 · `6057f1e`
  Redacta el admin (hace de tutor de referencia); próximas fechas automáticas desde los
  exámenes; la familia ve el informe completo + historial (con consentimiento) y el alumno ve
  los suyos. Verificado: helpers 10/10, UI por HTTP 7/7. La acción de guardado no se ha
  probado de punta a punta desde el navegador (sí su camino en BD con sesión de admin).
- **Web vendible sin cuenta** · 2026-10-07 · `869d218` → `50e78b1`
  Diagnóstico gratis sin registro (`/diagnostico`: autoevaluación por RA → Mapa de Dominio en
  vivo → plan inverso semana a semana → recomendación con créditos; estado compartible en la
  URL). Home convertida en página de venta (dolores, cómo funciona, diferenciadores, demo de Bit,
  productos, garantía, mentores, FAQ). Precios con "¿cuánto me cuesta aprobar?" y tabla de
  productos. Landing `/hazte-mentor`. Fichas de módulo con CTA a su diagnóstico y productos.
  RA de los 5 módulos killer restantes cargados (orientativos). Sin testimonios ni cifras
  inventadas.
- **F2.1 — Tickets y reservas = consumo de créditos** · 2026-10-08 · `902b7c7` + arreglos tras
  prueba en navegador. Migración `20261008090100_tickets_bookings.sql` aplicada.
  - BD: tarifas en `product_price` (por nivel de mentor), RPC atómicas de cobro/devolución
    (`create_ticket`, `cancel_ticket`, `claim_ticket`, `release_ticket`, `post_ticket_message`,
    `close_ticket`, `create_booking`, `respond_booking`, `cancel_booking`, `complete_booking`)
    solo ejecutables por service role; bloqueo por alumno (sin saldo negativo); índices únicos
    (un gasto y una devolución por ticket/reserva); `ticket_message`; `mentor_earning`
    inmutable (atribución al responder/completar); `my_student_names` (mentor ve solo nombre de
    pila). **Seguridad**: quitadas las políticas del scaffolding que dejaban al alumno crear
    tickets/reservas sin pagar o cambiarles el estado.
  - UI: `/panel/tickets` (alumno: nueva duda + lista; mentor: bolsa + asignados),
    `/panel/tickets/[id]` (hilo, cancelar, resolver, coger/soltar), `/panel/sesiones` (solicitar
    con mentor y hora de Madrid; mentor acepta/rechaza/hecha; sala Jitsi provisional), accesos y
    contadores en el panel, ganancias del mes en el panel del mentor, concepto del producto en el
    historial del ledger. Filtro anti-contacto (`src/lib/contact-filter.ts`). i18n es/ca.
  - Verificado: `verify-consumo` 56/56 (re-ejecutable; deja los mentores de prueba en
    pendiente), sin regresión en verify-db/auth/credits/roles/family; navegador (es + ca): alumno
    envía ticket (email ocultado) → mentora lo coge y responde (teléfono ocultado) → reserva flash
    con precio por nivel → mentora acepta → sala Jitsi; cancelar ticket devuelve créditos.
    Arreglado en la prueba: `min` del selector de fecha no alineado con `step` (el navegador
    bloqueaba el envío), radios desmarcados tras el reset de React 19 (formularios con
    `onSubmit` + `startTransition`), "Esperando mentor" en tickets cancelados.
- **Política de cancelación** · 2026-10-09 · `7c4f7de`. Página pública `/cancelacion` (es/ca)
  enlazada desde precios y los formularios de ticket/sesión; regla nueva: el alumno puede cancelar
  con devolución un ticket **cogido pero sin respuesta en plazo**. Migración
  `20261008090200_cancel_policy.sql` aplicada. Verificado: `verify-consumo` 59/59 (caso nuevo
  incluido: devuelve créditos y el mentor no cobra).
- **Fusión del diseño · fase 1: marca y tokens** · 2026-10-09
  - Tema oscuro único con los tokens de DISENO.md §4 en `:root` + `[data-theme="student"]`
    (fuera el `:root` claro y `.dark` de shadcn y el tema `family`); nuevos `--warning`, `--sos`,
    `--sos-text`, `--secondary-text`, `--label`, `--divider`, fondos `tint-*`, `--nivel-*`,
    `.glow-secondary`; rejilla HUD 48 px. Zona Tutor247/familias con `data-accent="tutor"`
    (primario magenta): `/familias`, panel de familia, informes del alumno, franja de la home.
  - Mapa de Dominio a 4 niveles (`src/lib/dominio.ts`; `MapaDominio` y `RaBadge nivel`), con
    texto + forma, i18n y aviso "orientativo, no nota oficial". Datos sin cambios (se mapean).
  - Marca: appName y metadatos es/ca (plantilla `%s · Checkpoint Academy` en el layout), menciones
    a la plataforma en los textos → Checkpoint Academy; `Logo`, `SectionLabel`; header nuevo
    (Aprueba tu módulo, Tutor247, Mentores, Tarifas, SOS, Test gratis, cuenta; menú móvil
    accesible) y footer nuevo; `/styleguide` rehecho.
  - Verificado: lint + build OK; navegador es/ca (styleguide, home, `/ca/familias`, `/entrar`),
    móvil 360/390 px sin scroll horizontal, menú móvil (aria-expanded, enlaces), 1024/1280 px.
    No probado con sesión: panel de familia/alumno (solo cambia el atributo de tema).
- **Fusión del diseño · fase 2: portada y Tutor247** · 2026-10-09
  - Portada rehecha con las 15 secciones de DISENO.md §6: hero (selector de módulo → diagnóstico,
    cifras de catálogo desde BD, demo de código con Bit y mentor), `ModelCard` ×2, `Ticker` +
    `TrustStrip`, `BeforeAfter`, presencial/online, `PathFinder` (cliente, regla de §6), 5 pasos +
    módulos killer y productos, la fórmula + Mapa de ejemplo, Tutor247 (semana tipo + chat con Bit y
    tutor), `ComparisonTable`, mentores (BD) + bloque SOS, `FounderBlock`, `Testimonials` (creado,
    oculto: lista vacía), `Faq` (acordeón accesible, 7 preguntas) y CTA final de piloto.
  - `/tutor247` nueva (acento magenta): hero + informe de ejemplo, ¿es para ti?, qué incluye,
    `#familias` (seguridad, cómo empezamos, FAQ de familias), `#planes` (Familia/Familia+ desde BD;
    Autónomo «Próximamente», precio por confirmar). `/familias` y `/ca/familias` → 308 a
    `/tutor247#familias` (next.config). Enlaces de header, footer, precios y panel de familia actualizados.
  - Lo no construido con `ComingSoon`: Bit, Modo Examen, Plan Módulo, Rescate 48h, simulacro, SOS en
    directo, plan Autónomo. Textos es/ca; claves antiguas de `home` y de la landing de familias podadas.
  - Verificado: lint + build; DOM en navegador (PathFinder → recomendación correcta y acento, FAQ
    aria-expanded/hidden, 7 killer, 3 mentores, sin testimonios); 360/768/1280 px sin scroll horizontal
    (es/ca, portada y /tutor247); capturas a 1440 px de portada y /ca/tutor247; 308 comprobados.
- **Fusión del diseño · fase 3: resto de páginas públicas** · 2026-10-09 · `7299446` → `6f62866`
  - `/modulos` y `/ciclos`: cabecera con buscador, atajo al test y filtro por ciclo (`?ciclo=`);
    módulos por ciclo y curso. La búsqueda también encuentra por código catalán (M03…) y limpia el
    término de caracteres especiales de PostgREST.
  - `/modulos/[code]`: cabecera con ciclos, equivalencia catalana y cifras de BD; bloque «¿Cuándo es
    tu examen?» que abre el diagnóstico con módulo, fecha y horas; RA, cómo prepararlo y mentores.
  - `/mentores` (filtros módulo/idioma/nivel por GET) y `/mentores/[id]` (servicios con tarifas
    reales de `product_price`; sin cifras ni testimonios inventados; agenda marcada como pendiente).
  - `/precios`: casos, packs, tabla de productos (Próximamente en lo no disponible), garantía,
    suscripción IA (Próximamente) y planes Tutor247.
  - `/diagnostico`: autoevaluación con los 4 niveles; URL compatible con enlaces viejos; RA sin
    responder como «Pendiente» en el Mapa.
  - Acceso (`AuthShell` a dos columnas, campos de 44 px), `/hazte-mentor` (Próximamente en aula,
    materiales, agenda y Bit) y `/cancelacion` con los mismos patrones.
  - Verificado: lint + build; `verify-db` OK; capturas a 1440 px de cada página (es/ca); 360 px sin
    scroll horizontal en todas (build de producción); filtros, búsqueda catalana y plan desde la ficha.
- **Ajustes tras revisión de David** · 2026-10-09
  - **Temas en vez de RA**: cada módulo tiene sus temas en lenguaje directo (i18n `temas`: Java, SQL,
    triggers, DNS, subnetting…) en tarjetas, ficha, portada y selector del hero; el buscador de
    `/modulos` encuentra por tema (python → 0485/0491, triggers → 0372/0377/0484). Los RA de los 7
    módulos con test tienen nombre corto (`temasRa`, p. ej. «Consultas SQL: SELECT, JOIN, subconsultas»)
    en diagnóstico, Mapa y temario de la ficha; el código RA queda en pequeño. Textos reescritos sin
    «resultados de aprendizaje».
  - **Captación de mentores**: «Hazte mentor» en el menú (escritorio y móvil; el menú completo pasa a
    verse desde 1280 px) y bloque con botón en la portada.
  - **Precios más suaves**: menú «Planes»; sin cifras de créditos en portada, fichas de módulo ni
    tarjetas de mentor (siguen en /precios y en la ficha de cada mentor); /precios empieza por lo gratis
    (test, Mapa y plan) y quita los rangos de «¿cuánto me cuesta aprobar?».
- **«Los 5 errores que suspenden»** · 2026-10-09 · bloque en la ficha de los 7 módulos killer
  (0485, 0484, 0225, 0370, 0373, 0613, 0486) con fragmento de código y explicación. Textos en i18n
  (`messages/*.json` → `errores`), opción B elegida por David: **pendiente de que David los revise**.
- **Fusión del diseño · fase 4: panel del alumno** · 2026-10-09
  - `panel/layout.tsx` con AppShell (`app-shell-nav.tsx`): barra lateral por rol (alumno: Mi panel,
    Tickets, Sesiones, Créditos con contadores; mentor: Mi panel, Tickets de mis módulos, Sesiones),
    tarjeta de saldo con «Recargar» y «Salir»; en móvil, menú desplegable. Tickets, sesiones y créditos
    lo heredan (sin `<main>` anidado). Onboarding dentro del panel solo con la tarjeta.
  - Panel del alumno: resumen (saldo, próximo examen con días, tickets respondidos, sesiones
    próximas), módulos con fecha, días que faltan (ámbar ≤ 21, SOS ≤ 7), temas y atajos (test con la
    fecha, preguntar duda), pedir ayuda, familia, informes y últimos 5 movimientos.
  - `/panel/creditos` nueva: saldo, próxima caducidad (pack que antes caduca), gasto del mes, recarga
    (compra simulada) e historial completo (`LedgerTable`). Referidos y facturas no existen: no salen.
  - `getSessionUser` con `cache()` de React (layout y página comparten la lectura).
  - Verificado: lint + build; verify-credits/roles/family/consumo OK; con sesión del alumno de prueba
    (Chrome headless por CDP): panel y créditos a 1440 y 390 px sin scroll horizontal; añadir módulo
    con fecha muestra «11 días» en ámbar. Panel de mentor/familia/admin: solo la barra lateral nueva
    (su contenido se rediseña en la fase 6).
- **Fusión del diseño · fase 5: tickets y sesiones** · 2026-10-09 (sin tocar RPC ni cobros)
  - `/panel/tickets` (SOS.html): «Ayuda inmediata», formulario con Ticket Express / normal en
    tarjetas grandes y «SOS en directo» como Próximamente; «Mis tickets» en columna lateral. Mentor:
    bolsa y asignados con tarjetas nuevas. Detalle: hilo tipo chat (mentor en cian), avisos en ámbar.
  - `/panel/sesiones` (Reserva.html): formulario en 4 pasos (módulo y mentor con avatar, tipo, día y
    hora, qué trabajar) con resumen fijo (mentor, tipo, fecha, coste, saldo después) y botón.
    `?mentor=<id>` deja el mentor elegido: «Reservar» de la ficha y la tarjeta de mentor ya lo usan.
  - Botones de acción a 40–44 px. Textos sin «RA» (placeholder y chat de la portada).
  - Verificado: lint + build; verify-consumo OK; con sesión del alumno de prueba: ticket creado desde
    la UI, visto en lista y detalle, y cancelado con devolución (saldo 317 → 320); 1440 y 390 px sin
    scroll horizontal; mentor preseleccionado con `?mentor=`.
- **Fusión del diseño · fase 6: paneles de mentor, familia y admin** · 2026-10-09 · `0202380`
  - Mentor (PanelMentor.html): cifras del mes (créditos, bolsa, por responder, solicitudes), próxima
    sesión con sala, agenda (confirmadas y por confirmar), bandeja de tickets asignados con plazo
    (ámbar ≤ 2 h, rojo vencido) y perfil plegado. Brief de Bit, alertas de riesgo y generador de
    material: ocultos hasta que exista Bit.
  - Familia (Familia.html, oscuro con acento magenta): por hijo, estado del último informe, próximas
    fechas, módulos con temas, saldo e informes; vincular y aviso de privacidad en columna lateral.
    Tutor de referencia y plan/pagos sin datos: no se muestran.
  - Admin (Admin.html): cifras de mentores (pendientes en ámbar), verificación con avatar y nivel,
    informes semanales. Métricas de negocio, incidencias y demanda: sin datos, no se muestran.
  - `Button` de shadcn con objetivos de 40–48 px en toda la app (iguala formularios antiguos).
  - `src/lib/tiempo.ts` (`horasHasta`): Date.now() fuera de los componentes (regla react-hooks/purity).
  - Verificado: lint + build; verify-roles y verify-family OK; revisión en navegador (Chrome headless
    con sesión) de los tres paneles a 1440 y 390 px, sin scroll horizontal: mentora Laura (verificada,
    con sesión confirmada y ticket asignado), familia de prueba vinculada al alumno de prueba con un
    informe, y admin de prueba.
  - Datos de prueba creados para la revisión (todo `@tutor247.dev`): `test.visual.familia` (familia
    vinculada a `test.alumno` con consentimiento + informe de la semana), `test.visual.admin` (rol
    admin), una sesión flash confirmada con Laura y un ticket de 0485 asignado a Laura (pagados con
    créditos de `test.alumno`). `apply_all.sql` los limpia al reaplicar.
- **Diagnóstico: examen parcial y plan concreto** · 2026-10-09
  - Paso «¿Qué entra en tu examen?»: todo el módulo o solo algunos temas (p. ej. un primer parcial),
    con una casilla por tema. Mapa, horas, veredicto, semanas y recomendación se calculan solo con lo
    que entra. Se guarda en la URL (`?p=1111000`, un 1/0 por tema; sin `p` = todo).
  - Plan inverso con el nombre del tema y sus subtemas (i18n `subtemasRa`, p. ej. «SELECT con WHERE y
    ORDER BY · INNER y LEFT JOIN · GROUP BY y HAVING · Subconsultas») en vez de «RA4 estudiar»; los
    subtemas también salen en cada tema del test. Cubre los 7 módulos con test.
  - Verificado: lint + build; captura de 0484 con 4 temas en el examen (13 h en 4 semanas).
- **Atajos por evaluación + contacto para familias** · 2026-10-09 · `6d8d488`
  - Diagnóstico: botones «1.ª/2.ª/3.ª evaluación» (combinables) que marcan los temas de cada una.
    Reparto orientativo en `src/lib/evaluaciones.ts` (3 evaluaciones en 1.º, 2 en 2.º).
  - `/tutor247#familias`: «¿Os suena?» (sin tiempo, no entienden lo que estudia, se enteran tarde,
    no encuentran a alguien de confianza) + tarjeta de contacto. Teléfono 634 48 40 29 (llamada y
    WhatsApp) en `src/lib/contacto.ts` y en el pie. Email por `NEXT_PUBLIC_CONTACT_EMAIL` (vacío =
    no se muestra; falta decidir el dominio).
- **Bit, asistente IA (chat)** · 2026-10-09
  - Widget flotante «Pregunta a Bit» en todas las páginas (`components/bit/bit-chat.tsx`):
    conversación en `sessionStorage`, sugerencias, streaming, avisos de error, accesible (diálogo,
    Escape, aria-live). Ruta `POST /api/bit` con el SDK oficial (`@anthropic-ai/sdk`), modelo
    `claude-opus-5-5` con esfuerzo `low` y `fallbacks: "default"` (beta
    `server-side-fallback-2026-07-01`) por si el modelo declina; prompt de sistema cacheado.
  - Instrucciones (`lib/bit/prompt.ts`): socrático, nunca hace prácticas ni exámenes, dice que es IA,
    solo la oferta real (lo no construido como «próximamente»), deriva a una persona (teléfono), tono
    para familias, sin pedir datos personales, 112 si hay riesgo.
  - Límites: 30 mensajes/hora por IP en memoria (freno, no garantía en Vercel), últimos 12 turnos,
    2000 caracteres por mensaje.
  - **Falta la clave**: `ANTHROPIC_API_KEY` en `.env.local` (y en Vercel). Sin ella la ruta responde
    `noKey` y el widget lo avisa. Probado: build, ruta sin clave (503 noKey) y widget en navegador.
    **No probado con respuestas reales** (sin clave).
- **Contacto sin cuenta + bienvenida** · 2026-10-09 · `3cc7769`. Migración
  `20261009090100_leads_welcome.sql` aplicada. Verificado: `verify-leads` 9/9, resto de verify OK
  (`verify-consumo` usa ahora Ticket Express en la prueba de saldo insuficiente, para que el bonus
  no la rompa) y en navegador de punta a punta: duda enviada desde /pregunta → aparece en
  «Contactos sin cuenta» del admin.
  - `/pregunta` («Tu primera duda, gratis»): formulario sin cuenta (alumno/familia, módulo, duda,
    nombre opcional, email o teléfono, consentimiento). Entradas: SOS del menú, portada (bloque SOS),
    ficha de módulo, final del diagnóstico. Bit también la conoce.
  - `/tutor247#llamada`: «Quiero que me llaméis» (teléfono + cuándo) bajo la tarjeta de contacto.
  - Tabla `lead` (RLS: nadie desde el cliente; solo el admin con su sesión), insertada por una server
    action con service role; antispam con campo trampa + 5 envíos/hora por IP. Admin: sección
    «Contactos sin cuenta» (nuevos primero, enlace mailto/tel, marcar contactado/cerrar/reabrir) y
    cifra «Contactos nuevos».
  - Bienvenida: trigger en `student_profile` que inserta 3 créditos `bonus` (nota `bienvenida`,
    caducan a 12 meses), uno por alumno (índice único). Avisado en el registro y en /precios.
  - Respuesta a los contactos: manual por ahora (falta servicio de email).
- **Fusión del diseño** (Checkpoint Academy) · fases 0–6 cerradas 2026-10-09; siguiente: despliegue en Vercel, legal y Stripe real
  (o fases 7–9, backend nuevo).
- **Fase 7 — Mapa de Dominio guardado y tutor de referencia** · 2026-10-10 · `2a2b8cd`
  - Migración `20261010090100_mapa_tutor.sql`: `ra_progress` (nivel de 4, progreso, sello «Lo entiendo»)
    + `ra_evidence` inmutable (autoevaluación, sesión, ticket, tutor, quiz, simulacro, ajuste),
    `tutor_assignment`, `checkin`, `student_activity` (días activos). Escritura solo por RPC:
    `save_self_assessment` (alumno, nunca sella), `assess_ra` (mentor con reserva confirmada/hecha o
    ticket respondido de ese módulo, tutor asignado o admin; puede sellar), `touch_activity`,
    `my_tutor_students` (cartera sin email), `admin_make_tutor` / `admin_assign_tutor`. Cierra un
    agujero: antes cualquiera podía crearse su fila en `reference_tutor`.
  - `/panel/mapa`: pestañas por módulo, preparación, examen, sellos, prioridad (más flojo y más peso),
    RA con evidencia y sello, plan inverso con fecha y horas/semana guardadas (`student_modulo.hours_week`).
  - Diagnóstico con sesión de alumno: «Guardar en mi Mapa de Dominio». Panel del alumno → «Mi Mapa».
  - Mentor: «Actualizar su Mapa» tras la sesión (`/panel/sesiones/[id]/mapa`, solo RA de esa reserva).
  - Rol `tutor_referencia`: `/panel` = cartera (Va bien / Atención / En riesgo con alertas calculadas:
    días sin actividad, examen cerca con RA flojos, informe en rojo o pendiente), filtros, check-ins de
    hoy y protocolo; `/panel/alumno/[id]` (actividad 4 semanas, check-ins con notas, Mapa con
    valoración y sello, informe semanal); `/panel/checkins` (agenda). Admin: «Tutores de referencia».
  - Abrir el panel o usar Bit cuenta como día activo (racha y días/semana).
- **Fase 8 — Logros, Bit en el panel y referidos** · 2026-10-10 · `7f828fd`
  - Migración `20261010090200_logros_bit_referidos.sql`: `xp_event` inmutable que llenan triggers
    (+5 RA autoevaluado, +50 sello, +30 «Lo domino» confirmado por una persona, +25 sesión hecha) y el
    servidor (+20 quiz superado); `quiz` (respuestas solo en servidor); `conversation`/`message`
    escritas solo por servidor; `material` (banco por módulo/RA, full-text en español, solo lo revisado
    alimenta a Bit); `referral_code`, `handle_new_user` apunta el referido (`?ref=`), `reward_referral`.
  - `/panel/logros`: nivel (10 niveles), racha semanal (semana con ≥ 2 días), insignias calculadas,
    últimos puntos. Retos, liga y muro de aprobados del mockup: ocultos (no existen).
  - `/panel/bit`: conversaciones guardadas, contexto del alumno en un bloque de sistema aparte (tras el
    bloque estable cacheado): módulos, examen, Mapa, sesiones hechas, tutor; + material revisado (RAG).
    Quiz de 3 preguntas (Claude con salida estructurada; sube el RA como mucho a «Casi», nunca lo baja).
    «Quiero a mi mentor» → ticket. El widget flotante se oculta en /panel/bit y en el aula.
  - `/panel/materiales`: mentores verificados proponen material de sus módulos; admin revisa.
  - Referidos: «Invita a tu clase» en Créditos (código, copiar, WhatsApp, estado). 20 + 20 cr al primer
    pack del invitado; tope 200 cr/trimestre para quien invita. Se dispara en la compra mock (con
    Stripe real, en el webhook).
- **Fase 9 — Aula integrada y PWA** · 2026-10-10 · `a6189f8`
  - Migración `20261010090300_aula.sql`: `aula_doc` (editor; Modo Examen solo lo cambia el mentor),
    `aula_stroke` (pizarra), ambas en Supabase Realtime con RLS «solo las partes de una reserva
    confirmada/hecha»; bucket privado `aula` (10 MB, carpeta = reserva); `booking.summary`.
  - `/panel/aula/[id]`: abre 15 min antes y cierra 30 min después. Vídeo Daily.co (sala privada +
    token por persona) si hay `DAILY_API_KEY`; si no, Jitsi incrustado con la sala aleatoria de siempre.
    Editor compartido (último en escribir gana), pizarra, ficheros con URL firmada, Modo Examen (sin
    pegar ni soltar, sin Bit), marcar hecha, actualizar Mapa y «Resumen con Bit» (notas del mentor +
    código + valoraciones; lo ve el alumno en Sesiones). Sin grabación.
  - PWA: `app/manifest.ts` (arranca en /panel, atajos), iconos en `public/icons/`, `public/sw.js`
    (solo página sin conexión, no cachea páginas personales).
  - **Verificado** 2026-10-11: migraciones aplicadas; `verify-mapa` 37/37, `verify-logros` 28/28,
    `verify-aula` 19/19 y el resto de verify OK (sin regresiones). Navegador (es y ca): Mapa, plan
    inverso, Bit (contexto correcto), Logros (85 XP cuadra), aula (editor guarda; Modo Examen llega por
    Realtime), cartera y ficha del tutor (valoración con sello guardada como `tutor`). Ajustes tras la
    prueba: chat de Bit más ancho, cartera del tutor a lo ancho, textos neutros del sello para el tutor,
    no se pierde el aviso de error al crear conversación.
  - **Sin probar**: respuestas reales de Bit, quiz y resumen (la cuenta de Anthropic no tiene saldo);
    vídeo real de Daily (falta método de pago); Jitsi incrustado deja la pestaña lenta en Chrome automatizado.
  - **Daily.co conectado** (2026-10-11): cuenta `checkpointacademy.daily.co`, `DAILY_API_KEY` en `.env.local`.
    Probado: la API crea sala privada + token (y borra), el aula crea su sala al abrirla la mentora
    (`booking.aula_room`, caduca 30 min tras el final) y muestra «Videollamada privada»; un usuario ajeno a
    la reserva recibe 404. **Bloqueo:** Daily muestra «Missing payment method» dentro del vídeo hasta añadir
    una tarjeta en el dashboard (Billing); sin eso no hay llamada.
  - `scripts/aula-demo.mjs`: crea una sesión confirmada que empieza ya (60 min) entre
    `test.visual.f7alumna` y `test.visual.f7mentora` y da el enlace del aula. Commit `5b8909b`.
  - Incidencia: tras parar el dev server a la fuerza, `.next` quedó corrupto (500 «Unexpected non-whitespace
    character after JSON» en todas las páginas). Solución: borrar `.next` y reiniciar `npm run dev`.
  - Usuarios de prueba visuales: `test.visual.f7alumna`, `test.visual.f7tutor`, `test.visual.f7mentora`
    (@tutor247.dev, contraseña de los demás usuarios de prueba) con Mapa, tutor asignado y una reserva.
- **Next.js 16.4.0 → 16.5.1** (aviso de seguridad) · 2026-12-10 · `6abad7c`. Lint + build OK. `npm audit` sigue
  marcando dependencias transitivas (undici, body-parser, cross-spawn…): revisar aparte.
- **Cambio de marca a bitabit Academy** · 2026-12-10 · `c9d692f`. «Checkpoint Academy» → «bitabit Academy» (y «Checkpoint» →
  «bitabit») en textos es/ca, logo, metadatos/SEO, imágenes Open Graph, manifest PWA, página sin conexión
  (caché del SW renombrada), prompt de Bit, CLAUDE.md y DISENO.md. Sin tocar: maquetas `docs/diseno/pantallas/`,
  comentarios de migraciones ya aplicadas e historial de este documento. Pendiente de David: dominio, logo propio.
  Eslogan combinado: «0 bugs. 1 aprobado.» en el eyebrow de la portada y en el pie («bitabit Academy — 0 bugs.
  1 aprobado. Aprende con IA, demuéstralo sin ella.»); el titular «Aprende con IA. Demuéstralo sin ella.» se queda.
  Guía de marca nueva en `brand-bitabit-academy.md` (raíz): de ella solo se aplican nombre y eslogan; su paleta clara
  navy/verde NO (decisión de David: se mantiene el tema oscuro cian/magenta). Sus ficheros de logo (SVG, favicon,
  `tokens.css`) no están en el repo.
- **Repo publicado** en https://github.com/dporti/hackademyLabs (rama `main`); último push
  2026-10-12 (agenda y emparejamiento, fases A–D, incluidas).

- **Agenda y emparejamiento — Fase A (agenda del mentor)** · 2026-10-12 · `a80608f`; migración aplicada,
  `verify-agenda.mjs` OK (18/18) y sin regresión en consumo/credits/roles; revisada en navegador.
  - Tablas `availability` (franjas semanales, hora de Madrid, rejilla 30 min; trigger fusiona solapes; máx. 40)
    y `availability_off` (días bloqueados, ≤ 120 días). RLS solo del dueño (+ admin).
  - RPC `mentor_slots(mentor, tipo, días)` (anon/authenticated): huecos libres = franjas − reservas activas −
    bloqueos, ≥ 3 h, ≤ 90 días; solo devuelve horas. `create_booking` → `outsideAgenda` si el mentor tiene agenda
    y la sesión no cabe. Mentor sin agenda: flujo antiguo (el alumno propone hora).
  - UI: `/panel/agenda` (mentor: semana, añadir franja a varios días, bloqueos, vista previa); reserva con
    selector de día/hueco; ficha pública del mentor con próximos huecos.
- **Fase B (emparejamiento)** · 2026-10-12 · `df86fa9` + ajustes; migración aplicada, `verify-match.mjs` OK (15/15)
  y revisada en navegador (mentora publica franjas → ficha pública con huecos → alumna marca disponibilidad →
  «Coincidís 4 h/semana» → selector de huecos; `/mentores?hueco=1` filtra bien). Build de producción OK (2026-10-12).
  Arreglado: la fila de días del selector desbordaba la página (fieldset con min-width: min-content).
  - El alumno guarda sus franjas en `availability` (`/panel/agenda` = «Mi disponibilidad» para alumno).
  - RPC `match_mentors(módulo, límite)` (solo authenticated, alumno = auth.uid()): mentores verificados del
    módulo con horas/semana en común, primer hueco libre, primer hueco dentro de sus franjas, idioma (profile.locale)
    y precio 1:1; puntuación 0–185. Sin email/teléfono. `agenda_overlap` interna.
  - RPC pública `mentors_with_slots(días)` → filtro «Con hueco libre esta semana» en `/mentores?hueco=1`.
  - Panel del alumno: bloque «Mentores para ti» (hasta 4 módulos × 3 mentores) con enlace a reservar.
- **Fase C (avisos)** · 2026-10-12 · `a950c36` + ajustes; migración aplicada,
  `verify-avisos.mjs` OK (30/30) y sin regresión (consumo, agenda, match, roles, credits). En navegador: campana
  con contador, desplegable y llegada en tiempo real; caja «Avísame» en la ficha de módulo sin mentor.
  Arreglado: la campana no recibía eventos (el canal Realtime se suscribía antes de recuperar la sesión → iba como
  anónimo; ahora `realtime.setAuth` antes de suscribir); la cabecera se partía en dos líneas con la campana; la
  caja «Avísame» ya no sale a mentores/familia/admin. Pendiente revisar en navegador el flujo de Marta (pedir aviso
  con cuenta) y el formulario sin cuenta.
  - `notification` (RLS solo dueño, Realtime; se escribe solo desde funciones del servidor; avisos agrupados
    12 h) + campana en el header con contador y marcar leídos.
  - `module_alert` «Avísame»: alumno con cuenta (RPC `create_module_alert`, opción «solo si encaja con mi
    horario») o email sin cuenta (servidor, consentimiento + ≥ 14 años + antispam). Se cubre al crearla si ya hay
    mentor que encaja, o cuando un mentor se verifica, añade el módulo o abre franjas compatibles → aviso al alumno.
    Al crearla → aviso de demanda (agrupado) a los mentores verificados del módulo.
  - Avisos de reservas (solicitud, confirmada, rechazada, cancelada) y de respuestas en tickets.
  - `/panel/demanda` (mentor): alumnos esperando por módulo, perfil anónimo (examen, franjas, si encaja).
  - Web pública: caja «Avísame» en `/modulos/[code]` y `/mentores` sin resultados, bloque informativo en
    `/mentores`, «Módulos con alumnos esperando mentor» (`public_demand`, solo cifras) en `/hazte-mentor`.
  - Los avisos por email (alertas sin cuenta) quedan guardados con `email_sent_at` vacío hasta la fase E.
- **Fase D (ofertas de hueco)** · 2026-10-12 · `595e154`; migración aplicada, `verify-ofertas.mjs` OK
  (26/26) y sin regresión (avisos, consumo, agenda, match, roles, credits). Demo: `node scripts/oferta-demo.mjs`
  (Laura ofrece a Marta un hueco de 0224; Marta lo ve en `/panel/sesiones#ofertas`). Revisión visual pendiente.
  - `slot_offer`: el mentor (verificado, del módulo) ofrece un hueco de SU agenda a una alerta abierta con cuenta
    (RPC `offer_slot`, máx. 10 pendientes, 1 por alerta; mensaje sin datos de contacto). Caduca a las 48 h o 3 h antes.
  - El alumno la ve en `/panel/sesiones#ofertas` (mentor, fecha, tipo, precio, mensaje) y acepta (servidor:
    `respond_slot_offer` → `create_booking` + `respond_booking` = cobrada y CONFIRMADA; alerta cubierta; otras
    ofertas retiradas) o rechaza. Avisos: `slot_offer`, `offer_accepted`, `offer_declined` (sin «nueva solicitud»).
  - `/panel/demanda`: botón «Ofrecerle un hueco» por perfil anónimo (ref = id de la alerta), estado y retirar.
- **Familias: alumnos con TDAH, dislexia, autismo (TEA) u otras dificultades de aprendizaje** · 2026-10-12 ·
  `860fff6` + ajustes · bloque `/tutor247#apoyo` (dentro de familias, tras «¿Os suena?»), FAQ q5 de familias y
  una línea en la portada (bloque Tutor247) que enlaza ahí. Solo lo que ya hacemos (pasos cortos, tutor fijo,
  otras formas de explicar, informe semanal) y límites claros (sin diagnóstico ni terapia; no sustituye al
  orientador ni a las adaptaciones oficiales del centro). Datos de salud = categoría especial RGPD: se invita a
  contarlo en la llamada, no por escrito; no hay campo para guardarlos.
- **Páginas legales** · 2026-10-12 · lint + tsc + build OK (sin revisar en navegador). `/aviso-legal`, `/privacidad`,
  `/cookies`, `/condiciones` (es + ca) con maqueta común (`components/legal/legal-page.tsx`, textos en
  `legal.*.sections`) y enlaces en el pie. Reflejan lo real: solo cookies técnicas (sin banner), encargados Supabase,
  Vercel, Anthropic, Daily (+ pagos/email cuando se activen), menores (<14 con familia), datos de salud solo
  voluntarios con consentimiento explícito, créditos (caducidad 12 meses, sin canje salvo desistimiento/cancelación).
  Registro: casilla obligatoria de condiciones + privacidad (`terms_version` = `LEGAL_VERSION` en metadatos de
  auth.users). **Datos del titular: de momento no se ponen** (decisión de David 2026-10-12) en `src/lib/legal.ts` (nombre/razón social, NIF, domicilio; email por
  `NEXT_PUBLIC_CONTACT_EMAIL`): hasta entonces las páginas muestran «[pendiente]» y un aviso.
  **Recomendado:** revisión por un profesional antes de abrir al público.
- **Reseñas de mentores** · 2026-10-12 · migración `20261012090500_resenas.sql` aplicada; `verify-resenas` 32/32;
  `verify-ofertas`, `verify-consumo`, `verify-avisos` OK; lint + build OK (sin revisar en navegador).
  - Decisiones de David (2026-10-12): se publican **al momento** (contacto tachado en servidor; el mentor denuncia,
    el admin oculta/restaura); nombre «Nombre I.» o anónimo (forzado en menores y modo Familia); el mentor
    responde **una vez** (editable); la media se enseña **desde 3 reseñas** (`MIN_RESENAS_MEDIA`).
  - Solo reseña quien tuvo sesión «hecha» o ticket respondido con ese mentor, una vez por sesión/ticket, ≤60 días.
    RPC solo de servidor (`create_review`, `delete_review`, `reply_review`, `report_review`) para que el texto pase
    siempre por `redactContact`; `my_reviewable()` para el alumno. Web pública solo lee las vistas
    `mentor_review_public` (sin student_id) y `mentor_rating`.
  - Avisos: `review_request` al marcar una sesión hecha, `review_new` (agrupado) al mentor, `review_reply` al alumno.
  - UI: `/panel/sesiones#resenas` (pendientes + las suyas, borrar con confirmación), `/panel/resenas` (mentor:
    media, responder, denunciar), sección en el panel de admin, bloque «Reseñas de alumnos» en `/mentores/[id]` y
    estrellas en las tarjetas (portada, /mentores, módulo). SEO: la nota abre la meta description de la ficha
    (sin marcado AggregateRating: Google no lo muestra para personas).
  - Pendiente: aviso para valorar al cerrar un ticket; editar la reseña (hoy solo borrar).
  - **Reseñas de EJEMPLO cargadas** (2026-10-12, `scripts/resenas-demo.mjs`): 10 reseñas de 6 alumnos de demo
    (`test.demo.resenaN@tutor247.dev`) en Laura Gómez (5, media 4,6), Marc Soler (3, media 4,3) y Laura Visual (2, sin
    media, una denunciada); Marta tiene una sesión hecha con Laura Visual sin valorar. **NO son reales: borrarlas antes de
    abrir al público** con `node scripts/resenas-demo.mjs --borrar` (regla: sin testimonios inventados).
- **SEO técnico y metadatos** · 2026-10-12 · lint + tsc + build OK; revisado el HTML servido (`next start`).
  - `src/lib/seo.ts`: `SITE_URL` (`NEXT_PUBLIC_SITE_URL` → URL de producción de Vercel → localhost), `seo()` por página
    = canonical + hreflang es/ca/x-default + Open Graph + Twitter; `recorta()` deja la descripción en ≤155 caracteres.
    `INDEXABLE` = solo producción: en los previews de Vercel robots.txt bloquea todo y las páginas llevan noindex.
  - `app/robots.ts` (bloquea /panel, /onboarding, /styleguide, /api en es y ca) y `app/sitemap.ts` (páginas públicas +
    todas las fichas de módulo y de mentor, en los dos idiomas, con alternativas hreflang; sin fechas inventadas).
  - Imágenes Open Graph de marca (1200×630): `app/[locale]/opengraph-image.tsx` y una por módulo
    (`modulos/[code]/opengraph-image.tsx`: código grande + nombre + ciclos). El proxy ya no toca las rutas
    `opengraph-image` (evita el 307 de /es).
  - JSON-LD (`components/seo/json-ld.tsx`): Organization + WebSite + FAQPage en la portada, Course + BreadcrumbList
    en cada módulo, BreadcrumbList en cada mentor, FAQPage en /tutor247 y /precios.
  - Textos de búsqueda nuevos (`seo.meta.*`, es + ca) orientados a lo que se busca («0485 Programación: cómo aprobarlo
    (DAM, DAW)»); /entrar y /registro con noindex,follow; panel y onboarding noindex. hreflang solo en metadatos
    (`alternateLinks: false` en next-intl).
  - **Al desplegar:** poner `NEXT_PUBLIC_SITE_URL` con el dominio final, dar de alta el sitio en Google Search Console
    (`GOOGLE_SITE_VERIFICATION`, opcional) y enviar `/sitemap.xml`.
- **Fusión del diseño (Checkpoint Academy) e historial del aula** (Checkpoint Academy, referencia
  `docs/diseno/DISENO.md`; prompts por fase en `docs/diseno/PROMPTS.md`). Cada fase cierra con
  lint + build + `verify-*` afectados + navegador (es y ca) + commit + ESTADO.md.
  - [x] **Fase 0** — Cerrar lo pendiente y preparar el terreno (CLAUDE.md + ESTADO.md).
  - [x] **Fase 1 — Marca y tokens** (2026-10-09): tokens del tema oscuro único (§4), `--warning`/`--sos`,
    eliminar `family`; Mapa de Dominio a 4 niveles; appName/metadatos a Checkpoint Academy,
    `Logo`, header y footer nuevos; `/styleguide` actualizado.
  - [x] **Fase 2 — Portada y Tutor247** (2026-10-09): home con las 15 secciones de §6 (ModelCard,
    TrustStrip, BeforeAfter, PathFinder, ComparisonTable, FounderBlock, Faq; testimonios
    ocultos); `/tutor247` con `#familias`; `/familias` → 308.
  - [x] **Fase 3 — Resto de públicas** (2026-10-09): `/modulos`, `/ciclos`, `/modulos/[code]` («5 errores
    que suspenden»: proponer modelo antes de migrar), `/mentores`, `/mentores/[id]`,
    `/precios` (dos modelos), `/diagnostico`, auth (`AuthShell`), `/hazte-mentor`,
    `/cancelacion`.
  - [x] **Fase 4 — Panel del alumno** (2026-10-09): `AppShell` por rol, panel con datos actuales,
    `/panel/creditos` nueva (saldo, caducidades, compra mock, ledger).
  - [x] **Fase 5 — Tickets y sesiones** (2026-10-09): `/panel/tickets` (SOS.html) y `/panel/sesiones`
    (Reserva.html) sin tocar RPC ni cobros.
  - [x] **Fase 6 — Paneles de mentor, familia (oscuro) y admin** (2026-10-09, `0202380`; revisada en navegador).
  - [x] **Fase 7 — Backend nuevo I** (2026-10-10, `2a2b8cd`): Mapa guardado y rol tutor con cartera.
  - [x] **Fase 8 — Backend nuevo II** (2026-10-10, `7f828fd`): logros, Bit en el panel (RAG, quiz), referidos.
  - [x] **Fase 9 — Backend nuevo III** (2026-10-10, `a6189f8`): aula integrada (A, B y C sin grabación) y PWA.
    WhatsApp NO: necesita proveedor (BSP) y número de empresa; sigue «próximamente».
  (Migraciones aplicadas y verificadas en BD y navegador el 2026-10-11.)
  **Próximos objetivos acordados (2026-10-09)**, en este orden: desplegar en Vercel → páginas legales
  (privacidad, cookies, aviso legal, condiciones) → Stripe real → **aula integrada**:
  - Fase A: videollamada dentro de la web (`/panel/aula/[sesión]`), solo alumno y mentor de la reserva y
    cerca de la hora; sustituye a Jitsi (enlace público) y puede marcar la sesión como hecha.
    Proveedor recomendado: Daily.co (alternativa Whereby Embedded). Necesita cuenta + clave en .env.local.
  - Fase B: editor de código compartido (tiempo real) + pizarra + subir ficheros (Supabase/Yjs o Liveblocks).
  - Fase C: Modo Examen (sin pegar), resumen de la sesión con Bit; grabación solo con consentimiento
    (menores) o no hacerla.
  - Decisiones de David: 1:1 o también grupos (≤ 5), grabación sí/no, si el mentor abre la sala antes.
  Después: productos empaquetados (simulacro, Rescate 48h, Plan Módulo, reparto por tareas)
  → Stripe real → deploy en Vercel → legal (aviso legal, RGPD, cookies, términos).

## 3. En curso
- **Web publicada en Vercel** (2026-10-12): https://checkpointacademy.vercel.app/ . Falta comprobar: `NEXT_PUBLIC_SITE_URL` con la URL de Vercel, Supabase
  Auth (Site URL + Redirect URLs) y probar registro/login en producción. La BD es la misma que en local.
- Nada más en curso (2026-10-12). Siguiente: elegir en «Próximos pasos».

## 4. Próximos pasos (orden de prioridad)
0. **SIGUIENTE (lo elige David)** — actualizado 2026-10-12. Hecho hasta aquí: fusión del diseño (fases 0–9),
   agenda y emparejamiento (A–D), familias/NEE, páginas legales, SEO técnico y reseñas de mentores (ver «Hecho»).
   a. **Dos detalles de la fase C** (~5 min): quitar el «te escribiremos» del aviso sin cuenta mientras no haya
      email, y marcar «Agenda» como hecha en `/hazte-mentor` (v5 «Agenda y facturación» sigue «Próximamente»).
   b. **Baja de cuenta automática (RGPD)**: botón «Eliminar mi cuenta» en el panel + borrado/anonimizado en BD (hoy es
      por email y manual). Conviene antes de abrir al público.
   c. **Reseñas, mejoras**: aviso para valorar al cerrar un ticket; permitir editar la reseña (hoy solo borrar).
   d. **Vercel: DESPLEGADO y funcionando (2026-10-12)**, desde GitHub (`main`): cada push publica. Primer build falló por
      faltar las variables de Supabase en Vercel (resuelto). Queda: dominio y `NEXT_PUBLIC_SITE_URL`; Supabase Auth (Site URL y
      Redirect URLs); Google Search Console (`GOOGLE_SITE_VERIFICATION`) y enviar `/sitemap.xml`.
   e. **Fase E: email (Resend) y push**: necesita dominio propio + cuenta de Resend; enviará también las alertas sin
      cuenta guardadas (`email_sent_at` vacío).
   f. **Stripe real** (después del despliegue).
   **Antes de abrir al público (checklist):** quitar `SITE_NOINDEX` en Vercel (y Redeploy); borrar las reseñas de ejemplo (`node scripts/resenas-demo.mjs --borrar`);
   rellenar los datos del titular en `src/lib/legal.ts`; revisión legal por un profesional; contenido propio por
   módulo («5 errores que suspenden» solo existe en 0485: es lo que más posiciona en Google).
   **Bloqueos que dependen de David:**
   - Recargar saldo en la cuenta de Anthropic para probar Bit, quiz y resumen de sesión.
   - Añadir método de pago en Daily.co (Billing) para que funcione el vídeo del aula; después probar con
    `node scripts/aula-demo.mjs` (alumna en Chrome normal, mentora en incógnito).
   - En Vercel: `ANTHROPIC_API_KEY` y `DAILY_API_KEY` cuando se despliegue.
   (Historial de la fusión del diseño y del aula: ver «Hecho».)
1. **Crear tu usuario admin real**: regístrate en `/registro` y ejecuta
   `node scripts/make-admin.mjs tu@email`.
2. **Configurar Supabase Auth** (panel): Site URL y Redirect URLs (`http://localhost:3000/**`
   y el dominio de producción). Opcional: plantilla "Confirm signup" con `token_hash` para
   que el enlace funcione abierto en otro dispositivo. Probar un registro real con tu email.
3. **Revisar con el usuario la web pública** (copys, orden de secciones, qué promesas mantener
   antes de lanzar: ver "promesas aún no construidas" en deuda).
4. **Panel del tutor de referencia** (cartera de familias, redactar informes; hoy lo hace el admin).
5. Completar mapeo real de equivalencias catalanas y validar RA con BOE/decreto.

## 5. Decisiones tomadas
- **Nombre de trabajo: Tutor247** · aún no definitivo, se usa el de los docs · 2026-10-06.
- **Stack: Next.js 16 + TS + Tailwind v4 + shadcn (Base UI) + Supabase + Vercel** · SEO de
  fichas clave, RLS por rol, i18n desde el inicio · 2026-10-06.
- **Ledger de créditos inmutable** (append-only, saldo = suma; triggers bloquean UPDATE/
  DELETE) · es regla de negocio de los docs, evita saldo editable · 2026-10-06.
- **Anti-bypass**: mentores públicos vía vista `mentor_public` sin email/contacto · 2026-10-06.
- **Multi-ciclo**: módulo con código único vinculado a varios ciclos (N:M `ciclo_modulo`) ·
  p. ej. 0373 en DAM/DAW/ASIR · 2026-10-06.
- **i18n**: es sin prefijo, ca con prefijo (`localePrefix: as-needed`) · 2026-10-06.
- ~~**Diseño "HUD Terminal" (opción A)**~~ (sustituida 2026-10-09 por Checkpoint Academy): cian/violeta + táctica, Space Grotesk; verde acid
  solo para aprobado; family claro con teal · elegido por el usuario · 2026-10-06.
- **Precios Fase 1 = extremo bajo de los rangos** de los docs (Compañero 9,90 / Acompaña 79
  / Acompaña+ 149) · a validar · 2026-10-06.
- **Stripe en Fase 1 = mock** (botón suma créditos, sin cobro real) · 2026-10-06.
- **Compra mock: un único movimiento `compra_pack`** con los créditos del pack (bonus
  incluido, como en `pack.credits`) y `expires_at` = +12 meses. Con Stripe real el insert
  pasará al webhook de pago confirmado · 2026-10-07.
- **"Módulos que prepara" = tabla `student_modulo`** (alumno, módulo, fecha de examen),
  separada de `study_plan` (plan inverso, más adelante) · 2026-10-07.
- **Admin solo por script** (`scripts/make-admin.mjs`, service role); el registro público
  nunca da admin. Cambios de rol/verificación/nivel: admin o servidor (`auth.uid()` nulo) ·
  2026-10-07.
- **Acciones de admin con la sesión del admin**, no con service role: la BD revalida (RLS +
  trigger) · 2026-10-07.
- **Un mentor verificado que edita su perfil sigue verificado** (los cambios salen en público
  sin re-revisión) · MVP; revisar si hace falta moderación · 2026-10-07.
- **Sesión en UI con `getUser`, no `getClaims`**: misma verdad que el panel (evita bucles con
  cookies de usuarios borrados/revocados); coste extra asumible (el proxy ya llama a getUser) ·
  2026-10-07.
- **`apply_all.sql` se genera** con `scripts/build-apply-all.mjs` (no editar a mano) · 2026-10-07.
- **Consumo vía RPC con service role**: el servidor autentica y llama a la RPC con el id del
  usuario; cobro + alta en una transacción. Ninguna RPC de consumo es ejecutable desde el
  cliente · 2026-10-08.
- **Tarifas F2.1 = extremo bajo** (ticket normal 3, Express 6; flash 12/13/15 y 1:1 25/30/35
  por nivel mentor/pro/experto) en `product_price` · a validar · 2026-10-08.
- **Tickets**: se cobran al enviar; el alumno recupera los créditos si cancela antes de que un
  mentor lo coja; la repregunta no se cobra; la ganancia del mentor se apunta en su 1.ª
  respuesta. SLA 2 h / 24 h de reloj (horario aún por decidir) · 2026-10-08.
- **Reservas**: el alumno propone hora (Madrid, ≥ 3 h y ≤ 90 días), el mentor confirma o
  rechaza (rechazo = devolución). Cancelación del alumno con devolución si no está confirmada
  o faltan ≥ 24 h; el mentor siempre puede cancelar devolviendo. Ganancia al marcar "hecha" ·
  2026-10-08.
- **Política de cancelación** (pública en `/cancelacion`, refleja lo que aplican las RPC):
  ticket libre o cogido sin respuesta en plazo → devolución íntegra; respondido → no (repregunta
  gratis). Sesión: sin confirmar o confirmada con ≥ 24 h → íntegra; < 24 h o no presentarse → no;
  cancela/rechaza el mentor → siempre íntegra. Créditos no canjeables por dinero salvo
  desistimiento 14 días sobre créditos sin usar · texto provisional, **a revisar legalmente** ·
  2026-10-08.
- **Sala de videollamada provisional = Jitsi** (`meet.jit.si`, nombre aleatorio, solo visible
  para las partes) hasta tener aula integrada · 2026-10-08.
- **Diseño: `docs/diseno/` es la referencia visual y `DISENO.md` manda en el aspecto** (datos,
  lógica, seguridad e i18n siguen CLAUDE.md) · sustituye a "HUD Terminal (opción A)" · 2026-10-09.
- ~~**Marca: Checkpoint Academy**~~ (sustituida 2026-12-10), con **Tutor247** como segundo producto; `hackademyLabs` solo
  nombre del repo · decidido por el usuario · 2026-10-09.
- **Marca: bitabit Academy** (sustituye a Checkpoint Academy; se escribe `bitabit` en minúsculas y junto, «bit a
  bit» en texto corrido), eslogan «0 bugs. 1 aprobado.» combinado con «Aprende con IA. Demuéstralo sin ella.»; se
  mantiene el tema oscuro cian/magenta y las fuentes (NO la paleta clara de la guía) · decidido por David · 2026-12-10.
- **Tutor247: David respondió «no» a si sigue como producto propio** · 2026-12-10 · pendiente de concretar qué
  implica (¿se integra en bitabit Academy con otro nombre?); de momento el código sigue con Tutor247.
- **Colores: cian `#2EF2FF` = Aprueba tu módulo** (primario); **magenta `#FF3DCB` = Tutor247**
  (sustituye al violeta); verde `#7CFF5B` solo aprobado · 2026-10-09.
- **Tema oscuro único**: se elimina el tema claro `family`; landing y panel de familia en
  oscuro con magenta de acento, vigilando AA · 2026-10-09.
- **Fuentes**: Space Grotesk títulos · Inter texto y paneles · JetBrains Mono códigos, RA,
  cifras y etiquetas · 2026-10-09.
- **Ruta de Tutor247: `/tutor247`**; `/familias` redirige (308) a `/tutor247#familias` ·
  2026-10-09.
- **Zona Tutor247 = `data-accent="tutor"`** (cambia `--primary` a magenta) en vez de un segundo
  tema · reutiliza todos los componentes sin variantes nuevas · 2026-10-09.
- **Planes de familia con nombre comercial por i18n** (acompana → «Tutor247 Familia», acompana_plus →
  «Tutor247 Familia+»); precio y features siguen saliendo de BD (79/149 €, no los 89/159 del mockup) ·
  2026-10-09.
- **Diagnóstico con 4 niveles sin migración**: el estado vive en la URL (v/c/a/r por RA); el plan
  inverso sigue con el semáforo (casi y con ayuda = ámbar, mismas horas) · 2026-10-09.
- **Temas de módulo en i18n, no en BD** (`messages/*.json` → `temas`, `temasRa`): son textos de
  marketing que cambian a menudo; si hace falta editarlos desde admin, pasarán a BD · 2026-10-09.
- **Filtros públicos por GET** (`/modulos?ciclo=`, `/mentores?modulo=&idioma=&nivel=`): funcionan sin
  JS y se pueden compartir; esas rutas pasan a renderizarse por petición · 2026-10-09.
- **Testimonios: componente listo y oculto** (`TESTIMONIOS = []`) hasta tener reales con permiso ·
  2026-10-09.
- **Variante `secondary` de Button/Badge = neutra** (superficie gris), aunque `--secondary` sea el
  magenta: evita que cualquier botón secundario parezca "Tutor247" · 2026-10-09.
- **4 niveles desde el semáforo guardado**: verde → Lo domino, rojo → Aún no, ámbar → Casi si
  progreso ≥ 60 % o Con ayuda si no. Sin migración hasta tener progreso por RA (fase 7) ·
  2026-10-09.

- **Mapa guardado con 4 niveles** (`nivel_dominio`) + evidencias inmutables; el semáforo antiguo
  (`ra_assessment`) queda sin usar · 2026-10-10.
- **Sello «Lo entiendo» solo por personas** (mentor de una sesión/ticket de ese módulo, tutor asignado o
  admin); la autoevaluación cambia el nivel pero conserva el sello; el quiz sube como mucho a «Casi» y
  nunca baja · integridad académica, Mapa orientativo · 2026-10-10.
- **Tutor = rol `tutor_referencia`** dado por admin a una cuenta existente (no alumno); un tutor por
  alumno; ve a sus asignados sin email/teléfono · 2026-10-10.
- **Reglas de estado de la cartera** (a validar): riesgo con ≥ 5 días sin actividad, examen ≤ 14 días con
  ≥ 2 RA flojos o informe en rojo; atención con ≥ 3 días, examen ≤ 30 días con algún RA flojo o ámbar ·
  2026-10-10.
- **XP solo por demostrar** (nada por tiempo conectado); racha semanal (≥ 2 días/semana); insignias
  calculadas, no guardadas · docs §8 y mockup · 2026-10-10.
- **Referidos 20 + 20 cr al primer pack, tope 200 cr/trimestre** (cifras del mockup Creditos.html) ·
  a validar · 2026-10-10.
- **RAG con búsqueda full-text de Postgres** (sin embeddings ni proveedor extra) sobre material revisado
  por mentores · 2026-10-10.
- **Aula: Daily.co si hay clave, Jitsi incrustado si no**; editor y pizarra con Supabase Realtime (RLS),
  último en escribir gana (1:1); sin grabación; ventana 15 min antes / 30 min después · 2026-10-10.
- **PWA sin caché de páginas** (son personales): solo página sin conexión · 2026-10-10.

## 6. Decisiones pendientes (las decide el usuario)
- (2026-10-12) Datos del titular para las páginas legales (nombre o razón social, NIF, domicilio): de momento no.
- (2026-10-12) Cuándo borrar las reseñas de ejemplo (como tarde, al abrir al público).
- (2026-10-12) Qué ve el mentor de la demanda: se aplicó el perfil anónimo (sin confirmar por David).
- (cerradas 2026-10-12, agenda y emparejamiento) «Avísame» SIN cuenta permitido (email + consentimiento; se
  enviará cuando haya proveedor de email); huecos de 30 min (flash) o 60 min (1:1); el mentor puede ofrecer un
  hueco a un alumno que espera (fase D); se hace todo antes de desplegar en Vercel. Qué ve el mentor de la
  demanda: perfil anónimo (curso, examen, franjas), sin nombre (recomendación, no confirmado).
- ~~Nombre y marca definitivos~~ → Checkpoint Academy + Tutor247 (2026-10-09).
- Bit: la clave ya está en `.env.local` (falta en Vercel); decidir si queda abierto a cualquier visitante o solo con
  cuenta (coste), y si el modelo sigue siendo Opus 5.5 o uno más barato (Sonnet/Haiku 5.5).
- Email de contacto (dominio) para `NEXT_PUBLIC_CONTACT_EMAIL`; confirmar que el 634 48 40 29 tiene WhatsApp.
- Plazas del programa piloto (CTA final de la portada; hoy «plazas limitadas», sin número).
- Planes Tutor247: precio del Autónomo; ¿Familia/Familia+ a 89/159 € (mockup) o 79/149 € (BD)?;
  renombrar en BD (`plan.name`) y revisar features (hoy en español y con «Acompaña»).
- «Agendar llamada gratis» del mockup: no hay agenda; hoy los CTA de /tutor247 van a `/registro?rol=familia`.
- Foto del fundador para `FounderBlock` (hoy iniciales).
- Revisar los textos de «5 errores que suspenden», temas y subtemas por módulo (`errores`, `temas`,
  `temasRa`, `subtemasRa`).
- Descripción corta y dificultad por módulo (las tarjetas del mockup las muestran; hoy no hay datos).
- Precio real del crédito y % de reparto con mentores (60–70 %).
- Confirmar precios de packs/planes y condiciones de la garantía "Seguimos contigo".
- Mapeo real de equivalencias catalanas (M/UF) y validación de RA con el BOE/decreto.
- MVP: ¿lanzar con 3–5 módulos killer y pocos mentores o catálogo completo?
- Edad/consentimiento: Modo Familia ¿obligatorio para <18 o solo recomendado?
- Aspectos legales: menores, facturación de mentores (autónomos), RGPD de grabaciones.

- Aula: ~~cuenta de Daily.co~~ (creada 2026-10-11; falta método de pago); grupos (≤ 5) en el aula sí/no.
- Validar cifras: XP por acción, niveles, umbrales de alerta del tutor, 20 + 20 cr de referidos y tope.
- Quién llena el banco de material de Bit al principio (hoy está vacío: Bit responde con conocimiento general).
- WhatsApp (empujón diario, quiz por WhatsApp): elegir BSP (Twilio, 360dialog) y número; normativa de
  Meta para asistentes IA (capa-ia §1).

## 7. Problemas conocidos / deuda técnica
- **Enlace de confirmación PKCE** (plantilla por defecto) solo funciona en el mismo navegador
  del registro; con la plantilla `token_hash` funciona en cualquiera. Sin "reenviar email".
- **Tipos de BD a mano** (`src/lib/db-types.ts`) hasta usar `supabase gen types` (CLI/MCP).
- **Equivalencias catalanas y RA** del seed son orientativos → validar.
- **Buscador de la home** postea a `/modulos` (es-centric); afinar i18n del form.
- **Patch next-intl** (`@swc/core` lazy) por Windows App Control: revisar si deja de hacer
  falta en otros entornos o al actualizar next-intl.
- **Borrar un usuario con movimientos en el ledger falla**: el borrado en cascada choca con
  el trigger de inmutabilidad. Necesario definir estrategia (anonimizar en vez de borrar)
  para bajas/RGPD. El preámbulo de `apply_all.sql` ya borra los usuarios de prueba DESPUÉS
  de los drops para evitarlo.
- **Caducidad de créditos**: solo se guarda `expires_at`; falta el job que inserte los
  movimientos `caducidad` negativos.
- **Precios → "Comprar"**: con sesión acaba en `/panel`; sin sesión va a
  `/registro?pack=…` y el parámetro `pack` aún no se usa (no preselecciona el pack).
- **Formularios y reset de React 19**: tras una server action React resetea el formulario.
  Resuelto en auth, onboarding y perfil de mentor (devuelven los valores en error); falta
  "añadir módulo" del alumno (solo pierde la selección).
- **Evitar `redirect()` en Server Components hacia rutas que cambian tras una acción**: el
  router del cliente cachea la redirección. Patrón usado: renderizar el contenido en sitio.
- (Descartado) "el primer click no envía" en las pruebas: era la automatización de Chrome
  (el primer click solo activa la ventana; `document.hasFocus()` = false). No es bug.
- **Header oscuro en páginas claras** (`/familias`) — desaparece en la fase 1 de "Fusión del diseño" (tema oscuro único): el header es global (layout) y no sabe la
  ruta; se ve correcto pero no "family". Revisar si se quiere un header claro en esa zona.
- **`?plan=` en `/registro`** (desde planes Familia) aún no se usa.
- **Migraciones a mano**: el MCP de Supabase no accede a este proyecto (solo ve "gifter"), así
  que cada migración nueva se pega en el SQL Editor. Escribirlas **re-ejecutables** (if not
  exists / drop ... if exists) para que un intento a medias no bloquee el siguiente.
- **Promesas aún no construidas en la web pública**: Bit (IA, WhatsApp, quizzes), Ticket
  Express/Rescate 48h/sesiones reales, aula online, banco de materiales, Plan Módulo con
  garantía y liquidación a mentores (60–70 %, % aún por decidir). La web describe la visión de
  los docs; antes de abrir a usuarios reales, o se construyen o se marcan como "próximamente".
- **RA orientativos**: los de 0485/0484 y los 5 killer nuevos (`supabase/data/ra-killer.json`)
  hay que validarlos con el BOE/decreto; el diagnóstico solo cubre módulos con RA cargados (7).
- **"Días activos" del informe es manual**: no hay registro de actividad del alumno todavía.
- **Nombres de módulo y RA solo en español** en BD: en catalán la búsqueda por nombre catalán no
  encuentra (sí por código y por código catalán).
- **Dev server y mensajes nuevos**: tras añadir claves a `messages/*.json`, las páginas cacheadas del
  dev siguen mostrando la clave hasta reiniciar `npm run dev` (en build no pasa).
- **`Panel.html` del mockup está vacío** (0 bytes): el AppShell sigue la barra lateral de `Creditos.html`.
- **Features de planes en BD solo en español** (se ven en /ca/tutor247 y /ca/precios).
- **Promesas de la portada a validar**: «certificado negativo para trabajar con menores» y «mentores
  verificados» son políticas (no hay flujo que lo compruebe en la plataforma todavía).
- **`/styleguide` con textos en español en el código** (página interna `noindex`); excepción
  consciente a la regla de i18n.
- **Tickets/sesiones sin automatismos**: no hay devolución automática si un ticket cogido no
  se responde en plazo, ni si una solicitud de sesión caduca sin respuesta (el alumno puede
  cancelarla), ni autocompletado de sesiones que el mentor no marca. Falta un job.
- **Incidencias de sesión sin flujo**: si el mentor no se presenta o hay un fallo técnico grave
  no hay botón de reclamación ni canal de contacto; la política pública no lo promete. Decidir
  regla (¿devolución + sin pago al mentor?) y canal.
- ~~Sin disponibilidad del mentor~~ → agenda del mentor (fase A, 2026-10-12).
- **Sin notificaciones** (email) de ticket respondido / sesión confirmada.
- **Filtro anti-contacto** básico (emails, teléfonos españoles, enlaces a apps); el texto de
  sustitución se guarda en español en BD.
- **Avisos de hidratación** en navegador por extensiones del cliente (LanguageTool), no del código.

- **Editor del aula «último en escribir gana»**: si los dos escriben a la vez se pisan; para más de 2
  personas o edición simultánea real habría que pasar a CRDT (Yjs).
- **Jitsi incrustado** (meet.jit.si) exige que un moderador inicie sesión (Google/GitHub) para abrir la sala:
  solo queda como respaldo si Daily falla; con Daily no pasa.
- **Resumen de sesión y quiz** dependen de `ANTHROPIC_API_KEY`; sin clave avisan y no se generan.
- **Límites de Bit/quiz/resumen en memoria** (por instancia), como el widget: freno, no garantía.
- **Familia aún no ve el Mapa del hijo** en su panel (la RLS ya lo permite con la regla de consentimiento).
- **Manifest de la PWA solo en español** (uno por sitio) y `public/offline.html` estático bilingüe:
  excepciones conscientes a i18n.
- **Imágenes de iconos** generadas con sharp desde `public/icons/icon.svg` (regenerar si cambia el logo).

## 8. Cómo arrancar el proyecto
Entorno: Windows + PowerShell. Requiere Node (con npm).

```powershell
npm install            # instala dependencias (postinstall aplica patch-package)
npm run dev            # desarrollo en http://localhost:3000
npm run build          # build de producción (incluye typecheck)
npm start              # servir el build
npm run lint           # eslint
```

Rutas: `/` = español (sin prefijo), `/ca` = catalán. Referencia de diseño: `/styleguide`.

### Decisiones legales (confirmadas por David 2026-10-12)
- Desistimiento: 14 días si no se ha usado ningún crédito del pack (devolución por el mismo medio de pago).
- Créditos de regalo caducan; créditos de packs no se canjean por dinero salvo desistimiento/cancelación.
- Baja por email (no hay botón aún) y supresión de datos manual: falta automatizarlo (deuda RGPD ya anotada).

### Cuentas de prueba (local)
`test.visual.{admin,f7alumna,f7mentora,f7tutor,familia}@tutor247.dev` (admin, alumna Marta, mentora
verificada Laura con agenda lun–jue 18–20, tutor Sergi, familia Carmen). Contraseña: la de los
`scripts/verify-*.mjs` (no se escribe aquí). `apply_all.sql` las borra.

### Base de datos (Supabase)
El esquema y los datos viven en `supabase/`. Para aplicarlos a un proyecto:
- **Cloud (SQL Editor)**: pegar `supabase/apply_all.sql` (re-ejecutable: limpia y recrea).
- **CLI local**: `supabase start` + `supabase db reset` (aplica `migrations/` + `seed.sql`).

Verificación: `node scripts/verify-db.mjs` (catálogo + mentores),
`node scripts/verify-auth.mjs` (trigger + RLS + guard) y
`node scripts/verify-credits.mjs` (ledger + compra mock + `student_modulo`) y
`node scripts/verify-roles.mjs` (guardas de rol + verificación de mentores),
`node scripts/verify-family.mjs` (vinculación familia + consentimiento),
`node scripts/verify-consumo.mjs` (tickets, reservas, cobros, devoluciones, ganancias),
`node scripts/verify-mapa.mjs` (Mapa guardado, evidencias, tutor), `node scripts/verify-logros.mjs`
(XP, quiz, conversaciones, material, referidos) y `node scripts/verify-aula.mjs` (aula y ficheros).
Textos i18n nuevos en bloque: `node scripts/merge-messages.mjs nuevas.es.json nuevas.ca.json`.
RA de catálogo: `node scripts/seed-ra.mjs` (carga `supabase/data/ra-killer.json`).
Admin: `node scripts/make-admin.mjs <email>` (el usuario debe existir).
`node scripts/verify-confirm.mjs` (enlace de confirmación; requiere `npm run dev`).
Tras tocar migraciones o seed: `node scripts/build-apply-all.mjs`.

### Variables de entorno
Copiar `.env.local.example` → `.env.local` y rellenar (NUNCA commitear valores):
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` (publishable)
- `SUPABASE_SERVICE_ROLE_KEY` (secret; solo servidor)
- `NEXT_PUBLIC_SITE_URL` (p. ej. `http://localhost:3000`; respaldo para enlaces de email y enlace de referido)
- `ANTHROPIC_API_KEY` (Bit, quiz, resumen de sesión; solo servidor)
- `DAILY_API_KEY` (opcional; vídeo del aula con Daily.co; vacía = Jitsi)
- `GOOGLE_SITE_VERIFICATION` (opcional; código de Google Search Console)
- `SITE_NOINDEX` (`1` = Google no indexa aunque sea producción; **puesta en Vercel hasta el lanzamiento**)
