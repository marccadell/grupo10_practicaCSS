# TecnoCafé | Práctica 4 IPO

**Presentación del proyecto — Grupo 10**

TecnoCafé es una propuesta de plataforma web para realizar pedidos anticipados en la cafetería del TecnoCampus. El proyecto está orientado a estudiantes universitarios que disponen de poco tiempo entre clases y necesitan recoger sus pedidos sin esperar largas colas.

Este repositorio contiene la presentación final de la asignatura de Interficies Persona-Ordinador (IPO), en la que resumimos el recorrido de las prácticas anteriores: análisis PACT, benchmarking, sketch, prototipado en Figma, implementación en HTML y definición de estilos CSS.

## Información académica

| Concepto                  | Información                                   |
| ------------------------- | --------------------------------------------- |
| Asignatura                | IPO — Interficies Persona-Ordinador           |
| Titulación                | Grado en Ingeniería Informática (GEISI 1)     |
| Centro                    | TecnoCampus                                   |
| Grupo                     | 10                                            |
| Actividad                 | Práctica 4: presentación del proyecto con CSS |
| Entrega                   | 1 de diciembre de 2026                        |
| Duración de la exposición | 10 minutos por grupo                          |
| Peso de la práctica       | 20 % de A02                                   |

**Integrantes:** Marc Adell, Laia Brugarolas y Roger Buendía.

- [Enunciado de la práctica](https://github.com/marccadell/grupo10_practicaCSS/blob/main/documents/Pr%C3%A1ctica%204%20IPO%20presentaci%C3%B3n%20del%20proyecto%20con%20CSS.pdf)
- [Repositorio de la presentación](https://github.com/marccadell/grupo10_practicaCSS)
- [Diseño en Figma](https://www.figma.com/design/93CuBA6sYQJHrzO3VP39Yq)
- [Repositorio del prototipo HTML de la práctica anterior](https://github.com/marccadell/Practica-3-IPO-prototipo-web-en-HTML)

## 1. Objetivo del proyecto y análisis PACT

La tarea principal consiste en elegir productos desde un dispositivo móvil, seleccionar una hora de recogida, completar el proceso de pedido y mostrar un código de recogida en la cafetería.

| PACT            | Análisis                                                                       |
| --------------- | ------------------------------------------------------------------------------ |
| P — Personas    | Estudiantes universitarios con poco tiempo entre clases.                       |
| A — Actividades | Seleccionar productos, elegir una hora, pagar y mostrar el código de recogida. |
| C — Contexto    | Antes de los descansos universitarios.                                         |
| T — Tecnologías | Navegador web de un smartphone.                                                |

El objetivo de diseño es reducir el número de pasos necesarios y facilitar una experiencia de compra clara y rápida. TecnoCafé se presenta como un prototipo académico: este repositorio no implementa un servicio real de pagos, reservas ni gestión de pedidos.

## 2. Recorrido de las prácticas

### Benchmarking

Analizamos Glovo, Burger King y Deliverum utilizando criterios de eficacia, eficiencia y accesibilidad.

| Plataforma  | Hallazgo documentado                                                        |
| ----------- | --------------------------------------------------------------------------- |
| Glovo       | Facilita la búsqueda de productos, aunque añade pantallas al proceso.       |
| Burger King | Permite programar la recogida, pero requiere demasiados clics.              |
| Deliverum   | Se detectaron dificultades técnicas y de accesibilidad durante el análisis. |

A partir de estos resultados, priorizamos la búsqueda de productos, la organización por categorías, la selección de una franja horaria y un flujo de pedido con pocos pasos.

### Sketch y prototipado en Figma

El sketch inicial permitió definir la distribución del catálogo, el buscador, las categorías y el acceso al carrito. Al trasladarlo a Figma, eliminamos el botón inferior fijo «Ver carrito» para evitar duplicidades y desplazamos la navegación a la parte inferior de la interfaz.

El prototipo se organizó en cuatro pantallas principales:

1. Inicio y catálogo de productos.
2. Detalle del producto y selección de cantidad.
3. Carrito y selección de hora de recogida.
4. Confirmación del pedido y código de recogida.

Utilizamos componentes reutilizables e instancias de Figma, como tarjetas de productos, botones, controles de cantidad, selectores horarios y mensajes de estado. El uso de Auto Layout facilitó la organización y la coherencia visual de los elementos.

Además, diseñamos un caso de error para una franja horaria no disponible. El prototipo muestra un mensaje comprensible y propone seleccionar otra hora sin perder la información del carrito. La finalidad es facilitar la recuperación del error, siguiendo los principios de usabilidad de Nielsen.

### Implementación en HTML

El diseño se trasladó a una estructura HTML que separa el contenido de su presentación visual. Documentamos etiquetas semánticas, jerarquía de encabezados, enlaces relativos, asociación de etiquetas con campos de formulario y textos alternativos de las imágenes.

La diapositiva 7 incluye un ejemplo del catálogo sin estilos CSS y explica un fragmento representativo del prototipo HTML. La navegación del prototipo se plantea mediante enlaces entre páginas.

### De Figma a CSS

La diapositiva 8 documenta la tipografía Inter y una propuesta de variables CSS para reproducir los estilos de la aplicación. La diapositiva 9 muestra la clase `.producto-card`, aplicada conceptualmente a los elementos de producto (`<li>`) para reutilizar su diseño: distribución vertical, espaciado, fondo, borde y esquinas redondeadas.

Estos fragmentos se muestran como ejemplos de la interfaz de TecnoCafé. La presentación web tiene su propia hoja de estilos compartida y una identidad visual diferenciada.

## 3. Contenido de la presentación

La presentación está formada por 11 diapositivas independientes, conectadas mediante enlaces HTML. Cada una recoge un apartado del enunciado.

| N.º | Diapositiva                                     | Contenido                                                             |
| --- | ----------------------------------------------- | --------------------------------------------------------------------- |
| 01  | [Index](index.html)                             | Identificación del equipo y del proyecto.                             |
| 02  | [Presentación del proyecto](02-proyecto.html)   | Tarea principal, objetivo y análisis PACT.                            |
| 03  | [Benchmarking](03-benchmarking.html)            | Plataformas analizadas, criterios y hallazgos.                        |
| 04  | [Sketch](04-sketch.html)                        | Boceto a mano y cambios introducidos en Figma.                        |
| 05  | [Figma: componentes](05-figma-componentes.html) | Capturas de la pantalla relevante y de la biblioteca de componentes.  |
| 06  | [Figma: caso de error](06-figma-error.html)     | Franja horaria no disponible y propuesta de recuperación.             |
| 07  | [Prototipo HTML](07-html.html)                  | Captura del prototipo sin CSS y fragmento de código semántico.        |
| 08  | [De Figma a CSS](08-figma-a-css.html)           | Tipografía, paleta y propuesta de variables CSS.                      |
| 09  | [Fragmento de CSS](09-css-fragmento.html)       | Estilo de la tarjeta de producto y explicación del selector de clase. |
| 10  | [Dificultades](10-dificultades.html)            | Problemas, soluciones y mejoras futuras.                              |
| 11  | [Conclusiones](11-conclusiones.html)            | Recorrido completo y resultados del proyecto.                         |

## 4. Tecnologías y diseño de la presentación

- **HTML:** estructura de las diapositivas y navegación mediante enlaces relativos.
- **CSS:** estilos compartidos, variables globales en `:root`, Flexbox, Grid, selectores condicionales y efectos visuales.
- **Bootstrap 5:** sistema de contenedores, filas y columnas responsive; se referencia mediante CDN.
- **Figma:** diseño del prototipo móvil, componentes y documentación visual.
- **GitHub:** control de versiones, colaboración y publicación del repositorio.

### Estructura común y navegación

Cada diapositiva contiene una cabecera con acceso directo a las 11 páginas, un bloque de título e información del equipo, una zona principal de contenido y un pie con navegación anterior/siguiente. La primera diapositiva permite avanzar y la última permite regresar al inicio mediante «Reiniciar Presentación».

Los estilos se centralizan en `styles/styles.css`. El contenido se organiza con la cuadrícula de Bootstrap y clases propias como `.slide`, `.container-img`, `.code-example` y `.btn-actions`.

### Estilos visuales implementados

La presentación utiliza una paleta cálida de tonos beige y marrón, botones naranja, tarjetas con sombras y una imagen de fondo difuminada. El fondo se genera mediante `body::before`, con `filter: blur(12px)` y `opacity: 0.35`, evitando desenfocar el contenido principal.

| Variable CSS           | Valor     | Uso                                 |
| ---------------------- | --------- | ----------------------------------- |
| `--color-primary`      | `#674533` | Cabecera y elementos principales    |
| `--color-bg`           | `#F5EBE0` | Fondo de la cabecera de diapositiva |
| `--color-bg-secondary` | `#EDEDE9` | Superficies secundarias             |
| `--color-surface`      | `#E3D5CA` | Barra de navegación                 |
| `--color-surface-hgl`  | `#D5BDAF` | Tono complementario definido        |
| `--color-border`       | `#D6CCC2` | Bordes y contenedor principal       |
| `--color-bg-btn`       | `#E6956A` | Botones de navegación               |
| `--color-text`         | `#302923` | Color de texto principal definido   |

La hoja de estilos declara Raleway, Montserrat, Arial y `sans-serif` como familia tipográfica de la presentación. La fuente Inter corresponde al diseño del prototipo documentado en la diapositiva 8. La disponibilidad de las fuentes locales determina cuál se utiliza finalmente.

También se adaptó la distribución de imágenes: una sola tarjeta puede abarcar la cuadrícula; dos tarjetas consecutivas se organizan en una columna y dos filas mediante `:has()`. La clase `.second`, utilizada en las diapositivas 6 y 10, limita el ancho de la tarjeta al 60 % y la centra. Los bloques de código utilizan un fondo oscuro y permiten desplazamiento interno cuando resulta necesario.

## 5. Estructura del repositorio

```text
grupo10_practicaCSS/
├── README.md
├── index.html
├── 02-proyecto.html
├── 03-benchmarking.html
├── 04-sketch.html
├── 05-figma-componentes.html
├── 06-figma-error.html
├── 07-html.html
├── 08-figma-a-css.html
├── 09-css-fragmento.html
├── 10-dificultades.html
├── 11-conclusiones.html
├── styles/
│   └── styles.css
├── images/
│   └── Capturas, fotografías, iconos y recursos gráficos
└── documents/
    └── Práctica 4 IPO presentación del proyecto con CSS.pdf
```

La estructura representa las rutas que utilizan los documentos HTML. Las imágenes y el PDF deben conservarse en sus carpetas correspondientes para que los enlaces funcionen correctamente.

## 6. Cómo ejecutar la presentación

No es necesario instalar dependencias mediante npm ni configurar un servidor de aplicaciones o una base de datos. Se necesita un navegador moderno y conexión a Internet para cargar Bootstrap desde su CDN.

Clonar el repositorio:

```bash
git clone https://github.com/marccadell/grupo10_practicaCSS.git
cd grupo10_practicaCSS
```

Abrir `index.html` en el navegador o utilizar la extensión Live Server de Visual Studio Code.:

```bash
python -m http.server 8000
```

Acceder a `http://localhost:8000/`. Los botones numerados permiten acceder directamente a cualquier diapositiva, mientras que los botones inferiores permiten avanzar o retroceder.

## 7. Requisitos técnicos y revisión de entrega

El enunciado establece una web de 11 páginas con rutas relativas, un CSS común, navegación coherente y una estructura adecuada para su proyección. Recomienda un elemento visual y aproximadamente cinco puntos por diapositiva.

| Requisito                         | Situación o comprobación                                                    |
| --------------------------------- | --------------------------------------------------------------------------- |
| 11 páginas HTML independientes    | Incluidas en la presentación.                                               |
| Navegación anterior/siguiente     | Destinos de los enlaces definidos en los HTML, con acceso directo numerado. |
| CSS propio compartido             | Referenciado desde las 11 páginas como `styles/styles.css`.                 |
| Idioma y título                   | Las páginas declaran `lang="es"` y un título.                               |
| Textos alternativos               | Atributos `alt` presentes; revisar que describan adecuadamente cada imagen. |
| Fuente sans-serif y legibilidad   | Fuente sans-serif declarada; revisar los tamaños de texto y contraste.      |
| Ajuste a pantalla y zoom al 150 % | Comprobación obligatoria en navegador antes de la entrega.                  |
| Rutas y recursos gráficos         | Verificar la carga de todas las imágenes, el CSS y el documento PDF.        |

Los tamaños mínimos exigidos son **40 px para títulos, 24 px para texto principal y 18 px para texto secundario**. La prueba al 150 % de zoom debe confirmar que no aparece desplazamiento ni texto cortado. Estas comprobaciones requieren revisar la presentación con todos sus recursos cargados; no constituyen una certificación de accesibilidad ni de cumplimiento visual.

## 8. Dificultades, soluciones y mejoras futuras

Una de las principales dificultades fue organizar el prototipo en Figma mediante componentes, instancias y Auto Layout, y trasladar su estructura al HTML manteniendo la coherencia del diseño.

Durante el desarrollo trabajamos el caso de error de selección horaria, la corrección de rutas relativas, la adaptación de las imágenes a las diapositivas y la centralización de estilos CSS. La reutilización de componentes y reglas comunes ayudó a evitar duplicidades y mantener una estructura más consistente.

Como mejoras futuras, definiríamos la guía de estilos y la nomenclatura de archivos desde el inicio, realizaríamos pruebas de usabilidad con estudiantes reales del campus y validaríamos de forma sistemática la navegación, el contraste y la adaptación al proyector.

## 9. Conclusiones

Con TecnoCafé hemos aplicado las distintas fases del diseño de interfaces: análisis de necesidades, comparación de soluciones existentes, diseño de bocetos, prototipado, estructura HTML y definición de estilos CSS.

Se consiguió definir un flujo de pedido en cuatro pantallas, representar la confirmación y el código de recogida, diseñar un caso de error comprensible y crear una presentación web que reúne el trabajo realizado durante las prácticas de IPO.

El proyecto nos ha permitido comprender la importancia de la usabilidad, la accesibilidad, la coherencia visual y la reutilización de componentes al diseñar una interfaz centrada en las necesidades del usuario.

---

Proyecto TecnoCafé del Grupo 10 — GEISI 1 TecnoCampus Curso 2026–2027

