---
title: Popups
description: Muestra una encuesta como popup en tu web o tu app, elige quién la ve y cuándo, y actívala o desactívala.
sidebar:
  order: 7
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Un popup muestra una de tus encuestas dentro de tu web o tu app. Los popups pertenecen a una integración **App o web**: los configuras en su pestaña **Popups**.

Dónde: **Menú › Fuentes de datos › Integraciones**, después tu app o tu web, pestaña **Popups** ([app.deepdots.com/collections/integrations](https://app.deepdots.com/collections/integrations))

Quién puede hacerlo: todas las personas cuyo rol tiene **Integraciones y encuestas** pueden abrir la página de la app. Para cambiar popups necesitas **Editar** en **Popups** en el rol.

Antes de tu primer popup, tus desarrolladores añaden el SDK de popups a la web o la app: consulta [SDK Popup Web](/es/popup-web/) o [SDK Popup Nativo](/es/popup-native/). Para añadir la app en sí, consulta [Integraciones](/es/platform/guides/integrations/).

## Añade un popup

1. Abre la pestaña **Popups** de la app.
2. Haz clic en **Agregar nuevo popup**.
3. En **Encuesta**, elige la encuesta que se mostrará.
4. Configura las secciones que necesites (más abajo).
5. Haz clic en **Guardar** o en **Guardar y salir**.

Para empezar desde un popup que ya existe, usa **Clonar** en su tarjeta.

## Elige cuándo y a quién

* **Disparador**: **Después de un tiempo en la página**, **Al desplazarse**, **Al salir**, **Al hacer clic** o **EVENT**. El valor dice cuándo se dispara; **Retraso** espera ese número de segundos más. Usa **Añadir trigger** para tener más de uno.
* **Segmentación de audiencia**: limita por **Idioma**, **Rutas** y **Rutas excluidas**.
* **Audiencia**: muestra el popup solo a las personas de una de estas audiencias. Vacío significa todo el mundo. Gestiona las audiencias en **Menú › Ajustes › Audiencias**.
* **Restricción**: **Añadir límite** para limitar cuántas personas lo ven o cuántas respuestas recoge.
* **Reglas de reaparición**: evita mostrar el popup otra vez demasiado pronto.
* **Exclusiones**: personas que nunca ven este popup, por ID de usuario, correo o `@dominio`, por atributo, o porque vieron o respondieron un popup hace poco.
* **Estilo**: título, posición y fuente. **Botones de acción personalizados** cambia los botones.

## Activa o desactiva un popup

Cada tarjeta de popup muestra **Activo** o **Borrador**.

* Para detenerlo, haz clic en **Pasar a borrador**. Nadie lo ve hasta que lo vuelves a activar.
* Para ponerlo en marcha, haz clic en **Activar** y confirma en **Activar este popup**.

Las dos cosas se aplican al momento, sin **Guardar**.

## Resultados y reglas del proyecto

En la pestaña Popups de la app, **Resultados** muestra cómo funcionan los popups y **Exclusiones** contiene las reglas propias del proyecto para todos los popups. La pestaña **Contactos** muestra quién vio los popups.

## Conviene saber

* Un popup que añades aquí está activo en cuanto lo guardas. Un popup que crea el asistente por ti empieza como **Borrador**.
* Sin límite, el popup puede mostrarse cada vez que se dispara su disparador.
* Los visitantes anónimos nunca coinciden con una audiencia.
* Las exclusiones por correo, dominio o atributo solo funcionan si la web los envía como atributos del contacto junto con el ID de usuario.
* Cambiar de página cancela el **Retraso** de un disparador.
* **Menú › Fuentes de datos › Encuestas** también puede mostrar un botón **Popups**, para popups que no están vinculados a una app. Funcionan igual.
