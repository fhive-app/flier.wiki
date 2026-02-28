[← Voltar ao início](Home) | [🇺🇸 English](Resource-Builder)

# ResourceBuilder

O `ResourceBuilder` é o núcleo do Flier. Ele permite construir e editar recursos FHIR com uma API PHP fluente. Todo nome de propriedade FHIR vira um método via `__call`. As operações são gravadas como um log imutável e aplicadas somente quando você pede um resultado.

## Criando um recurso

Comece com `Flier::resource($type)` e encadeie os setters de propriedade:

```php
use FHIR\Flier\Flier;

$patient = Flier::resource('Patient')
    ->name([['family' => 'Costa', 'given' => ['Mariana']]])
    ->birthDate('1992-08-10')
    ->gender('female')
    ->active(true)
    ->toArray();
```

`toArray()` aplica todas as operações acumuladas e retorna o array final. Nada é enviado a lugar nenhum.

Você pode usar qualquer nome de propriedade FHIR válido — o Flier não sabe nem se importa com o que são. `birthDate`, `status`, `valueQuantity`, `component` — todos funcionam da mesma forma. Isso significa que recursos customizados funcionam exatamente igual aos recursos padrão do FHIR.

## Editando um recurso existente

Passe um array de recurso existente como segundo argumento:

```php
$existing = [
    'resourceType' => 'Patient',
    'id' => 'p1',
    'gender' => 'male',
    'birthDate' => '1990-01-01',
];

$updated = Flier::resource('Patient', $existing)
    ->birthDate('1990-03-15')  // substitui via AddOperation
    ->active(true)             // adiciona nova propriedade
    ->toArray();
```

> **Atenção:** chamar `->birthDate('1990-03-15')` em um recurso que já tem `birthDate` grava uma `AddOperation`, que **substitui** o valor existente. Se você quiser ser explícito sobre a intenção, use `->birthDate()->replace('1990-03-15')` — isso gera uma operação `replace` no documento FHIRPath Patch.

## Usando um driver

Por padrão, todas as operações ficam em memória. Para enviá-las a algum lugar, defina um driver com `useDriver()`:

```php
$driver = new FHIRHttpDriver('https://hapi.fhir.org/baseR4');

Flier::resource('Patient')
    ->name([['family' => 'Doe']])
    ->gender('female')
    ->useDriver($driver)
    ->create(); // POST /Patient
```

O driver também pode ser passado como string de classe e será resolvido pelo container:

```php
->useDriver(MyCustomDriver::class)
```

## Nomes de método reservados

Os seguintes nomes de método são reservados — são métodos reais no `ResourceBuilder` e não serão interceptados como setters de propriedade FHIR:

```
create   update   put   delete   index
useDriver   toArray   asFHIRPatch   addOperation
getData   getOperations   getResourceType
```

Se um recurso FHIR tiver uma propriedade com um desses nomes (improvável, mas possível com recursos customizados), adicione o sufixo `Property` ao nome do método:

```php
// Define a propriedade FHIR "delete" em um recurso customizado
$builder->deleteProperty('algum-valor');

// Define a propriedade FHIR "create"
$builder->createProperty('algum-modo');
```

A mesma convenção se aplica ao `SearchBuilder` — `->searchProperty('valor')` define o parâmetro de busca FHIR `search`.

## Todos os métodos do ResourceBuilder

| Método | Retorna | Descrição |
|---|---|---|
| `->algumaPropriedade($valor)` | `static` | Grava um `AddOperation` para `algumaPropriedade` |
| `->algumaPropriedade()` | `PropertyProxy` | Retorna um proxy para edições cirúrgicas (veja abaixo) |
| `->useDriver($driver)` | `static` | Define o driver de operações |
| `->create()` | `mixed` | Semântica POST — aplica ops ou delega ao driver |
| `->update()` | `mixed` | Semântica PATCH — aplica ops ou envia FHIRPath Patch |
| `->put()` | `mixed` | Semântica PUT — substituição completa ou delega ao driver |
| `->delete()` | `mixed` | Semântica DELETE — array vazio ou delega ao driver |
| `->toArray()` | `array` | Aplica todas as operações e retorna o resultado |
| `->asFHIRPatch()` | `array` | Gera um recurso `Parameters` para FHIRPath Patch |
| `->addOperation($op)` | `static` | Adiciona uma operação pré-construída (usado pelo `PropertyProxy`) |
| `->getData()` | `array` | Retorna os dados brutos atuais (antes das operações) |
| `->getOperations()` | `list<Operation>` | Retorna a lista de operações pendentes |
| `->getResourceType()` | `string` | Retorna o tipo do recurso (ex.: `"Patient"`) |

---

[← Instalação](Installation-pt) | [Próximo → PropertyProxy](Property-Proxy-pt)
