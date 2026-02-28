[🇺🇸 English](Macros)

# Macros

Tanto `ResourceBuilder` quanto `SearchBuilder` usam `Illuminate\Support\Traits\Macroable`. Essa é uma trait do Laravel que permite adicionar novos métodos a uma classe em tempo de execução, sem criar subclasses nem modificar o código-fonte do pacote. Você registra um closure com um nome, e a partir daí pode chamá-lo como se fosse um método normal da classe.

É assim que o Flier permanece pequeno enquanto suporta operações específicas de domínio (lookups de terminologia, execução de SQL on FHIR, etc.) por meio de módulos separados que registram macros em seus próprios `ServiceProvider::boot()`.

## Registrando uma macro

Chame o método estático `::macro($name, $closure)` em `ResourceBuilder` ou `SearchBuilder` a partir de um método `ServiceProvider::boot()`.

Dentro do closure, `$this` se refere à instância do builder — o objeto `ResourceBuilder` (ou `SearchBuilder`) real em que a macro foi chamada. O PHP vincula `$this` automaticamente quando um closure Macroable é invocado. Você pode chamar qualquer método público do builder de dentro da macro. Adicione um docblock `/** @var ResourceBuilder $this */` para obter inferência de tipos na IDE.

```php
use FHIR\Flier\Builder\ResourceBuilder;

// In a ServiceProvider::boot()
ResourceBuilder::macro('summarize', function (): string {
    // Quando um closure de macro é chamado em uma instância de ResourceBuilder,
    // o PHP automaticamente vincula $this a esse ResourceBuilder.
    // Você pode chamar qualquer método público do ResourceBuilder a partir daqui.
    /** @var ResourceBuilder $this */
    $family    = $this->name()->value()[0]['family'] ?? 'Unknown';
    $birthDate = $this->birthDate()->value() ?? 'Unknown';

    return "{$this->getResourceType()} — {$family} ({$birthDate})";
});

// Uso em qualquer lugar no código da aplicação
$patient = ['resourceType' => 'Patient', 'name' => [['family' => 'Silva']], 'birthDate' => '1990-03-15'];

echo Flier::resource('Patient', $patient)->summarize();
// => 'Patient — Silva (1990-03-15)'
```

Macros podem encadear com métodos existentes do builder. Se a sua macro retornar `$this`, quem a chamou pode continuar encadeando:

```php
ResourceBuilder::macro('marcarAtivo', function (): static {
    /** @var ResourceBuilder $this */
    return $this->status()->replace('active');
    // returns the ResourceBuilder, so chaining works
});

$result = Flier::resource('Patient', $patient)
    ->marcarAtivo()            // macro — sets status = 'active'
    ->birthDate('1990-03-15') // regular __call setter
    ->toArray();
```

## Protegendo o registro

Se o seu módulo é opcional — pode não estar sempre instalado junto com o Flier — proteja o registro para que ele só rode quando `ResourceBuilder` (ou `SearchBuilder`) estiver disponível:

```php
private function registrarMacrosFlier(): void
{
    // Skip silently if Flier is not installed
    if (! class_exists(ResourceBuilder::class)) {
        return;
    }

    ResourceBuilder::macro('meuMetodo', function (): mixed {
        /** @var ResourceBuilder $this */
        // sua lógica de macro
    });
}
```

Chame esse método com guard a partir do `ServiceProvider::boot()`.

## Prioridade das macros

Macros têm prioridade sobre o magic de propriedades FHIR via `__call`. Se você registrar uma macro chamada `status`, chamar `->status()` sempre invocará a macro — não o handler `__call` que retorna um `PropertyProxy`.

Tenha isso em mente ao nomear macros. Evite nomes que correspondam a propriedades FHIR comuns a menos que substituir o comportamento padrão seja intencional.

## Macros nativas dos módulos Fhive

Essas macros são registradas automaticamente quando o módulo Fhive correspondente é instalado junto com o Flier:

| Módulo | Macro | Disponível em | Descrição |
|---|---|---|---|
| `fhive/terminology` | `lookup()` | `ResourceBuilder` | Inicia uma operação `$lookup` em um CodeSystem — veja docs de terminologia |
| `fhive/terminology` | `expand()` | `ResourceBuilder` | Expande um ValueSet — retorna a expansão |
| `fhive/terminology` | `validateCode($code)` | `ResourceBuilder` | Valida um código contra um CodeSystem ou ValueSet |
| `fhive/sql-on-fhir` | `run($resources)` | `ResourceBuilder` | Executa uma ViewDefinition em memória contra os recursos fornecidos |

Cada `ServiceProvider::boot()` de módulo registra suas macros usando o padrão com guard mostrado acima, então são seguros para instalar de forma independente.
