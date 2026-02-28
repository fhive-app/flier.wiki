[← Voltar ao início](Home) | [🇺🇸 English](Operations)

# Operações

Toda mutação que você faz pelo `ResourceBuilder` é gravada como um objeto de operação. As operações se acumulam em uma lista ordenada e são aplicadas sequencialmente quando você chama um método terminal (`toArray()`, `create()`, `update()` ou `put()`). Esse design garante que nada seja alterado até que você peça um resultado.

## Os três tipos de operação

| Operação | Criada por | Efeito em `data` | Tipo no FHIRPath Patch |
|---|---|---|---|
| `AddOperation` | `->prop($valor)` | Define `data['prop'] = $valor` | `add` |
| `ReplaceOperation` | `->prop()->replace($valor)` | Define `data['prop'] = $valor` | `replace` |
| `DeleteOperation` | `->prop()->delete()` | Remove `data['prop']` | `delete` |

`AddOperation` e `ReplaceOperation` têm o mesmo efeito em memória — ambas definem o valor da propriedade. A diferença importa quando você gera um documento FHIRPath Patch (veja [FHIRPath Patch](pt-FHIRPath-Patch)): servidores FHIR tratam `add` e `replace` de forma diferente. Use `replace` quando você sabe que a propriedade já existe no recurso do servidor.

## Inspecionando operações pendentes

`getOperations()` retorna a lista de operações gravadas até o momento sem aplicar nenhuma delas. Útil para depuração ou para construir ferramentas em cima do Flier.

```php
use FHIR\Flier\Flier;

$builder = Flier::resource('Patient', $existing)
    ->status()->replace('active')
    ->deceased()->delete()
    ->note([['text' => 'Example']]);

$ops = $builder->getOperations();
// => list<Operation> with three items:
//    [0] ReplaceOperation { path: 'status', value: 'active' }
//    [1] DeleteOperation  { path: 'deceased' }
//    [2] AddOperation     { path: 'note', value: [['text' => 'Example']] }
```

## Adicionando operações diretamente

Se você está construindo ferramentas em cima do Flier, pode empurrar objetos de operação pré-construídos diretamente no builder. Isso ignora completamente o magic `__call`.

```php
use FHIR\Flier\Builder\Operations\AddOperation;
use FHIR\Flier\Builder\Operations\DeleteOperation;
use FHIR\Flier\Builder\Operations\ReplaceOperation;

// All three return static (the builder), so you can chain
$builder
    ->addOperation(new ReplaceOperation('status', 'active'))
    ->addOperation(new DeleteOperation('deceased'))
    ->addOperation(new AddOperation('note', [['text' => 'Added via direct operation']]));

$result = $builder->toArray();
// => data with status replaced, deceased removed, note added
```

## Ordenação das operações

As operações são aplicadas na ordem em que foram gravadas. Se você adicionar duas operações para a mesma propriedade, a última vence:

```php
$result = Flier::resource('Patient', $existing)
    ->status('preliminary')   // AddOperation: status = 'preliminary'
    ->status('final')         // AddOperation: status = 'final'  (overrides)
    ->toArray();
// => status é 'final'
```

Isso é intencional — permite construir um recurso progressivamente, incluindo a substituição de decisões anteriores no mesmo encadeamento.
