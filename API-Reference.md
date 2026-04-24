# API Endpoints

All routes are registered in `crossword/http_server/main.py` → `register_routes()`.
Handler modules are in `crossword/http_server/`.

> Updated to match the current route registry in `crossword/http_server/main.py`.

## Static

`static_handlers.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/` | `handle_get_index` |
| GET | `/static/css/theme.css` | `handle_get_theme_css` |
| GET | `/static/{path}` | `handle_get_static` |

## Configuration

`static_handlers.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/api/config` | `handle_get_config` |

## Puzzles

`puzzle_handlers.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/api/puzzles` | `handle_list_puzzles` |
| POST | `/api/puzzles` | `handle_create_puzzle` |
| GET | `/api/puzzles/{name}` | `handle_load_puzzle` |
| DELETE | `/api/puzzles/{name}` | `handle_delete_puzzle` |
| POST | `/api/puzzles/{name}/copy` | `handle_copy_puzzle` |
| POST | `/api/puzzles/{name}/rename` | `handle_rename_puzzle` |
| POST | `/api/puzzles/{name}/open` | `handle_open_puzzle_for_editing` |
| POST | `/api/puzzles/{name}/mode/grid` | `handle_switch_to_grid_mode` |
| POST | `/api/puzzles/{name}/mode/puzzle` | `handle_switch_to_puzzle_mode` |
| PUT | `/api/puzzles/{name}/title` | `handle_set_puzzle_title` |
| PUT | `/api/puzzles/{name}/grid/cells/{r}/{c}` | `handle_toggle_puzzle_black_cell` |
| POST | `/api/puzzles/{name}/grid/rotate` | `handle_rotate_puzzle_grid` |
| POST | `/api/puzzles/{name}/grid/generate` | `handle_generate_puzzle_grid` |
| POST | `/api/puzzles/{name}/grid/undo` | `handle_undo_puzzle_grid` |
| POST | `/api/puzzles/{name}/grid/redo` | `handle_redo_puzzle_grid` |
| PUT | `/api/puzzles/{name}/cells/{r}/{c}` | `handle_set_cell_letter` |
| GET | `/api/puzzles/{name}/words/{seq}/{direction}` | `handle_get_word_at` |
| PUT | `/api/puzzles/{name}/words/{seq}/{direction}` | `handle_set_word_clue` |
| POST | `/api/puzzles/{name}/undo` | `handle_undo_puzzle` |
| POST | `/api/puzzles/{name}/redo` | `handle_redo_puzzle` |
| GET | `/api/puzzles/{name}/preview` | `handle_get_puzzle_preview` |
| GET | `/api/puzzles/{name}/stats` | `handle_get_puzzle_stats` |
| GET | `/api/puzzles/{name}/fill-order` | `handle_get_fill_order` |

## Words

`word_handlers.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/api/words/suggestions` | `handle_get_suggestions` |
| GET | `/api/words/all` | `handle_get_all_words` |
| GET | `/api/words/validate` | `handle_validate_word` |
| GET | `/api/words/{word}/definitions` | `handle_get_word_definitions` |
| GET | `/api/puzzles/{name}/words/{seq}/{direction}/constraints` | `handle_get_word_constraints` |
| GET | `/api/puzzles/{name}/words/{seq}/{direction}/suggestions` | `handle_get_ranked_suggestions` |

## Export

`export_handlers.py`

| Method | Path | Handler |
|--------|------|---------|
| GET | `/api/export/puzzles/{name}/acrosslite` | `handle_export_puzzle_to_acrosslite` |
| GET | `/api/export/puzzles/{name}/xml` | `handle_export_puzzle_to_xml` |
| GET | `/api/export/puzzles/{name}/nytimes` | `handle_export_puzzle_to_nytimes` |
| GET | `/api/export/puzzles/{name}/json` | `handle_export_puzzle_to_json` |
| GET | `/api/export/puzzles/{name}/solver-pdf` | `handle_export_puzzle_to_solver_pdf` |
| GET | `/api/export/puzzles/{name}/puz` | `handle_export_puzzle_to_puz` |
| GET | `/api/export/puzzles/{name}/xd` | `handle_export_puzzle_to_xd` |

## Import

`import_handlers.py`

| Method | Path | Handler |
|--------|------|---------|
| POST | `/api/import/acrosslite` | `handle_import_puzzle_from_acrosslite` |
| POST | `/api/import/puz` | `handle_import_puzzle_from_puz` |
| POST | `/api/import/xd` | `handle_import_puzzle_from_xd` |
