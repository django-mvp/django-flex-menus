# Checks

A check is a function `(request, **kwargs) -> bool` given as a `MenuItem`'s `check`. The functions below are in `flex_menu.checks`. Those that need arguments are builders: they return a check, so you call them when you declare the item.

```python
from flex_menu.checks import user_in_any_group, user_is_staff

MenuItem(name="reports", view_name="reports", check=user_in_any_group("analysts"))
MenuItem(name="admin", view_name="admin", check=user_is_staff)
```

Every check that reads the user returns false for a request with no `user`, and for an anonymous user, except where noted. The keywords given to the template tag reach a check as `**kwargs`.

## Ready-made checks

Used as they are, without calling them.

| Check | True when |
|---|---|
| `user_is_authenticated` | The user is logged in. |
| `user_is_anonymous` | The user is not logged in. |
| `user_is_staff` | The user is staff. |
| `user_is_superuser` | The user is a superuser. |
| `user_is_active` | The user's account is active. |
| `user_email_verified` | The user is logged in and their `email_verified` attribute is true. A user model with no `email_verified` attribute counts as verified. |
| `user_has_profile` | The user is logged in and has a `profile`, `userprofile` or `user_profile` that is not `None`. A user model with none of them counts as having one. |
| `request_is_ajax` | The request carries the header `X-Requested-With: XMLHttpRequest`. |
| `request_is_secure` | The request is over HTTPS. |
| `debug_mode_only` | `settings.DEBUG` is true. |

## Builders

Called with arguments, and the result is the check.

| Builder | The check is true when |
|---|---|
| `user_in_any_group(*groups)` | The user is logged in and in at least one of the groups, named by string. |
| `user_in_all_groups(*groups)` | The user is logged in and in every one of the groups. |
| `user_has_any_permission(*perms)` | The user is logged in and has at least one of the permissions, such as `"book.add_book"`. |
| `user_has_all_permissions(*perms)` | The user is logged in and has every one of the permissions. |
| `user_in_group_with_permission(group_name, permission)` | The user is logged in, is in the group and has the permission. |
| `user_attribute_equals(attribute_name, expected_value)` | The user is logged in, has the attribute, and it equals the value. |
| `request_method_is(*methods)` | The request's method is one of the methods. |

## Combinators

| Function | Result |
|---|---|
| `combine_checks(*checks, operator="and")` | A check that is true when all of the checks are, or with `operator="or"`, when any is. |
| `negate_check(check)` | A check that is true when the given check is false. |

```python
check=combine_checks(user_is_authenticated, negate_check(user_is_staff))
```

## Removed

`user_has_object_permission(perm)` returns a check that is always false and raises a `DeprecationWarning`. An object-level check is written by hand: a function that finds the object from the keywords or the request, and tests the permission against it. See [Context-aware checks](../developer/visibility-checks.md).
