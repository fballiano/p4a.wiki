P4A has a great multilingual and multilocale support and allows you to create multilingual and multilocale applications.

## The P4A_LOCALE constant

This is the most important localization configuration, you've to set this constant (in the index.php file of your application, before requiring p4a.php) to your locale:

```php
define("P4A_LOCALE", "it_IT"); // for italian users
```

the default value is

```php
define("P4A_LOCALE", "en_US");
```

Setting _P4A_LOCALE_ will automatically make P4A output every message translated in your language (P4A supports more than 40 languages).
If you don't set _P4A_LOCALE_ in your _index.php_ you can still change the locale of your application, read the next section to understand how.

## Changing locale within the application lifecycle

Within any part of your application simply:

```php
p4a::singleton()->i18n->setLocale("it_IT"); // replace it_IT with your locale
```

## Retrieving currently used language/country/locale

```php
$locale = p4a::singleton()->i18n->getLocale(); // eg: en_US
$language = p4a::singleton()->i18n->getLanguage(); // eg: en
$country = p4a::singleton()->i18n->getCountry(); // eg: US
```

## P4A core messages and application messages

P4A contains a lot of messages that are already translated in many languages, these messages are used by P4A's core components and widgets and that's the reason why we provide them already translated.

Developing your application you'll surely add more messages (just think about the fiels names of a table) that's won't be translated until you manually provide P4A the translations.

## How to add translated messages to your application

All components within P4A will call the _p4a::singleton()->i18n->translate()_ method when a translated string in needed. This method looks within P4A's internal dictionary for the translation, if it doesn't find any it simply returns the original string.

Developing your application you'll need to fill P4A's internal dictionary with your own translations.

Reading and parsing your translation files is completely up to you, this gives maximum flexibility, in facts you can use a simple array to store your translations (if you're developing a little application) or use on of the [[Zend_Translate|http://framework.zend.com/manual/en/zend.translate.html]] components or build your own solution.

Let's take a look at a simple example to fill P4A's internal dictionary

```php
$msg = array();
$msg['Message number 1'] = 'Translated message 1';
$msg['Message number 2'] = 'Translated message 2';
p4a::singleton()->i18n->mergeTranslation($msg);
```

Obviously defining the _$msg_ array within the source code is not a best practice, you surely want (at least) to have it in an external file, something like:

```php
@include(P4A_APPLICATION_DIR . '/i18n/' . $this->i18n->getLanguage() . '.php');
if (isset($msg)) $this->i18n->mergeTranslation($msg);
```

## A complete example

Check _products_catalogue_ application's source code, it's bundled with P4A's default download package.
This sample contains different languages and also a mask where user is allowed to choose his preferred language, clicking on the _apply_ button the application will change P4A's locale and load the news translations.

## Tracking translations (available since P4A 3.0.3)

Most of the times you write your application in your natural language (or better in English), but after some time you need to add multilingual support and you need to send all the messages to the translators.

How can you gather all messages that need to be translated?

P4A helps you with the _ontranslate_ event. Intercept it with a code like this (in your main application class, the one that extends P4A itself):

```php
$this->implement("ontranslate", $this, "traslationsTrack");
```

than create the _traslationsTrack_ method, that will look like:

```php
public function traslationsTrack($o, $string, $translation, $translated)
{
	$this->TO_TRANSLATE[$string] = $translation; // continuously fills a temporary array with all strings
}
```

We've four parameters, the first is always the object triggering the event (simply don't look at it, you don't need it here), but you've three important parameters here:
* _$string_: the original string that needs to be translated
* _$translation_: the available translation
* _$translated_: boolean, is string translated or not?

If you want to gather only untranslated strings just change the _traslationsTrack_ method this way:
```php
public function traslationsTrack($o, $string, $translation, $translated)
{
	if ($translated) return; // discard translated strings
	$this->TO_TRANSLATE[$string] = $translation; // continuously fills a temporary array with all strings
}
```

Now you can simply browse your applications, opening masks, saving, creating data etc. Every string that needs translation will be gathered, when you're done you can change the _traslationsTrack_ method this way:

```php
public function traslationsTrack($o, $string, $translation, $translated)
{
	foreach ($this->TO_TRANSLATE as $a) {
		print '$msg["'.$a.'"] = "";' . "<br>";
	}
	die();
}
```

Now hit the refresh button on your browser. This action will print all the strings in an array form, ready for a cut&paste operation.

Obviously you can change the _traslationsTrack_ method as you like, saving to a database or whatever, you've endless possibilities.