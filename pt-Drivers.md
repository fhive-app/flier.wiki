[← Voltar ao início](Home) | [🇺🇸 English](Drivers)

# Drivers

Drivers são o mecanismo pelo qual o Flier se comunica com o mundo externo. Sem um driver, todas as operações ficam em memória — chamar `toArray()` aplica-as localmente e retorna o resultado. Com um driver, os métodos terminais (`create()`, `update()`, `put()`, `delete()`, `search()`) delegam ao driver.

Há duas interfaces de driver:

- `ResourceDriver` — lida com `create`, `update`, `put` e `delete`.
- `SearchDriver` — lida com `search`.

Uma única classe pode implementar as duas. O `FHIRHttpDriver` faz exatamente isso.

## ArrayResourceDriver

O `ArrayResourceDriver` é o driver em memória padrão. Aplica a lista de operações ao array de dados e retorna o resultado. Sem rede, sem banco de dados, sem dependências externas.

Você raramente precisa instanciá-lo diretamente — `toArray()` o usa internamente. Ele é exposto como API pública para ferramentas que precisam aplicar operações em um contexto controlado.

```php
use FHIR\Flier\Drivers\ArrayResourceDriver;

$driver = new ArrayResourceDriver;

// apply($data, $operations) — applies the operation list to the data array and returns the result
$result = $driver->apply(
    ['resourceType' => 'Patient', 'status' => 'preliminary'],
    [new ReplaceOperation('status', 'final')]
);
// => ['resourceType' => 'Patient', 'status' => 'final']
```

## FHIRHttpDriver

O `FHIRHttpDriver` envia operações a um servidor FHIR externo usando a facade `Http` do Laravel. Implementa tanto `ResourceDriver` quanto `SearchDriver` e trata toda a semântica HTTP FHIR corretamente.

Todas as requisições definem `Content-Type: application/fhir+json` e `Accept: application/fhir+json`.

```php
use FHIR\Flier\Drivers\FHIRHttpDriver;

// Constructor: new FHIRHttpDriver($baseUrl)
// $baseUrl — the FHIR server base URL, without a trailing slash
$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');
```

### create()

Envia uma requisição `POST /{resourceType}` com o corpo completo do recurso (após todas as operações serem aplicadas).

```php
Flier::resource('Patient')
    ->name([['family' => 'Doe', 'given' => ['Jane']]])
    ->gender('female')
    ->birthDate('1985-06-15')
    ->useDriver($driver)
    ->create();
// Sends: POST https://hapi.fhir.org/baseR4/Patient
// Body:  { "resourceType": "Patient", "name": [...], "gender": "female", "birthDate": "1985-06-15" }
// Returns: created Patient array from server (includes server-assigned id, meta, etc.)
```

### update()

Envia uma requisição `PATCH /{resourceType}/{id}` com um recurso `Parameters` de FHIRPath Patch construído a partir do log de operações.

```php
Flier::resource('Patient', ['resourceType' => 'Patient', 'id' => 'p1', 'status' => 'preliminary'])
    ->status()->replace('final')     // will become type: replace in the patch
    ->deceased()->delete()           // will become type: delete in the patch
    ->useDriver($driver)
    ->update();
// Sends: PATCH https://hapi.fhir.org/baseR4/Patient/p1
// Body:  Parameters resource (FHIRPath Patch document)
// Returns: updated Patient array from server response
```

### put()

Envia uma requisição `PUT /{resourceType}/{id}` com o corpo completo do recurso. Use para substituição completa do recurso.

```php
Flier::resource('Patient', $fullResource)
    ->useDriver($driver)
    ->put();
// Sends: PUT https://hapi.fhir.org/baseR4/Patient/{id}
// Body:  full resource as JSON
// Returns: the updated Patient array from server response
```

### delete()

Envia uma requisição `DELETE /{resourceType}/{id}`.

```php
Flier::resource('Patient', ['resourceType' => 'Patient', 'id' => 'p1'])
    ->useDriver($driver)
    ->delete();
// Sends: DELETE https://hapi.fhir.org/baseR4/Patient/p1
// Returns: empty array []
```

### search()

Envia uma requisição `GET /{resourceType}?{params}` e retorna o array Bundle decodificado.

```php
$bundle = Flier::search('Patient')
    ->family('Doe')
    ->birthdate('ge1985-01-01')
    ->useDriver($driver)
    ->search();
// Sends: GET https://hapi.fhir.org/baseR4/Patient?family=Doe&birthdate=ge1985-01-01
// Returns: decoded Bundle array (resourceType: 'Bundle', entry: [...])
```

## Escrevendo seu próprio driver

Implemente `ResourceDriver`, `SearchDriver` ou ambos. Cada interface define os métodos que o Flier chama quando o método terminal correspondente é invocado no builder.

```php
use FHIR\Flier\Builder\Operations\Operation;
use FHIR\Flier\Builder\SearchParam;
use FHIR\Flier\Drivers\ResourceDriver;
use FHIR\Flier\Drivers\SearchDriver;

// Example: a decorator that wraps another driver and logs all operations
class DriverComAuditoria implements ResourceDriver, SearchDriver
{
    public function __construct(
        private readonly ResourceDriver $inner,  // the wrapped driver (e.g. FHIRHttpDriver)
        private readonly AuditService $audit,    // your audit service
    ) {}

    /** @param list<Operation> $operations */
    public function create(string $resourceType, array $data, array $operations): array
    {
        // Apply the operations to get the final resource, then send via inner driver
        $result = $this->inner->create($resourceType, $data, $operations);
        $this->audit->registrar('create', $resourceType, $result['id'] ?? null);

        return $result;
    }

    /** @param list<Operation> $operations */
    public function update(string $resourceType, array $data, array $operations): array
    {
        $result = $this->inner->update($resourceType, $data, $operations);
        $this->audit->registrar('update', $resourceType, $data['id'] ?? null);

        return $result;
    }

    /** @param list<Operation> $operations */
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

Instancie o driver e passe-o para `useDriver()`:

```php
$driver = new DriverComAuditoria(
    new FHIRHttpDriver('https://hapi.fhir.org/baseR4'),
    app(AuditService::class),
);

Flier::resource('Patient', $data)
    ->status()->replace('inactive')
    ->useDriver($driver)
    ->update();
// Calls DriverComAuditoria::update() -> inner FHIRHttpDriver::update() -> audit->registrar()
```

Você também pode registrar seu driver personalizado no container do Laravel e passar a string de classe:

```php
// In a ServiceProvider::register()
$this->app->singleton(DriverComAuditoria::class, fn ($app) => new DriverComAuditoria(
    $app->make(FHIRHttpDriver::class),
    $app->make(AuditService::class),
));

// In application code
Flier::resource('Patient', $data)
    ->status()->replace('inactive')
    ->useDriver(DriverComAuditoria::class)  // resolved from container
    ->update();
```
