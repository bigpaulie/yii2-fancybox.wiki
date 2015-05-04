## Standalone bigpaulie\fancybox\FancyBox
This is the standalone (single element) FancyBox widget, to use this widget, don't forget to require it.
```php
    use bigpaulie\fancybox\FancyBox;
```

### Example usage
#### Inline content
```php
    echo FancyBox([
        'type' => 'inline',
        'item' => [
            'href' => '#myInline',
            'text' => 'click here',
        ],
    ]);
```
```html
    <div style="display:none;">
        <p id="#myInline">This is my inline content !</p>
    </div>
```
#### Ajax
```php
    echo FancyBox::widget([
        'type' => 'ajax',
        'item' => [
            'href' => 'http://example.com/ajax.php',
            'text' => 'click here',
        ],
    ]);
```
OR
```php
    echo FancyBox::widget([
        'type' => 'ajax',
        'item' => [
            'href' => Url::to(['site/ajax']),
            'text' => 'click here',
        ],
    ]);
```
#### Media content
Currently the widget works with the following media providers : 
    *   Youtube
    * Vimeo
    * Metacafe
    * Dailymotion
    * Twitvid
    * Twitpic
    * Instagram
    * Google maps
```php
    echo FancyBox::widget([
        'type' => 'media',
        'item' => [
            'href' => 'https://www.youtube.com/watch?v=YE7VzlLtp-4',
            'text' => 'click here',
        ],
        'clientOptions' => [
            'helpers' => [
                'media' => true,
            ],
        ],
    ]);
```
* test