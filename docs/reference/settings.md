# Settings

All settings are keys of one dictionary, `FLEX_MENUS`. Every key is optional.

| Key | Type | Default | What it does |
|---|---|---|---|
| `renderers` | dict | `{}` | Renderer names mapped to the dotted path of a renderer class. |
| `default_renderer` | string | `"default"` | The renderer `get_renderer()` returns when given no name, and the one `render_item` uses when given none. `render_menu` does not use it: it always needs a `renderer`. |
| `log_url_failures` | boolean | `settings.DEBUG` | Whether an item whose URL cannot be resolved logs a warning. |

```python
FLEX_MENUS = {
    "renderers": {
        "navbar": "myproject.renderers.NavbarRenderer",
        "sidebar": "myproject.renderers.SidebarRenderer",
    },
    "default_renderer": "navbar",
    "log_url_failures": False,
}
```

## Renderer lookup

`get_renderer(name)` imports the class at `renderers[name]` and returns a new instance. With no name it uses `default_renderer`. When the name is `"default"` and not listed, it returns the base renderer, which uses the templates `menu/group.html` and `menu/item.html`; the package ships neither, so that renderer needs templates of your own.

| Problem | Raises |
|---|---|
| The name is not in `renderers` | `ValueError`, naming the renderers that are configured |
| The class cannot be imported | `ImportError` |
| The class has no `render` method | `TypeError` |

An item that cannot resolve its URL has `url` set to `None`, and the failure is logged only when `log_url_failures` is true.
