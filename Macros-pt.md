[← Voltar ao início](Home) | [🇺🇸 English](Macros)

# Macros

Tanto `ResourceBuilder` quanto `SearchBuilder` usam `Illuminate\Support\Traits\Macroable`. Isso significa que qualquer código pode registrar novos métodos neles no momento do boot — sem subclasses, sem modificar o pacote.

É assim que o Flier permanece pequeno enquanto suporta operações específicas de domínio (lookups de terminologia, execução de SQL on FHIR, etc.) por meio de módulos separados.

## Registrando uma macro

```php
use FHIR\Flier\Builder\ResourceBuilder;

// Em um ServiceProvider::boot()
ResourceBuilder::macro('resumir', function (): string {
    /** @var ResourceBuilder $this */
    return "{$this->getResourceType()} — {$this->name()->value()[0]['family']} " .
           "({$this->birthDate()->value()})";
});

// Uso
echo Flier::resource('Patient', $patient)->resumir();
// → "Patient — Silva (1990-03-15)"
```

O docblock `/** @var ResourceBuilder $this */` diz à sua IDE o que é `$this` dentro do closure.

## Protegendo o registro

Se seu módulo é opcional (pode não estar sempre instalado junto com o Flier), proteja o registro:

```php
private function registrarMacrosFlier(): void
{
    if (! class_exists(ResourceBuilder::class)) {
        return;
    }

    ResourceBuilder::macro('meuMetodo', function (): mixed {
        // ...
    });
}
```

## Prioridade das macros

Macros têm prioridade sobre o magic de propriedades FHIR. Se você registrar uma macro chamada `status`, chamar `->status()` sempre invocará a macro — não o handler `__call`. Tenha isso em mente ao nomear macros.

## Macros nativas dos módulos Fhive

| Módulo | Macro | Disponível em | Descrição |
|---|---|---|---|
| `fhive/terminology` | `lookup()` | `ResourceBuilder` | Inicia uma operação `$lookup` em um CodeSystem |
| `fhive/terminology` | `expand()` | `ResourceBuilder` | Expande um ValueSet |
| `fhive/terminology` | `validateCode($code)` | `ResourceBuilder` | Valida um código |
| `fhive/sql-on-fhir` | `run($recursos)` | `ResourceBuilder` | Executa uma ViewDefinition em memória |

---

[← Parseando Respostas](Parsing-Responses-pt) | [Próximo → Fontes de Parâmetros](Search-Parameter-Sources-pt)
