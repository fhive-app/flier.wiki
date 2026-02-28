[🇺🇸 English](Property-Proxy)

# PropertyProxy

Chamar um método de propriedade **sem argumentos** não grava nenhuma operação — em vez disso, retorna um `PropertyProxy`. Um `PropertyProxy` é um pequeno objeto intermediário que dá controle preciso sobre qual operação será gravada para aquela propriedade específica.

Pense nele como uma chamada em dois passos: primeiro você nomeia a propriedade (`->status()`), depois diz o que fazer com ela (`.replace('active')`, `.delete()` ou `.value()`). Sem o segundo passo, nada é gravado.

Esse é o mecanismo que distingue "definir este valor" de "substituir este valor", "deletar este valor", ou "ler este valor sem mutar nada".

## Métodos terminais do PropertyProxy

O `PropertyProxy` expõe três métodos terminais que gravam uma operação e retornam o `ResourceBuilder` pai, e um método de leitura que não grava nada:

```php
// ->propertyName() with NO value returns a PropertyProxy
// PropertyProxy exposes four methods:

$builder->status()->replace('final');   // records ReplaceOperation; returns ResourceBuilder
$builder->status()->add('amended');     // records AddOperation; returns ResourceBuilder
$builder->deceased()->delete();         // records DeleteOperation; returns ResourceBuilder
$value = $builder->name()->value();     // reads the current value; records nothing
```

`replace()`, `add()` e `delete()` retornam o `ResourceBuilder` pai, então você pode continuar encadeando imediatamente após eles.

## Lendo um valor

`->value()` lê o valor atual da propriedade nos dados brutos sem gravar nenhuma operação. É seguro chamar em qualquer ponto de um encadeamento.

```php
$builder = Flier::resource('Patient', $existing);

// Read the current name without mutating anything
$currentName = $builder->name()->value();
// => [['family' => 'Costa', 'given' => ['Mariana']]]

// Read birthDate as a string (calls __toString on the proxy)
echo $builder->birthDate();
// => '1992-08-10'
```

## Encadeando após o PropertyProxy

Como `replace()`, `add()` e `delete()` retornam o `ResourceBuilder` pai, você pode encadear múltiplas edições de propriedade de forma fluente:

```php
$updated = Flier::resource('Patient', $existing)
    ->deceased()->delete()          // remove the deceased property
    ->status()->replace('active')   // replace status with 'active'
    ->gender()->replace('female')   // replace gender with 'female'
    ->toArray();
// => dados existentes sem 'deceased', com status='active', gender='female'
```

## Por que isso importa para o FHIR Patch

A distinção entre `->prop($valor)` e `->prop()->replace($valor)` é significativa quando você gera um recurso `Parameters` de FHIR Patch via `asFHIRPatch()`:

- `->status('active')` grava um `AddOperation` → vira `"type": "add"` no documento Patch.
- `->status()->replace('active')` grava um `ReplaceOperation` → vira `"type": "replace"` no documento Patch.

Ao enviar uma requisição `PATCH` para um servidor FHIR, `replace` é a operação semanticamente correta para atualizar uma propriedade existente. Use `->prop()->replace($valor)` quando você sabe que a propriedade já existe no recurso do servidor. Veja [FHIR Patch](pt-FHIRPath-Patch) para a estrutura completa do recurso `Parameters`.

## Exemplo completo

```php
use FHIR\Flier\Flier;

$existing = [
    'resourceType' => 'Patient',
    'id'           => 'p1',
    'status'       => 'preliminary',
    'deceased'     => false,
    'gender'       => 'male',
];

$result = Flier::resource('Patient', $existing)
    ->deceased()->delete()           // remove deceased
    ->status()->replace('final')     // replace status (was 'preliminary')
    ->gender()->replace('female')    // replace gender
    ->note()->add([['text' => 'Updated via Flier']])  // add new property
    ->toArray();
// => [
//     'resourceType' => 'Patient',
//     'id'           => 'p1',
//     'status'       => 'final',
//     'gender'       => 'female',
//     'note'         => [['text' => 'Updated via Flier']],
// ]
// (deceased foi removido)
```
