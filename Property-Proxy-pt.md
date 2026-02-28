[← Voltar ao início](Home) | [🇺🇸 English](Property-Proxy)

# PropertyProxy

Chamar um método de propriedade **sem argumentos** retorna um `PropertyProxy` — um pequeno cursor imutável que dá controle sobre qual operação será gravada.

```php
$builder = Flier::resource('Patient', $existing);

// Deletar uma propriedade
$builder->deceased()->delete();

// Substituir o valor de uma propriedade
$builder->status()->replace('active');

// Ler o valor atual sem gravar nenhuma operação
$nomeAtual = $builder->name()->value();

// Converter para string
echo $builder->birthDate(); // chama __toString() no proxy
```

`delete()` e `replace()` retornam o `ResourceBuilder` pai, então você pode continuar encadeando:

```php
Flier::resource('Patient', $existing)
    ->deceased()->delete()
    ->status()->replace('active')
    ->gender()->replace('female')
    ->toArray();
```

---

[← ResourceBuilder](Resource-Builder-pt) | [Próximo → Operações](Operations-pt)
