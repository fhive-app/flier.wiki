[← Voltar ao início](Home) | [🇺🇸 English](Search-Parameter-Sources)

# Fontes de Parâmetros de Busca

O Flier inclui um sistema de registro de fontes que permite que módulos declarem quais definições de `SearchParameter` eles gerenciam. Uma definição de `SearchParameter` descreve como um parâmetro de busca específico mapeia para dados em um recurso FHIR — ela tem um `code` (nome do parâmetro), um `type` (string, token, date, etc.) e uma `expression` (expressão FHIRPath apontando para os dados).

Esse registro é usado pelo `fhive/flier-storage` ao indexar recursos para busca. A API de fontes em si faz parte da camada open-source do Flier e está disponível para qualquer código que precise dela.

## O contrato

Qualquer classe que atue como fonte deve implementar `FHIRSearchParameterSource`:

```php
namespace FHIR\Flier\Contracts;

interface FHIRSearchParameterSource
{
    /**
     * Returns the search parameter definitions for the given FHIR resource type.
     *
     * @return list<FHIRSearchParameter>
     */
    public function forType(string $resourceType): array;
}
```

`FHIRSearchParameter` é um objeto de valor com três campos:

- `code` — nome do parâmetro de busca usado em queries (ex.: `'family'`)
- `type` — tipo de busca FHIR: `'string'`, `'token'`, `'date'`, `'number'`, `'reference'`, `'quantity'`, `'uri'`, `'composite'`, `'special'`
- `expression` — expressão FHIRPath que localiza os dados (ex.: `'Patient.name.family'`)

## Registrando uma fonte

Chame `Flier::registerSearchParameterSource($source)` no método `boot()` de qualquer `ServiceProvider` de módulo. É seguro chamar de múltiplos módulos — cada chamada adiciona ao mesmo singleton `CompositeSearchParameterSource`.

```php
use FHIR\Flier\Flier;
use FHIR\Flier\Sources\InMemorySearchParameterSource;
use FHIR\Flier\ValueObjects\SearchParam;

public function boot(): void
{
    // Register search parameters for a custom resource type 'LeitoHospitalar'
    Flier::registerSearchParameterSource(
        InMemorySearchParameterSource::only('LeitoHospitalar', [
            new SearchParam(code: 'ala',   type: 'token',  expression: 'LeitoHospitalar.ala'),
            new SearchParam(code: 'andar', type: 'string', expression: 'LeitoHospitalar.andar'),
            new SearchParam(code: 'data',  type: 'date',   expression: 'LeitoHospitalar.data'),
        ])
    );
}
```

## InMemorySearchParameterSource

`InMemorySearchParameterSource` é a fonte mais simples — mantém parâmetros definidos diretamente em código PHP. É ideal para testes e para módulos com um conjunto fixo de parâmetros conhecido em tempo de compilação.

```php
use FHIR\Flier\Sources\InMemorySearchParameterSource;
use FHIR\Flier\ValueObjects\SearchParam;

// Single resource type — use the static factory method
$source = InMemorySearchParameterSource::only('Patient', [
    new SearchParam(code: 'family',    type: 'string', expression: 'Patient.name.family'),
    new SearchParam(code: 'given',     type: 'string', expression: 'Patient.name.given'),
    new SearchParam(code: 'gender',    type: 'token',  expression: 'Patient.gender'),
    new SearchParam(code: 'birthdate', type: 'date',   expression: 'Patient.birthDate'),
]);

// Multiple resource types at once — pass an array keyed by resource type
$source = new InMemorySearchParameterSource([
    'Patient' => [
        new SearchParam(code: 'family', type: 'string', expression: 'Patient.name.family'),
        new SearchParam(code: 'gender', type: 'token',  expression: 'Patient.gender'),
    ],
    'Observation' => [
        new SearchParam(code: 'code',   type: 'token', expression: 'Observation.code'),
        new SearchParam(code: 'status', type: 'token', expression: 'Observation.status'),
    ],
]);

// forType() returns only the parameters for the requested resource type
$patientParams = $source->forType('Patient');
// => [SearchParam(family, string, ...), SearchParam(gender, token, ...)]

$missingParams = $source->forType('Encounter');
// => []  (empty list if the type is not registered)
```

## CompositeSearchParameterSource

O `CompositeSearchParameterSource` agrega múltiplas fontes em uma só. O Flier o registra como singleton no container do Laravel e faz o bind de `FHIRSearchParameterSource` para ele. Toda chamada a `Flier::registerSearchParameterSource()` adiciona uma nova fonte a esse composite.

Quando duas fontes definem o mesmo `code` para o mesmo tipo de recurso, **a primeira registrada vence**. Registre fontes de maior prioridade antes no boot:

```php
// In AppServiceProvider::boot() — runs before module providers
// This source will win on any code conflict
Flier::registerSearchParameterSource($overridesHardCoded);

// In a module ServiceProvider::boot() — runs later
// Lower priority — loses on conflict with earlier registrations
Flier::registerSearchParameterSource($fonteModulo);
```

`forType()` no composite chama `forType()` em cada fonte interna na ordem de registro e mescla os resultados, deduplicando por `code`.

## Escrevendo sua própria fonte

Se seus parâmetros de busca estão em um banco de dados, arquivo ou API remota, implemente `FHIRSearchParameterSource` diretamente:

```php
use FHIR\Flier\Contracts\FHIRSearchParameter;
use FHIR\Flier\Contracts\FHIRSearchParameterSource;
use FHIR\Flier\ValueObjects\SearchParam;

class FonteDeParametrosBancoDeDados implements FHIRSearchParameterSource
{
    /**
     * Carrega definições de parâmetros de busca do banco de dados para o tipo de recurso informado.
     *
     * @return list<FHIRSearchParameter>
     */
    public function forType(string $resourceType): array
    {
        return SearchParameterModel::query()
            ->where('resource_type', $resourceType)
            ->get()
            ->map(fn ($row) => new SearchParam(
                code:       $row->code,
                type:       $row->type,
                expression: $row->expression,
            ))
            ->all();
        // => list<SearchParam> loaded from the database
    }
}
```

Registre uma vez no boot:

```php
// In a ServiceProvider::boot()
Flier::registerSearchParameterSource(app(FonteDeParametrosBancoDeDados::class));
```

> **Nota FrankenPHP / Octane:** Fontes são registradas durante o `boot()`, antes que qualquer requisição seja servida. O singleton `CompositeSearchParameterSource` é efetivamente imutável em runtime — `add()` nunca deve ser chamado durante uma requisição. Todo registro de fonte deve acontecer no boot.
