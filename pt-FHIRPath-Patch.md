[← Voltar ao início](Home) | [🇺🇸 English](FHIRPath-Patch)

# FHIRPath Patch

Quando você chama `update()` com um driver HTTP, o Flier gera um documento [FHIRPath Patch](https://hl7.org/fhir/http.html#patch) a partir do log de operações e o envia como uma requisição `PATCH`. Você também pode gerar o documento manualmente:

```php
$patch = Flier::resource('Patient', $existing)
    ->status()->replace('inactive')
    ->birthDate()->delete()
    ->name([['family' => 'Novo']])
    ->asFHIRPatch();
```

O resultado é um recurso FHIR `Parameters`:

```php
[
    'resourceType' => 'Parameters',
    'parameter' => [
        [
            'name' => 'operation',
            'part' => [
                ['name' => 'type',  'valueCode'   => 'replace'],
                ['name' => 'path',  'valueString' => 'Patient.status'],
                ['name' => 'value', 'valueString' => 'inactive'],
            ],
        ],
        [
            'name' => 'operation',
            'part' => [
                ['name' => 'type', 'valueCode'   => 'delete'],
                ['name' => 'path', 'valueString' => 'Patient.birthDate'],
            ],
        ],
        [
            'name' => 'operation',
            'part' => [
                ['name' => 'type',  'valueCode'   => 'add'],
                ['name' => 'path',  'valueString' => 'Patient'],
                ['name' => 'name',  'valueString' => 'name'],
                ['name' => 'value', 'valueArray'  => [['family' => 'Novo']]],
            ],
        ],
    ],
]
```

Isso é exatamente o que `FHIRHttpDriver::update()` envia pela rede.

---

[← Operações](pt-Operations) | [Próximo → SearchBuilder](pt-Search-Builder)
