# Django Flex Menus

Django Flex Menus builds navigation menus from Python. You declare a menu as a tree of `Menu` and `MenuItem` objects, choose who sees each item with a check function, and draw the tree in a template with a renderer you write once. Each request gets its own processed copy of the tree, with links resolved from Django view names, static URLs or callables, invisible items removed and the current page marked. The package ships no menu templates or styles: your renderers decide the markup.

## Features

- [Build menus](developer/building-menus.md): links, parents, parents that are links, and items that are only headings or dividers.
- [Change a menu after it is built](developer/manipulating-menus.md): add, insert, find and remove items, so one app can extend another's menu.
- [Draw a menu in a template](developer/template-usage.md): the `render_menu`, `process_menu` and `render_item` tags.
- [Show items to the right people](developer/visibility-checks.md): built-in checks for users, groups, permissions and requests, and how to combine them.
- [Write a renderer](developer/custom-renderers.md): templates by depth, media and extra context.
- [Use it with django-mvp](developer/with-django-mvp.md): the menus django-mvp defines with it.

## Requirements

- Python 3.12 or later
- Django 5.2, 6.0 or 6.1

## Installation

```bash
pip install django-flex-menus
```

```python
# settings.py
INSTALLED_APPS = [
    ...,
    "flex_menu",
]

FLEX_MENUS = {
    "renderers": {"navbar": "myproject.renderers.NavbarRenderer"},
}
```

[Getting started](developer/getting-started.md) explains each step and writes a first menu and renderer.

## An example

```python
# myapp/menus.py
from flex_menu import Menu, MenuItem

Menu(
    "main_nav",
    children=[
        MenuItem(name="home", view_name="home"),
        MenuItem(name="about", view_name="about"),
    ],
)
```

```django
{% load flex_menu %}
{% render_menu "main_nav" renderer="navbar" %}
```

The template draws both links through your `navbar` renderer, for the user making the request.

## Next steps

- [Developer guide](developer/index.md): one page for each feature.
- [Reference](reference/index.md): the settings, the template tags, the management command, the menu classes and every check.

## About the project

- [CONSTITUTION.md](https://github.com/django-mvp/django-flex-menus/blob/main/CONSTITUTION.md): the rules the package is built under.
- [CHANGELOG.md](https://github.com/django-mvp/django-flex-menus/blob/main/CHANGELOG.md): what changed in each release.

## Support

Report a problem or ask a question in the [issue tracker](https://github.com/django-mvp/django-flex-menus/issues).

## Licence

MIT. See [LICENSE](https://github.com/django-mvp/django-flex-menus/blob/main/LICENSE).

```{toctree}
:hidden:
:caption: Developer guide
:maxdepth: 1

developer/index
developer/getting-started
developer/building-menus
developer/manipulating-menus
developer/template-usage
developer/visibility-checks
developer/custom-renderers
developer/with-django-mvp
```

```{toctree}
:hidden:
:caption: Reference
:maxdepth: 1

reference/index
reference/settings
reference/template-tags
reference/management-command
reference/menu-classes
reference/checks
api/index
```

```{toctree}
:hidden:
:caption: Contributing
:maxdepth: 1

contributing/standards/testing
contributing/standards/code-documentation
contributing/standards/django
```
