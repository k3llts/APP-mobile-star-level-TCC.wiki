# Itens coletáveis

## Finalidade

A página `ItensColetaveisPage` apresenta os objetos coletáveis do jogo, mostrando o nome, a descrição, a qualidade e uma imagem de cada item.

<img width="499" height="570" alt="Captura de tela 2026-11-17 202228" src="https://github.com/user-attachments/assets/e6ac4979-1b1e-4512-b26a-ef048ed3b35d" />

## Modelo `ItemColetavel`

```dart
class ItemColetavel {
  final String nome;
  final String descricao;
  final String qualidade;
  final String caminhoImagem;

  const ItemColetavel({
    required this.nome,
    required this.descricao,
    required this.qualidade,
    required this.caminhoImagem,
  });
}
```

A classe funciona como um modelo de dados. Cada objeto reúne as quatro informações necessárias para apresentar um item.

- `final String` declara campos de texto que não podem receber outro valor depois da inicialização.
- `const ItemColetavel(...)` permite construir objetos constantes.
- `required` exige que todos os campos sejam informados. Diferentemente do modelo `Integrante`, não há campo opcional neste modelo.

## Lista `itensColetaveis`

A lista contém os objetos `ItemColetavel` cadastrados. Cada elemento informa nome, descrição, qualidade e caminho da imagem.

O tipo foi declarado como `final List<ItemColetavel>`. Isso impede que a variável `itensColetaveis` passe a apontar para outra lista, mas **não torna a lista imutável**: seus elementos ainda poderiam ser adicionados ou removidos. Como os dados mostrados são estáticos no código fornecido, uma lista `const` também seria uma opção caso não exista intenção de modificá-la durante a execução.

## Página `ItensColetaveisPage`

A classe estende `StatelessWidget`, pois o trecho não possui estado mutável. Os itens são apresentados a partir da lista declarada no arquivo.

- `Scaffold` fornece a estrutura básica da tela.
- `backgroundColor: Colors.black` define o fundo preto desta página explicitamente.
- `SingleChildScrollView` habilita a rolagem do conteúdo.
- `Column` empilha barra de navegação, título e cartões.
- `crossAxisAlignment: CrossAxisAlignment.stretch` permite que os elementos ocupem a largura disponível.
- `BarraNavegacao()` mantém a navegação consistente com outras páginas.
- `Text` apresenta o título da seção.
- `Padding` cria margens laterais e espaçamento inferior nos cartões.

### Transformação da lista em cartões

```dart
itensColetaveis.map((item) {
  return Padding(
    padding: const EdgeInsets.only(bottom: 20),
    child: _CartaoItemColetavel(item: item),
  );
}).toList()
```

`map()` percorre a lista e transforma cada item em um cartão. `item` é o elemento atual. `toList()` transforma o resultado em uma lista de widgets para ser usada em `Column.children`.

## Widget `_CartaoItemColetavel`

O sublinhado inicial indica que o widget é privado ao arquivo. Ele recebe um `ItemColetavel` obrigatório e monta o cartão de apresentação.

### Cartão e layout

- `Container` agrupa o conteúdo e aplica preenchimento interno.
- `BoxDecoration` define o fundo cinza-escuro, os cantos arredondados e a borda roxa.
- `Row` posiciona imagem e informações lado a lado.
- `crossAxisAlignment: CrossAxisAlignment.start` alinha os elementos pelo topo.
- `ClipRRect` recorta a imagem com cantos arredondados.
- `SizedBox(width: 16)` separa a imagem dos textos.
- `Expanded` faz a coluna de informações usar o espaço restante da linha.
- `Column` empilha nome, qualidade e descrição.

### Carregamento e tratamento de erro da imagem

```dart
Image.asset(
  item.caminhoImagem,
  width: 90,
  height: 90,
  fit: BoxFit.cover,
  errorBuilder: (context, error, stackTrace) {
    return Container(
      width: 90,
      height: 90,
      color: const Color(0xFF121212),
      child: const Icon(Icons.image_not_supported, color: Colors.white54),
    );
  },
)
```

- `Image.asset` carrega uma imagem armazenada dentro dos assets do projeto.
- `item.caminhoImagem` permite que cada cartão carregue o arquivo correspondente ao objeto atual.
- `width` e `height` definem o espaço ocupado pela imagem.
- `BoxFit.cover` preenche o espaço definido, podendo cortar as bordas da imagem.
- `errorBuilder` fornece uma interface alternativa quando a imagem não pode ser carregada, por exemplo, quando o caminho está incorreto ou o arquivo não foi incluído nos assets.
- `Icons.image_not_supported` comunica visualmente que a imagem não está disponível.

Esse tratamento evita que uma imagem ausente deixe o cartão sem qualquer indicação visual do problema.

### Qualidade do item

A qualidade é exibida em um `Container` menor, com fundo roxo translúcido, borda e cantos arredondados. A expressão:

```dart
'Qualidade: ${item.qualidade}'
```

usa interpolação de strings (`${...}`) para inserir o valor do objeto no texto. Assim, cada cartão mostra sua própria qualidade sem precisar de textos fixos diferentes.

`Color(0xFFB800E5).withOpacity(0.2)` cria uma versão da cor roxa com 20% de opacidade para o fundo do marcador.

## Por que essa implementação foi utilizada?

O modelo concentra os dados de cada item, e o cartão reutilizável garante que todos sejam exibidos no mesmo padrão. O uso de `map()` torna simples ampliar a lista: novos itens podem ser incluídos nos dados e serão apresentados automaticamente.
