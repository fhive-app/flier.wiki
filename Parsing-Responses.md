[← Back to Home](Home) | [🇧🇷 Português](pt-Parsing-Responses)

# Parsing FHIR Responses

When you receive a response from a FHIR server, you can wrap it in a builder for further editing:

```php
// Single resource
$response = Http::get('https://hapi.fhir.org/baseR4/Patient/p1')->json();

$builder = Flier::from($response);
echo $builder->getResourceType(); // "Patient"
echo $builder->name()->value();   // the name array
```

`Flier::from()` throws `InvalidArgumentException` if the array doesn't have a `resourceType` key.

## Parsing a Bundle

```php
$bundle = Http::get('https://hapi.fhir.org/baseR4/Patient?family=Silva')->json();

// Returns a Collection<int, ResourceBuilder>
$builders = Flier::fromBundle($bundle);

// Work with specific types
$patients = $builders->filter(fn ($b) => $b->getResourceType() === 'Patient');

// Extract data
$names = $patients->map(fn ($b) => $b->name()->value());

// Edit and batch — each builder is independent
$patches = $patients->map(fn ($b) =>
    $b->status()->replace('active')->asFHIRPatch()
);
```

Entries in the Bundle without a `resource` key are silently skipped.

---

[← Drivers](Drivers) | [Next → Macros](Macros)
