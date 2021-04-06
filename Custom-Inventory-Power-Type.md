## **Custom Inventory Power Type**
***

The custom inventory power type allows for creating bigger than 3x3 inventories, and also you can give the custom container a name.

Fields:

* `name`, STRING, DEFAULT: `container.inventory`
* `drop_on_death`, BOOLEAN, DEFAULT: `false`
* `drop_on_death_filter`, [ITEM_CONDITION](https://github.com/apace100/origins-fabric/wiki/List-of-item-conditions)
* `size`, INT, DEFAULT: `9`
* `key`, [BACKWARDS_COMPATABLE_KEY](https://github.com/apace100/origins-fabric/wiki/Key), DEFAULT: `key.origins.primary_active`