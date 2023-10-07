# How to make item

An item in "GS13" is an object that you can hold in your hands and do different things with it, for example, if a burger, then you can eat it. Items can be almost anything: from medical syringes to technological PDAs.

"ItemData" is the name of the table that stores information about the item being created.

## How to construct ItemData
In order to create a simple item, we need to create a table **Entity_Data**.

```lua
{
    Entity_Data = {
        -- here do magick
    }
}
```

Now let's talk about all the existing fields for items in the table:

```
            string Name - nice name for item
            string Desc - description,
            string Model - model,
            string ENT_Name - for some spec entity (but i now think now is need to be deprecated)
            number ENUM_Type - identifier of what the item will be, what it will be for, and what functions it will perform
            number ENUM_Subtype - sub identifier,
            bool Simple_Examine - indicates how the Examine function will be executed,
            number Size - size of item,
```
In order to create a dummy object, we can construct an object like this

```lua
{
    Entity_Data = {
        Name = "Dummy item",
        Desk = "Useless item",
        Model = "for/some/dummy/model",
        ENUM_Type = GS_ITEM_COMMON,
        Simple_Examine = true,
        Size = ITEM_SMALL,
    }
}
```