[← Voltar ao início](Home) | [🇺🇸 English](Installation)

# Instalação e Configuração

O Flier é instalado via Composer. Requer PHP 8.1+ e Laravel 10+.

```bash
composer require fhive/flier
```

O sistema de auto-discovery do Laravel detecta o `FlierServiceProvider` automaticamente. Não há arquivo de configuração para publicar e nenhuma necessidade de registrar o service provider manualmente — tudo funciona imediatamente.

O service provider registra dois itens no boot:

- O facade `Flier` e o singleton subjacente.
- O singleton `CompositeSearchParameterSource` (veja [Fontes de Parâmetros de Busca](pt-Search-Parameter-Sources)).

Após a instalação, todos os pontos de entrada estão disponíveis imediatamente pelo facade `Flier`:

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

Nenhuma configuração adicional é necessária para começar a construir e editar recursos FHIR em memória. Para comunicação com um servidor FHIR externo, veja [Drivers](pt-Drivers).
