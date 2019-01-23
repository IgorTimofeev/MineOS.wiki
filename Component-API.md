This library is provided as default **global** variable by OpenComputers and allows to interact with components in computer environment. In addition to it, MineOS adds some useful methods.

## MineOS methods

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

## OpenComputers methods

### component.**proxy**(*string* address): *table* or *nil* proxy

Returns `proxy` table with all methods of component by given address. If this component doesn't found, returns `nil`.

```lua
component.proxy("3da4522c-ddf0-42ee-8a3d-2ec3a80b0769")
```

### component.**list**(*string* or *nil* name): *function* iterator -> address, name

Returns an iterator `function` over available components matching given name or just all components:

```lua
for address, name in component.list("gpu") do
  -- Do something with each gpu
end
```

### component.**doc**(*string* address, *string* method): *string* or *nil* documentation

Returns the documentation `string` for the method with given name of the component with given address if any, or `nil` otherwise.

### component.**invoke**(*string* address, *string* methodName, ...): ...

Calls the method with given `name` on the component with given `address`, passing the remaining `arguments` as arguments to that method. Returns the result of the method call.