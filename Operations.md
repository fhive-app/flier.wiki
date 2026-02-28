[← Back to Home](Home) | [🇧🇷 Português](pt-Operations)

# Operations

Every mutation you make through `ResourceBuilder` is recorded as an operation object. Operations accumulate in an ordered list and are applied sequentially when you call a terminal method (`toArray()`, `create()`, `update()`, or `put()`). This design means nothing changes until you ask for a result.

## The three operation types

| Operation | Created by | Effect on `data` | FHIRPath Patch `type` |
|---|---|---|---|
| `AddOperation` | `->prop($value)` | Sets `data['prop'] = $value` | `add` |
| `ReplaceOperation` | `->prop()->replace($value)` | Sets `data['prop'] = $value` | `replace` |
| `DeleteOperation` | `->prop()->delete()` | Unsets `data['prop']` | `delete` |

`AddOperation` and `ReplaceOperation` have the same in-memory effect — they both set the property value. The difference matters when you generate a FHIRPath Patch document (see [FHIRPath Patch](FHIRPath-Patch)): FHIR servers treat `add` and `replace` differently. Use `replace` when you know the property already exists on the server resource.

## Inspecting pending operations

`getOperations()` returns the list of operations recorded so far without applying any of them. This is useful for debugging or for building tooling on top of Flier.

```php
use FHIR\Flier\Flier;

$builder = Flier::resource('Patient', $existing)
    ->status()->replace('active')
    ->deceased()->delete()
    ->note([['text' => 'Example']]);

$ops = $builder->getOperations();
// => list<Operation> with three items:
//    [0] ReplaceOperation { path: 'status', value: 'active' }
//    [1] DeleteOperation  { path: 'deceased' }
//    [2] AddOperation     { path: 'note', value: [['text' => 'Example']] }
```

## Adding operations directly

If you are building tooling on top of Flier, you can push pre-built operation objects directly onto the builder. This bypasses the `__call` magic entirely.

```php
use FHIR\Flier\Builder\Operations\AddOperation;
use FHIR\Flier\Builder\Operations\DeleteOperation;
use FHIR\Flier\Builder\Operations\ReplaceOperation;

// All three return static (the builder), so you can chain
$builder
    ->addOperation(new ReplaceOperation('status', 'active'))
    ->addOperation(new DeleteOperation('deceased'))
    ->addOperation(new AddOperation('note', [['text' => 'Added via direct operation']]));

$result = $builder->toArray();
// => data with status replaced, deceased removed, note added
```

## Operation ordering

Operations are applied in the order they were recorded. If you add two operations for the same property, the last one wins:

```php
$result = Flier::resource('Patient', $existing)
    ->status('preliminary')   // AddOperation: status = 'preliminary'
    ->status('final')         // AddOperation: status = 'final'  (overwrites)
    ->toArray();
// => status is 'final'
```

This is intentional — it lets you build up a resource progressively, including overriding earlier decisions in the same chain.
