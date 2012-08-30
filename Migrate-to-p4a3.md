This little guide will help you migrating your _'P4A 2 applications to P4A 3_', because a lot of things were changed between the old and the new version and this is a highlight.

Issues in alphabetical order:

## Constructors

In P4A 2 objects constructor method had the same name of the class itself (that was the PHP4 way), in P4A 3 all constructors are named ___construct_ (this is the PHP5 way) so:

```php
// p4a2 calling p4a constructor
parent::p4a();

// now must be converted to
parent::__construct();
```

## Currencies

The _currency_ data type has been dropped from P4A 3, that happened because if you've international applications you won't have your data formatted with the currency symbol depending on the locale of the application, if you've a _price_in_dollars_ field you surely do not want german users to see _1000_ formatted as _1.000,00 €_.

## P4A_Base_Mask

In P4A 2 you had to download the _P4A_Base_Mask_ from the contribs repository and put it inside your application directory. In P4A 3 _P4A_Base_Mask_ has been added to the core to you'll have to delete your local (and old) copy of _p4a_base_mask.php_.

## P4A_Base_Mask::addMandatoryField()

This method was renamed to _P4A_Mask::setRequiredField()_.

## P4A_Button::setValue()

This method was removed in P4A 3, replace your _setTitle()_ calls with _setLabel()_.

## P4A_Db_Source::setFields()

You cannot use the _table.column_ syntax anymore, the _P4A_Db_Source::setFields()_ now only accepts columns from the main table and not from the joined ones, thus the syntax become:
```php
$db_source->setFields(
	array(
		"column1" => "alias1",
		"column2" => "alias2"
	)
);
```

## P4A_Db_Source::addJoin()

The old _P4A_Db_Source::addJoin()_ syntax is changed (eg: having _schema.table_ in the _table_ param won't work anymore), the new syntax is _P4A_Db_Source::addJoin($table, $clausole, $fields = '*', $schema = null)_.

A sample code is:
```php
$db_source->addJoin(
	"table2", // the joined table
	"table2.column1 = table2.column2", // matching clausole
	array(
		"column1" => "alias1",
		"column2" => "alias2"
	),
	"schema1" // if you have a schema
);
```

## P4A_Db_Source::addOrder()

Never use the _P4A_Db_Source::addOrder("table.column")_ or _P4A_Db_Source::addOrder("alias")_ syntax anymore, you have to use _P4A_Db_Source::addOrder("data_field_name")_.

## P4A_Field::setType("image")

This type of field is not supported in P4A 3 because the "file" and "image" type were joined together within the "file" type.

## P4A_Fieldset::setTitle()

This method was removed in P4A 3, replace your _setTitle()_ calls with _setLabel()_.

## P4A_Menu's accesskey

In P4A 2 you could write:
```php
$this->menu->addItem("products", "P&roducts");
```
using the _&_ symbol to identify the accesskey. This feature was removed in P4A 3 thus you'll have to use
```php
$this->menu->addItem("products")
	->setAccessKey("r");
```

## products_catalogue sample application

If you want to try the new P4A _products_catalogue_ sample application while you have installed it with an old release, please be sure to _'drop the old database and recreate it from the new SQL dump_' file bundled with the P4A package. This operation is due because the application changed a lot, adding more samples of P4A usage.