Get users without roles.

```php
$users = User::doesntHave('roles')->get();
```

Get users with ability

```php
// add to Users model
public function scopeWhereCan($query, $ability)
{
    $query->where(function ($query) use ($ability) {
        // direct
        $query->whereHas('abilities', function ($query) use ($ability) {
            $query->byName($ability);
        });
        // through roles
        $query->orWhereHas('roles', function ($query) use ($ability) {
             $query->whereHas('abilities', function ($query) use ($ability) {
                 $query->byName($ability);
             });
         });
     });
}

$users = User::whereCan($ability);
```