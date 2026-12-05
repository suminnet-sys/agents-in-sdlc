---
title: "Lección 12: Publica el sitio con GitHub Pages"
description: "Utiliza la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de incorporación de cambios y comprobar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Publica el Space Quiz en GitHub Pages para que todo el mundo pueda probarlo. Copilot puede preparar el flujo de trabajo y guiarte durante la publicación, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté disponible.

En esta lección:

- pedirás a Copilot que configure la publicación en GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de incorporación de cambios antes de combinarlos;
- supervisarás la publicación y comprobarás el sitio publicado.

## Escenario

El Space Quiz ya está en un repositorio de GitHub, pero las personas aún necesitan una forma sencilla de probarlo. Si publicas el sitio de un solo archivo con GitHub Pages, estará disponible en una URL pública sin añadir un servidor ni una dependencia de ejecución.

## Pide a Copilot que prepare la publicación

> [!WARNING]
> Crear una solicitud de incorporación de cambios puede confirmar y publicar código. Antes de enviar esta solicitud, revisa la configuración de aprobaciones y el repositorio de destino. Si seleccionas **Approve all**, no esperes que aparezca otro cuadro de confirmación.

En la sesión de la aplicación Copilot para `space-quiz`, envía esta solicitud:

```plaintext
Prepara la publicación de este repositorio en GitHub Pages. Crea un flujo de trabajo de GitHub Actions que, si hace falta, compile el sitio y lo publique en GitHub Pages después de que lleguen cambios a la rama predeterminada. Si todavía no hay un archivo README, añade uno que describa la aplicación y explique cómo ejecutarla en local. Crea una solicitud de incorporación de cambios con estos cambios e indica su enlace y cualquier configuración o permiso necesario para Pages. No combines la solicitud, no habilites la combinación automática, no cambies la configuración de Pages ni publiques el sitio. Detente y espera a que lo revise.
```

## Revisa el flujo de trabajo y la solicitud de incorporación de cambios

1. Comprueba que el README solo se añada si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud, incluidos los pasos de compilación y publicación del flujo de trabajo, sus activadores y sus permisos.
3. Comprueba que el flujo publique desde la rama predeterminada y no desde una solicitud de incorporación de cambios que todavía no se haya combinado.
4. Pide las correcciones necesarias y revisa las diferencias actualizadas. Espera a que se superen las comprobaciones obligatorias de la solicitud antes de autorizar la combinación.

## Autoriza la combinación y la publicación

> [!WARNING]
> La siguiente solicitud autoriza al agente a combinar la solicitud revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala únicamente después de terminar la revisión y confirmar cuál es el repositorio y la solicitud. La configuración de aprobaciones puede permitir estas acciones sin pedir otra confirmación.

Sustituye `<PR_NUMBER>` por el número de la solicitud de incorporación de cambios que has revisado y envía esta solicitud por separado:

```plaintext
He revisado la solicitud de incorporación de cambios <PR_NUMBER> de este repositorio y autorizo su combinación y publicación. Habilita GitHub Pages mediante GitHub Actions, combina únicamente esa solicitud cuando se hayan superado las comprobaciones obligatorias y supervisa la publicación hasta que termine correctamente. Indica la URL final del sitio. Si no tienes permiso para habilitar Pages o combinar la solicitud, dime exactamente qué debo aprobar o hacer. No indiques que ha terminado correctamente hasta que el sitio esté publicado.
```

![Diagrama en tres etapas: se combina una solicitud del proyecto space-quiz; se ejecuta correctamente el flujo Deploy website de GitHub Actions con los pasos Build website, Upload artifact y Deploy to Pages; y se muestra el Space Quiz en vivo en yourname.github.io/space-quiz/](../../../_images/first-steps-app-pages-deploy.svg)

## Comprueba la publicación

1. Supervisa la ejecución de publicación de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y comprueba que se carga el Space Quiz.

Si el agente no puede habilitar Pages o combinar la solicitud, sigue las instrucciones específicas que te indique. No des la tarea por terminada hasta que la publicación se complete correctamente y el sitio esté disponible.

## Resumen y siguientes pasos

El Space Quiz ya está publicado y has comprobado que funciona, en lugar de limitarte a confiar en el informe del agente. Continúa con la [lección 13: Revisión y siguientes pasos][next-lesson].

[next-lesson]: ../13-review/
