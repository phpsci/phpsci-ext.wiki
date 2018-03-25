After we are done with some CArrays or temporary ones, it's good to
destroy them by calling the `destroy()` static method.

```php
CArray::destroy($a->uuid);
CArray::destroy($b->uuid);
CArray::destroy($c->uuid);
```

> In small cases, this may not cause trouble, but in larger scales if you
don't destroy temporary CArrays, they will stay in memory until PHP runtime 
send the shutdown signal.