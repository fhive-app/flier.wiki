<p align="center">
  <img src="flier.png" alt="Flier" width="280">
</p>

<p align="center">
  <strong>Work with FHIR the Laravel way.</strong>
</p>

---

Flier is a fluent PHP SDK for building, editing, searching, and sending [FHIR](https://hl7.org/fhir/) resources from Laravel applications.

```php
// Build a resource
$patient = Flier::resource('Patient')
    ->name([['family' => 'Silva', 'given' => ['João']]])
    ->birthDate('1990-03-15')
    ->toArray();

// Search
$url = Flier::search('Patient')
    ->family('Silva')
    ->birthdate('ge1990-01-01')
    ->asUrl('https://hapi.fhir.org/baseR4');

// Edit and PATCH
Flier::resource('Observation', $existing)
    ->status()->replace('final')
    ->useDriver(new FHIRHttpDriver('https://hapi.fhir.org/baseR4'))
    ->update();
```

---

## Documentation

- **[Guide (English)](Guide)** — full documentation in English
- **[Guia (Português)](Guia-em-Portugues)** — documentação completa em português

---

## Installation

```bash
composer require fhive/flier
```

The `FlierServiceProvider` is auto-discovered. Nothing else to configure.

---

## Links

- [GitHub](https://github.com/fhive-app/flier)
- [Packagist](https://packagist.org/packages/fhive/flier)
- [FHIR R4 specification](https://hl7.org/fhir/R4/)
