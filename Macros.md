[← Back to Home](Home) | [🇧🇷 Português](pt-Macros)

# Macros

Both `ResourceBuilder` and `SearchBuilder` use `Illuminate\Support\Traits\Macroable`. This means any code can register new methods on them at boot time — without subclassing, without modifying the package.

This is how Flier stays small while supporting domain-specific operations (terminology lookups, SQL on FHIR execution, etc.) through separate modules.

## Registering a macro

```php
use FHIR\Flier\Builder\ResourceBuilder;
use FHIR\Flier\Builder\SearchBuilder;

// In a ServiceProvider::boot()
ResourceBuilder::macro('summarize', function (): string {
    /** @var ResourceBuilder $this */
    return "{$this->getResourceType()} with {$this->name()->value()[0]['family']} " .
           "({$this->birthDate()->value()})";
});

// Usage
echo Flier::resource('Patient', $patient)->summarize();
// → "Patient with Silva (1990-03-15)"
```

The `/** @var ResourceBuilder $this */` docblock tells your IDE what `$this` is inside the closure.

## Guarding registration

If your module is optional (might not always be installed alongside Flier), guard the registration:

```php
private function registerFlierMacros(): void
{
    if (! class_exists(ResourceBuilder::class)) {
        return;
    }

    ResourceBuilder::macro('myMethod', function (): mixed {
        // ...
    });
}
```

## Macro priority

Macros take priority over FHIR property magic. If you register a macro named `status`, calling `->status()` will always invoke the macro — not the `__call` handler. Keep this in mind when naming macros.

## Built-in macros from Fhive modules

| Module | Macro | Available on | Description |
|---|---|---|---|
| `fhive/terminology` | `lookup()` | `ResourceBuilder` | Start a `$lookup` operation on a CodeSystem |
| `fhive/terminology` | `expand()` | `ResourceBuilder` | Expand a ValueSet |
| `fhive/terminology` | `validateCode($code)` | `ResourceBuilder` | Validate a code |
| `fhive/sql-on-fhir` | `run($resources)` | `ResourceBuilder` | Run a ViewDefinition in-memory |

---

[← Parsing Responses](Parsing-Responses) | [Next → Search Parameter Sources](Search-Parameter-Sources)
