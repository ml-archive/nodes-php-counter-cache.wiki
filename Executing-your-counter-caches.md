Now that you have [implemented](https://github.com/nodes-php/counter-cache/wiki/Implementing-counter-caching-on-your-models) and [defined](https://github.com/nodes-php/counter-cache/wiki/Defining-your-counter-caches) your counter caches, all you need is now to specify when you want the counter caches to be executed.

A model supports five different types of events: `created`, `updated`, `saved`, `deleted` and `restored`. This packages comes with support for all of these events.

This package contains six traits:
* [CounterCacheCreated](https://github.com/nodes-php/counter-cache/blob/master/src/Traits/CounterCacheCreated.php) - Executes the counter caches on the `created` event
* [CounterCacheUpdated](https://github.com/nodes-php/counter-cache/blob/master/src/Traits/CounterCacheUpdated.php) - Executes the counter caches on the `updated` event.
* [CounterCacheSaved](https://github.com/nodes-php/counter-cache/blob/master/src/Traits/CounterCacheSaved.php) - Executes the counter caches on the `created` **and** `updated` event.
* [CounterCacheDeleted](https://github.com/nodes-php/counter-cache/blob/master/src/Traits/CounterCacheDeleted.php) - Executes the counter caches on the `deleted` event.
* [CounterCacheRestored](https://github.com/nodes-php/counter-cache/blob/master/src/Traits/CounterCacheRestored.php) - Executes the counter caches on the `restored` event.
* [CounterCache](https://github.com/nodes-php/counter-cache/blob/master/src/Traits/CounterCacheCreated.php) - Executes the counter caches on `created`, `updated`, `deleted` **and** `restored` event.

By using traits it increases the flexible of "subscribing" to the model events. I.e. it would make it easy and quick to setup the counter caches to only execute when an entry has been `created` and `restored` after have being soft deleted.

To enable a specific event on your model, simply use the trait that on your model:
```php
use Nodes\CounterCache\CounterCacheable;
use Nodes\CounterCache\Traits\CounterCacheCreated;
use Nodes\CounterCache\Traits\CounterCacheRestored;

class Post implements CounterCacheable
{
    use CounterCacheCreated, CounterCacheRestored;

    /**
     * Post belongs to user
     *
     * @return \Illuminate\Database\Eloquent\Relations\BelongsTo
     */
    public function user()
    {
        return $this->belongsTo(User::class, 'user_id', 'id');
    }

    /**
     * Retrieve array of counter caches.
     *
     * @return array
     */
    public function counterCaches()
    {
        return [
            'posts_count' => 'user'
        ];
    }
}
```

[← Defining your counter caches](https://github.com/nodes-php/counter-cache/wiki/Defining-your-counter-caches)