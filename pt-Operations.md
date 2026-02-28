[← Voltar ao início](Home) | [🇺🇸 English](Operations)

# Operações

O Flier grava mutações como objetos de operação. Elas são aplicadas em ordem quando você chama `toArray()`, `create()`, `update()` ou `put()`.

| Operação | Criada por | Aplica como | Tipo no FHIRPath Patch |
|---|---|---|---|
| `AddOperation` | `->prop($valor)` | Define `data['prop'] = $valor` | `add` |
| `ReplaceOperation` | `->prop()->replace($valor)` | Define `data['prop'] = $valor` | `replace` |
| `DeleteOperation` | `->prop()->delete()` | Remove `data['prop']` | `delete` |

Você também pode adicionar operações diretamente se estiver construindo ferramentas em cima do Flier:

```php
use FHIR\Flier\Builder\Operations\AddOperation;
use FHIR\Flier\Builder\Operations\DeleteOperation;
use FHIR\Flier\Builder\Operations\ReplaceOperation;

$builder->addOperation(new AddOperation('status', 'active'));
$builder->addOperation(new ReplaceOperation('gender', 'female'));
$builder->addOperation(new DeleteOperation('deceased'));
```

Para inspecionar o que está pendente sem aplicar nada:

```php
$ops = $builder->getOperations(); // list<Operation>
```

---

[← PropertyProxy](pt-Property-Proxy) | [Próximo → FHIRPath Patch](pt-FHIRPath-Patch)
