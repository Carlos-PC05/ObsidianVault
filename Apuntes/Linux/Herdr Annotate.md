---
tags:
  - linux
  - terminal
  - agentes
---
# Herdr Annotate para desarrollo agéntico

> **Idea:** convierte fragmentos de terminal, planes, respuestas y cambios de código en comentarios concretos que puedes devolver al agente desde [[herdr]]. Revisado el 30 de noviembre de 2026.

[Repositorio y documentación oficial](https://github.com/plannotator/herdr-annotate) · [Plannotator TUI](https://github.com/plannotator/plannotator-tui)

## Qué aporta

Herdr mantiene los panes y agentes; Annotate añade una capa de revisión. Seleccionas un fragmento, escribes qué quieres cambiar y acumulas comentarios. Después los copias o los envías al agente como feedback estructurado. La edición **Full** también permite revisar documentos Markdown, respuestas y diffs de Git mediante Plannotator TUI. Codex y Claude Code están entre los agentes compatibles.

## Instalación en Linux

Necesitas Herdr 0.8.0 o posterior y, para acceder al portapapeles, `wl-clipboard`, `xclip` o `xsel`. Instala Full:

```bash
herdr plugin install plannotator/herdr-annotate
```

La instalación descarga binarios precompilados y verifica su SHA-256. Repite el comando para actualizar: la instalación queda fijada al commit original. Lite (`herdr plugin install plannotator/herdr-annotate/lite`) solo cubre anotaciones de terminal; instalar otra variante sustituye la anterior.

**Tu configuración actual** ya incluye los siguientes atajos en `~/.config/herdr/config.toml`:

```toml
[[keys.command]]
key = "prefix+a"
type = "plugin_action"
command = "annotate.capture"
description = "annotate text"

[[keys.command]]
key = "prefix+m"
type = "plugin_action"
command = "annotate.manage"
description = "manage annotations"

[[keys.command]]
key = "prefix+shift+a"
type = "plugin_action"
command = "annotate.copy-context"
description = "copy annotations"

[[keys.command]]
key = "prefix+ctrl+v"
type = "plugin_action"
command = "annotate.paste-archive"
description = "paste annotations and archive"

[[keys.command]]
key = "prefix+ctrl+s"
type = "plugin_action"
command = "annotate.send-archive"
description = "send annotations and archive"

```

Para configurar más acciones, consulta la lista oficial y evita los atajos ya ocupados. Valida y recarga tras cualquier cambio:

```bash
herdr config check
herdr server reload-config
```

En tu configuración, `prefix` es `Ctrl+Espacio`: pulsa y suelta el prefijo y después la segunda combinación. La [lista completa de acciones](https://github.com/plannotator/herdr-annotate#install) incluye copia con archivado, selección de revisiones y aprobación de documentos.

## Flujo recomendado con Codex o Claude

1. Abre el repositorio en un workspace de Herdr y ejecuta el agente en su pane. Pídele un plan o una implementación con sus pruebas.
2. **Revisa el plan:** Configura antes un atajo libre para `annotate.last` o `annotate.open` para abrir las respuestas recientes o el árbol de documentos. En tu configuración `prefix+shift+o` y `prefix+d` ya están ocupados. Selecciona los fragmentos relevantes y anota decisiones o correcciones. En la vista de revisión, `Send` o `E` envía el feedback; en respuestas `S` envía y cierra.
3. Deja que implemente y configura un atajo libre para `annotate.review` y úsalo para abrir el diff. Arrastra sobre las líneas y pulsa `c` para comentar o `s` para sugerir código. Si no hay cambios sin commit aparece un selector que permite elegir rama o commit reciente. Envía los comentarios al agente del pane.
4. Repite la revisión y ejecuta las comprobaciones pertinentes. La aprobación del plan o del diff no sustituye comprobar el comportamiento y las pruebas.

Ejemplos de comentarios útiles:

- Sobre un plan: «Incluye cómo se comporta cuando falla la conexión y cómo lo comprobarás».
- Sobre un diff: «Esta operación puede fallar a mitad; conserva el archivo original y añade una prueba de ese caso».
- Sobre una respuesta: «Indica qué pruebas ejecutaste y cuáles no».

En la revisión de código, `o` abre el archivo actual, `O` la versión anterior, `Esc` vuelve al diff, `x` marca un archivo como revisado y `/` filtra archivos. Para revisar un PR, `plannotator-tui herdr review 123` se ejecuta desde el repositorio; requiere el binario en `PATH` y sesión de `gh`. Según el proyecto no publica comentarios en GitHub.

## Anotar cualquier salida de terminal

1. Selecciona el texto y pulsa `Ctrl+Espacio`, después `A`.
2. Escribe el comentario y guarda con `Ctrl+S`. Repite para otros fragmentos.
3. `Ctrl+Espacio`, después `M`, abre el gestor: `e` edita, `Enter` vuelve al pane de origen y `Tab` muestra el archivo de anotaciones.
4. Enfoca el pane del agente correcto. `Ctrl+Espacio`, después `Ctrl+V`, pega el conjunto en su prompt **sin enviarlo** y archiva las anotaciones; revisa el texto antes de enviarlo. `Ctrl+Espacio`, después `Ctrl+S`, lo envía directamente y lo archiva. `Ctrl+Espacio`, después `Shift+A`, copia el Markdown sin archivarlo.

Las anotaciones se entregan en orden de creación, con el fragmento y su comentario. El envío directo comprueba que Herdr reconozca un agente listo: si está arrancando o esperando una aprobación o pregunta, no escribe nada y conserva las anotaciones activas. Comprueba siempre el pane enfocado, especialmente si trabajas con varios agentes o worktrees.

## Casos especiales

- **SSH:** en Herdr 0.9.5 usa copy mode: `Ctrl+Espacio`, `[`, sitúa el cursor, `v`, selecciona y `prefix+a`. El arrastre con ratón puede perder la selección al pulsar el prefijo. Con `herdr --remote`, utiliza `--remote-keybindings server` para los bindings del servidor.
- **Neovim:** el plugin no lee por sí solo la selección visual del editor. El repositorio incluye un [mapping que envía la selección por el socket de Herdr](https://github.com/plannotator/herdr-annotate#neovim-integration).
- **Sin Herdr:** Plannotator TUI puede usarse por separado. Para que los agentes soliciten revisiones por sí mismos, el repositorio propone instalar su skill con `npx skills add plannotator/herdr-annotate --skill plannotator-tui -g`; revisa sus instrucciones antes de incorporarla.
- **Aprobación explícita:** `annotate.gate`, sin atajo predeterminado, ofrece un botón Approve para la revisión de documentos. Es útil cuando quieres introducir un punto de decisión antes de continuar.
