[← Back to Home](Home) | [🇧🇷 Português](pt-Drivers)

# Drivers

Drivers are the mechanism through which Flier communicates with the outside world. Without a driver, all operations stay in memory — calling `toArray()` applies them locally and returns the result. With a driver, terminal methods (`create()`, `update()`, `put()`, `delete()`, `search()`) delegate to the driver.

There are two driver interfaces:

- `ResourceDriver` — handles `create`, `update`, `put`, and `delete`.
- `SearchDriver` — handles `search`.

A single class can implement both. `FHIRHttpDriver` does exactly this.

## ArrayResourceDriver

`ArrayResourceDriver` is the default in-memory driver. It applies the operation list to the data array and returns the result. No network, no database, no external dependencies.

You rarely need to instantiate it directly — `toArray()` uses it internally. It is exposed as a public API for tooling that needs to apply operations in a controlled context.

```php
use FHIR\Flier\Drivers\ArrayResourceDriver;

$driver = new ArrayResourceDriver;

// apply($data, $operations) — applies the operation list to the data array and returns the result
$result = $driver->apply(
    ['resourceType' => 'Patient', 'status' => 'preliminary'],
    [new ReplaceOperation('status', 'final')]
);
// => ['resourceType' => 'Patient', 'status' => 'final']
```

## FHIRHttpDriver

`FHIRHttpDriver` sends operations to an external FHIR server using Laravel's `Http` facade. It implements both `ResourceDriver` and `SearchDriver` and handles all FHIR HTTP semantics correctly.

All requests set `Content-Type: application/fhir+json` and `Accept: application/fhir+json`.

```php
use FHIR\Flier\Drivers\FHIRHttpDriver;

// Constructor: new FHIRHttpDriver($baseUrl)
// $baseUrl — the FHIR server base URL, without a trailing slash
$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');
```

### create()

Sends a `POST /{resourceType}` request with the full resource body (after all operations are applied).

```php
Flier::resource('Patient')
    ->name([['family' => 'Doe', 'given' => ['Jane']]])
    ->gender('female')
    ->birthDate('1985-06-15')
    ->useDriver($driver)
    ->create();
// Sends: POST https://hapi.fhir.org/baseR4/Patient
// Body:  { "resourceType": "Patient", "name": [...], "gender": "female", "birthDate": "1985-06-15" }
// Returns: created Patient array from server (includes server-assigned id, meta, etc.)
```

### update()

Sends a `PATCH /{resourceType}/{id}` request with a FHIRPath Patch `Parameters` resource built from the operation log.

```php
Flier::resource('Patient', ['resourceType' => 'Patient', 'id' => 'p1', 'status' => 'preliminary'])
    ->status()->replace('final')     // will become type: replace in the patch
    ->deceased()->delete()           // will become type: delete in the patch
    ->useDriver($driver)
    ->update();
// Sends: PATCH https://hapi.fhir.org/baseR4/Patient/p1
// Body:  Parameters resource (FHIRPath Patch document)
// Returns: updated Patient array from server response
```

### put()

Sends a `PUT /{resourceType}/{id}` request with the full resource body. Use this for a complete resource replacement.

```php
Flier::resource('Patient', $fullResource)
    ->useDriver($driver)
    ->put();
// Sends: PUT https://hapi.fhir.org/baseR4/Patient/{id}
// Body:  full resource as JSON
// Returns: the updated Patient array from server response
```

### delete()

Sends a `DELETE /{resourceType}/{id}` request.

```php
Flier::resource('Patient', ['resourceType' => 'Patient', 'id' => 'p1'])
    ->useDriver($driver)
    ->delete();
// Sends: DELETE https://hapi.fhir.org/baseR4/Patient/p1
// Returns: empty array []
```

### search()

Sends a `GET /{resourceType}?{params}` request and returns the decoded Bundle array.

```php
$bundle = Flier::search('Patient')
    ->family('Doe')
    ->birthdate('ge1985-01-01')
    ->useDriver($driver)
    ->search();
// Sends: GET https://hapi.fhir.org/baseR4/Patient?family=Doe&birthdate=ge1985-01-01
// Returns: decoded Bundle array (resourceType: 'Bundle', entry: [...])
```

## Writing your own driver

Implement `ResourceDriver`, `SearchDriver`, or both. Each interface defines the methods Flier calls when the corresponding terminal method is invoked on the builder.

```php
use FHIR\Flier\Builder\Operations\Operation;
use FHIR\Flier\Builder\SearchParam;
use FHIR\Flier\Drivers\ResourceDriver;
use FHIR\Flier\Drivers\SearchDriver;

// Example: a decorator that wraps another driver and logs all operations
class AuditingFHIRDriver implements ResourceDriver, SearchDriver
{
    public function __construct(
        private readonly ResourceDriver $inner,  // the wrapped driver (e.g. FHIRHttpDriver)
        private readonly AuditService $audit,    // your audit service
    ) {}

    /** @param list<Operation> $operations */
    public function create(string $resourceType, array $data, array $operations): array
    {
        // Apply the operations to get the final resource, then send via inner driver
        $result = $this->inner->create($resourceType, $data, $operations);
        $this->audit->record('create', $resourceType, $result['id'] ?? null);

        return $result;
    }

    /** @param list<Operation> $operations */
    public function update(string $resourceType, array $data, array $operations): array
    {
        $result = $this->inner->update($resourceType, $data, $operations);
        $this->audit->record('update', $resourceType, $data['id'] ?? null);

        return $result;
    }

    /** @param list<Operation> $operations */
    public function put(string $resourceType, array $data, array $operations): array
    {
        // Delegate without auditing (or add your own logic here)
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

Instantiate the driver and pass it to `useDriver()`:

```php
$driver = new AuditingFHIRDriver(
    new FHIRHttpDriver('https://hapi.fhir.org/baseR4'),
    app(AuditService::class),
);

Flier::resource('Patient', $data)
    ->status()->replace('inactive')
    ->useDriver($driver)
    ->update();
// Calls AuditingFHIRDriver::update() -> inner FHIRHttpDriver::update() -> audit->record()
```

You can also bind your custom driver in the Laravel container and pass the class string:

```php
// In a ServiceProvider::register()
$this->app->singleton(AuditingFHIRDriver::class, fn ($app) => new AuditingFHIRDriver(
    $app->make(FHIRHttpDriver::class),
    $app->make(AuditService::class),
));

// In application code
Flier::resource('Patient', $data)
    ->status()->replace('inactive')
    ->useDriver(AuditingFHIRDriver::class)  // resolved from container
    ->update();
```
