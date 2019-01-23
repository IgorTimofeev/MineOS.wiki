This library is provided as default **global** variable by OpenComputers and allows to interact with computer components. In addition to it, MineOS adds some useful methods.

| Contents |
| - |
| [component.isAvailable](#componentisavailablestring-name-boolean-available) |
| [component.get](#componentgetstring-name-table-or-nil-proxy) |

### component.**isAvailable**(*string* name): *boolean* available

Checks if any component with given `name` is available in computer environment:

```lua
component.isAvailable("gpu")
```

```lua
> true
```

### component.**get**(*string* name): *table* or *nil* proxy

Returns `proxy` of first available component with given name on success, `nil` otherwise.

```lua
component.get("gpu")
```

```lua
> table
```
