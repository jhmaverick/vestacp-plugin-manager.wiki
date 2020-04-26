# Filters

* **css:** List of css that will be inserted in the head tag.
* **js:** List of js that will be inserted in the head tag.
* **header_menu:** Items that will be inserted in the header by the action "header_menu".
* **menu:** Items that will be inserted in the "l-stats" tag by the action "menu".
* **body_class:** List of classes that will be called and treated "body_class" action.

## Examples

### Change a menu link
```php
Vesta::add_filter("menu", function ($items) {
    // Change mail link
    $items = array_map(function ($item){
        if ($item['name'] == 'MAIL') $item['link'] = "/plugin/single-mail-list/";
        return $item;
    },$items);

    return $items;
}, 10);
```


### Shortcuts for adding filter

```php
Vesta::add_header_menu('Name to display', '/plugin/plugin-name/', 'PAGE_TAG');
```

```php
Vesta::add_menu('Name to display', '/plugin/plugin-name/', 'PAGE_TAG');
```

```php
Vesta::add_css('/plugin/plugin-name/style.css');
```

```php
Vesta::add_js('/plugin/plugin-name/file.js');
```
