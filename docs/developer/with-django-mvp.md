# Use it with django-mvp

[django-mvp](https://github.com/django-mvp/django-mvp) draws its sidebar and its Account Center navigation with Django Flex Menus. A project that uses django-mvp adds its entries to those menus instead of writing its own.

## Add an entry to django-mvp's sidebar

`mvp.menus.AppMenu` is a `Menu` that ships empty. Extend it from your app's `menus.py`:

```python
# myapp/menus.py
from flex_menu import MenuItem
from mvp.menus import AppMenu

AppMenu.extend([
    MenuItem(
        name="dashboard",
        view_name="dashboard",
        extra_context={"label": "Dashboard", "icon": "home"},
    ),
])
```

The menu is drawn by renderers you register in `FLEX_MENUS`:

```python
FLEX_MENUS = {
    "renderers": {
        "sidebar": "mvp.renderers.SidebarRenderer",
        "local": "mvp.renderers.LocalNavigationRenderer",
    },
}
```

django-mvp reports a missing `sidebar` renderer when Django's checks run. The label and the icon are `extra_context` keys, because `label` and `icon` are not arguments of `MenuItem`: passing `label="Home"` to the constructor stores it on the item, and no renderer reads it there.

## Know what django-mvp adds

django-mvp defines `MenuGroup`, a non-clickable section heading, and `MenuCollapse`, an expandable section, as subclasses of `MenuItem` in `mvp.menus`, and the menus `AppMenu` and `AccountCenterMenu`. Everything else on these pages, including checks, `insert_after` and `get`, works on them as on any `MenuItem`. See django-mvp's [navigation guide](https://github.com/django-mvp/django-mvp/blob/main/docs/navigation.md) for the classes and the renderers' `extra_context` keys.

## Why the menu is declared in Python

A menu declared at import time is one tree shared by the whole process, so any installed app can add to it. Each request is given its own processed copy, so one user's visibility checks never change another's menu.
