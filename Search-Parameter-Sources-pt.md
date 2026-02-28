[← Voltar ao início](Home) | [🇺🇸 English](Search-Parameter-Sources)

# Fontes de Parâmetros de Busca

O Flier inclui um sistema de registro de fontes que permite que módulos declarem quais definições de `SearchParameter` eles gerenciam. Isso é usado pelo `fhive/flier-storage` ao indexar recursos — mas a API de fontes em si é open-source e disponível para qualquer um.

## O contrato

```php
namespace FHIR\Flier\Contracts;

interface FHIRSearchParameterSource
{
    /** @return list<FHIRSearchParameter> */
    public function forType(string $resourceType): array;
}
```

`FHIRSearchParameter` é um objeto de valor com `code`, `type` e `expression` (uma expressão FHIRPath).

## Registrando uma fonte

Chame `Flier::registerSearchParameterSource()` no método `boot()` de qualquer módulo. É seguro chamar múltiplas vezes de múltiplos módulos.

```php
use FHIR\Flier\Flier;
use FHIR\Flier\Sources\InMemorySearchParameterSource;

public function boot(): void
{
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

A fonte mais simples — mantém parâmetros definidos diretamente em código. Ótima para testes e para tipos de recursos embutidos:

```php
use FHIR\Flier\Sources\InMemorySearchParameterSource;

// Tipo único (mais comum)
$source = InMemorySearchParameterSource::only('Patient', [
    new SearchParam(code: 'family', type: 'string', expression: 'Patient.name.family'),
    new SearchParam(code: 'gender', type: 'token',  expression: 'Patient.gender'),
]);

// Múltiplos tipos de uma vez
$source = new InMemorySearchParameterSource([
    'Patient'     => [...],
    'Observation' => [...],
]);
```

## CompositeSearchParameterSource

O `CompositeSearchParameterSource` agrega múltiplas fontes. O Flier o registra como singleton e faz o bind de `FHIRSearchParameterSource` para ele. Toda chamada a `Flier::registerSearchParameterSource()` adiciona ao composite.

Quando duas fontes definem o mesmo `code` para o mesmo tipo de recurso, **a primeira registrada vence**. Registre fontes de maior prioridade antes no boot.

```php
// Em AppServiceProvider::boot() — roda antes dos providers de módulos
Flier::registerSearchParameterSource($overridesHardCoded); // vence nos conflitos

// Em um ServiceProvider de módulo::boot()
Flier::registerSearchParameterSource($fonteModulo); // menor prioridade
```

## Escrevendo sua própria fonte

Se seus parâmetros de busca estão em um banco de dados, arquivo ou serviço remoto, implemente `FHIRSearchParameterSource`:

```php
use FHIR\Flier\Contracts\FHIRSearchParameter;
use FHIR\Flier\Contracts\FHIRSearchParameterSource;

class FonteDeParametrosBancoDeDados implements FHIRSearchParameterSource
{
    /** @return list<FHIRSearchParameter> */
    public function forType(string $resourceType): array
    {
        return SearchParameterModel::query()
            ->where('resource_type', $resourceType)
            ->get()
            ->map(fn ($row) => new SearchParam(
                code: $row->code,
                type: $row->type,
                expression: $row->expression,
            ))
            ->all();
    }
}
```

Depois registre:

```php
Flier::registerSearchParameterSource(app(FonteDeParametrosBancoDeDados::class));
```

> **Nota FrankenPHP / Octane:** Fontes são registradas durante o `boot()`, antes que qualquer requisição seja servida. O singleton composite é efetivamente imutável em runtime. Isso é intencional e seguro — `add()` nunca deve ser chamado durante uma requisição.

---

[← Macros](Macros-pt)
