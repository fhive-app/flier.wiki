[🇧🇷 Português](pt-Resource-Builder)

# ResourceBuilder

`ResourceBuilder` is the core of Flier. It lets you build and edit FHIR resources using a fluent PHP API. Every FHIR property name becomes a method via PHP's `__call` magic — Flier intercepts unknown method calls and records them as operations. Operations accumulate in an immutable log and are applied only when you ask for a result — nothing is sent anywhere until you call a terminal method.

## Creating a resource

`Flier::resource($type, $existing = [])` creates a new builder. `$type` is any FHIR resource type name — Flier keeps no hardcoded list. Chain property setters and call `toArray()` to get the result.

```php
use FHIR\Flier\Flier;

// Flier::resource($type)
// $type — FHIR resource type name (any string; Flier has no hardcoded list)
$patient = Flier::resource('Patient')
    ->name([['family' => 'Costa', 'given' => ['Mariana']]]) // sets Patient.name
    ->birthDate('1992-08-10')                               // sets Patient.birthDate
    ->gender('female')                                      // sets Patient.gender
    ->active(true)                                          // sets Patient.active
    ->toArray();
// => [
//     'resourceType' => 'Patient',
//     'name'         => [['family' => 'Costa', 'given' => ['Mariana']]],
//     'birthDate'    => '1992-08-10',
//     'gender'       => 'female',
//     'active'       => true,
// ]
```

`toArray()` applies all accumulated operations and returns the final array. Nothing is sent anywhere.

You can use any valid FHIR property name — Flier doesn't know or care what they are. `birthDate`, `status`, `valueQuantity`, `component` — all work the same way. This means custom resources work exactly like standard FHIR resources.

## Editing an existing resource

Pass an existing resource array as the second argument. The builder starts from that data and records additional operations on top of it.

```php
$existing = [
    'resourceType' => 'Patient',
    'id'           => 'p1',
    'gender'       => 'male',
    'birthDate'    => '1990-01-01',
];

$updated = Flier::resource('Patient', $existing)
    ->birthDate('1990-03-15')  // records AddOperation — overwrites existing birthDate
    ->active(true)             // records AddOperation — adds new property
    ->toArray();
// => [
//     'resourceType' => 'Patient',
//     'id'           => 'p1',
//     'gender'       => 'male',
//     'birthDate'    => '1990-03-15',  // replaced
//     'active'       => true,          // added
// ]
```

**Building or editing an array:** `->birthDate('1990-03-15')` always works regardless of whether the field already exists. The result is the same either way.

**Generating a FHIR Patch request:** if you call `asFHIRPatch()` later, the operation type matters. `->birthDate('1990-03-15')` records an `AddOperation`, which becomes `"type": "add"` in the `Parameters` resource. Some strict FHIR servers reject an `add` operation on a field that already exists — in that case, use `->birthDate()->replace('1990-03-15')` to record a `ReplaceOperation` instead. For most servers and everyday use, the simple form is fine. See [PropertyProxy](Property-Proxy) and [FHIR Patch](FHIRPath-Patch).

## Using a driver

By default, all operations stay in memory. To send them somewhere, set a driver with `useDriver()` and call a terminal operation method.

```php
use FHIR\Flier\Drivers\FHIRHttpDriver;

// Instantiate a driver pointing at a FHIR base URL
$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');

Flier::resource('Patient')
    ->name([['family' => 'Doe']])
    ->gender('female')
    ->useDriver($driver)
    ->create();
// Sends: POST /Patient
// Body:  { "resourceType": "Patient", "name": [...], "gender": "female" }
// Returns: the created Patient array from server response
```

The driver can also be passed as a fully-qualified class string and will be resolved from the Laravel service container:

```php
->useDriver(MyCustomDriver::class)
// equivalent to: ->useDriver(app(MyCustomDriver::class))
```

See [Drivers](Drivers) for all driver options and how to write your own.

## Reserved method names

The following method names are reserved — they are real methods on `ResourceBuilder` and will not be intercepted as FHIR property setters:

```
create   update   put   delete   index
useDriver   toArray   asFHIRPatch   addOperation
getData   getOperations   getResourceType
```

If a FHIR resource happens to have a property with one of these names (unlikely, but possible with custom resources or extensions), append `Property` to the method name to bypass the reserved name:

```php
// Sets the FHIR property "delete" on a custom resource
$builder->deleteProperty('some-value');

// Sets the FHIR property "create"
$builder->createProperty('some-mode');

// Sets the FHIR property "index"
$builder->indexProperty(0);
```

The same `Property` suffix convention applies to `SearchBuilder`. For example, `->searchProperty('value')` sets the FHIR search parameter named `search`.

## All ResourceBuilder methods

| Method | Returns | Description |
|---|---|---|
| `->someProperty($value)` | `static` | Records an `AddOperation` for `someProperty` |
| `->someProperty()` | `PropertyProxy` | Returns a proxy for surgical edits — see [PropertyProxy](Property-Proxy) |
| `->useDriver($driver)` | `static` | Sets the driver; accepts an instance or a class string |
| `->create()` | `mixed` | POST semantics — applies all ops, or delegates to driver |
| `->update()` | `mixed` | PATCH semantics — sends FHIR Patch `Parameters` resource if driver set, else applies in memory |
| `->put()` | `mixed` | PUT semantics — full replace, or delegates to driver |
| `->delete()` | `mixed` | DELETE semantics — returns empty array, or delegates to driver |
| `->toArray()` | `array` | Applies all operations in order and returns the result array |
| `->asFHIRPatch()` | `array` | Generates a FHIR Patch `Parameters` resource from the current operation list |
| `->addOperation($op)` | `static` | Adds a pre-built `Operation` object (used internally by `PropertyProxy`) |
| `->getData()` | `array` | Returns the current raw data before any operations are applied |
| `->getOperations()` | `list<Operation>` | Returns the list of pending operations without applying them |
| `->getResourceType()` | `string` | Returns the resource type string, e.g. `"Patient"` |
