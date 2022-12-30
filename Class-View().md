## Return theme variables

**Methods** can be called statically
```txt
Array
(
    [0] => __construct
    [1] => main_style
    [2] => brand_text
    [3] => main_meta
    [4] => footer_codes
    [5] => main_script
    [6] => admin_main_style
    [7] => admin_main_script
    [8] => chose
    [9] => data_render
    [10] => render
    [11] => is_brand
    [12] => show_brand
    [13] => get_template_url
    [14] => get_resources_url
    [15] => get_template_dir
    [16] => theme_lang
    [17] => theme_language_loader
    [18] => save_loc_address
    [19] => notifications
    [20] => notification_template
    [21] => variables_handler
    [22] => period
)
```

```php
// get template vars in administration template files
View::chose('admin');
// get same values in own class
View::$init->chose'admin');
// get front end template vars
View::chose('website');
```