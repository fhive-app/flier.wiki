[← Voltar ao início](Home) | [🇺🇸 English](Drivers)

# Drivers

Drivers são o mecanismo pelo qual o Flier se comunica com o mundo externo. Um `ResourceDriver` lida com create, update, put e delete. Um `SearchDriver` lida com busca. O `FHIRHttpDriver` implementa os dois.

## ArrayResourceDriver

O driver padrão. Aplica operações em memória e retorna o array resultante. Sem rede, sem banco de dados, sem dependências.

```php
use FHIR\Flier\Drivers\ArrayResourceDriver;

$driver = new ArrayResourceDriver;

// Nível baixo: aplica operações diretamente
$result = $driver->apply($data, $operations);
```

Normalmente você não precisa instanciar isso — é o que `toArray()` usa internamente.

## FHIRHttpDriver

Envia operações a um servidor FHIR externo usando a facade `Http` do Laravel. Trata toda a semântica HTTP FHIR corretamente:

- `create()` → `POST /{resourceType}` com o corpo completo do recurso
- `update()` → `PATCH /{resourceType}/{id}` com um recurso Parameters de FHIRPath Patch
- `put()` → `PUT /{resourceType}/{id}` com o corpo completo do recurso
- `delete()` → `DELETE /{resourceType}/{id}`
- `search()` → `GET /{resourceType}?...` com parâmetros de query

Todas as requisições usam `application/fhir+json` tanto para `Accept` quanto para `Content-Type`.

```php
use FHIR\Flier\Drivers\FHIRHttpDriver;

$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');

// Criar
Flier::resource('Patient')
    ->name([['family' => 'Doe']])
    ->gender('female')
    ->useDriver($driver)
    ->create();

// Atualizar com FHIRPath Patch
Flier::resource('Patient', ['id' => 'p1', ...])
    ->status()->replace('inactive')
    ->useDriver($driver)
    ->update();

// PUT — substituição completa
Flier::resource('Patient', $recursoCompleto)
    ->useDriver($driver)
    ->put();

// DELETE
Flier::resource('Patient', ['id' => 'p1'])
    ->useDriver($driver)
    ->delete();

// Search — retorna o array Bundle decodificado
$bundle = Flier::search('Patient')
    ->family('Doe')
    ->useDriver($driver)
    ->search();
```

## Escrevendo seu próprio driver

Implemente `ResourceDriver`, `SearchDriver` ou ambos:

```php
use FHIR\Flier\Builder\Operations\Operation;
use FHIR\Flier\Builder\SearchParam;
use FHIR\Flier\Drivers\ResourceDriver;
use FHIR\Flier\Drivers\SearchDriver;

class DriverComAuditoria implements ResourceDriver, SearchDriver
{
    public function __construct(
        private readonly ResourceDriver $inner,
        private readonly AuditService $audit,
    ) {}

    public function create(string $resourceType, array $data, array $operations): array
    {
        $result = $this->inner->create($resourceType, $data, $operations);
        $this->audit->registrar('create', $resourceType, $result['id'] ?? null);

        return $result;
    }

    public function update(string $resourceType, array $data, array $operations): array
    {
        $result = $this->inner->update($resourceType, $data, $operations);
        $this->audit->registrar('update', $resourceType, $data['id'] ?? null);

        return $result;
    }

    public function put(string $resourceType, array $data, array $operations): array
    {
        return $this->inner->put($resourceType, $data, $operations);
    }

    public function delete(string $resourceType, array $data): array
    {
        $this->audit->registrar('delete', $resourceType, $data['id'] ?? null);

        return $this->inner->delete($resourceType, $data);
    }

    /** @param list<SearchParam> $params */
    public function search(string $resourceType, array $params): mixed
    {
        return $this->inner->search($resourceType, $params);
    }
}
```

Depois use assim:

```php
$driver = new DriverComAuditoria(
    new FHIRHttpDriver('https://hapi.fhir.org/baseR4'),
    app(AuditService::class),
);

Flier::resource('Patient', $data)
    ->status()->replace('inactive')
    ->useDriver($driver)
    ->update();
```

---

[← SearchBuilder](pt-Search-Builder) | [Próximo → Parseando Respostas](pt-Parsing-Responses)
