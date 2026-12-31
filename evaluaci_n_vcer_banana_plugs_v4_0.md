Rúbrica VCER: Recomendable (90 %)
Versión evaluada: Banana Plugs v4.0 (`banana_plugs_4_0.html`, fecha en la app: 31 de diciembre de 2026) — Evaluación realizada el 31 de diciembre de 2026 sobre el archivo HTML proporcionado en este espacio de trabajo.
Significado del resultado: cumple lo esencial de la guía y puede utilizarse o publicarse; las mejoras propuestas lo completan.

---

## Inventario completo previo a la puntuación

### 1. Datos de personas, almacenamiento y exportación
- **Formularios o entradas de texto:**
  - `projectName` (`<input type="text">`): nombre del proyecto, inicializado aleatoriamente desde `FUNNY_NAMES` (ej. `"Chispas_Locas"`). No pide datos personales.
  - `alias` (`<input type="text">`): etiqueta de hasta 6 caracteres para cada componente.
  - `text` (`<textarea>`): texto libre para anotaciones dentro del esquema.
  - Resto de controles: parámetros eléctricos numéricos/selectores (voltaje, resistencia, capacidad, temperatura, luz, ganancia $\beta$, color de LED, color de cable).
- **Almacenamiento en el dispositivo:** no utiliza `localStorage`, `sessionStorage`, `IndexedDB` ni cookies. Todo vive en memoria de React mientras la pestaña está abierta.
- **Exportación e importación:**
  - `handleExportJSON()`: genera un archivo local `.json` (`version`, `timestamp`, `projectName`, `components`, `wires`) y dispara la descarga manual en el navegador.
  - `handleImportJSON()`: lee un `.json` local mediante `FileReader` sin subirlo a ningún servidor.
  - `handleDownloadImage()`: clona el `<svg>`, lo pinta en un `<canvas>` y descarga un `.png` local con marca de agua `"Made with ♥ & Banana Plugs"`.
- **Comunicaciones con servidores propios o de terceros:** ninguna. No hay `fetch`, `XMLHttpRequest`, WebSockets ni scripts de analítica.

### 2. Imágenes, sonidos, iconos y tipografías
- **Símbolos eléctricos y lienzo:** todos dibujados con primitivas SVG propias dentro de `SymbolRenderer` (pila, fusible, bombilla, resistencia, potenciómetro, interruptores, pulsadores, voltímetro, amperímetro, zumbador, motor DC, LED, diodo, LDR, NTC, condensador, NPN BC547, cruce y texto).
- **Iconos de interfaz:** importados de **Lucide React 0.294.0** (licencia ISC) vía `esm.sh`.
- **Sonidos:** generados sintéticamente en el navegador con **Web Audio API** (`playFuseBlowSound` para fusible/diodo/transistor y oscilador `sawtooth` para el zumbador). No carga archivos de audio externos.
- **Imágenes y logotipos:** no incluye imágenes rasterizadas ni logotipos de terceros.
- **Tipografías:** usa las fuentes genéricas del sistema (`font-sans`, `font-mono`, `sans-serif`, `monospace`). No carga fuentes externas.

### 3. Recursos externos cargados y cuándo
Al abrir el archivo `banana_plugs_4_0.html` en el navegador se cargan automáticamente:
1. `https://cdn.tailwindcss.com` — Tailwind CSS (MIT), estilos de la interfaz.
2. `https://esm.sh/react@18.2.0` — React (MIT), lógica de interfaz.
3. `https://esm.sh/react-dom@18.2.0/client` — React DOM (MIT), renderizado en el DOM.
4. `https://esm.sh/lucide-react@0.294.0` — Lucide React (ISC), iconos de barra y botones.

Enlaces que **solo se abren en ventana nueva** si la persona pulsa en ellos dentro del modal de información:
- `https://creativecommons.org/licenses/by-sa/4.0/deed.es` (licencia CC BY-SA 4.0)
- `https://tailwindcss.com/`, `https://react.dev/`, `https://lucide.dev/` (dependencias)
- `https://vibe-coding-educativo.github.io/vibe-responsable/es/vcer.html?...` (evaluación VCER v3.3)
- `https://github.com/albertogilsanz/bananaplugs` y `https://www.linkedin.com/in/albertogilsanz/` (autor)

---

## Puntuación según la rúbrica VCER

| # | Criterio | Puntuación | Justificación |
|---|----------|------------|---------------|
| 1 | **Contenido** *(eliminatorio)* | **2 / 2** | No se detectan errores conceptuales en los símbolos ni en las relaciones básicas del simulador (ley de Ohm, divisores, polaridad de diodos/LED, NTC con curva exponencial $\beta = 3950$, LDR inversa con la luz, carga/descarga RC y regiones Corte/Activa/Saturación/Roto del NPN). *Conviene revisión humana docente:* el modelo nodal simplificado del NPN (`rBE = 5000 Ω`, `rCE` acotada a `≥ 25 Ω`) y del LED (`rL = 1 Ω`) está calibrado para fines didácticos de iniciación y no sustituye a un simulador SPICE. |
| 2 | **Datos personales** *(eliminatorio)* | **2 / 2** | No pide datos personales, no usa cookies ni analítica, no guarda nada en el servidor ni en almacenamiento persistente del navegador y solo descarga archivos `.json` o `.png` de forma manual en el equipo. |
| 3 | **Entender qué hace** | **2 / 2** | *Qué hace:* simulador web de circuitos eléctricos y electrónicos básicos con símbolos normalizados, edición sobre rejilla, medición de tensión/corriente, animación opcional de flujo de corriente, sonido de zumbador/avería y exportación a JSON/PNG. *Qué guarda:* nada en el navegador; solo archivos JSON/PNG si el usuario los descarga. *Con qué se comunica:* no envía datos a ningún servidor. Todo lo declarado en el modal de información coincide con el código. |
| 4 | **Dependencias** | **2 / 2** | Todo el código y los símbolos propios están dentro del único HTML. Las cuatro cargas externas proceden de CDN conocidos (`cdn.tailwindcss.com` y `esm.sh` para React 18.2.0, React DOM 18.2.0 y Lucide React 0.294.0) y están declaradas con su licencia en el modal. **Qué dejaría de funcionar sin internet:** al abrir el archivo descargado en un ordenador sin conexión, la aplicación no se renderizaría ni tendría estilos ni iconos, ya que React, Tailwind y Lucide se cargan desde internet. |
| 5 | **Accesibilidad** | **1 / 2** | *Método:* solo lectura de código (no ejecutado en navegador con axe-core ni recorrido con tabulador). Los botones principales tienen `aria-label`, `title` y `aria-pressed`; el modal usa `role="dialog"`, `aria-modal="true"` y cierre con `ESC`; y hay atajos de teclado (`Ctrl+Z`, `Ctrl+Y`, `R`, `Supr`, `0-8` para color de cable). Falla en dos aspectos: el lienzo SVG principal (añadir cables, mover componentes y arrastrar deslizadores de potenciómetro/LDR/NTC) depende exclusivamente del ratón, y la interfaz está diseñada para pantalla ancha (`w-24` fija + barra superior densa) con poca adaptación a pantallas estrechas. |
| 6 | **Material ajeno** | **2 / 2** | El único material ajeno son las tres bibliotecas cargadas por CDN —**Tailwind CSS** (MIT), **React / React DOM 18.2.0** (MIT) y **Lucide React 0.294.0** (ISC)—, todas con licencia libre válida, enlazadas y acreditadas en el modal de información. Los símbolos eléctricos y efectos de audio son propios. |
| 7 | **Rastro** | **2 / 2** | Incluye dentro de la propia aplicación un **registro de cambios** desplegable por versiones (`v4.0`, `v3.4`, `v3.2`, `v3.1`) que documenta qué se ha añadido y el motivo de los ajustes clave (por ejemplo, transición suave del NPN para evitar oscilaciones o recolocación del icono de borrar cable para no crear nodos por error). |
| 8 | **Uso de IA** | **2 / 2** | El modal de información indica explícitamente que se ha desarrollado con asistencia de IA y qué comprobaciones manuales ha realizado la persona autora (trazado de circuitos, simulación eléctrica y exportación/importación de proyectos). |
| 9 | **Licencia** | **2 / 2** | Autoría (**Alberto Gilsanz Mir**) y licencia libre (**CC BY-SA 4.0**) visibles en el modal de información, con enlace directo al texto en español (`creativecommons.org/licenses/by-sa/4.0/deed.es`). |
| 10 | **Reutilización** | **1 / 2** | El código está completo en un único archivo legible, sin ofuscar ni comprimir, pero tiene comentarios escasos en la lógica del solver nodal (`solveCircuit`) y carece de una breve guía interna para modificarlo o añadir nuevos componentes. |

**Cálculo final:** $(2 + 2 + 2 + 2 + 1 + 2 + 2 + 2 + 2 + 1) / 20 = 18 / 20 = \mathbf{90\,\%}$

---

## Las tres mejoras que más subirían la puntuación

1. **Accesibilidad de teclado y pantallas estrechas (punto 5, +1 punto → 95 %):** permitir seleccionar/mover componentes y ajustar los deslizadores de LDR/NTC/potenciómetro desde el teclado (por ejemplo con controles accesibles en el panel inferior) y añadir un ajuste responsive para la barra superior y el catálogo en pantallas estrechas.
2. **Documentación y comentarios para reutilización (punto 10, +1 punto → 100 %):** añadir comentarios breves en `solveCircuit` (modelo de NPN, diodo y condensador) y un comentario inicial con los pasos para añadir un componente nuevo a `CATALOG` y `SymbolRenderer`.
3. **Verificación real en navegador con axe-core y tabulador (confirmación del punto 5):** abrir la versión publicada en un navegador, ejecutar `axe-core` tanto en la vista inicial como con un circuito cargado y el modal abierto, y comprobar el orden de foco con `Tab`.