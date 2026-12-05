---
title: "Lección 6: Valida la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y utilízalo para explorar en el navegador la funcionalidad de filtros."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ya hemos mencionado, escribir código implica mucho más que limitarse a escribirlo. Tenemos que trabajar con datos y servicios externos, e incluso permitir que Copilot utilice automatizaciones adicionales. Para esto sirven los servidores MCP: permiten que Copilot vaya más allá de las funciones integradas en CLI y tenga acceso a más herramientas y servicios.

En esta lección:

- aprenderás qué es el Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- añadirás el servidor Playwright MCP si todavía no está disponible;
- pedirás al agente que controle un navegador y explore la funcionalidad de filtros.

## Escenario

Las pruebas unitarias y de extremo a extremo son importantes, pero para validar cambios en la interfaz hay que interactuar con ella. Quieres que Copilot pueda utilizar el sitio como lo haría una persona y automatizar más tareas, para tener mayor confianza en que los cambios se comportan como esperas.

## ¿Qué es el Model Context Protocol (MCP)?

El [Model Context Protocol (MCP)][mcp-blog-post] ofrece a los agentes de IA una forma de comunicarse con herramientas y servicios externos. Gracias a MCP, los agentes pueden interactuar con herramientas y servicios externos en tiempo real, acceder a información actualizada y realizar acciones en tu nombre.

Para acceder a estas herramientas y recursos se utiliza un servidor MCP, que actúa como puente entre el agente de IA y los servicios o herramientas externos. Cada servidor MCP proporciona un conjunto distinto de herramientas y recursos.

Algunos servidores MCP conocidos:

- **[Servidor MCP de GitHub][github-mcp]**: proporciona acceso a las API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios de GitHub.
- **[Servidor Playwright MCP][playwright-mcp-server]**: proporciona funciones de automatización del navegador con Playwright.

Hay muchos otros servidores MCP disponibles. GitHub aloja un [registro de MCP][mcp-registry] que facilita descubrir servidores y contribuir al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de utilizarlos, revisa su código fuente, comprueba quién los publica y valora las implicaciones de seguridad.

## Añade el servidor Playwright MCP

Si todavía no está disponible, añade el servidor Playwright MCP para que Copilot pueda interactuar con el sitio como lo haría una persona.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos y continúa con la sección siguiente.

1. Vuelve a tu Codespace.
2. En Copilot CLI, escribe este comando para abrir el cuadro de diálogo para añadir un servidor MCP:

   ```plaintext
   /mcp add
   ```

3. Escribe `playwright` como nombre y pulsa <kbd>Tab</kbd>.
4. Comprueba que el tipo de servidor sea **STDIO** y pulsa <kbd>Enter</kbd>; después, pulsa <kbd>Tab</kbd>.
5. Pega lo siguiente en el cuadro **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar el servidor MCP.
7. Pulsa <kbd>Esc</kbd> para salir del cuadro de MCP.

## Pide a Copilot que explore la funcionalidad con Playwright

Antes has comprobado manualmente el funcionamiento de la funcionalidad. Ahora haremos lo mismo con el servidor Playwright MCP disponible en Copilot.

1. Utiliza esta solicitud para pedir a Copilot que valide la funcionalidad mediante el servidor Playwright MCP:

   ```plaintext
   Inicia la aplicación y utiliza Playwright MCP para comprobar los filtros según la incidencia y el plan. Dime qué funciona y qué no, sin hacer cambios. Cuando termines, detén el servidor que has iniciado.
   ```

> [!NOTE]
> No es imprescindible pedir a Copilot que utilice el servidor MCP, porque normalmente lo descubrirá por su cuenta. Aun así, como sabes qué herramienta debería usar, indicárselo puede mejorar la coherencia de los resultados y reducir el uso de tokens.

2. Observa cómo Copilot enumera las distintas acciones que realiza en el navegador para comprobar que la funcionalidad funciona.
3. Lee el informe y comprueba que todo se comporte como esperas.

Copilot iniciará el servidor, utilizará Playwright para interactuar con el sitio, detendrá el servidor y te entregará un informe.

## Resumen y siguientes pasos

¡Enhorabuena! Has utilizado Playwright MCP para explorar la funcionalidad en un navegador real desde Copilot CLI. En esta lección:

- has aprendido qué es el Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- has añadido el servidor Playwright MCP si todavía no estaba disponible;
- has pedido al agente que controlara un navegador y explorara la funcionalidad de filtros.

Después, [crearás un agente personalizado de QA][next-lesson] que combine una habilidad y las herramientas del navegador en una función especializada.

## Recursos

- [¿Qué es MCP y por qué habla todo el mundo de ello?][mcp-blog-post]
- [Servidor Playwright MCP de Microsoft][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
