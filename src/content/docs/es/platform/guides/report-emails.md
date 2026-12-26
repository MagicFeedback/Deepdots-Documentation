---
title: Correos de informes
description: Envía un informe por correo como PDF cada vez que esté listo, cambia quién lo recibe o detén el correo.
sidebar:
  order: 3
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Un informe se envía por correo mediante una acción: una automatización que envía el informe como PDF cada vez que está listo. Ves y gestionas estas acciones desde el propio informe o desde la página Acciones.

Dónde: **Menú › Informes** ([app.deepdots.com/insights/reporting](https://app.deepdots.com/insights/reporting)) y **Menú › Ajustes › Acciones** ([app.deepdots.com/actions](https://app.deepdots.com/actions))

Quién puede hacerlo: todas las personas que pueden abrir informes ven qué acciones envían un informe. Para crear o cambiar esas acciones necesitas acceso a Acciones en tu rol.

## Mira quién recibe un informe

1. Abre el informe desde **Menú › Informes**.
2. Haz clic en el botón de acciones de arriba (**Acciones**, o por ejemplo **2 acciones**).
3. El panel **Acciones de este report** lista, en **Envían este report**, cada acción con sus destinatarios, si está **Activa** o **Inactiva**, y su última ejecución.

En la lista de Informes, un informe que se envía por correo muestra una etiqueta como **1 por correo**.

## Envía un informe por correo

1. Abre el informe y haz clic en su botón de acciones.
2. Haz clic en **Enviar este report**. Se abre una acción nueva desde la plantilla **Informe listo**, con el informe ya elegido.
3. En **Quién lo recibe**, escribe las direcciones de correo, separadas por comas.
4. Cambia el **Asunto del email** si quieres. Puedes añadir fechas como `{{ monthName }}`, `{{ week }}` o `{{ previousMonthName }}`.
5. Haz clic en **Crear**.

A partir de ahora el informe se envía como PDF cada vez que esté listo. Para recibirlo cada semana o cada mes, dale una programación al informe: consulta [Informes y programaciones](/es/platform/guides/reports-and-schedules/).

## Añade o quita destinatarios

1. Abre el panel de acciones del informe y haz clic en la acción, o búscala en **Menú › Ajustes › Acciones**.
2. Abre el paso **Enviar email** y cambia **Destinatarios**.
3. Haz clic en **Guardar**.

## Detén el correo

1. Abre la acción.
2. Haz clic en **Desactivar** y después en **Desactivar**. La acción deja de ejecutarse y puedes volver a activarla en cualquier momento.

También puedes abrir el menú de la acción en **Menú › Ajustes › Acciones** y elegir **Deprecar action**. Elige **Eliminar** solo si no la vas a querer nunca más.

## Conviene saber

* El correo sale cuando se genera el informe. Un informe que se genera **Una vez, ahora** solo se envía esa vez.
* Un informe **Sin datos** en su periodo no se genera, así que no se envía ningún correo.
* Una acción también puede enviar todos los informes de un tipo, o todos los informes. El panel lo muestra debajo de cada acción, por ejemplo **Todos los reports de este tipo**.
* **Enviar una prueba** no está disponible para los correos de informes.
* Una pregunta que se repite de forma programada en Research tiene su propio correo: la persona que preguntó recibe cada ejecución, y también quien esté en **Cc**. Consulta [Research](/es/platform/guides/requests/).
* Regenerar un informe solo lo vuelve a enviar por email a sus destinatarios si marcas **Enviarlo de nuevo por email a sus destinatarios**. La casilla está desmarcada por defecto. Las ejecuciones programadas siempre envían el email.
