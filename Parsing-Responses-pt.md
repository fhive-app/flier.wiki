[← Voltar ao início](Home) | [🇺🇸 English](Parsing-Responses)

# Parseando Respostas FHIR

Quando você recebe uma resposta de um servidor FHIR, pode encapsulá-la em um builder para edição posterior:

```php
// Recurso único
$response = Http::get('https://hapi.fhir.org/baseR4/Patient/p1')->json();

$builder = Flier::from($response);
echo $builder->getResourceType(); // "Patient"
echo $builder->name()->value();   // o array name
```

`Flier::from()` lança `InvalidArgumentException` se o array não tiver a chave `resourceType`.

## Parseando um Bundle

```php
$bundle = Http::get('https://hapi.fhir.org/baseR4/Patient?family=Silva')->json();

// Retorna uma Collection<int, ResourceBuilder>
$builders = Flier::fromBundle($bundle);

// Trabalhar com tipos específicos
$patients = $builders->filter(fn ($b) => $b->getResourceType() === 'Patient');

// Extrair dados
$nomes = $patients->map(fn ($b) => $b->name()->value());

// Editar em lote — cada builder é independente
$patches = $patients->map(fn ($b) =>
    $b->status()->replace('active')->asFHIRPatch()
);
```

Entradas no Bundle sem chave `resource` são ignoradas silenciosamente.

---

[← Drivers](Drivers-pt) | [Próximo → Macros](Macros-pt)
