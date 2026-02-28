[← Back to Home](Home) | [🇧🇷 Português](pt-Parsing-Responses)

# Parsing FHIR Responses

When you receive a response from a FHIR server — via `Http::get()`, from a webhook, or from any other source — you can wrap it in a `ResourceBuilder` to inspect or edit its contents using the same fluent API.

## Wrapping a single resource

`Flier::from($array)` takes a decoded FHIR resource array and returns a `ResourceBuilder` initialized with that data.

```php
use FHIR\Flier\Flier;
use Illuminate\Support\Facades\Http;

// Fetch a Patient from a FHIR server
$response = Http::get('https://hapi.fhir.org/baseR4/Patient/p1')->json();
// => ['resourceType' => 'Patient', 'id' => 'p1', 'name' => [...], ...]

// Wrap it — the builder starts with all the server data
$builder = Flier::from($response);

echo $builder->getResourceType();  // => 'Patient'
echo $builder->id()->value();      // => 'p1'
$name = $builder->name()->value(); // => [['family' => 'Doe', 'given' => ['Jane']]]
```

`Flier::from()` throws `InvalidArgumentException` if the array does not have a `resourceType` key.

Once you have a `ResourceBuilder`, you can read properties, record new operations, and generate a patch document or call a terminal method:

```php
$updated = Flier::from($response)
    ->status()->replace('final')      // record a replace operation
    ->note([['text' => 'Reviewed']]) // record an add operation
    ->useDriver(new FHIRHttpDriver('https://hapi.fhir.org/baseR4'))
    ->update();
// Sends: PATCH /Patient/p1 with FHIRPath Patch document
// Returns: updated Patient array from server
```

## Wrapping a Bundle

`Flier::fromBundle($bundle)` parses a FHIR Bundle and returns a `Collection<int, ResourceBuilder>` — one builder per entry that has a `resource` key. Entries without a `resource` key (e.g. `OperationOutcome` entries) are silently skipped.

```php
// Search results come back as a Bundle
$bundle = Http::get('https://hapi.fhir.org/baseR4/Patient?family=Silva')->json();
// => ['resourceType' => 'Bundle', 'entry' => [['resource' => {...}], ...]]

// Parse all entries into builders
$builders = Flier::fromBundle($bundle);
// => Collection<int, ResourceBuilder>

// Filter to a specific resource type
$patients = $builders->filter(fn ($b) => $b->getResourceType() === 'Patient');
// => Collection<int, ResourceBuilder> — only Patient builders

// Extract data from each builder
$names = $patients->map(fn ($b) => $b->name()->value());
// => Collection of name arrays

$ids = $patients->map(fn ($b) => $b->id()->value());
// => Collection of id strings
```

## Editing and batch patching from a Bundle

Each builder returned by `fromBundle()` is independent — editing one does not affect others. You can generate a patch document for each and send them in bulk.

```php
$bundle = Http::get('https://hapi.fhir.org/baseR4/Patient?status=preliminary')->json();

$patches = Flier::fromBundle($bundle)
    ->filter(fn ($b) => $b->getResourceType() === 'Patient')
    ->map(fn ($b) =>
        $b->status()->replace('final')  // mark each patient as final
          ->asFHIRPatch()               // generate the Parameters patch document
    );
// $patches is a Collection of Parameters arrays, one per Patient

// Send each patch individually
$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');

Flier::fromBundle($bundle)
    ->filter(fn ($b) => $b->getResourceType() === 'Patient')
    ->each(fn ($b) =>
        $b->status()->replace('final')
          ->useDriver($driver)
          ->update()  // sends PATCH /Patient/{id} for each
    );
```
