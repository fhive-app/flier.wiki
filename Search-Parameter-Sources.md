[← Back to Home](Home) | [🇧🇷 Português](Search-Parameter-Sources-pt)

# Search Parameter Sources

Flier includes a source registration system that lets modules declare which `SearchParameter` definitions they own. This is used by `fhive/flier-storage` when indexing resources — but the source API itself is open-source and available to anyone.

## The contract

```php
namespace FHIR\Flier\Contracts;

interface FHIRSearchParameterSource
{
    /** @return list<FHIRSearchParameter> */
    public function forType(string $resourceType): array;
}
```

`FHIRSearchParameter` is a value object with `code`, `type`, and `expression` (a FHIRPath expression).

## Registering a source

Call `Flier::registerSearchParameterSource()` from any module's `boot()` method. This is safe to call multiple times from multiple modules.

```php
use FHIR\Flier\Flier;
use FHIR\Flier\Sources\InMemorySearchParameterSource;

public function boot(): void
{
    Flier::registerSearchParameterSource(
        InMemorySearchParameterSource::only('HospitalBed', [
            new SearchParam(code: 'ward',  type: 'token',   expression: 'HospitalBed.ward'),
            new SearchParam(code: 'floor', type: 'string',  expression: 'HospitalBed.floor'),
            new SearchParam(code: 'date',  type: 'date',    expression: 'HospitalBed.date'),
        ])
    );
}
```

## InMemorySearchParameterSource

The simplest source — holds parameters defined directly in code. Great for tests and for built-in resource types:

```php
use FHIR\Flier\Sources\InMemorySearchParameterSource;

// Single type (most common)
$source = InMemorySearchParameterSource::only('Patient', [
    new SearchParam(code: 'family', type: 'string', expression: 'Patient.name.family'),
    new SearchParam(code: 'gender', type: 'token',  expression: 'Patient.gender'),
]);

// Multiple types at once
$source = new InMemorySearchParameterSource([
    'Patient'     => [...],
    'Observation' => [...],
]);
```

## CompositeSearchParameterSource

`CompositeSearchParameterSource` aggregates multiple sources. Flier registers it as a singleton and binds `FHIRSearchParameterSource` to it. Every call to `Flier::registerSearchParameterSource()` adds to this composite.

When two sources define the same `code` for the same resource type, **the first registered wins**. Register higher-priority sources earlier in the boot sequence.

```php
// In AppServiceProvider::boot() — runs before module providers
Flier::registerSearchParameterSource($hardCodedOverrides); // wins on conflict

// In a module ServiceProvider::boot()
Flier::registerSearchParameterSource($moduleSource); // lower priority
```

## Writing your own source

If your search parameters live in a database, a file, or a remote service, implement `FHIRSearchParameterSource`:

```php
use FHIR\Flier\Contracts\FHIRSearchParameter;
use FHIR\Flier\Contracts\FHIRSearchParameterSource;

class DatabaseSearchParameterSource implements FHIRSearchParameterSource
{
    /** @return list<FHIRSearchParameter> */
    public function forType(string $resourceType): array
    {
        return SearchParameterModel::query()
            ->where('resource_type', $resourceType)
            ->get()
            ->map(fn ($row) => new SearchParam(
                code: $row->code,
                type: $row->type,
                expression: $row->expression,
            ))
            ->all();
    }
}
```

Then register it:

```php
Flier::registerSearchParameterSource(app(DatabaseSearchParameterSource::class));
```

> **FrankenPHP / Octane note:** Sources are registered during `boot()`, before any requests are served. The composite singleton is effectively immutable at runtime. This is intentional and safe — `add()` should never be called during a request.

---

[← Macros](Macros)
