[🇧🇷 Português](pt-Search-Builder)

# SearchBuilder

`SearchBuilder` accumulates FHIR search parameters and either builds a search URL or delegates to a search driver. Like `ResourceBuilder`, every parameter name becomes a method via PHP's `__call` magic — you can call any search parameter name as a method, and Flier will record it. There is no predefined list of parameters.

`Flier::search($resourceType)` creates a new `SearchBuilder` for the given resource type.

## Building a URL

`asUrl($baseUrl = '')` assembles all accumulated parameters into a query string and optionally prepends a base URL.

```php
use FHIR\Flier\Flier;

// Flier::search($resourceType)
// $resourceType — the FHIR resource type to search (e.g. 'Patient', 'Observation')
$url = Flier::search('Patient')
    ->family('Silva')               // adds ?family=Silva
    ->birthdate('ge1990-01-01')     // adds &birthdate=ge1990-01-01
    ->gender('male')                // adds &gender=male
    ->asUrl('https://hapi.fhir.org/baseR4');
// => 'https://hapi.fhir.org/baseR4/Patient?family=Silva&birthdate=ge1990-01-01&gender=male'
```

Without a base URL, `asUrl()` returns only the relative path:

```php
Flier::search('Observation')
    ->code('8867-4')    // LOINC code for heart rate
    ->asUrl();
// => 'Observation?code=8867-4'
```

## Executing a search

With `useDriver()` set, calling `search()` delegates to the driver and returns whatever the driver returns. Without a driver, `search()` is equivalent to `asUrl()`.

```php
use FHIR\Flier\Drivers\FHIRHttpDriver;

// Against an external FHIR server — driver returns the decoded Bundle array
$bundle = Flier::search('Patient')
    ->family('Silva')
    ->birthdate('ge1990-01-01')
    ->useDriver(new FHIRHttpDriver('https://hapi.fhir.org/baseR4'))
    ->search();
// Sends: GET /Patient?family=Silva&birthdate=ge1990-01-01
// Returns: decoded Bundle array (resourceType: 'Bundle', entry: [...])

// Against a local search index (custom SearchDriver) — driver returns whatever your driver returns
$resources = Flier::search('Patient')
    ->family('Silva')
    ->useDriver(app(MyLocalSearchDriver::class))
    ->search();
// Returns: whatever your SearchDriver implementation returns (e.g. a Collection of results)
```

Without a driver:

```php
$result = Flier::search('Patient')->family('Silva')->search();
// => 'Patient?family=Silva'  (same as asUrl())
```

## Modifiers

FHIR search parameters support modifiers that refine how the server interprets the value. Pass the modifier as the second argument to any parameter method.

```php
Flier::search('Patient')
    ->name('Silva', ':exact')       // name:exact=Silva   — exact string match
    ->identifier('12345', ':text')  // identifier:text=12345 — text search
    ->gender('male', ':not')        // gender:not=male    — negate the match
    ->asUrl();
// => 'Patient?name:exact=Silva&identifier:text=12345&gender:not=male'
```

Common FHIR modifiers: `:exact`, `:contains`, `:text`, `:not`, `:above`, `:below`, `:in`, `:not-in`, `:of-type`.

## All SearchBuilder methods

| Method | Returns | Description |
|---|---|---|
| `->someParam($value, $modifier?)` | `static` | Adds a search parameter, with an optional modifier like `:exact` |
| `->useDriver($driver)` | `static` | Sets the search driver; accepts an instance or a class string |
| `->search()` | `mixed` | Executes the search — URL string without a driver, driver result with a driver |
| `->asUrl($baseUrl?)` | `string` | Assembles the query string with an optional base URL prepended |
| `->getParams()` | `list<SearchParam>` | Returns the accumulated search parameters without executing anything |
| `->getResourceType()` | `string` | Returns the resource type, e.g. `"Patient"` |
