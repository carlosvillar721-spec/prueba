# 🐟 Infografía Interactiva — Trucha Arco Iris en Jaulas Flotantes

Infografía estadística interactiva basada en el **Manual de Cultivo de Trucha Arco Iris en Jaulas Flotantes** (Mendoza & Palomino, 2004 · FONDEPES). Presenta 10 parámetros técnicos clave en un diseño de tarjetas con revelación progresiva de datos al interactuar.

---

## 📁 Estructura del proyecto

```
trucha-infografia/
│
├── index.html          # Archivo principal — toda la aplicación en un solo documento
├── README.md           # Este archivo
│
└── assets/             # Íconos SVG originales (Adobe Illustrator)
    ├── agua.svg                  # Gota de agua — oxígeno disuelto
    ├── barras.svg                # Gráfico de barras — factor de conversión
    ├── calendario.svg            # Calendario — CO₂ en agua
    ├── campeon.svg               # Trofeo — supervivencia
    ├── canasta.svg               # Canasta — alimentación
    ├── casa.svg                  # Casa/instalación — profundidad de jaulas
    ├── circulo_estadistico.svg   # Gráfico circular — oxígeno disuelto
    ├── datos.svg                 # Documento — pH del agua
    ├── icono10.svg               # Trucha — diseño con trazo (stroke)
    ├── pescando.svg              # Pescador — costo de alimento
    └── tina_con_pescados.svg     # Jaula con truchas — densidad de carga
```

> **Nota:** En la versión de producción (`index.html`), todos los SVG están incrustados directamente como código inline dentro del HTML. La carpeta `assets/` representa la fuente original de los archivos gráficos; no es requerida para que la infografía funcione.

---

## 🛠️ Tecnologías utilizadas

El proyecto sigue un enfoque de **archivo único autocontenido** — cero dependencias locales, cero frameworks.

| Capa | Tecnología | Detalle |
|---|---|---|
| Estructura | **HTML5 semántico** | Etiquetas `<article>`, `<main>`, `<header>`, `<footer>` con atributos ARIA |
| Estilos | **Vanilla CSS3** | Variables CSS, Grid Layout, transiciones, `box-shadow: inset`, `color-mix()` |
| Interacción | **Vanilla JavaScript (ES6)** | Eventos `click` y `keydown`; sin librerías externas |
| Tipografía | **Google Fonts (CDN)** | `Playfair Display` (700) · `DM Sans` (300, 400, 500, 600) |
| Gráficos | **SVG inline** | Íconos vectoriales de Adobe Illustrator incrustados directamente en el HTML |

### Características técnicas destacadas

- **Mobile-first:** grid fluido con `auto-fill` y `minmax(260px, 1fr)` que se adapta desde 320 px hasta pantallas anchas.
- **Revelación progresiva:** las cifras parten con `opacity: 0; transform: translateY(8px)` y se animan al estado `:hover`, `:focus-visible` o `.active`.
- **Accesibilidad:** tarjetas con `role="button"`, `tabindex="0"`, soporte de teclado (`Enter` / `Space`) y compatibilidad con `prefers-reduced-motion`.
- **SVG adaptable:** los paths heredan el `fill` del contenedor `.card-icon svg`, permitiendo cambiar toda la paleta de íconos desde una sola variable CSS.
- **Sin dependencias de build:** no requiere Node.js, Webpack, npm ni ningún proceso de compilación.

---

## 🚀 Cómo visualizar la infografía localmente

### Opción 1 — Abrir directamente en el navegador (más simple)

1. Descarga o clona el repositorio.
2. Navega hasta la carpeta del proyecto.
3. Haz doble clic sobre `index.html`.

El archivo se abrirá en tu navegador predeterminado. Funciona en Chrome, Firefox, Safari y Edge sin configuración adicional.

```
# En sistemas Unix/macOS también puedes usar:
open index.html

# En Linux:
xdg-open index.html
```

---

### Opción 2 — Servidor local con Python (recomendado para desarrollo)

Si tienes **Python 3** instalado:

```bash
# 1. Entra a la carpeta del proyecto
cd trucha-infografia

# 2. Levanta un servidor local en el puerto 8000
python -m http.server 8000

# 3. Abre en el navegador
# http://localhost:8000
```

Con **Python 2** (legacy):

```bash
python -m SimpleHTTPServer 8000
```

---

### Opción 3 — Servidor local con Node.js

Si tienes **Node.js** instalado:

```bash
# Usando npx (sin instalación global)
npx serve .

# O con http-server
npx http-server . -p 8080
```

---

### Opción 4 — Extensión VS Code

Si usas **Visual Studio Code**, instala la extensión [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer):

1. Abre la carpeta del proyecto en VS Code.
2. Haz clic derecho sobre `index.html` en el explorador de archivos.
3. Selecciona **"Open with Live Server"**.
4. El navegador se abrirá automáticamente en `http://127.0.0.1:5500`.

---

## 🎨 Paleta de colores

| Variable CSS | Valor HEX | Uso |
|---|---|---|
| `--c-sky` | `#c8e3ea` | Encabezados de tarjeta, texto de acento |
| `--c-ocean` | `#306182` | Fondo de tarjetas, íconos |
| `--c-moss` | `#5e7750` | Variante de acento (cada 3.ª tarjeta) |
| `--c-gold` | `#d4a843` | Línea divisora animada, badge de cabecera |
| `--c-ink` | `#1a2e3b` | Texto oscuro sobre fondos claros |
| `--c-mist` | `#a0bbc5` | Texto secundario y subtítulos |

---

## 📊 Datos estadísticos incluidos

| # | Parámetro | Valor | Unidad |
|---|---|---|---|
| 1 | Alimentación (alevines) | 8 – 9 | % biomasa/día |
| 2 | Temperatura óptima | 11 – 15 | °C |
| 3 | Densidad máxima en jaulas | 13 | kg/m³ |
| 4 | Factor de conversión alimenticia | 1:1 – 1:1.2 | FCA |
| 5 | Supervivencia fase inicial | 99 | % |
| 6 | Oxígeno disuelto | 7 – 9 | ppm (mg/L) |
| 7 | Costo de alimento sobre total | 50 – 60 | % |
| 8 | pH del agua | 7 – 9 | pH |
| 9 | CO₂ en agua | 0 – 2 | ppm |
| 10 | Profundidad de instalación | 10 – 20 | metros |

---

## 📖 Fuente bibliográfica

> Mendoza, R. & Palomino, A. (2004). *Manual de cultivo de trucha arco iris en jaulas flotantes.* Lima: FONDEPES — Fondo Nacional de Desarrollo Pesquero.

---

## ✏️ Créditos

Diseñado por **Carlos Villar**  
Íconos SVG originales elaborados en Adobe Illustrator 29.3  
Desarrollado con el modelo **RISEN** de ingeniería de prompts
