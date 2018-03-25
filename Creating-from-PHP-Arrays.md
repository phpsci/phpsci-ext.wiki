You also create CArrays from PHP Arrays, use the static `toArray()` method
to create a CArray from PHP Array:

```php
$a = CArray::fromArray([[0,1],[2,3]]);
print_r(CArray::toArray($a);
```
```php
Array
(
    [0] => Array
        (
            [0] => 0
            [1] => 1
        )

    [1] => Array
        (
            [0] => 2
            [1] => 3
        )

)
```
