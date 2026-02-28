[← Back to Home](Home) | [🇧🇷 Português](pt-Operations)

# Operations

Flier records mutations as operation objects. They're applied in order when you call `toArray()`, `create()`, `update()`, or `put()`.

| Operation | Created by | Applies as | FHIRPath Patch type |
|---|---|---|---|
| `AddOperation` | `->prop($value)` | Sets `data['prop'] = $value` | `add` |
| `ReplaceOperation` | `->prop()->replace($value)` | Sets `data['prop'] = $value` | `replace` |
| `DeleteOperation` | `->prop()->delete()` | Unsets `data['prop']` | `delete` |

You can also add operations directly if you're building tooling on top of Flier:

```php
use FHIR\Flier\Builder\Operations\AddOperation;
use FHIR\Flier\Builder\Operations\DeleteOperation;
use FHIR\Flier\Builder\Operations\ReplaceOperation;

$builder->addOperation(new AddOperation('status', 'active'));
$builder->addOperation(new ReplaceOperation('gender', 'female'));
$builder->addOperation(new DeleteOperation('deceased'));
```

To inspect what's pending without applying anything:

```php
$ops = $builder->getOperations(); // list<Operation>
```

---

[← PropertyProxy](Property-Proxy) | [Next → FHIRPath Patch](FHIRPath-Patch)
