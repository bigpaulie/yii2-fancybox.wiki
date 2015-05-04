#Welcome to the yii2-fancybox wiki!

FancyBox is a tool that offers a nice and elegant way to add zooming functionality for images, html content and multi-media on your webpages. It is built on the top of the popular JavaScript framework jQuery and is both easy to implement and a snap to customize.

Form more information on how to use FancyBox please go to their website http://fancyapps.com/fancybox/

### Install
The preferred way of installing is through <a href="http://getcomposer.org">composer</a>
```
composer require --prefer-dist bigpaulie/yii2-fancybox "dev-master"
```
OR add to composer.json
```
"bigpaulie/yii2-fancybox": "dev-master"
```
### Example usage
There are two types of Fancybox widgets provided in this package
    1. Standalone (single element) bigpaulie\fancybox\FancyBox
    2. Gallery (multiple elements) bigpaulie\fancybox\FancyGallery

Remember to require one of the above classes.
```php
use bigpaulie\fancybox\FancyBox;
```
OR
```php
use bigpaulie\fancybox\FancyGallery;
```

#### FancyBox Widget
```php
   echo FancyBox::widget([
        'type' => 'image',
        'item' => [
            'href' => 'url_to_thumbnail',
            'src' => 'url_to_big_image',
        ],
    ]);
```
For more examples and configuration options please visit the dedicated <a href="https://github.com/bigpaulie/yii2-fancybox/wiki/Standalone">wiki page</a>
#### FancyGallery Widget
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
For more examples and configuration options please visit the dedicated <a href="https://github.com/bigpaulie/yii2-fancybox/wiki/Gallery">wiki page</a>