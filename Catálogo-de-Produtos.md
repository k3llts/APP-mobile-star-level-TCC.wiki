# Catálogo de produtos

## Finalidade

A página `CatalogoProdutosPage` apresenta uma coleção de produtos fictícios relacionados ao universo do projeto, exibindo o nome, o preço, a descrição e a imagem de cada produto.

<img width="483" height="549" alt="Captura de tela 2026-11-26 174041" src="https://github.com/user-attachments/assets/4249e81b-9675-402c-86aa-084d1be917cd" />


## Modelo `Produto`

```dart
class Produto {
  final String nome;
  final String descricao;
  final String preco;
  final String caminhoImagem;

  const Produto({
    required this.nome,
    required this.descricao,
    required this.preco,
    required this.caminhoImagem,
  });
}
```

A classe `Produto` agrupa em um objeto os dados necessários para montar cada cartão do catálogo.

- `final String` define propriedades de texto que recebem seus valores na criação do objeto e não podem ser reatribuídas.
- `const Produto(...)` permite criar instâncias constantes.
- `required` exige o preenchimento de todos os campos no construtor.
- `caminhoImagem` armazena o caminho do arquivo local usado na apresentação do produto.

## Lista `produtos`

A `const List<Produto> produtos` contém os cadastros dos produtos. Cada objeto informa seu nome e caminho de imagem. No código enviado, `descricao` e `preco` estão vazios (`''`) em todos os registros.

Como a lista é `const`, ela e seus elementos são constantes em tempo de compilação. Isso é adequado para um catálogo estático, cujos dados não são alterados durante a execução.

## Página `CatalogoProdutosPage`

A página estende `StatelessWidget`, pois apenas exibe os dados da lista.

- `Scaffold` cria a estrutura básica da tela.
- `backgroundColor: Colors.black` define o fundo preto.
- `SingleChildScrollView` permite rolagem quando há mais produtos do que cabem na altura da tela.
- `Column` organiza barra, título e cartões verticalmente.
- `BarraNavegacao()` reaproveita a navegação compartilhada.
- `Text` mostra o título da seção.
- `Padding` cria margens laterais e separação entre os cartões.

### Criação dos cartões a partir dos dados

```dart
produtos.map((produto) {
  return Padding(
    padding: const EdgeInsets.only(bottom: 20),
    child: _CartaoProduto(produto: produto),
  );
}).toList()
```

`map()` percorre a lista e transforma cada `Produto` em um widget `_CartaoProduto`. `toList()` converte os resultados em uma lista que pode ser usada na propriedade `children` da `Column`.

## Widget `_CartaoProduto`

O sublinhado no início do nome indica que esse widget é privado ao arquivo. Ele recebe um produto obrigatório e apresenta seus dados.

- `Container` reúne o conteúdo, aplica preenchimento e configura o visual do cartão.
- `BoxDecoration` define o fundo cinza-escuro, a borda roxa e os cantos arredondados.
- `Row` posiciona a imagem ao lado das informações.
- `ClipRRect` arredonda os cantos da imagem.
- `Image.asset(produto.caminhoImagem, ...)` carrega a imagem correspondente ao produto atual.
- `BoxFit.cover` ocupa todo o espaço reservado, podendo cortar partes da imagem.
- `SizedBox(width: 16)` separa imagem e texto.
- `Expanded` permite que a coluna de informações utilize a largura restante.
- `Column` organiza nome, preço e descrição verticalmente.
- `Text` apresenta os valores recebidos do objeto `Produto`.

### Tratamento de erro da imagem

A propriedade `errorBuilder` define o que será exibido caso a imagem não seja carregada. Nesse caso, o código mostra um `Container` escuro com o ícone `Icons.image_not_supported`.

Esse recurso é importante porque evita que a ausência de um arquivo de imagem resulte em um espaço sem explicação visual.

## Por que essa implementação foi utilizada?

A separação entre modelo, lista de produtos e cartão visual facilita a manutenção. Para inserir um produto, basta acrescentar um objeto à lista; o `map()` cria automaticamente o cartão correspondente.

## Ponto a completar

Como os campos `preco` e `descricao` estão vazios nos registros enviados, os `Text` correspondentes são criados, mas não exibem conteúdo visível. A equipe pode preencher esses campos ou condicionar a exibição dos widgets para que espaços vazios não apareçam no cartão.
