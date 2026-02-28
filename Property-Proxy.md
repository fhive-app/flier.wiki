[← Back to Home](Home) | [🇧🇷 Português](pt-Property-Proxy)

# PropertyProxy

Calling a property method **without arguments** returns a `PropertyProxy` — a small immutable cursor that gives you control over what operation gets recorded.

```php
$builder = Flier::resource('Patient', $existing);

// Delete a property
$builder->deceased()->delete();

// Replace a property's value
$builder->status()->replace('active');

// Read the current value without recording any operation
$currentName = $builder->name()->value();

// Cast to string
echo $builder->birthDate(); // calls __toString() on the proxy
```

`delete()` and `replace()` both return the parent `ResourceBuilder`, so you can keep chaining:

```php
Flier::resource('Patient', $existing)
    ->deceased()->delete()
    ->status()->replace('active')
    ->gender()->replace('female')
    ->toArray();
```

---

[← ResourceBuilder](Resource-Builder) | [Next → Operations](Operations)
