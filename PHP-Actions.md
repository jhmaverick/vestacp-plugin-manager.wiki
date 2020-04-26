# Actions

* **init:** Loaded before display the "header.html".
* **head:** Loaded at the end of the head tag.
* **body_class:** Loaded in the body class attr.
* **panel_init:** Loaded in the admin/user panel after vesta get user information.
* **header_menu:** Loaded at the end of the header menu.
* **header_tray:** Loaded at the beginning of the "l-profile" tag.
* **menu:** Loaded at the end of the ".l-stats". Only displayed if "vestoid-theme" is installed.
* **pre_load_template:** Loaded before include template.
* **footer:** Loaded in the beginning of the "footer.html".

## Examples

#### Execute action after Vesta define the panel variables
```php
Vesta::add_action('panel_init', function () {
    global $panel, $user;

    echo "Some thing";
}, 10);
```
