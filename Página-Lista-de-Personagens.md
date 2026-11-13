# Lista de personagens

## Finalidade

A página `ListaPersonagensPage` apresenta os personagens do jogo em sequência, exibindo seus nomes, subtítulos opcionais e descrições.

O código reúne tanto a estrutura dos dados quanto a construção visual da página. Dessa forma, a classe `Personagem` define as informações de cada personagem, enquanto a lista `personagens` armazena os registros que serão apresentados pela interface.

Essa organização permite cadastrar novos personagens diretamente no arquivo e gerar automaticamente seus respectivos cartões.

## Imports

- `package:flutter/material.dart` importa os widgets e recursos visuais disponibilizados pelo Flutter, como `Scaffold`, `Column`, `Container`, `Text`, `Row` e `StatelessWidget`.
- `../componentes/barra_navegacao.dart` importa a barra de navegação compartilhada entre as páginas do aplicativo.

A importação de `personagem.dart` não é necessária, pois a classe `Personagem` e a lista `personagens` estão definidas no próprio arquivo da página.

## Classe `Personagem`

A classe `Personagem` define a estrutura dos dados de cada personagem. Ela agrupa as informações em um único objeto, evitando que nomes, descrições e subtítulos precisem ser armazenados separadamente.

```dart
class Personagem {
  final String nome;
  final String descricao;
  final String? subtitulo;

  const Personagem({
    required this.nome,
    required this.descricao,
    this.subtitulo,
  });
}
```

- `class Personagem` declara um novo tipo de objeto que representa um personagem.
- `final String nome` armazena o nome do personagem. O `final` impede que a propriedade receba outro valor depois de inicializada.
- `final String descricao` armazena o texto descritivo do personagem.
- `final String? subtitulo` armazena um subtítulo opcional. O símbolo `?` indica que o valor pode ser uma `String` ou `null`.
- `const Personagem(...)` define um construtor constante, permitindo criar objetos cujos dados são conhecidos durante a compilação.
- `required` exige que os campos `nome` e `descricao` sejam preenchidos ao criar um personagem.
- `this.nome`, `this.descricao` e `this.subtitulo` inicializam diretamente as propriedades com os valores recebidos pelo construtor.

O campo `subtitulo` não utiliza `required`, permitindo que alguns personagens tenham apenas nome e descrição, sem a necessidade de preencher essa informação.

## Lista `personagens`

A lista `personagens` armazena os registros que serão apresentados na página.

```dart
const List<Personagem> personagens = [
  Personagem(
    nome: 'M.Genérico',
    descricao: '...',
  ),
];
```

- `List<Personagem>` declara uma lista cujos elementos são objetos do tipo `Personagem`.
- `personagens` é o nome utilizado para identificar a coleção de registros.
- `const` indica que a lista e seus elementos são constantes e não podem ser modificados durante a execução do aplicativo.
- Cada `Personagem(...)` representa um registro com seus respectivos dados.

A lista contém nove personagens: M.Genérico, M.Cliche, M.Obvio, Zé Birulilo, A Veja, Nerd Gamer, Hatsune Miku, Zoiudo e Kinomeko Neilo.

Kinomeko Neilo possui um subtítulo preenchido com o texto em japonês `木野目湖内子`, enquanto os demais personagens possuem apenas nome e descrição.

Para adicionar, remover ou alterar um personagem, é necessário modificar os registros diretamente no código.

## Widget `ListaPersonagensPage`

A classe `ListaPersonagensPage` é responsável por construir a interface que apresenta os personagens.

Ela estende `StatelessWidget` porque, no código apresentado, a página apenas exibe informações estáticas e não precisa modificar seu estado em resposta às interações do usuário.

### Largura da tela

```dart
final largura = MediaQuery.sizeOf(context).width;
```

`MediaQuery.sizeOf(context)` obtém as dimensões disponíveis da tela utilizando o contexto atual.

A propriedade `.width` seleciona a largura da tela, armazenando o resultado na variável `largura`.

Esse valor é utilizado para calcular as margens horizontais:

```dart
padding: EdgeInsets.symmetric(horizontal: largura * 0.10),
```

O cálculo `largura * 0.10` corresponde a 10% da largura disponível.

Essa implementação permite adaptar o espaçamento ao tamanho da tela, evitando depender exclusivamente de uma margem fixa.

### Estrutura visual

A página utiliza diferentes widgets para organizar e apresentar os elementos:

- `Scaffold` cria a estrutura básica da página.
- `SingleChildScrollView` permite a rolagem vertical quando a lista de personagens ultrapassa o espaço disponível na tela.
- `Column` organiza os elementos de cima para baixo.
- `crossAxisAlignment: CrossAxisAlignment.stretch` permite que os filhos ocupem a largura disponível.
- `BarraNavegacao()` reutiliza o menu de navegação do aplicativo.
- `SizedBox` cria espaços entre a barra, o título e a lista de personagens.
- `Padding` aplica margens laterais ao título e à área dos cartões.
- `Text` apresenta o título `LISTA DE PERSONAGENS`.
- `TextStyle` define a aparência dos textos, incluindo cor, tamanho e espessura da fonte.

## Geração dos cartões

Para apresentar todos os personagens sem precisar escrever manualmente cada cartão, o código utiliza `List.generate()`.

```dart
List.generate(personagens.length, (index) {
  return Padding(
    padding: EdgeInsets.only(
      bottom: index == personagens.length - 1 ? 24 : 38,
    ),
    child: CartaoPersonagem(personagem: personagens[index]),
  );
})
```

- `personagens.length` informa a quantidade de personagens cadastrados na lista.
- `List.generate(...)` cria automaticamente uma lista de widgets com a mesma quantidade de elementos.
- `index` representa a posição atual do personagem na lista, começando em zero.
- `personagens[index]` acessa o personagem correspondente à posição atual.
- `CartaoPersonagem(personagem: ...)` envia os dados do personagem para o widget responsável por construir seu cartão.
- `Padding` adiciona um espaçamento abaixo de cada cartão.

O operador ternário `condição ? valor1 : valor2` é utilizado para controlar o espaçamento inferior.

Nesse caso, o último cartão recebe 24 pixels de espaçamento, enquanto os demais recebem 38 pixels. Isso evita que o espaço após o último personagem seja tão grande quanto os espaços entre os cartões.

## Widget `CartaoPersonagem`

A classe `CartaoPersonagem` é responsável por construir a apresentação visual de cada personagem.

Ela recebe um objeto `Personagem` e utiliza suas propriedades para exibir as informações correspondentes.

- `final Personagem personagem` armazena o objeto que será apresentado.
- `required this.personagem` torna obrigatório o envio de um personagem ao criar o cartão.
- `Row` organiza a área reservada à imagem e as informações textuais lado a lado.
- `crossAxisAlignment: CrossAxisAlignment.start` alinha os elementos pelo início do eixo vertical.
- `Container(width: 83, height: 95, color: ...)` cria um espaço azul reservado à imagem do personagem.
- `SizedBox(width: 8)` cria uma separação horizontal entre o espaço da imagem e os textos.
- `Expanded` permite que a coluna de informações ocupe o espaço horizontal restante.
- `Column` organiza nome, subtítulo e descrição verticalmente.
- `Text` apresenta as informações recebidas do objeto `Personagem`.
- `TextStyle` define as características visuais dos textos.

### Exibição do subtítulo opcional

O subtítulo é apresentado somente quando o personagem possui essa informação.

```dart
if (personagem.subtitulo != null)
  Text(
    personagem.subtitulo!,
    style: const TextStyle(...),
  ),
```

Esse `if` é uma condição de coleção do Dart, permitindo adicionar um widget à lista de elementos da interface somente quando determinada condição é verdadeira.

A expressão `personagem.subtitulo != null` verifica se existe um subtítulo cadastrado.

O operador `!` informa ao Dart que o valor não é nulo naquele ponto do código, pois a condição anterior já verificou sua existência.

Dessa maneira, os personagens sem subtítulo não recebem um espaço desnecessário na interface.

## Por que essa implementação foi utilizada?

A utilização da classe `Personagem` permite organizar as informações de cada personagem em um único objeto, facilitando o cadastro e a manutenção dos dados.

A lista `personagens` centraliza os registros, enquanto `List.generate()` cria automaticamente os cartões de acordo com a quantidade de personagens cadastrados.

A separação entre `ListaPersonagensPage` e `CartaoPersonagem` dentro do mesmo arquivo também ajuda a organizar o código, deixando a construção geral da página independente da apresentação individual de cada personagem.

Essa estrutura reduz a repetição de código, mantém a apresentação visual padronizada e facilita a inclusão de novos personagens.

## Observação sobre as imagens

No código apresentado, a área à esquerda de cada cartão é apenas um `Container` colorido.

Não existe uma chamada a `Image.asset()` nessa parte da implementação. Portanto, o espaço funciona como uma área reservada para uma imagem, mas ainda não carrega imagens dos personagens.