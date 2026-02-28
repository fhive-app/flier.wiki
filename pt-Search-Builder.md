[← Voltar ao início](Home) | [🇺🇸 English](Search-Builder)

# SearchBuilder

O `SearchBuilder` acumula parâmetros de busca FHIR e constrói uma URL ou delega a um driver de busca. Assim como o `ResourceBuilder`, todo nome de parâmetro é um método mágico.

## Construindo uma URL

```php
$url = Flier::search('Patient')
    ->family('Silva')
    ->birthdate('ge1990-01-01')
    ->gender('male')
    ->asUrl('https://hapi.fhir.org/baseR4');

// → "https://hapi.fhir.org/baseR4/Patient?family=Silva&birthdate=ge1990-01-01&gender=male"
```

Sem uma URL base, `asUrl()` retorna apenas o caminho:

```php
Flier::search('Observation')->code('8867-4')->asUrl();
// → "Observation?code=8867-4"
```

## Executando uma busca

Com `useDriver()`, `search()` delega ao driver e retorna o que ele responder:

```php
// Contra um servidor externo — retorna o array Bundle decodificado
$bundle = Flier::search('Patient')
    ->family('Silva')
    ->useDriver(new FHIRHttpDriver('https://hapi.fhir.org/baseR4'))
    ->search();

// Contra um índice local (fhive/flier-storage) — retorna Collection<int, Resource>
$resources = Flier::search('Patient')
    ->family('Silva')
    ->useDriver(app(\FHIR\Flier\Drivers\SearchDriver::class))
    ->search();
```

Sem driver, `search()` retorna o mesmo que `asUrl()` — apenas a query string.

## Modificadores

O FHIR Search suporta modificadores como `:exact`, `:contains`, `:text`, `:not`. Passe-os como segundo argumento:

```php
Flier::search('Patient')
    ->name('Silva', ':exact')       // name:exact=Silva
    ->identifier('12345', ':text')  // identifier:text=12345
    ->gender('male', ':not')        // gender:not=male
```

## Todos os métodos do SearchBuilder

| Método | Retorna | Descrição |
|---|---|---|
| `->algumaParam($valor, $modificador?)` | `static` | Adiciona um parâmetro de busca |
| `->useDriver($driver)` | `static` | Define o driver de busca |
| `->search()` | `mixed` | Executa — string URL sem driver, resultado do driver com driver |
| `->asUrl($baseUrl?)` | `string` | Gera a query string com URL base opcional |
| `->getParams()` | `list<SearchParam>` | Retorna os parâmetros acumulados |
| `->getResourceType()` | `string` | Retorna o tipo do recurso |

---

[← FHIRPath Patch](pt-FHIRPath-Patch) | [Próximo → Drivers](pt-Drivers)
