# Menu classes

`Menu`, `MenuItem` and `root` are imported from `flex_menu`. The renderer base class is `flex_menu.renderers.BaseRenderer`.

## `root`

The global node every `Menu` attaches to. `root.get("main_nav")` finds a menu by name, and `root.print_tree()` returns every tree as text. Every `MenuItem` created without a `parent` also attaches to it.

## `Menu`

`Menu(name, children=None, check=True, extra_context=None, **kwargs)`

A container that attaches itself to `root`. It has no URL. It is otherwise a `MenuItem`.

## `MenuItem`

`MenuItem(name, view_name="", url="", params=None, parent=None, children=None, check=True, extra_context=None, **kwargs)`

One node: a link, a container of children, both, or neither (a heading or a divider).

| Argument | What it is |
|---|---|
| `name` | Required. Identifies the item among its siblings and is the name `get` finds it by. |
| `view_name` | A Django URL name, resolved with `reverse()`. |
| `url` | A static URL string, or a callable `(request, *args, **kwargs) -> str`. |
| `params` | A dictionary appended to a static `url` as a query string. It is ignored for `view_name` and callable URLs. |
| `parent` | The parent item. Omitted attaches the item to `root`. |
| `children` | A list of child items. An item may have children and a URL. |
| `check` | A boolean, or a callable `(request, **kwargs) -> bool`. An item whose check returns false is not visible. |
| `extra_context` | A dictionary handed to the renderer's template. Put display data such as `label` and `icon` here. |
| `**kwargs` | Stored on the item as attributes. Nothing renders them. |

The class attribute `allowed_children` is a tuple of the classes a child may be, subclasses included, or `None` (the default) for any class. Adding any other child raises `TypeError`, at construction and through every method that adds one.

An item with no link of its own is hidden when it has no visible children. An item with a link stays visible when all its children are hidden.

### Properties

| Property | Value |
|---|---|
| `has_url` | True when the item has a `view_name` or a `url`. |
| `has_children`, `is_parent` | True when the item has children. |
| `is_leaf` | True when it has none. |
| `is_clickable` | True when it has a URL. |
| `depth` | Depth in the tree: 0 for the root, 1 for a menu, 2 for its items. |
| `visible_children` | The processed children that are visible. Available on a processed item. |
| `has_visible_children` | True when `visible_children` is not empty. |

A processed item also has `visible`, `selected`, `url` (the resolved URL, or `None`) and `request`.

### Methods

| Method | What it does |
|---|---|
| `append(child)` | Add a child at the end. |
| `extend(children)` | Add several children at the end. |
| `insert(children, position)` | Add a child or a list of children at a position. |
| `insert_after(child, named)` | Add a child after the sibling called `named`. Raises `ValueError` when there is none. |
| `pop(name=None)` | Remove and return the child called `name`, or detach this item when `name` is `None`. Raises `ValueError` for an unknown name. |
| `get(name, maxlevel=None)` | Find a descendant by name, searching `maxlevel` levels down, or `None`. |
| `item[name]` | The same lookup as `get`, raising `KeyError` when there is none. |
| `iter(item)` | Iterate the children. |
| `print_tree()` | The tree as text. |
| `check(request, **kwargs)` | Whether the item's check passes for the request. |
| `process(request, **kwargs)` | A copy of the item and its descendants with `visible`, `selected` and `url` set for the request. The declared tree is not changed. |
| `resolve_url(*args, **kwargs)` | The item's URL, or `None` when it cannot be resolved. For a `view_name`, only the keywords its URL pattern needs are used. |
| `match_url()` | Whether the item points at the current request. An item with a `view_name` is compared with the resolved view name of the request, and one with a `url` is compared by path, ignoring the query string, fragment and trailing slash. |

`MenuItem` is an [anytree](https://github.com/c0fec0de/anytree) node, so anytree's traversal methods and properties such as `ancestors`, `descendants`, `siblings`, `is_root` and `path` also work on it.

## `BaseRenderer`

`flex_menu.renderers.BaseRenderer()`

The class a renderer extends. A renderer is named in `FLEX_MENUS["renderers"]` and instantiated without arguments.

| Member | What it is |
|---|---|
| `templates` | A dictionary mapping a depth, or `"default"`, to a dictionary with `parent` and `leaf` template names, or one `default` name. An item with children uses `parent`, any other `leaf`. Depth 1 is a top-level menu. A depth that is not listed uses `"default"`; with none, `ValueError` is raised. |
| `Media` | An optional inner class declaring `css` and `js`, as Django's `Form.Media` does. |
| `media` | The `Media` for the renderer, written by `render_menu` unless `include_media=False`. |
| `get_template(item)` | The template name for an item. |
| `get_context_data(item, **kwargs)` | The template context. |
| `render(item, **kwargs)` | The item's markup marked safe, or an empty string when it is not visible. |

The template context holds `item`, `renderer`, `depth`, `visible`, `children` (the visible children), `selected`, `label` (the item's name), `url` (or `None`), every key of the item's `extra_context`, and any keywords given to the tag. A keyword or `extra_context` key named like a default replaces it.
