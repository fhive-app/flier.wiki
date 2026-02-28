[← Back to Home](Home) | [🇧🇷 Português](pt-Resource-Builder)

# ResourceBuilder

`ResourceBuilder` is the core of Flier. It lets you build and edit FHIR resources using a fluent PHP API. Every FHIR property name becomes a method via `__call`. Operations are recorded as an immutable log and applied only when you ask for a result.

## Creating a resource

Start with `Flier::resource($type)` and chain property setters:

```php
use FHIR\Flier\Flier;

$patient = Flier::resource('Patient')
    ->name([['family' => 'Costa', 'given' => ['Mariana']]])
    ->birthDate('1992-08-10')
    ->gender('female')
    ->active(true)
    ->toArray();
```

`toArray()` applies all accumulated operations and returns the final array. Nothing is sent anywhere.

You can use any valid FHIR property name — Flier doesn't know or care what they are. `birthDate`, `status`, `valueQuantity`, `component` — all work the same way.

## Editing an existing resource

Pass an existing resource array as the second argument:

```php
$existing = [
    'resourceType' => 'Patient',
    'id' => 'p1',
    'gender' => 'male',
    'birthDate' => '1990-01-01',
];

$updated = Flier::resource('Patient', $existing)
    ->birthDate('1990-03-15')  // replaces via AddOperation
    ->active(true)             // adds new property
    ->toArray();
```

> **Heads up:** calling `->birthDate('1990-03-15')` on a resource that already has `birthDate` records an `AddOperation`, which **replaces** the existing value. If you want to be explicit about the intent, use `->birthDate()->replace('1990-03-15')` — it generates a `replace` operation in the FHIRPath Patch document.

## Using a driver

By default, all operations stay in memory. To send them somewhere, set a driver with `useDriver()`:

```php
$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');

Flier::resource('Patient')
    ->name([['family' => 'Doe']])
    ->gender('female')
    ->useDriver($driver)
    ->create(); // POST /Patient
```

The driver can also be passed as a class string and will be resolved from the container:

```php
->useDriver(MyCustomDriver::class)
```

## Reserved method names

The following method names are reserved — they're real methods on `ResourceBuilder` and won't be intercepted as FHIR property setters:

```
create   update   put   delete   index
useDriver   toArray   asFHIRPatch   addOperation
getData   getOperations   getResourceType
```

If a FHIR resource happens to have a property with one of these names (unlikely, but possible with custom resources), append `Property` to the method name:

```php
// Sets the FHIR property "delete" on a custom resource
$builder->deleteProperty('some-value');

// Sets the FHIR property "create"
$builder->createProperty('some-mode');
```

The same convention applies to `SearchBuilder` — `->searchProperty('value')` sets the FHIR search parameter `search`.

## All ResourceBuilder methods

| Method | Returns | Description |
|---|---|---|
| `->someProperty($value)` | `static` | Records an `AddOperation` for `someProperty` |
| `->someProperty()` | `PropertyProxy` | Returns a proxy for surgical edits (see below) |
| `->useDriver($driver)` | `static` | Sets the operation driver |
| `->create()` | `mixed` | POST semantics — applies ops or delegates to driver |
| `->update()` | `mixed` | PATCH semantics — applies ops or sends FHIRPath Patch |
| `->put()` | `mixed` | PUT semantics — full replace or delegates to driver |
| `->delete()` | `mixed` | DELETE semantics — empty array or delegates to driver |
| `->toArray()` | `array` | Applies all operations, returns the result |
| `->asFHIRPatch()` | `array` | Generates a `Parameters` resource for FHIRPath Patch |
| `->addOperation($op)` | `static` | Adds a pre-built operation (used by `PropertyProxy`) |
| `->getData()` | `array` | Returns the current raw data (before operations) |
| `->getOperations()` | `list<Operation>` | Returns the list of pending operations |
| `->getResourceType()` | `string` | Returns the resource type (e.g. `"Patient"`) |

---

[← Installation](Installation) | [Next → PropertyProxy](Property-Proxy)
