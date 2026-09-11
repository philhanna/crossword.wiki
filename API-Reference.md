# API Endpoints

All routes are registered in `crossword/http_server/main.py` → `register_routes()`.
The route modules are in `crossword/http_server/`.

> Updated to match the current route registry in `crossword/http_server/main.py`.
> The running server also publishes this API as OpenAPI at `/openapi.json`,
> with a browsable version at `/docs`.

## Static

`static_routes.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/` | `get_index` |
| GET | `/static/css/theme.css` | `get_theme_css` |
| GET | `/static/{path}` | served by a `StaticFiles` mount |

## Configuration

`static_routes.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/api/config` | `get_config` |

## Puzzles

`puzzle_routes.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/api/puzzles` | `list_puzzles` |
| POST | `/api/puzzles` | `create_puzzle` |
| GET | `/api/puzzles/{name}` | `load_puzzle` |
| DELETE | `/api/puzzles/{name}` | `delete_puzzle` |
| POST | `/api/puzzles/{name}/copy` | `copy_puzzle` |
| POST | `/api/puzzles/{name}/rename` | `rename_puzzle` |
| POST | `/api/puzzles/{name}/open` | `open_puzzle_for_editing` |
| POST | `/api/puzzles/{name}/mode/grid` | `switch_to_grid_mode` |
| POST | `/api/puzzles/{name}/mode/puzzle` | `switch_to_puzzle_mode` |
| PUT | `/api/puzzles/{name}/title` | `set_puzzle_title` |
| PUT | `/api/puzzles/{name}/grid/cells/{r}/{c}` | `toggle_black_cell` |
| POST | `/api/puzzles/{name}/grid/rotate` | `rotate_grid` |
| POST | `/api/puzzles/{name}/grid/generate` | `generate_grid` |
| POST | `/api/puzzles/{name}/grid/undo` | `undo_grid` |
| POST | `/api/puzzles/{name}/grid/redo` | `redo_grid` |
| PUT | `/api/puzzles/{name}/cells/{r}/{c}` | `set_cell_letter` |
| GET | `/api/puzzles/{name}/words/{seq}/{direction}` | `get_word_at` |
| PUT | `/api/puzzles/{name}/words/{seq}/{direction}` | `set_word_clue` |
| POST | `/api/puzzles/{name}/undo` | `undo_puzzle` |
| POST | `/api/puzzles/{name}/redo` | `redo_puzzle` |
| GET | `/api/puzzles/{name}/preview` | `get_puzzle_preview` |
| GET | `/api/puzzles/{name}/stats` | `get_puzzle_stats` |
| GET | `/api/puzzles/{name}/fill-order` | `get_fill_order` |

## Words

`word_routes.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/api/words/suggestions` | `get_suggestions` |
| GET | `/api/words/{word}/definitions` | `get_word_definitions` |
| GET | `/api/puzzles/{name}/words/{seq}/{direction}/constraints` | `get_word_constraints` |
| GET | `/api/puzzles/{name}/words/{seq}/{direction}/suggestions` | `get_ranked_suggestions` |

## Export

`export_routes.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/api/export/puzzles/{name}/acrosslite` | `export_to_acrosslite` |
| GET | `/api/export/puzzles/{name}/xml` | `export_to_xml` |
| GET | `/api/export/puzzles/{name}/nytimes` | `export_to_nytimes` |
| GET | `/api/export/puzzles/{name}/solver-pdf` | `export_to_solver_pdf` |
| GET | `/api/export/puzzles/{name}/puz` | `export_to_puz` |
| GET | `/api/export/puzzles/{name}/xd` | `export_to_xd` |

## Import

`import_routes.py`

| Method | Path | Handler |
|--------|------|---------|
| POST | `/api/import/acrosslite` | `import_from_acrosslite` |
| POST | `/api/import/puz` | `import_from_puz` |
| POST | `/api/import/xd` | `import_from_xd` |
