[← Voltar ao início](Home) | [🇺🇸 English](Parsing-Responses)

# Parseando Respostas FHIR

Quando você recebe uma resposta de um servidor FHIR — via `Http::get()`, por webhook, ou de qualquer outra fonte — pode encapsulá-la em um `ResourceBuilder` para inspecionar ou editar seu conteúdo usando a mesma API fluente.

## Encapsulando um único recurso

`Flier::from($array)` recebe um array de recurso FHIR decodificado e retorna um `ResourceBuilder` inicializado com esses dados.

```php
use FHIR\Flier\Flier;
use Illuminate\Support\Facades\Http;

// Fetch a Patient from a FHIR server
$response = Http::get('https://hapi.fhir.org/baseR4/Patient/p1')->json();
// => ['resourceType' => 'Patient', 'id' => 'p1', 'name' => [...], ...]

// Wrap it — the builder starts with all the server data
$builder = Flier::from($response);

echo $builder->getResourceType();  // => 'Patient'
echo $builder->id()->value();      // => 'p1'
$name = $builder->name()->value(); // => [['family' => 'Doe', 'given' => ['Jane']]]
```

`Flier::from()` lança `InvalidArgumentException` se o array não tiver a chave `resourceType`.

Uma vez com um `ResourceBuilder`, você pode ler propriedades, gravar novas operações e gerar um documento de patch ou chamar um método terminal:

```php
$updated = Flier::from($response)
    ->status()->replace('final')      // record a replace operation
    ->note([['text' => 'Reviewed']]) // record an add operation
    ->useDriver(new FHIRHttpDriver('https://hapi.fhir.org/baseR4'))
    ->update();
// Sends: PATCH /Patient/p1 with FHIRPath Patch document
// Returns: updated Patient array from server
```

## Encapsulando um Bundle

`Flier::fromBundle($bundle)` analisa um Bundle FHIR e retorna uma `Collection<int, ResourceBuilder>` — um builder por entry que tenha a chave `resource`. Entries sem a chave `resource` (ex.: entries `OperationOutcome`) são ignoradas silenciosamente.

```php
// Search results come back as a Bundle
$bundle = Http::get('https://hapi.fhir.org/baseR4/Patient?family=Silva')->json();
// => ['resourceType' => 'Bundle', 'entry' => [['resource' => {...}], ...]]

// Parse all entries into builders
$builders = Flier::fromBundle($bundle);
// => Collection<int, ResourceBuilder>

// Filter to a specific resource type
$patients = $builders->filter(fn ($b) => $b->getResourceType() === 'Patient');
// => Collection<int, ResourceBuilder> — apenas builders de Patient

// Extract data from each builder
$names = $patients->map(fn ($b) => $b->name()->value());
// => Collection de arrays de nome

$ids = $patients->map(fn ($b) => $b->id()->value());
// => Collection de strings de id
```

## Editando e fazendo patch em lote a partir de um Bundle

Cada builder retornado por `fromBundle()` é independente — editar um não afeta os outros. Você pode gerar um documento de patch para cada um e enviá-los em massa.

```php
$bundle = Http::get('https://hapi.fhir.org/baseR4/Patient?status=preliminary')->json();

$patches = Flier::fromBundle($bundle)
    ->filter(fn ($b) => $b->getResourceType() === 'Patient')
    ->map(fn ($b) =>
        $b->status()->replace('final')  // mark each patient as final
          ->asFHIRPatch()               // generate the Parameters patch document
    );
// $patches é uma Collection de arrays Parameters, um por Patient

// Send each patch individually
$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');

Flier::fromBundle($bundle)
    ->filter(fn ($b) => $b->getResourceType() === 'Patient')
    ->each(fn ($b) =>
        $b->status()->replace('final')
          ->useDriver($driver)
          ->update()  // sends PATCH /Patient/{id} for each
    );
```
