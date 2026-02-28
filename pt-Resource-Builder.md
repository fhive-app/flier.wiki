[← Voltar ao início](Home) | [🇺🇸 English](Resource-Builder)

# ResourceBuilder

O `ResourceBuilder` é o núcleo do Flier. Ele permite construir e editar recursos FHIR com uma API PHP fluente. Todo nome de propriedade FHIR vira um método via `__call`. As operações são gravadas como um log imutável e aplicadas somente quando você pede um resultado — nada é enviado até que você chame um método terminal.

## Criando um recurso

`Flier::resource($type, $existing = [])` cria um novo builder. `$type` é qualquer nome de tipo de recurso FHIR — o Flier não mantém uma lista predefinida. Encadeie os setters de propriedade e chame `toArray()` para obter o resultado.

```php
use FHIR\Flier\Flier;

// Flier::resource($type)
// $type — FHIR resource type name (any string; Flier has no hardcoded list)
$patient = Flier::resource('Patient')
    ->name([['family' => 'Costa', 'given' => ['Mariana']]]) // sets Patient.name
    ->birthDate('1992-08-10')                               // sets Patient.birthDate
    ->gender('female')                                      // sets Patient.gender
    ->active(true)                                          // sets Patient.active
    ->toArray();
// => [
//     'resourceType' => 'Patient',
//     'name'         => [['family' => 'Costa', 'given' => ['Mariana']]],
//     'birthDate'    => '1992-08-10',
//     'gender'       => 'female',
//     'active'       => true,
// ]
```

`toArray()` aplica todas as operações acumuladas e retorna o array final. Nada é enviado a lugar nenhum.

Você pode usar qualquer nome de propriedade FHIR válido — o Flier não sabe nem se importa com o que são. `birthDate`, `status`, `valueQuantity`, `component` — todos funcionam da mesma forma. Isso significa que recursos customizados funcionam exatamente igual aos recursos padrão do FHIR.

## Editando um recurso existente

Passe um array de recurso existente como segundo argumento. O builder começa a partir desses dados e registra operações adicionais sobre eles.

```php
$existing = [
    'resourceType' => 'Patient',
    'id'           => 'p1',
    'gender'       => 'male',
    'birthDate'    => '1990-01-01',
];

$updated = Flier::resource('Patient', $existing)
    ->birthDate('1990-03-15')  // records AddOperation — overwrites existing birthDate
    ->active(true)             // records AddOperation — adds new property
    ->toArray();
// => [
//     'resourceType' => 'Patient',
//     'id'           => 'p1',
//     'gender'       => 'male',
//     'birthDate'    => '1990-03-15',  // replaced
//     'active'       => true,          // added
// ]
```

> **Atenção:** chamar `->birthDate('1990-03-15')` em um recurso que já tem `birthDate` grava uma `AddOperation`, que **substitui** o valor existente. Se você quiser ser explícito sobre a intenção — especialmente ao gerar um documento FHIRPath Patch — use `->birthDate()->replace('1990-03-15')`. Isso gera uma operação `replace` em vez de `add`. Veja [PropertyProxy](pt-Property-Proxy) e [FHIRPath Patch](pt-FHIRPath-Patch).

## Usando um driver

Por padrão, todas as operações ficam em memória. Para enviá-las a algum lugar, defina um driver com `useDriver()` e chame um método terminal de operação.

```php
use FHIR\Flier\Drivers\FHIRHttpDriver;

// Instantiate a driver pointing at a FHIR base URL
$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');

Flier::resource('Patient')
    ->name([['family' => 'Doe']])
    ->gender('female')
    ->useDriver($driver)
    ->create();
// Sends: POST /Patient
// Body:  { "resourceType": "Patient", "name": [...], "gender": "female" }
// Returns: the created Patient array from server response
```

O driver também pode ser passado como string de classe e será resolvido pelo container do Laravel:

```php
->useDriver(MyCustomDriver::class)
// equivalent to: ->useDriver(app(MyCustomDriver::class))
```

Veja [Drivers](pt-Drivers) para todas as opções de driver e como escrever o seu próprio.

## Nomes de método reservados

Os seguintes nomes de método são reservados — são métodos reais no `ResourceBuilder` e não serão interceptados como setters de propriedade FHIR:

```
create   update   put   delete   index
useDriver   toArray   asFHIRPatch   addOperation
getData   getOperations   getResourceType
```

Se um recurso FHIR tiver uma propriedade com um desses nomes (improvável, mas possível com recursos customizados ou extensões), adicione o sufixo `Property` ao nome do método para contornar o nome reservado:

```php
// Sets the FHIR property "delete" on a custom resource
$builder->deleteProperty('some-value');

// Sets the FHIR property "create"
$builder->createProperty('some-mode');

// Sets the FHIR property "index"
$builder->indexProperty(0);
```

A mesma convenção com sufixo `Property` se aplica ao `SearchBuilder`. Por exemplo, `->searchProperty('valor')` define o parâmetro de busca FHIR chamado `search`.

## Todos os métodos do ResourceBuilder

| Método | Retorna | Descrição |
|---|---|---|
| `->algumaPropriedade($valor)` | `static` | Grava um `AddOperation` para `algumaPropriedade` |
| `->algumaPropriedade()` | `PropertyProxy` | Retorna um proxy para edições cirúrgicas — veja [PropertyProxy](pt-Property-Proxy) |
| `->useDriver($driver)` | `static` | Define o driver; aceita instância ou string de classe |
| `->create()` | `mixed` | Semântica POST — aplica todas as ops ou delega ao driver |
| `->update()` | `mixed` | Semântica PATCH — envia FHIRPath Patch se driver definido, senão aplica em memória |
| `->put()` | `mixed` | Semântica PUT — substituição completa ou delega ao driver |
| `->delete()` | `mixed` | Semântica DELETE — retorna array vazio ou delega ao driver |
| `->toArray()` | `array` | Aplica todas as operações em ordem e retorna o array resultado |
| `->asFHIRPatch()` | `array` | Gera um recurso FHIR `Parameters` para FHIRPath Patch |
| `->addOperation($op)` | `static` | Adiciona um objeto `Operation` pré-construído (usado internamente pelo `PropertyProxy`) |
| `->getData()` | `array` | Retorna os dados brutos atuais antes de qualquer operação ser aplicada |
| `->getOperations()` | `list<Operation>` | Retorna a lista de operações pendentes sem aplicá-las |
| `->getResourceType()` | `string` | Retorna a string do tipo do recurso, ex.: `"Patient"` |
