---
title: Métricas y KPI
description: Crea las métricas que se leen de cada feedback, construye KPI a partir de ellas y elige dónde se muestran.
sidebar:
  order: 13
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Una métrica es algo que se mide en cada feedback, como una tienda, una marca o una valoración. Un KPI es una puntuación calculada a partir de los valores de las métricas, como un CSAT o un NPS.

Dónde: **Menú › Ajustes › Métricas** ([app.deepdots.com/metrics](https://app.deepdots.com/metrics)) y **Menú › Ajustes › KPI** ([app.deepdots.com/kpis](https://app.deepdots.com/kpis))

Quién puede hacerlo: las personas cuyo rol incluye los permisos de **Métricas**. Crear, editar y eliminar son permisos distintos.

## Tipos de métrica

El filtro **Tipo** de la página Métricas muestra tres clases:

- **Automático** (**Auto** en la columna **Tipo**): se crea por ti a partir de un campo que tu fuente ya envía, como una columna o una pregunta de encuesta. Se queda fuera de los filtros y los dashboards hasta que la activas.
- **Manual**: la creas tú, normalmente se lee del texto del feedback siguiendo la **Consulta** de la métrica.
- **KPI**: una puntuación calculada a partir de otras métricas. Se gestionan en la página KPI.


## Crea una métrica

1. En la página Métricas, haz clic en **Nueva métrica**.
2. Haz clic en **Usar plantillas** para empezar desde una métrica ya hecha, o rellena tú el formulario.
3. Rellena **Nombre**, **Descripción**, **Nombre de la métrica**, **Producto**, **Tipo** y **Objetivo**.
4. Añade los **Valores** que puede tomar, la **Consulta** (qué buscar en el feedback) y algunos **Ejemplos**.
5. Elige **Usar como filtro** y **Restringida** y haz clic en **Enviar**.

## Edita o elimina una métrica

Abre el menú **⋯** en la fila de la métrica:

- **Editar** abre el mismo formulario. Haz clic en **Actualizar** para guardar.
- **Asignar** vincula la métrica a las fuentes de las que se debe leer.
- **Eliminar** la quita después de que confirmes.

En una métrica **AUTO** la mayoría de los campos están bloqueados, porque los decide la fuente.

## Favoritas, dashboards y filtros

Los iconos de cada fila de métrica activan y desactivan esto:

- **Favorito** (el corazón): la métrica aparece como filtro propio en la barra de filtros de **Paneles de control** y **Explorador**.
- **Mostrar en paneles** / **Ocultar de los paneles**: si los dashboards pueden usarla.
- **Usar como filtro** / **Dejar de usar como filtro**: si se puede elegir como filtro.

## Crea un KPI

1. En la página KPI, haz clic en **Nuevo KPI**.
2. Escribe un **Nombre** y elige el **Producto**.
3. Elige el tipo: **CSAT**, **NPS** o **Puntuación neta**, y si **Más alto es mejor**.
4. En **Métricas y cómo cuenta cada valor**, haz clic en **Añadir una métrica**. Coloca cada valor como **Positivo**, **Neutro**, **Negativo** o **No cuenta**.
5. Revisa la **Vista previa** y haz clic en **Guardar**.

## Edita un KPI

Haz clic en el KPI de la lista. En el menú **⋯** de una fila también encuentras:

- **Marcar por defecto**: el KPI que se usa cuando un dashboard u Oportunidades no tiene ninguno elegido.
- **Eliminar**.

## Conviene saber

- Hay que colocar todos los valores antes de poder guardar un KPI. Los valores que se quedan en **No cuenta** quedan fuera del total.
- La **Vista previa** cuenta todas las respuestas hasta ahora. No se guarda nada hasta que haces clic en **Guardar**.
- Una métrica restringida solo es visible para los roles que pueden ver métricas restringidas.
- Cambiar la pregunta de una métrica solo afecta al feedback nuevo. Cambiar cómo cuenta un KPI los valores también cambia los resultados pasados.
- Cuando no has elegido un KPI, los dashboards y Oportunidades muestran el KPI por defecto.
