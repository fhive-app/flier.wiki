[🇧🇷 Português](pt-Property-Proxy)

# PropertyProxy

Calling a property method **without arguments** does not record any operation — instead, it returns a `PropertyProxy`. A `PropertyProxy` is a small intermediate object that gives you precise control over what operation gets recorded for that specific property.

Think of it as a two-step call: first you name the property (`->status()`), then you say what to do with it (`.replace('active')`, `.delete()`, or `.value()`). Without the second step, nothing is recorded.

This is the mechanism that distinguishes "set this value" from "replace this value", "delete this value", or "read this value without mutating anything".

## PropertyProxy terminal methods

`PropertyProxy` exposes three terminal methods that record an operation and return the parent `ResourceBuilder`, and one read method that records nothing:

```php
// ->propertyName() with NO value returns a PropertyProxy
// PropertyProxy exposes four methods:

$builder->status()->replace('final');   // records ReplaceOperation; returns ResourceBuilder
$builder->status()->add('amended');     // records AddOperation; returns ResourceBuilder
$builder->deceased()->delete();         // records DeleteOperation; returns ResourceBuilder
$value = $builder->name()->value();     // reads the current value; records nothing
```

`replace()`, `add()`, and `delete()` all return the parent `ResourceBuilder`, so you can keep chaining immediately after them.

## Reading a value

`->value()` reads the current property value from the raw data without recording any operation. It is safe to call at any point during a chain.

```php
$builder = Flier::resource('Patient', $existing);

// Read the current name without mutating anything
$currentName = $builder->name()->value();
// => [['family' => 'Costa', 'given' => ['Mariana']]]

// Read birthDate as a string (calls __toString on the proxy)
echo $builder->birthDate();
// => '1992-08-10'
```

## Chaining after PropertyProxy

Because `replace()`, `add()`, and `delete()` return the parent `ResourceBuilder`, you can chain multiple property edits fluently:

```php
$updated = Flier::resource('Patient', $existing)
    ->deceased()->delete()          // remove the deceased property
    ->status()->replace('active')   // replace status with 'active'
    ->gender()->replace('female')   // replace gender with 'female'
    ->toArray();
// => existing data minus 'deceased', with status='active', gender='female'
```

## Why this matters for FHIR Patch

The distinction between `->prop($value)` and `->prop()->replace($value)` is significant when you generate a FHIR Patch `Parameters` resource via `asFHIRPatch()`:

- `->status('active')` records an `AddOperation` → becomes `"type": "add"` in the Patch document.
- `->status()->replace('active')` records a `ReplaceOperation` → becomes `"type": "replace"` in the Patch document.

When sending a `PATCH` request to a FHIR server, `replace` is the semantically correct operation for updating an existing property. Use `->prop()->replace($value)` when you know the property already exists on the resource. See [FHIR Patch](FHIRPath-Patch) for the full `Parameters` resource structure.

## Complete example

```php
use FHIR\Flier\Flier;

$existing = [
    'resourceType' => 'Patient',
    'id'           => 'p1',
    'status'       => 'preliminary',
    'deceased'     => false,
    'gender'       => 'male',
];

$result = Flier::resource('Patient', $existing)
    ->deceased()->delete()           // remove deceased
    ->status()->replace('final')     // replace status (was 'preliminary')
    ->gender()->replace('female')    // replace gender
    ->note()->add([['text' => 'Updated via Flier']])  // add new property
    ->toArray();
// => [
//     'resourceType' => 'Patient',
//     'id'           => 'p1',
//     'status'       => 'final',
//     'gender'       => 'female',
//     'note'         => [['text' => 'Updated via Flier']],
// ]
// (deceased is gone)
```
