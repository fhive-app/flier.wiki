[🇺🇸 English](Search-Builder)

# SearchBuilder

O `SearchBuilder` acumula parâmetros de busca FHIR e constrói uma URL de busca ou delega a um driver de busca. Assim como o `ResourceBuilder`, todo nome de parâmetro vira um método via o magic `__call` do PHP — você pode chamar qualquer nome de parâmetro de busca como método, e o Flier o registrará. Não há lista predefinida de parâmetros.

`Flier::search($resourceType)` cria um novo `SearchBuilder` para o tipo de recurso informado.

## Construindo uma URL

`asUrl($baseUrl = '')` monta todos os parâmetros acumulados em uma query string e, opcionalmente, prepende uma URL base.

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

Sem uma URL base, `asUrl()` retorna apenas o caminho relativo:

```php
Flier::search('Observation')
    ->code('8867-4')    // LOINC code for heart rate
    ->asUrl();
// => 'Observation?code=8867-4'
```

## Executando uma busca

Com `useDriver()` definido, chamar `search()` delega ao driver e retorna o que ele retornar. Sem driver, `search()` é equivalente a `asUrl()`.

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

// Contra um índice de busca local (SearchDriver customizado) — o driver retorna o que sua implementação retornar
$resources = Flier::search('Patient')
    ->family('Silva')
    ->useDriver(app(MeuDriverDeBuscaLocal::class))
    ->search();
// Returns: o que seu SearchDriver retornar (ex.: uma Collection de resultados)
```

Sem driver:

```php
$result = Flier::search('Patient')->family('Silva')->search();
// => 'Patient?family=Silva'  (same as asUrl())
```

## Modificadores

Parâmetros de busca FHIR suportam modificadores que refinam como o servidor interpreta o valor. Passe o modificador como segundo argumento em qualquer método de parâmetro.

```php
Flier::search('Patient')
    ->name('Silva', ':exact')       // name:exact=Silva   — correspondência exata de string
    ->identifier('12345', ':text')  // identifier:text=12345 — busca em texto
    ->gender('male', ':not')        // gender:not=male    — nega a correspondência
    ->asUrl();
// => 'Patient?name:exact=Silva&identifier:text=12345&gender:not=male'
```

Modificadores FHIR comuns: `:exact`, `:contains`, `:text`, `:not`, `:above`, `:below`, `:in`, `:not-in`, `:of-type`.

## Todos os métodos do SearchBuilder

| Método | Retorna | Descrição |
|---|---|---|
| `->algumaParam($valor, $modificador?)` | `static` | Adiciona um parâmetro de busca, com modificador opcional como `:exact` |
| `->useDriver($driver)` | `static` | Define o driver de busca; aceita instância ou string de classe |
| `->search()` | `mixed` | Executa a busca — string URL sem driver, resultado do driver com driver |
| `->asUrl($baseUrl?)` | `string` | Monta a query string com URL base opcional preposta |
| `->getParams()` | `list<SearchParam>` | Retorna os parâmetros acumulados sem executar nada |
| `->getResourceType()` | `string` | Retorna o tipo do recurso, ex.: `"Patient"` |
