---
title: Señales
description: Mira qué ha empeorado, cuánto puede costar si nada cambia y por qué ha pasado.
sidebar:
  order: 17
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Las señales muestran lo que te arriesgas a perder. Cada noche el análisis compara un periodo reciente con el anterior y marca lo que se ha movido: más quejas, menos elogios, un KPI que empeora, una fuente que se ha quedado en silencio.

Dónde: **Menú › Señales** ([app.deepdots.com/signals](https://app.deepdots.com/signals))

Quién puede hacerlo: todas las personas cuyo rol incluye Señales. Cada usuario puede activar o desactivar sus propios correos de señales. **Análisis a fondo** solo se muestra a las personas que pueden preguntar al asistente.

## Lee el resumen

La tarjeta de arriba, **Qué necesita tu atención**, resume las alertas de la vista actual.

* El titular es una predicción de lo que pierdes si nada cambia, por ejemplo "+2.078 problemas más en las próximas 4 semanas si nada cambia" o "−3 pts de tu NPS total si nada cambia". Es una estimación, no una promesa.
* La línea de debajo cuenta las alertas y dice por dónde empezar.
* Los niveles reparten las alertas según cuánto pesan en tu total: **Crítico** (mueve claramente el total), **Alto** (se nota en el total) y **Vigilar** (un cambio real que pesa poco). Haz clic en un nivel para ver solo esas. **Todas** vuelve a mostrarlas todas.
* El gráfico muestra las últimas semanas. La línea discontinua son las próximas 4 semanas si las alertas mantienen su ritmo.

## Elige qué vigilar

El primer selector de la barra de filtros decide de qué tratan las señales (**Agrupar señales por**):

* **Volumen**: cuánto habla la gente. Por **Tema**, por **Integraciones** (cada fuente) o por **Métrica** (cada valor de una métrica, como una tienda).
* **Impacto**: cómo se mueve un KPI. Por **Tema**, **Integración** o **Métrica**. Elige el KPI en el filtro **KPI**.

Después acota la lista:

* **Tipo**: **Menciones** (todo el feedback), **Problemas** o **Elogios**. Para una fuente, **Menciones** pasa a ser **Respuestas**.
* **Periodo**: **Último día**, **Últimos 7 días**, **Últimos 30 días** o **Últimos 90 días**. Cada uno compara esos días con el mismo número de días anteriores.
* Los tipos de señal de abajo, que aparecen en la barra. Haz clic en uno para ver solo ese tipo.

## Tipos de señal

| Señal | Vistas de volumen | Vistas de impacto |
|---|---|---|
| **Pico** | Sube un 50% o más respecto al periodo anterior | Sube 10 puntos o más |
| **Aumento** | Sube un 20% o más | Sube 3 puntos o más |
| **Desplome** | Baja un 50% o más | Baja 10 puntos o más |
| **Caída** | Baja un 20% o más | Baja 3 puntos o más |
| **Tendencia al alza** | Sube 4 periodos seguidos | Sube 4 periodos seguidos |
| **Tendencia a la baja** | Baja 4 periodos seguidos | Baja 4 periodos seguidos |
| **Sin datos** | La fuente no ha enviado feedback en los últimos días | Igual |

Que un cambio sea una mala noticia depende de lo que cuenta: más problemas es malo, menos elogios es malo, un KPI más bajo es malo.

## Alertas y otros cambios

Por defecto la lista muestra solo alertas: quejas que suben o KPI que empeoran, con confianza media o alta.

* Haz clic en **Ver todo · +N** para ver también los otros cambios. **Solo alertas** vuelve atrás.
* Cada señal tiene una confianza: **Confianza alta** (95% o más), **Confianza media** (del 80% al 95%) o **Confianza baja** (menos del 80%, basada en pocas respuestas). Las señales de confianza baja nunca son alertas.

## Lee una fila

Cada fila muestra el tema, la fuente o el valor, con etiquetas debajo del nombre: el tipo o el KPI, **Nuevo** (encontrado por primera vez en el último análisis), **Predicción** y el periodo. Después:

* **Señal**: el tipo de cambio.
* **Antes** y **Ahora**: los dos periodos. Pasa el ratón por un número para ver sus fechas.
* **Cambio**: la diferencia en su propia unidad, por ejemplo "+38 problemas (+45%)" o "−2,1 pts".
* **Previsión**: una predicción de las próximas 4 semanas si nada cambia. Solo se muestra cuando el mismo método acertó las últimas 4 semanas reales; si no, la celda muestra un guion.
* **Relevancia**: **Crítico**, **Alto** o **Vigilar**.

## Abre una señal

Haz clic en una fila. Se abre un panel con el periodo, el **Cambio** y la **Señal**, y un informe en secciones cortas: **Qué ha pasado**, cómo se compara con el resto (otras fuentes, otros valores o todas las respuestas), **Qué lo explica** con citas de los clientes en sus propias palabras, **Desde cuándo?** y **Qué hacer**. **Abrir feedback**, debajo de una cita, abre la respuesta completa.

Un cambio que no es una alerta todavía no tiene informe. Haz clic en **Generar informe**: tarda unos minutos, puedes cerrar el panel y volver, y el informe se guarda para todo el mundo.

* **Análisis a fondo** abre un chat nuevo con una pregunta sobre esta señal ya escrita. Puedes cambiarla antes de enviarla. Consulta [Pregunta al asistente](/es/platform/guides/requests/).
* **Exportar** descarga la señal y su informe como PDF, una vez escrito el informe.

## Recibe las señales nuevas por correo

1. Elige el producto en la cabecera.
2. Haz clic en el botón de la campana (**Recibir las señales nuevas por correo**). Recibes un correo al día con las nuevas señales **Crítico**. Los días sin una nueva señal Crítico no se envía ningún correo. Vuelve a hacer clic para dejar de recibirlas.

Consulta [Correos que recibes](/es/platform/guides/notification-emails/).

## Busca, guarda y comparte

* El buscador encuentra una señal por su nombre. El botón de filtro acota por fuente de datos y por métrica.
* El menú **⋯** tiene **Filtros guardados**, **Restablecer**, **Copiar enlace** y **Exportar PDF** (toda la vista). Consulta [Proyectos, productos y filtros](/es/platform/guides/filters-and-selectors/).

## Conviene saber

* Las señales se crean por producto, cada noche. Si las de hoy todavía no están listas, la página lo dice: vuelve más tarde.
* Cuando una fuente se queda en silencio, sus caídas se muestran como una sola señal **Sin datos** en lugar de muchas.
* En una vista de Impacto, "Las respuestas han cambiado" avisa de que el número de respuestas se ha movido mucho, así que el KPI puede haber cambiado porque han respondido clientes distintos.
* "Las señales están desactivadas para este producto" significa que el producto no crea señales. "Las señales no se actualizan automáticamente para este producto" significa que ves las últimas que se crearon. Las dos cosas se configuran en el producto, en la pestaña **Procesamiento**. Consulta [Productos y contexto](/es/platform/guides/products-and-context/).
* Para las ganancias (qué arreglar para ganar), consulta [Oportunidades](/es/platform/guides/opportunities/). Para leer el feedback detrás de un tema, consulta [Explorador](/es/platform/guides/explorer/).
