[🇧🇷 Português](pt-Search-Parameter-Sources)

# Search Parameter Sources

Flier includes a source registration system that lets any code declare which search parameters apply to which FHIR resource types. A `SearchParameter` definition has a `code` (the parameter name used in queries), a `type` (string, token, date, etc.), and an `expression` (a FHIRPath expression pointing to the field in the resource).

You might use this to drive autocomplete in a search UI, to validate search queries before sending them to a server, or to power a local search index in your application. The API is part of Flier's open-source layer and is available to any code that needs it.

## The contract

Any class that acts as a source must implement `FHIRSearchParameterSource`:

```php
namespace FHIR\Flier\Contracts;

interface FHIRSearchParameterSource
{
    /**
     * Returns the search parameter definitions for the given FHIR resource type.
     *
     * @return list<FHIRSearchParameter>
     */
    public function forType(string $resourceType): array;
}
```

`FHIRSearchParameter` is a value object with three fields:

- `code` — the search parameter name used in queries (e.g. `'family'`)
- `type` — the FHIR search type: `'string'`, `'token'`, `'date'`, `'number'`, `'reference'`, `'quantity'`, `'uri'`, `'composite'`, `'special'`
- `expression` — the FHIRPath expression that locates the data (e.g. `'Patient.name.family'`)

## Registering a source

Call `Flier::registerSearchParameterSource($source)` from any module's `ServiceProvider::boot()` method. It is safe to call from multiple modules — each call adds to the same `CompositeSearchParameterSource` singleton.

```php
use FHIR\Flier\Flier;
use FHIR\Flier\Sources\InMemorySearchParameterSource;
use FHIR\Flier\ValueObjects\SearchParam;

public function boot(): void
{
    // Register search parameters for a custom resource type 'HospitalBed'
    Flier::registerSearchParameterSource(
        InMemorySearchParameterSource::only('HospitalBed', [
            new SearchParam(code: 'ward',  type: 'token',  expression: 'HospitalBed.ward'),
            new SearchParam(code: 'floor', type: 'string', expression: 'HospitalBed.floor'),
            new SearchParam(code: 'date',  type: 'date',   expression: 'HospitalBed.date'),
        ])
    );
}
```

## InMemorySearchParameterSource

`InMemorySearchParameterSource` is the simplest source — it holds parameters defined directly in PHP code. It is best suited for tests and for modules with a fixed set of parameters known at compile time.

```php
use FHIR\Flier\Sources\InMemorySearchParameterSource;
use FHIR\Flier\ValueObjects\SearchParam;

// Single resource type — use the static factory method
$source = InMemorySearchParameterSource::only('Patient', [
    new SearchParam(code: 'family', type: 'string', expression: 'Patient.name.family'),
    new SearchParam(code: 'given',  type: 'string', expression: 'Patient.name.given'),
    new SearchParam(code: 'gender', type: 'token',  expression: 'Patient.gender'),
    new SearchParam(code: 'birthdate', type: 'date', expression: 'Patient.birthDate'),
]);

// Multiple resource types at once — pass an array keyed by resource type
$source = new InMemorySearchParameterSource([
    'Patient' => [
        new SearchParam(code: 'family', type: 'string', expression: 'Patient.name.family'),
        new SearchParam(code: 'gender', type: 'token',  expression: 'Patient.gender'),
    ],
    'Observation' => [
        new SearchParam(code: 'code',   type: 'token', expression: 'Observation.code'),
        new SearchParam(code: 'status', type: 'token', expression: 'Observation.status'),
    ],
]);

// forType() returns only the parameters for the requested resource type
$patientParams = $source->forType('Patient');
// => [SearchParam(family, string, ...), SearchParam(gender, token, ...)]

$missingParams = $source->forType('Encounter');
// => []  (empty list if the type is not registered)
```

## CompositeSearchParameterSource

`CompositeSearchParameterSource` aggregates multiple sources into one. Flier registers it as a singleton in the Laravel container and binds `FHIRSearchParameterSource` to it. Every call to `Flier::registerSearchParameterSource()` adds a new source to this composite.

When two sources define the same `code` for the same resource type, **the first registered wins**. Register higher-priority sources earlier in the boot sequence:

```php
// In AppServiceProvider::boot() — runs before module providers
// This source will win on any code conflict
Flier::registerSearchParameterSource($hardCodedOverrides);

// In a module ServiceProvider::boot() — runs later
// Lower priority — loses on conflict with earlier registrations
Flier::registerSearchParameterSource($moduleSource);
```

`forType()` on the composite calls `forType()` on each inner source in registration order and merges the results, deduplicating by `code`.

## Writing your own source

A `SearchParameterSource` tells Flier which search parameters apply to which resource types in your application. You can implement one to drive autocomplete in a UI, to validate search queries before sending them to a server, or to power a local search index.

```php
use FHIR\Flier\Contracts\FHIRSearchParameterSource;
use FHIR\Flier\ValueObjects\SearchParam;

class MyAppSearchParameterSource implements FHIRSearchParameterSource
{
    public function forType(string $resourceType): array
    {
        return match ($resourceType) {
            'Patient' => [
                new SearchParam(code: 'family',    type: 'string',    expression: 'Patient.name.family'),
                new SearchParam(code: 'birthdate', type: 'date',      expression: 'Patient.birthDate'),
                new SearchParam(code: 'identifier', type: 'token',   expression: 'Patient.identifier'),
            ],
            'Observation' => [
                new SearchParam(code: 'subject', type: 'reference', expression: 'Observation.subject'),
                new SearchParam(code: 'code',    type: 'token',     expression: 'Observation.code'),
                new SearchParam(code: 'date',    type: 'date',      expression: 'Observation.effective'),
            ],
            default => [],
        };
    }
}
```

If your search parameters live in a database, a file, or a remote API, implement `FHIRSearchParameterSource` directly:

```php
use FHIR\Flier\Contracts\FHIRSearchParameter;
use FHIR\Flier\Contracts\FHIRSearchParameterSource;
use FHIR\Flier\ValueObjects\SearchParam;

class DatabaseSearchParameterSource implements FHIRSearchParameterSource
{
    /**
     * Loads search parameter definitions from the database for the given resource type.
     *
     * @return list<FHIRSearchParameter>
     */
    public function forType(string $resourceType): array
    {
        return SearchParameterModel::query()
            ->where('resource_type', $resourceType)
            ->get()
            ->map(fn ($row) => new SearchParam(
                code:       $row->code,
                type:       $row->type,
                expression: $row->expression,
            ))
            ->all();
        // => list<SearchParam> loaded from the database
    }
}
```

Register it once at boot time:

```php
// In a ServiceProvider::boot()
Flier::registerSearchParameterSource(app(DatabaseSearchParameterSource::class));
```

> **FrankenPHP / Octane note:** Sources are registered during `boot()`, before any requests are served. The `CompositeSearchParameterSource` singleton is effectively immutable at runtime — `add()` must never be called during a request. All source registration must happen at boot time.
