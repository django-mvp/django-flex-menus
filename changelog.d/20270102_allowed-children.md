### Added

- `MenuItem.allowed_children`: a menu item class can name the classes its children may be. Adding a child of any other class raises `TypeError`, at construction and through `append`, `extend`, `insert`, `insert_after` or setting `parent`, and leaves the tree as it was.
