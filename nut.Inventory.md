# `nut.Inventory`
This page is a reference for the members and methods of the `nut.Inventory` class.

## Members
Members are keys within the `nut.Inventory` class. These members usually should not be written to.

#### `data`
A `table` that contains keys and values for holding arbitrary data in an inventory. The data in this inventory can be saved to a database or replicated to players to access the data. By default, this is the empty table `{}`.

#### `items`
A `table` that holds items belonging to this inventory. The keys are numbers corresponding to IDs of items and the values are the item instances. By default, this is the empty table `{}`.

#### `id`
A value that is used to identify a specific inventory instance. By default, the value is `-1`. Note that this does not need to be a number.

## Methods
#### `addDataProxy(key, onChange)`
This method takes a string `key` and a function `onChange`, and has `onChange` get called whenever data corresponding to `key` changes. `onChange` is called with the previous data value for `key` as the first argument and the new data value as the second argument. Note that this method is called by the `onDataChanged`, so overwriting that method may change the behavior of this method.

Example:
```lua
local inventory = nut.Inventory:new()
inventory:addDataProxy("foo", function(oldValue, newValue)
  print("Foo was changed from "..tostring(oldValue).." to "..tostring(newValue))
end)
inventory:setData("foo", "bar")
```
This will print _"Foo was changed from nil to bar"_.