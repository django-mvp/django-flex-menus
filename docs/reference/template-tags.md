# Template tags

Load the library with `{% load flex_menu %}`. `process_menu` and `render_menu` give no menu, and raise nothing, when the template context carries no `request`, such as the context Django uses for the production 500 page.

## `process_menu`

`{% process_menu menu **kwargs %}`

Returns the processed copy of a menu for the current request, for use with `as`.

| Argument | What it is |
|---|---|
| `menu` | A menu name, or a `MenuItem`. A name with no such menu raises `TemplateSyntaxError`. |
| `**kwargs` | Passed to check functions and to URL resolution. For an item with a `view_name`, only the keywords its URL pattern takes are used. A callable URL receives all of them. |

The result is stored on the request under the menu's name, so a second tag for the same menu in the same request reuses it, whatever keywords it is given.

```django
{% process_menu "main_nav" as menu %}
{% if menu %}…{% endif %}
```

## `render_menu`

`{% render_menu menu renderer include_media=True **kwargs %}`

Processes a menu and renders it.

| Argument | Default | What it does |
|---|---|---|
| `menu` | required | A menu name or a `MenuItem`. |
| `renderer` | required | A renderer name from `FLEX_MENUS["renderers"]`, or a renderer instance. Without it the tag raises `TemplateSyntaxError`. |
| `include_media` | `True` | Write the renderer's CSS before the menu and its JS after it. |
| `**kwargs` | none | As for `process_menu`, and also passed to the renderer as template context. |

It returns an empty string when the context has no request.

```django
{% render_menu "main_nav" renderer="navbar" %}
{% render_menu "project_menu" renderer="sidebar" project=project pk=project.pk %}
{% render_menu "sidebar" renderer="navbar" include_media=False %}
```

## `render_item`

`{% render_item item renderer=None **kwargs %}`

Renders one processed item, for a renderer template that draws its children. It draws nothing for an item that is not visible.

| Argument | Default | What it does |
|---|---|---|
| `item` | required | A processed `MenuItem`. |
| `renderer` | `default_renderer` | A renderer name or instance. |
| `**kwargs` | none | Passed to the renderer as template context. |

```django
{% for child in item.visible_children %}
  {% render_item child renderer=renderer %}
{% endfor %}
```
