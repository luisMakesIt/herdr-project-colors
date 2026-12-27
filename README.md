# herdr-project-colors

Plugin de [herdr](https://herdr.dev) que agrupa visualmente el panel de agents
por proyecto: cada proyecto recibe un color estable y cada agente lo muestra
junto a un círculo con el color de su tipo de agente.

```
▐ ● ◑ Agrupación por colores en herdr
Desktop
▐ ● ✳ Tareas pendientes
fresh
```

Un proyecto es el repositorio git en el que trabaja el agente; los worktrees
cuentan como su repo principal, así que todos comparten color. Fuera de git, el
proyecto es el nombre de la carpeta.

## Requisitos

herdr 0.9.0+, Python 3 y git, en macOS o Linux.

## Instalar

```sh
herdr plugin install luisMakesIt/herdr-project-colors --ref v0.2.0
herdr plugin action invoke luismakesit.project-colors.restart
```

herdr solo ejecuta el hook de arranque al iniciar el servidor; `restart` lo
arranca ahora. Sin `--ref` se instala el último commit de `main`, que puede ir
por delante del último [release](https://github.com/luisMakesIt/herdr-project-colors/releases).
Para desarrollo local: `herdr plugin link <ruta>`.

## Tokens

| Token             | Valor                                                     |
| ----------------- | --------------------------------------------------------- |
| `$pc0` … `$pc11`  | `▐` en el slot del color del proyecto (los demás vacíos)  |
| `$agent_mark`     | `●`, para colorearlo por agente con `rows_by_agent`       |
| `$project`        | `🟦 fresh`                                                |
| `$project_color`  | `🟦`                                                      |
| `$project_name`   | `fresh`                                                   |

Las workspaces reciben `$project`, `$project_color` y los `$pcN`
(para `[ui.sidebar.spaces]`).

El estilo de un token es fijo en `config.toml`, así que la barra usa un token
por color, cada uno con su `fg`. Por eso la paleta tiene 12 colores: herdr
admite como máximo 16 tokens por fila. herdr separa los tokens con un espacio,
de ahí que la barra sea `▐` (pegada a la derecha) para quedar junto al círculo.

## Configurar el panel

`./herdr-project-colors rows` imprime los 12 tokens de la barra con su `fg`.
Pégalos al inicio de la primera fila:

```toml
[ui.sidebar.agents]
rows = [
  [<salida de rows>, "state_icon", "terminal_title_stripped"],
  [{ token = "$project_name", bold = true, dim = false }, "agent"],
]

# Un círculo de color por tipo de agente en lugar de su nombre.
[ui.sidebar.agents.rows_by_agent]
claude = [
  [<salida de rows>, { token = "$agent_mark", fg = "#f97316" }, "state_icon", "terminal_title_stripped"],
  [{ token = "$project_name", bold = true, dim = false }],
]
codex    = [ ... fg = "#9ca3af" ... ]   # gris
gemini   = [ ... fg = "#3b82f6" ... ]   # azul
pi       = [ ... fg = "#22c55e" ... ]   # verde
opencode = [ ... fg = "#06b6d4" ... ]   # cyan
```

Luego `herdr server reload-config`.

## Fijar colores de proyecto

`~/.config/herdr/plugins/config/luismakesit.project-colors/colors.json`:

```json
{ "fresh": "🟩", "app-inventario": "🟥" }
```

Valores válidos: 🟦 🟩 🟧 🟪 🟥 🟨 🟫 ⬜ 🔵 🟢 🟠 🟣. Se lee en cada ciclo (2 s).
Las asignaciones automáticas se guardan en `$HERDR_PLUGIN_STATE_DIR/state.json`
y el log en `plugin.log` del mismo directorio.

## Acciones

- `herdr plugin action invoke luismakesit.project-colors.restart`
- `herdr plugin action invoke luismakesit.project-colors.stop` (borra los tokens)
- `./herdr-project-colors once` imprime el mapeo pane → proyecto

## Licencia

MIT. Ver [LICENSE](LICENSE).
