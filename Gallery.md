### Gallery bigpaulie\fancybox\FancyGallery
This is the gallery FancyBox widget. You can fully customize the widget via css.
#### Example Usage
```php
    echo FancyGallery([
         'tag' => 'div',
         'template' => '<div>{item}</div>',
         'items' => [
            [
                'href' => 'url_to_big_image',
                'title' => 'image title',
                'src' => 'url_to_thumbnail',
            ],
            [
                'href' => 'url_to_big_image',
                'title' => 'image title',
                'src' => 'url_to_thumbnail',
            ],
        ],
        'clientOptions' => [
            'padding' => false,
            'title' => [
                'type' => 'inside',
            ],
        ],
    ]);
```
Please note the <strong>{item}</strong> template tag, that tag will be replaced 
by the widget with the actual gallery item.