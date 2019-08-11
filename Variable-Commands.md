Variable commands are actually just normal game commands. They are grouped here for clarity, as they all have to do with manipulating variables.

Check out the [variable](https://github.com/S11m0niC/VNet/wiki/Variable) page to learn more about variables.

List of variable commands:

## Int
Used to create an integer variable.

**Structure:**

`int <name> <value>`

**Parameters**

* **name** - _required_. The name of the integer variable.
* **value** - _required_. The initial value of the integer. Must be a whole number.

## Bool
Used to create a boolean variable.

**Structure:**

`bool <name> <value>`

**Parameters**

* **name** - _required_. The name of the boolean.
* **value** - _required_. The initial value of the boolean. Can be "true" or "false".

## Add
Used to add a number to an existing integer variable.

**Structure:**

`add <name> <value>`

**Parameters**

* **name** - _required_. The name of the integer to add to.
* **value** - _required_. The value to add to the integer. Must be a whole number.

## Subtract
Used to subtract a number from an existing integer variable.

**Structure:**

`subtract <name> <value>`

**Parameters**

* **name** - _required_. The name of the integer to subtract from.
* **value** - _required_. The value to subtract from the integer. Must be a whole number.

## Set
Used to set an integer or boolean to specific value.

**Structure:**

`set <name> <value>`

**Parameters**

* **name** - _required_. The name of the integer or boolean variable.
* **value** - _required_. The value to set the integer or boolean to. For integers the value must be a whole number; for booleans, the value must be the word "true" or "false".

## If
Used to check if an integer variable is more than, less than or equal to a certain value; or if a boolean variable if true or false. If the comparison is true, jumps to the provided label.

**Structure:**

`if <name> = <value> <label name>` - Jump if an integer or boolean equals a certain value.

`if <name> > <value> <label name>` - Jump if an integer is more than a certain value.

`if <name> < <value> <label name>` - Jump if an integer is less than a certain value.

**Parameters**

* **name** - _required_. The name of the variable to check.
* **value** - _required_. The value to compare the variable to. For integers the value must be a whole number; for booleans, the value must be the word "true" or "false".
* **label name** - _required_. The label to jump to.