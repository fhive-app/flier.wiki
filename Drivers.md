[← Back to Home](Home) | [🇧🇷 Português](pt-Drivers)

# Drivers

Drivers are the mechanism through which Flier communicates with the outside world. A `ResourceDriver` handles create, update, put, and delete. A `SearchDriver` handles search. `FHIRHttpDriver` implements both.

## ArrayResourceDriver

The default driver. Applies operations in memory and returns the resulting array. No network, no database, no dependencies.

```php
use FHIR\Flier\Drivers\ArrayResourceDriver;

$driver = new ArrayResourceDriver;

// Low-level: apply operations directly
$result = $driver->apply($data, $operations);
```

You don't usually need to instantiate this yourself — it's what `toArray()` uses internally.

## FHIRHttpDriver

Sends operations to an external FHIR server using Laravel's `Http` facade. Handles all FHIR HTTP semantics correctly:

- `create()` → `POST /{resourceType}` with the full resource body
- `update()` → `PATCH /{resourceType}/{id}` with a FHIRPath Patch Parameters resource
- `put()` → `PUT /{resourceType}/{id}` with the full resource body
- `delete()` → `DELETE /{resourceType}/{id}`
- `search()` → `GET /{resourceType}?...` with query parameters

All requests use `application/fhir+json` for both `Accept` and `Content-Type`.

```php
use FHIR\Flier\Drivers\FHIRHttpDriver;

$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');

// Create
Flier::resource('Patient')
    ->name([['family' => 'Doe']])
    ->gender('female')
    ->useDriver($driver)
    ->create();

// Update with FHIRPath Patch
Flier::resource('Patient', ['id' => 'p1', ...])
    ->status()->replace('inactive')
    ->useDriver($driver)
    ->update();

// PUT — full replace
Flier::resource('Patient', $fullResource)
    ->useDriver($driver)
    ->put();

// DELETE
Flier::resource('Patient', ['id' => 'p1'])
    ->useDriver($driver)
    ->delete();

// Search — returns the decoded Bundle array
$bundle = Flier::search('Patient')
    ->family('Doe')
    ->useDriver($driver)
    ->search();
```

## Writing your own driver

Implement `ResourceDriver`, `SearchDriver`, or both:

```php
use FHIR\Flier\Builder\Operations\Operation;
use FHIR\Flier\Builder\SearchParam;
use FHIR\Flier\Drivers\ResourceDriver;
use FHIR\Flier\Drivers\SearchDriver;

class AuditingFHIRDriver implements ResourceDriver, SearchDriver
{
    public function __construct(
        private readonly ResourceDriver $inner,
        private readonly AuditService $audit,
    ) {}

    public function create(string $resourceType, array $data, array $operations): array
    {
        $result = $this->inner->create($resourceType, $data, $operations);
        $this->audit->record('create', $resourceType, $result['id'] ?? null);

        return $result;
    }

    public function update(string $resourceType, array $data, array $operations): array
    {
        $result = $this->inner->update($resourceType, $data, $operations);
        $this->audit->record('update', $resourceType, $data['id'] ?? null);

        return $result;
    }

    public function put(string $resourceType, array $data, array $operations): array
    {
        return $this->inner->put($resourceType, $data, $operations);
    }

    public function delete(string $resourceType, array $data): array
    {
        $this->audit->record('delete', $resourceType, $data['id'] ?? null);

        return $this->inner->delete($resourceType, $data);
    }

    /** @param list<SearchParam> $params */
    public function search(string $resourceType, array $params): mixed
    {
        return $this->inner->search($resourceType, $params);
    }
}
```

Then use it:

```php
$driver = new AuditingFHIRDriver(
    new FHIRHttpDriver('https://hapi.fhir.org/baseR4'),
    app(AuditService::class),
);

Flier::resource('Patient', $data)
    ->status()->replace('inactive')
    ->useDriver($driver)
    ->update();
```

---

[← SearchBuilder](Search-Builder) | [Next → Parsing Responses](Parsing-Responses)
