## P4A's built in events

Check the complete list on the [[Triggered events]] page.

## Intercepting events

## Adding actions to widgets

### Update after table record is selected

To update a image in a mask when a new record is selected these code list can be added to a mask

```php
$this->build("p4a_image", "image_to_update","image_to_update");
```

```php
function main()
{
	parent::main();
	$this->image_to_update->setIcon("/your_php_path/code_that_creates_the_image_eg_pchart_based.php?imageparameter=".$this->your_source_name->fields->your_field_name->getValue());
}
```
