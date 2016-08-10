Before we can define a counter cache, we need to have a relation.

Continuing on the case explained on the [previous page](https://github.com/nodes-php/counter-cache/wiki/Implementing-counter-caching-on-your-models), this means we need to implement a `user` relation in our `Post` model.

```php
use Nodes\CounterCache\CounterCacheable;

class Post implements CounterCacheable
{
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
        return [];
    }
}
```

By having a `user` relation, we're now able to create a counter cache between the `User` model and the `Post` model.

The way you define your relation, is to add it to the `array` inside the `counterCaches` method. The `key` of the array should be the name of the field, you wish to update on the related model.

```php
use Nodes\CounterCache\CounterCacheable;

class Post implements CounterCacheable
{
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

In our case we want to update the field `posts_count` on the `User` model, which we have created a relation to through the `user` method on our `Post` model.

To learn how and when to execute the counter caches, jump to the next page in this Wiki.

[← Implementing counter caching on your models](https://github.com/nodes-php/counter-cache/wiki/Implementing-counter-caching-on-your-models) | Execute your counter caches →