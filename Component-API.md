This library allows to interact with external components. By default, OpenComputers already has a **global** component library. In addition to it, MineOS adds some useful methods.

# OpenComputers methods

### component.**proxy**(*string* address): *table* or *nil* proxy

Returns `proxy` of component with given address is this component is available or `nil` otherwise.

```lua
component.proxy("3da4522c-ddf0-42ee-8a3d-2ec3a80b0769")
```

```lua
> table
```

### component.**list**(*string* or *nil* name): *function* iterator -> address, name

Returns an iterator function over available components matching given `name` or just all components:

```lua
for address, name in component.list("gpu") do
  -- Do something
end
```

### component.**doc**(*string* address, *string* method): *string* documentation

Returns the documentation string for the method with the specified name of the component with the specified address, if any.

### component.**invoke**(*string* address, *string* method, ...): ...

Calls the method with the specified name on the component with the specified address, passing the remaining arguments as arguments to that method. Returns the result of the method call, i.e. the values returned by the method. Depending on the called method's implementation this may throw.

# MineOS methods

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
