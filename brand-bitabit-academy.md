# bitabit Academy — Guía de marca

> Archivo pensado para personas **y para Claude Code**: si construyes la web o la app de bitabit Academy, lee este documento antes de tocar estilos, colores, tipografías o logos.

## 1. Identidad

- **Nombre:** bitabit Academy (se escribe así: `bitabit` en minúsculas y todo junto, `Academy` con mayúscula). En textos corridos también vale "bit a bit".
- **Eslogan:** **0 bugs. 1 aprobado.**
- **Qué es:** academia online de repaso y mentoría para alumnos de FP de informática (SMX, ASIR/ASIX, DAM, DAW). Vendemos aprobar un módulo concreto, no clases sueltas.
- **Idea de marca:** *del 0 al 1*, de suspendido a aprobado, paso a paso (bit a bit). El **0** es donde empieza el alumno y el **1** verde es el aprobado.
- **Tono:** cercano y con guiños informáticos para los alumnos (bugs, compilar, debug); claro y profesional para las familias. Nunca prometemos hacer prácticas ni exámenes.
- **Asistente IA:** se llama **Bit**.

## 2. Colores

| Token | Hex | Uso |
|---|---|---|
| `--bb-navy` | `#13213C` | Color principal: textos, icono, fondos oscuros |
| `--bb-navy-900` | `#0B1528` | Hover / estados pulsados sobre navy |
| `--bb-green` | `#12B76A` | Acento "aprobado": el "1", CTA, éxito, progreso |
| `--bb-green-700` | `#0E9F5B` | Hover del verde |
| `--bb-green-text` | `#067647` | Texto verde sobre fondo claro (contraste accesible) |
| `--bb-slate` | `#4A5670` | Texto secundario sobre claro ("Academy", eslogan) |
| `--bb-slate-light` | `#B7C2DA` | Texto secundario sobre navy |
| `--bb-bg` | `#F4F6FA` | Fondo general claro |
| `--bb-white` | `#FFFFFF` | Tarjetas, texto sobre navy |

Reglas:
- El verde es **solo acento**: el "1", botones principales, progreso, estados de éxito. No lo uses para bloques grandes ni para texto largo.
- El verde `#12B76A` no tiene contraste suficiente como texto sobre blanco: para texto verde en la interfaz usa `--bb-green-text` (`#067647`). En botones verdes, el texto va en **navy** y en negrita.
- Semáforo del Mapa de Dominio: verde `#12B76A`, ámbar `#F79009`, rojo `#D92D20`.

## 3. Tipografía

| Rol | Fuente | Pesos |
|---|---|---|
| Títulos y logo | **Space Grotesk** | 500, 700 |
| Código, eslogan, detalles "tech" | **JetBrains Mono** | 500, 800 |
| Texto de interfaz y párrafos | **Inter** | 400, 600 |

Las tres son de Google Fonts y gratuitas (licencia SIL OFL). En `fuentes/` están los `.woff2` de Space Grotesk y JetBrains Mono usados en el logo, con sus licencias.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;700&family=JetBrains+Mono:wght@500;800&family=Inter:wght@400;600&display=swap">
```

En Next.js es preferible `next/font/google` con `Space_Grotesk`, `JetBrains_Mono` e `Inter`.

- Titulares: Space Grotesk 700, `letter-spacing: -0.02em`.
- El eslogan siempre en JetBrains Mono, con "1 aprobado." en verde y negrita.

## 4. Archivos del logo

Todos los SVG tienen el texto **convertido a trazados**: se ven igual aunque la fuente no esté instalada. Los PNG están a 4× para que se vean nítidos.

| Archivo | Cuándo usarlo |
|---|---|
| `logo/bitabit-academy-horizontal.svg` | **Logo principal.** Cabecera de la web, documentos, firmas |
| `logo/bitabit-academy-horizontal-fondo-oscuro.svg` | El mismo sobre fondos navy u oscuros |
| `logo/bitabit-academy-vertical(.svg / -fondo-oscuro)` | Carteles, portadas, pantallas de bienvenida, espacios cuadrados |
| `logo/bitabit-academy-sello(.svg / -fondo-oscuro)` | Comunicación con familias, informes, diplomas, certificados |
| `logo/bitabit-academy-wordmark(.svg / -fondo-oscuro)` | Solo el nombre, sin icono ni eslogan (espacios estrechos, menú móvil) |
| `icono/icono-01.svg` (+ PNG 512 y 1024) | Icono suelto: app, avatar, sellos pequeños |
| `icono/icono-01-fondo-oscuro.svg` | Icono sobre fondos oscuros |
| `icono/icono-01-cuadrado.svg` (+ PNG) | Sin esquinas redondeadas: para plataformas que ya recortan (iOS, Android, redes) |
| `favicon/` | `favicon.ico`, `favicon.svg`, PNG 16/32/48/192/512 y `apple-touch-icon.png` |
| `redes/perfil-1080.png` | Foto de perfil en Instagram, TikTok, YouTube, WhatsApp |
| `redes/post-1080-oscuro.png` / `-claro.png` | Publicación de presentación |

Uso en la web:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

```html
<img src="/logo/bitabit-academy-horizontal.svg" alt="bitabit Academy — 0 bugs. 1 aprobado." height="48">
```

### Normas del logo
- Deja alrededor un margen libre de, como mínimo, la mitad de la altura del icono.
- Tamaño mínimo: horizontal 160 px de ancho; icono 24 px.
- No cambies colores, no estires, no añadas sombras ni degradados, no separes el "0" del "1".
- Sobre fotos, coloca el logo encima de una franja navy o blanca, nunca directamente.

## 5. Componentes de interfaz (orientativo)

- Radio de bordes: 8 px (inputs, botones), 20 px (tarjetas), 26/112 del lado (icono).
- Botón principal: fondo `--bb-navy`, texto blanco. CTA de compra/"Empieza": fondo `--bb-green`, texto navy en negrita.
- Tarjetas: fondo blanco sobre `--bb-bg`, sin bordes laterales de color ni degradados.
- Iconos: trazo (outline), 1,5–2 px, color navy o slate. Nada de emojis en la interfaz.
- Progreso: barras o celdas que se llenan de izquierda a derecha, con el último paso en verde (recuerda al logo).

## 6. Tokens

En `tokens.css` tienes las variables CSS y en `tailwind.config.snippet.js` la extensión para Tailwind. Usa siempre los tokens, nunca hex sueltos en los componentes.

## 7. Fuente de diseño

Las propuestas y versiones están en el lienzo de diseño de Claude: https://claude.ai/artifact/ChYVMGSiyf6kJ2ugTTXDfo (tabla "bitabit Academy + eslogan").
