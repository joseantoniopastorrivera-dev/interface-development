# Sesión 1: Orientación: qué es Metabase y cómo "piensa"

## Resumen

- **BI de autoservicio:** Metabase conecta las tablas crudas de una base de datos con gráficos y tablas reutilizables sin depender de SQL para consultas habituales.
- **Bloques principales:** Las **Preguntas** (`/question/...`) son consultas individuales; los **Dashboards** (`/dashboard/...`) agrupan varias preguntas y filtros globales; las **Colecciones** (`/collection/...`) organizan y controlan quién ve cada recurso.
- **Modelos y tablas:** Dentro de `DATA -> Databases` están las tablas originales (como `Orders` en `Sample Database`) y en `Models` (`/model/...`) las tablas curadas con uniones listas para consultar (como `Orders + People`).
- **X-ray (Rayos X):** Genera un dashboard exploratorio automático sobre cualquier tabla; se puede conservar como dashboard permanente pulsando **Save this**.
- **Modelo mental:** Base de datos -> Tablas/Modelos -> Preguntas -> Dashboards -> Alertas y suscripciones.

## Quiz de repaso

### Pregunta 1

**Enunciado:** Si en Metabase quieres compartir un panel con varios indicadores de ventas para que el equipo de dirección lo revise cada lunes, ¿qué pieza debes crear para agrupar esos indicadores y dónde conviene guardarla para que todos puedan verla?

- **Tu respuesta:** Primero crear las preguntas individuales (tabla de ventas, gráfica de tendencia), luego agruparlas en un **dashboard** y guardarlo en una colección compartida (como *Our analytics*, en vez de tu colección personal).
- **Corrección:** Correcta (tras precisar el contenedor y el destino compartido).

### Pregunta 2

**Enunciado:** Cuando pulsas el botón del rayo (**X-ray**) sobre una tabla como `Orders` en `Sample Database`, ¿qué genera Metabase exactamente y qué tienes que hacer si quieres conservar ese resultado para consultarlo más adelante?

- **Tu respuesta:** Genera automáticamente posibles consultas y desgloses (pedidos por producto, por estado, etc.) en un dashboard temporal; para conservarlo pulsas **Save this** y lo guardas en una colección.
- **Corrección:** Correcta.

### Pregunta 3

**Enunciado:** Según nuestro modelo mental (`Base de datos -> Tablas/Modelos -> Preguntas -> Dashboards -> Alertas y suscripciones`), ¿en qué orden tendrías que construir las piezas desde cero si acabas de conectar una base de datos nueva y quieres acabar teniendo un panel con métricas de ventas?

- **Tu respuesta:** Primero conectas la base de datos, luego lanzas las preguntas, después montas los dashboards con esas preguntas y, por último, generas alertas o suscripciones sobre ellos.
- **Corrección:** Correcta.

## Dudas pendientes

- Ninguna.
