## PHP functions

PHP functions to assist in creating plugins.

### Vesta::render

Args:
* string $template HTML or full path to the template file.
* array $args 
  * string .plugin       - Plugin name to use as template directory.
  * string .tab          - Tab name to top_panel function. If not defined use global $TAB.
  * string .template_dir - Full path to directory. Default: /usr/local/vesta/web.
  * The rest of the arguments will be extracted

### Vesta::render_cmd_output

Args:
* string $output
* string $title
* string $backbutton

### Vesta::exec

Args:
* string $cmd
* ... $args

### Vesta::add_filter

Args:
* string $tag
* callable $callback
* int $priority

### Vesta::apply_filters

Args:
* string $tag
* ... $init_value

### Vesta::add_action

Args:
* string $tag
* callable $callback
* int $priority

### Vesta::do_action

Args:
* string $tag
* ... $args

### Vesta::add_css

Args:
* string $link
* int $priority

### Vesta::add_js

Args:
* string $link
* int $priority

### Vesta::add_header_menu

Args:
* string $name
* string $link
* string $page_tab
* string $local
* int $priority

### Vesta::add_menu

Args:
* string $name
* string $link
* string $page_tab
* array $sub_items
  * string [].name
  * string [].value
  * string [].link
* string $local
* int $priority

### Vesta::current_panel
Return: user_panel|admin_panel|external

### Vesta::get_plugins

### Vesta::get_plugin
Args:
* string $plugin_name

### Vesta::plugin_manager_info
Args:
* string $index Optional

### Vesta::is_plugin_page
Args:
* string $plugin_name

