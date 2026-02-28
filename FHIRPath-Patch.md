[← Back to Home](Home) | [🇧🇷 Português](pt-FHIRPath-Patch)

# FHIRPath Patch

When you call `update()` with an HTTP driver, Flier generates a [FHIRPath Patch](https://hl7.org/fhir/http.html#patch) document from the operation log and sends it as a `PATCH` request. You can also generate the document yourself:

```php
$patch = Flier::resource('Patient', $existing)
    ->status()->replace('inactive')
    ->birthDate()->delete()
    ->name([['family' => 'Novo']])
    ->asFHIRPatch();
```

The result is a `Parameters` FHIR resource:

```php
[
    'resourceType' => 'Parameters',
    'parameter' => [
        [
            'name' => 'operation',
            'part' => [
                ['name' => 'type',  'valueCode'   => 'replace'],
                ['name' => 'path',  'valueString' => 'Patient.status'],
                ['name' => 'value', 'valueString' => 'inactive'],
            ],
        ],
        [
            'name' => 'operation',
            'part' => [
                ['name' => 'type', 'valueCode'   => 'delete'],
                ['name' => 'path', 'valueString' => 'Patient.birthDate'],
            ],
        ],
        [
            'name' => 'operation',
            'part' => [
                ['name' => 'type',  'valueCode'   => 'add'],
                ['name' => 'path',  'valueString' => 'Patient'],
                ['name' => 'name',  'valueString' => 'name'],
                ['name' => 'value', 'valueArray'  => [['family' => 'Novo']]],
            ],
        ],
    ],
]
```

This is exactly what `FHIRHttpDriver::update()` sends over the wire.

---

[← Operations](Operations) | [Next → SearchBuilder](Search-Builder)
