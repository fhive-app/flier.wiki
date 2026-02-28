[← Back to Home](Home) | [🇧🇷 Português](pt-Search-Builder)

# SearchBuilder

`SearchBuilder` accumulates FHIR search parameters and either builds a URL or delegates to a search driver. Like `ResourceBuilder`, every parameter name is a magic method.

## Building a URL

```php
$url = Flier::search('Patient')
    ->family('Silva')
    ->birthdate('ge1990-01-01')
    ->gender('male')
    ->asUrl('https://hapi.fhir.org/baseR4');

// → "https://hapi.fhir.org/baseR4/Patient?family=Silva&birthdate=ge1990-01-01&gender=male"
```

Without a base URL, `asUrl()` returns just the path:

```php
Flier::search('Observation')->code('8867-4')->asUrl();
// → "Observation?code=8867-4"
```

## Executing a search

With `useDriver()`, `search()` delegates to the driver and returns whatever it gives back:

```php
// Against an external server — returns the decoded Bundle array
$bundle = Flier::search('Patient')
    ->family('Silva')
    ->useDriver(new FHIRHttpDriver('https://hapi.fhir.org/baseR4'))
    ->search();

// Against a local index (fhive/flier-storage) — returns Collection<int, Resource>
$resources = Flier::search('Patient')
    ->family('Silva')
    ->useDriver(app(\FHIR\Flier\Drivers\SearchDriver::class))
    ->search();
```

Without a driver, `search()` returns the same as `asUrl()` — just the query string.

## Modifiers

FHIR search supports modifiers like `:exact`, `:contains`, `:text`, `:not`. Pass them as a second argument:

```php
Flier::search('Patient')
    ->name('Silva', ':exact')       // name:exact=Silva
    ->identifier('12345', ':text')  // identifier:text=12345
    ->gender('male', ':not')        // gender:not=male
```

## All SearchBuilder methods

| Method | Returns | Description |
|---|---|---|
| `->someParam($value, $modifier?)` | `static` | Adds a search parameter |
| `->useDriver($driver)` | `static` | Sets the search driver |
| `->search()` | `mixed` | Executes — URL string without driver, driver result with driver |
| `->asUrl($baseUrl?)` | `string` | Generates the query string with optional base URL |
| `->getParams()` | `list<SearchParam>` | Returns the accumulated parameters |
| `->getResourceType()` | `string` | Returns the resource type |

---

[← FHIRPath Patch](FHIRPath-Patch) | [Next → Drivers](Drivers)
