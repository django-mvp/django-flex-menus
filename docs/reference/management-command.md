# Management command

## `render_menu`

`python manage.py render_menu [--name NAME]`

Prints the tree of every menu registered under the global root, or of one menu, as text. Use it to check what an app added to a menu.

| Option | Effect |
|---|---|
| `--name NAME` | Print only the menu called `NAME`. A name that matches no menu prints an error and the suggestion to run the command without arguments. |
