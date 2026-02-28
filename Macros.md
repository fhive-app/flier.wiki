[🇧🇷 Português](pt-Macros)

# Macros

Both `ResourceBuilder` and `SearchBuilder` use `Illuminate\Support\Traits\Macroable`. This is a Laravel trait that lets you add new methods to a class at runtime, without subclassing it or modifying the package source. You register a named closure, and from that point on you can call it as if it were a regular method on the class.

This is how Flier stays small while supporting domain-specific operations (terminology lookups, SQL on FHIR execution, etc.) through separate modules that register macros in their own `ServiceProvider::boot()`.

## Registering a macro

Call the static `::macro($name, $closure)` method on `ResourceBuilder` or `SearchBuilder` from a `ServiceProvider::boot()` method.

Inside the closure, `$this` refers to the builder instance — the actual `ResourceBuilder` (or `SearchBuilder`) object that the macro was called on. PHP binds `$this` automatically when a Macroable closure is invoked. You can call any public method of the builder from inside the macro. Add a `/** @var ResourceBuilder $this */` docblock to get IDE type inference.

```php
use FHIR\Flier\Builder\ResourceBuilder;

// In a ServiceProvider::boot()
ResourceBuilder::macro('summarize', function (): string {
    // When a macro closure is called on a ResourceBuilder instance,
    // PHP automatically binds $this to that ResourceBuilder.
    // You can call any public method of ResourceBuilder from here.
    /** @var ResourceBuilder $this */
    $family    = $this->name()->value()[0]['family'] ?? 'Unknown';
    $birthDate = $this->birthDate()->value() ?? 'Unknown';

    return "{$this->getResourceType()} — {$family} ({$birthDate})";
});

// Usage anywhere in application code
$patient = ['resourceType' => 'Patient', 'name' => [['family' => 'Silva']], 'birthDate' => '1990-03-15'];

echo Flier::resource('Patient', $patient)->summarize();
// => 'Patient — Silva (1990-03-15)'
```

Macros can chain with existing builder methods. If your macro returns `$this`, the caller can keep chaining:

```php
ResourceBuilder::macro('markActive', function (): static {
    /** @var ResourceBuilder $this */
    return $this->status()->replace('active');
    // returns the ResourceBuilder, so chaining works
});

$result = Flier::resource('Patient', $patient)
    ->markActive()             // macro — sets status = 'active'
    ->birthDate('1990-03-15') // regular __call setter
    ->toArray();
```

## Guarding registration

If your module is optional — it might not always be installed alongside Flier — guard the registration so it only runs when `ResourceBuilder` (or `SearchBuilder`) is available:

```php
private function registerFlierMacros(): void
{
    // Skip silently if Flier is not installed
    if (! class_exists(ResourceBuilder::class)) {
        return;
    }

    ResourceBuilder::macro('myMethod', function (): mixed {
        /** @var ResourceBuilder $this */
        // your macro logic
    });
}
```

Call this guard method from your `ServiceProvider::boot()`.

## Macro priority

Macros take priority over the FHIR property `__call` magic. If you register a macro named `status`, calling `->status()` will always invoke the macro — not the `__call` handler that returns a `PropertyProxy`.

Keep this in mind when naming macros. Avoid names that match common FHIR property names unless overriding the default behavior is intentional.

## Built-in macros from Fhive modules

These macros are registered automatically when the corresponding Fhive module is installed alongside Flier:

| Module | Macro | Available on | Description |
|---|---|---|---|
| `fhive/terminology` | `lookup()` | `ResourceBuilder` | Starts a `$lookup` operation on a CodeSystem — see terminology docs |
| `fhive/terminology` | `expand()` | `ResourceBuilder` | Expands a ValueSet — returns the expansion |
| `fhive/terminology` | `validateCode($code)` | `ResourceBuilder` | Validates a code against a CodeSystem or ValueSet |
| `fhive/sql-on-fhir` | `run($resources)` | `ResourceBuilder` | Runs a ViewDefinition in-memory against the provided resources |

Each module's `ServiceProvider::boot()` registers its macros using the guard pattern shown above, so they are safe to install independently.
