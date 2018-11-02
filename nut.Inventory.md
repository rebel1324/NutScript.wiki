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
#### `__eq(other)`
This **shared** metamethod determines whether or not two inventory instances are equal. If `a` and `b` are two inventory instances, `a == b` is `true` if and only if `a:getID() == b:getID()`.

#### `__tostring()`
This **shared** metamethod returns a string in the form of **"a[b]"** where **a** is the class name of the inventory and **b** is the ID of the inventory. This is used for getting the string representation of an inventory instance.

#### `add(item)`
This **server** method takes an item instance as its first parameter and adds it to the inventory. This is done by calling the `addItem` method with the item passed as the first argument. You should overwrite this method if you want to change the logic for adding items to an inventory. For example, if you want to restrict how many items an inventory could hold, you would overwrite this method to add that check, then call the `addItem` method. If you choose to overwrite this method, you **must** support calls to this method where the only argument is an item instance.

Example:
```lua
nut.Inventory:instance()
  :next(function(inventory)
    print("My new inventory! "..inventory)
    nut.item.instance(0, "someitem", nil, nil, nil, function(item)
      print("Adding this item to inventory: ", item)
      inventory:add(item)
    end)
  end)
```
This creates a new inventory instance and creates a new item of type "someitem". The new item is then added to the inventory. All of the data is also saved to the database!

#### `addAccessRule(rule)`
This is a **shared** method for adding access rules to the inventory. For more information on access rules, see [Access Rules](AccessRules). Given an access rule, `rule`, this method adds the rule to the list of rules that will run. The order of the access rules matches the order of calls to this method.

#### `addDataProxy(key, onChange)`
This **shared** method takes a string `key` and a function `onChange`, and has `onChange` get called whenever data corresponding to `key` changes. `onChange` is called with the previous data value for `key` as the first argument and the new data value as the second argument. Note that this method is called by the `onDataChanged`, so overwriting that method may change the behavior of this method.

Example:
```lua
local inventory = nut.Inventory:new()
inventory:addDataProxy("foo", function(oldValue, newValue)
  print("Foo was changed from "..tostring(oldValue).." to "..tostring(newValue))
end)
inventory:setData("foo", "bar")
```
This will print _"Foo was changed from nil to bar"_.

#### `addItem(item)`
This **server** method takes an item instance, sets the `invID` member of `item` to the ID of the inventory, adds the item to the list of items in this inventory (see [items](#items)), updates the database to reflect these changes, and calls the [`syncItemAdded`](#syncItemAdded) method to replicate the addition of the item to the client side. Note that this does no validation, it only adds the item. So, this should not really be called elsewhere besides the [`add`](#add) method.

#### `canAccess(action, context)`
This **shared** method is used to determine whether or not an action (represented by a string describing the action) can be done on this inventory. To provide more information about the action, `context` can be a `table` with the additional information. Access is determined by running all the access rules, passing `action` and `context` as the second and third arguments, respectively, to each rule. If any of the rules return `true`, this method returns true. Similarly, if any return `false`, this method returns `false`.

Example:

Suppose `item1` is some item instance where `item1.weight` is 2, `item2` is some item instance where `item2.weight` is 7, and `inventory` is some inventory instance.
```lua
local function CanNotAddHeavyItems(inventory, action, context)
  -- Only determine access for adding items.
  if (action ~= "add") then return end
  -- Any item can be added as long as it's not overweight.
  if ((context.item.weight or 1) > 5) then
    return false, "tooHeavy"
  end
  return true
end

inventory:addAccessRule(CanNotAddHeavyItems)
print(inventory:canAccess("add", {item = item1})
-- > true
print(inventory:canAccess("add", {item = item2})
-- > false
```

#### `configure(config)`
This **shared** metamethod is called when an inventory class is registered. It is used to add additional configurations to the inventory. The first parameter `config` is a `table` containing keys, which can affect the behavior of the inventory. The keys can be modified in this method. You should add your access rules here.

Example:
```lua
local UselessInventory = nut.Inventory:extend("UselessInventory")
function UselessInventory:configure(config)
  self:addAccessRule(
    function(inventory, action, context)
      return false
    end
  )
end
UselessInventory:register("useless")
```
This creates a new inventory type where nothing practical can be done with it, because nothing can access it.

#### `delete()`
This **server** method deletes all of the database data and the instance in memory for the inventory and for the items within this inventory (both on the server and client). The deletion of the data is *permanent*. For example, when a character is deleted, this method is called on the character's main inventory. Note that this method calls [`destroy()`](#destroy).

#### `destroy()`
This **server** method deletes the data in memory for this inventory along with all the items in this inventory, both for the server and the client.

#### `extend(className)`
This **shared** method returns a new metatable for a new inventory class that inherits from this inventory class. The original members and methods of this inventory class can be accessed using a `BaseClass` member for the extended inventory class. This method takes one string parameter, which is the name of the inventory class. The value is `className` is stored in a member called `className`. Also, the metatable can be accessed using `FindMetaTable("class name here")`.

Example:
```lua
local NewInventory = nut.Inventory:extend("NewInventory")
print(FindMetaTable("NewInventory") == NewInventory)
-- > true
```

#### `getData(key, default)`
This **shared** method returns the value of inventory data corresponding to the string `key`. If no data exists for `key`, then `default` (which by default is `nil`) is returned.

Example:
Suppose `inventory` is some inventory instance.
```lua
-- On the server, you could run
inventory:setData("foo", "bar")
-- And on the server/client, you could run
print(inventory:getData("foo", "foo not set"))
-- which would print "bar"
```