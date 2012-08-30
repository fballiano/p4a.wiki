## How to use an icon pack

__Download__ the chosen icon pack, __extract__ it under the _p4a/icons_ folder and __define__ the _P4A_ICONS_NAME_ constant in your application's _index.php_ as the name of the folder just created under _p4a/icons_, eg:
```php
define('P4A_ICONS_NAME', 'human');
```

If you don't want to put your new icons pack within the _p4a/icons_ folder, extract it where you want (inside the web server's document root) and define the _P4A_ICONS_PATH_ constant instead of the _P4A_ICONS_NAME_ one, eg: 
```php
define('P4A_ICONS_PATH', '/human');
```

## How to create an icon pack

### Manually

Just copy the default P4A icons pack (available under the _p4a/icons/default_ folder) and replace all the icons you need with your new ones. Just remember to respect the icon sizes, in the icons pack folder you'll find some subfolders (_16_, _32_), that number is the size in pixels of all the icons within.

### Importing freedesktop compatible icons packs

freedesktop compatible icons packs are available for the [[GNOME|http://gnome.org]] desktop environment (maybe KDE 4 too, not sure about that)

* download the [[build_icon_theme.php|https://github.com/fballiano/p4a-contribs/blob/master/build_icon_theme.php]] script
* run _php build_icon_theme.php /path/where/new/icons/pack/will/be/created /path/to/your/first/icons/pack/ /path/to/your/second/icons/pack/_, the new icons pack will be created where you decided (the first parameter), now you have just to use it.

The _build_icon_theme.php_ script supports up to 2 source folders, that's commonly needed because a gtk theme can inherit from another gtk theme, thus in your chosen one maybe you won't find all the icons you need, the missing ones will be searched within the folder provided as the second parameter.

A quick video guide of this feature is contained in the [[Theme customizations in RC5|http://p4a.sf.net/tv/theme-customizations-in-rc5.html]] video tutorial on [[P4A TV|http://p4a.sf.net/tv]].

### Importing old KDE 3 themes

* download the [[oldkdeicons2p4a.php|https://github.com/fballiano/p4a-contribs/blob/master/oldkdeicons2p4a.php]] script
* run _php oldkdeicons2p4a.php /path/to/your/chosen/icons/pack/ /path/where/new/icons/pack/will/be/created_, the new icons pack will be created where you decided (the second parameter), now you have just to use it.

## Available icons packs

No available icons packs at this time, if you packaged an icon pack on your server, feel free to link it here.