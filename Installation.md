[← Back to Home](Home) | [🇧🇷 Português](pt-Installation)

# Installation & Setup

Flier is installed via Composer. It requires PHP 8.1+ and Laravel 10+.

```bash
composer require fhive/flier
```

Laravel's package auto-discovery picks up `FlierServiceProvider` automatically. There is no config file to publish and no manual service provider registration required — it just works.

The service provider registers two things at boot time:

- The `Flier` facade and its underlying singleton.
- The `CompositeSearchParameterSource` singleton (see [Search Parameter Sources](Search-Parameter-Sources)).

After installation, all entry points are available immediately through the `Flier` facade:

```php
use FHIR\Flier\Flier;

// Build a resource
$patient = Flier::resource('Patient')->name([['family' => 'Doe']])->toArray();

// Build a search URL
$url = Flier::search('Patient')->family('Doe')->asUrl('https://hapi.fhir.org/baseR4');

// Wrap a server response
$builder = Flier::from($serverResponse);

// Wrap a Bundle response
$builders = Flier::fromBundle($bundleResponse);
```

No further configuration is needed to start building and editing FHIR resources in memory. To communicate with an external FHIR server, see [Drivers](Drivers).
