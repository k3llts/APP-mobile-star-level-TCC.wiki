# Modelo `InscricaoNewsletter`

## Finalidade

O arquivo `modelos/inscricao_newsletter.dart` define a classe `InscricaoNewsletter`, utilizada pela [[Página Newsletter]] para organizar os dados preenchidos e converter esses dados para JSON.

## Importação

```dart
import 'dart:convert';
```

A biblioteca `dart:convert` fornece `JsonEncoder`, utilizado para produzir uma string JSON formatada.

## Atributos

A classe possui cinco atributos `final`, todos do tipo `String`:

| Atributo | Descrição |
|---|---|
| `tier` | Nível de notícias escolhido pelo usuário. |
| `nome` | Nome informado no formulário. |
| `email` | Endereço de e-mail informado. |
| `comidaFavorita` | Comida favorita, caso tenha sido preenchida. |
| `dataInscricao` | Data e hora registradas pela página no momento da inscrição, em formato ISO 8601. |

O construtor exige os cinco valores por meio de parâmetros `required`.

## Método `toJson()`

`toJson()` retorna um `Map<String, dynamic>` com as chaves:

- `tier`;
- `nome`;
- `email`;
- `comida_favorita`;
- `data_inscricao`.

O método também define valores substitutos para campos opcionais vazios:

- quando `nome` estiver vazio, o JSON recebe `Anônimo`;
- quando `comidaFavorita` estiver vazia, o JSON recebe `Não informada`.

As chaves `comida_favorita` e `data_inscricao` utilizam `snake_case`, embora os atributos Dart correspondentes estejam escritos em `camelCase`.

## Método `toJsonString()`

```dart
String toJsonString() {
  return const JsonEncoder.withIndent('  ').convert(toJson());
}
```

O método converte o mapa produzido por `toJson()` em uma string JSON com indentação de dois espaços. A página de newsletter utiliza essa string para apresentar os dados no diálogo de confirmação demonstrativo.

## Construtor nomeado `fromJson()`

`fromJson()` é um construtor de fábrica que recebe `Map<String, dynamic>` e cria um objeto `InscricaoNewsletter` a partir das chaves do mapa.

Caso não encontre alguma chave, utiliza valores padrão:

| Chave ausente | Valor padrão |
|---|---|
| `tier` | `NORMAL` |
| `nome` | string vazia |
| `email` | string vazia |
| `comida_favorita` | string vazia |
| `data_inscricao` | string vazia |

## O que o modelo não faz

A classe não salva dados em arquivo, banco de dados ou servidor. Ela apenas organiza os atributos e oferece conversões entre o objeto Dart e estruturas JSON. A persistência ou o envio dos dados dependeria de uma implementação adicional.
