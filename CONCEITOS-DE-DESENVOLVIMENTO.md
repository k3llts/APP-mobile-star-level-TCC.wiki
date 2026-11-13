# CONCEITOS DE DESENVOLVIMENTO — STAR LEVEL

Esta página reúne a documentação técnica do aplicativo Star Level desenvolvido em Flutter. O conteúdo explica a finalidade dos arquivos, os principais widgets e comandos utilizados, a organização dos dados e o motivo de cada estrutura ter sido adotada.

## Conteúdo da página

1. [Arquivo principal — `main.dart`](#arquivo-principal-main-dart)
2. [Modelo de personagem](#modelo-de-personagem)
3. [Lista de personagens](#lista-de-personagens)
4. [Página de controles](#página-de-controles)
5. [Página de curiosidades](#página-de-curiosidades)
6. [Catálogo de produtos](#catálogo-de-produtos)
7. [Artigo sobre gamificação](#artigo-sobre-gamificação)
8. [Página do blog](#página-do-blog)
9. [Itens coletáveis](#itens-coletáveis)
10. [Página Sobre e integrantes](#página-sobre-e-integrantes)
11. [Componente da barra de navegação](#componente-da-barra-de-navegação)
12. [Componentes e dependências compartilhadas](#componentes-e-dependências-compartilhadas)

---

## Arquivo principal (main dart)

### Finalidade

O arquivo `main.dart` é o ponto de entrada do aplicativo. Ele inicia a execução do Flutter e concentra as configurações gerais da aplicação, como título, tema visual, cor de fundo e tela inicial.

### Código analisado

```dart
import 'package:flutter/material.dart';
import 'paginas/blog_page.dart';

void main() {
  runApp(const BlogApp());
}

class BlogApp extends StatelessWidget {
  const BlogApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Star Level',
      theme: ThemeData(
        useMaterial3: true,
        scaffoldBackgroundColor: Colors.black,
        fontFamily: 'fonte_pixelada_do_undertale_hahaha',
      ),
      home: BlogPage(),
    );
  }
}
```

### Explicação dos comandos e estruturas

#### Imports

- `import 'package:flutter/material.dart';` importa os componentes do Material disponibilizados pelo Flutter. É por meio dessa biblioteca que o código utiliza classes como `MaterialApp`, `ThemeData`, `Colors` e `StatelessWidget`.
- `import 'paginas/blog_page.dart';` importa o arquivo que contém `BlogPage`, a tela definida como inicial. A separação permite manter a interface dessa página fora do arquivo de inicialização.

#### Função `main()` e `runApp()`

- `void main()` declara a função principal do programa. É o ponto a partir do qual a execução começa.
- `runApp(const BlogApp())` entrega o widget raiz ao Flutter para que ele monte a interface. Sem essa chamada, o aplicativo não iniciaria sua árvore de widgets.
- `const BlogApp()` cria a instância do widget como constante, pois sua configuração inicial não precisa ser modificada durante a execução.

#### Classe `BlogApp`

- `class BlogApp extends StatelessWidget` declara um widget sem estado interno mutável. Essa escolha é adequada porque o arquivo apenas define configurações gerais; não há nele uma informação que precise ser alterada por interação do usuário.
- `const BlogApp({super.key});` é o construtor da classe. `super.key` encaminha a chave opcional para a classe-base do Flutter, ajudando o framework a identificar widgets na árvore.
- `@override` indica que o método seguinte substitui uma implementação herdada.
- `Widget build(BuildContext context)` descreve os widgets que devem compor a interface. O `BuildContext` representa a posição desse widget na árvore e permite acessar informações do ambiente, como tema e tamanho da tela.

#### `MaterialApp`

`MaterialApp` configura a estrutura geral de uma aplicação Flutter que utiliza os padrões visuais Material. Neste código, são definidas estas propriedades:

- `debugShowCheckedModeBanner: false`: oculta a faixa de modo de depuração no canto da tela. Isso deixa a apresentação visual mais limpa durante a execução de desenvolvimento.
- `title: 'Star Level'`: define o título utilizado pelo aplicativo em contextos compatíveis com a plataforma.
- `theme: ThemeData(...)`: concentra configurações visuais que podem ser compartilhadas pelas telas.
- `home: BlogPage()`: determina o widget que será exibido como página inicial.

#### `ThemeData`

- `useMaterial3: true` ativa o padrão Material 3 nos componentes que utilizam esse sistema de design.
- `scaffoldBackgroundColor: Colors.black` define preto como cor de fundo padrão dos `Scaffold`, salvo quando uma tela informa outra cor.
- `fontFamily: 'fonte_pixelada_do_undertale_hahaha'` indica a família tipográfica personalizada que o aplicativo pretende utilizar. Para funcionar, a fonte precisa estar corretamente declarada no `pubspec.yaml` e disponível no projeto.

### Por que essa estrutura foi utilizada?

O arquivo mantém a inicialização e as configurações globais em um único lugar. Isso evita repetir o tema e o título em cada página e permite trocar a tela inicial ou ajustar a aparência geral sem precisar modificar todas as telas.

### Relação com a página inicial

A implementação da tela inicial está documentada em [Página do blog](#pagina-do-blog). A propriedade `home: BlogPage()` faz com que essa tela apareça assim que o aplicativo é iniciado.

## Modelo de personagem

### Finalidade

O arquivo `personagem.dart` define a estrutura dos dados de cada personagem e fornece uma lista com os personagens apresentados na página `ListaPersonagensPage`.

A separação entre dados e interface permite cadastrar personagens no modelo e deixar a página responsável apenas por montar a apresentação visual.

### Classe `Personagem`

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
- `final String nome` guarda o nome do personagem. `final` impede que a propriedade receba outro valor depois de inicializada.
- `final String descricao` guarda o texto descritivo do personagem.
- `final String? subtitulo` guarda um subtítulo opcional. O `?` indica que o valor pode ser uma `String` ou `null`.
- `const Personagem(...)` define um construtor constante, adequado para registros cujos dados são conhecidos durante a compilação.
- `required` exige que `nome` e `descricao` sejam informados em cada instância.
- `this.nome`, `this.descricao` e `this.subtitulo` inicializam diretamente as propriedades com os argumentos recebidos.

O campo `subtitulo` não possui `required`, portanto pode ser omitido. Isso permite cadastrar personagens que possuem apenas nome e descrição.

### Lista `personagens`

```dart
const List<Personagem> personagens = [
  Personagem(
    nome: 'M.Genérico',
    descricao: '...',
  ),
];
```

`List<Personagem>` declara uma lista cujos elementos são objetos do tipo `Personagem`. O nome `personagens` é usado pela página que apresenta a lista.

A palavra `const` indica que a lista e seus elementos são constantes e não podem ser modificados durante a execução. Para incluir, remover ou alterar um cadastro, é necessário editar os dados no código e executar novamente o aplicativo.

Cada `Personagem(...)` representa um registro. A lista fornecida contém nove personagens: M.Genérico, M.Cliche, M.Obvio, Zé Birulilo, A Veja, Nerd Gamer, Hatsune Miku, Zoiudo e Kinomeko Neilo. Kinomeko Neilo é o registro que preenche o campo opcional `subtitulo`, com o texto em japonês `木野目湖内子`.

### Relação com `ListaPersonagensPage`

O arquivo da página importa o modelo com:

```dart
import '../modelos/personagem.dart';
```

Depois, percorre a coleção e envia cada registro para `CartaoPersonagem`.

- `personagens.length` informa a quantidade de registros.
- `personagens[index]` acessa o objeto na posição atual.
- `personagem.nome` e `personagem.descricao` fornecem os textos apresentados.
- `personagem.subtitulo` é exibido somente quando não é `null`.

A verificação `if (personagem.subtitulo != null)` na interface evita criar um `Text` vazio para os personagens que não possuem subtítulo. O operador `!` usado depois dessa verificação informa ao Dart que o valor não é nulo naquele ponto.

### Por que essa estrutura foi utilizada?

O modelo agrupa os dados relacionados a cada personagem em um único objeto, em vez de manter nomes, descrições e subtítulos em listas separadas. Isso reduz o risco de misturar informações de personagens diferentes e facilita a inclusão de novos registros. O campo opcional permite que a interface mostre subtítulos apenas quando eles existem.

## Lista de personagens

### Finalidade

A página `ListaPersonagensPage` apresenta os personagens em sequência. Cada registro mostra o nome, um subtítulo opcional e uma descrição.

### Imports

- `package:flutter/material.dart` fornece os widgets e recursos visuais usados na página.
- `../modelos/personagem.dart` importa o modelo `Personagem` e a lista `personagens`. A estrutura de dados e os registros estão explicados em [Modelo de personagem](#modelo-de-personagem).
- `../componentes/barra_navegacao.dart` importa a barra de navegação compartilhada.

### Widget `ListaPersonagensPage`

A classe estende `StatelessWidget` porque, no trecho fornecido, a tela apenas apresenta uma lista já carregada no código e não altera seu estado em resposta a interações.

#### Largura da tela

```dart
final largura = MediaQuery.sizeOf(context).width;
```

`MediaQuery.sizeOf(context)` obtém as dimensões disponíveis da tela por meio do contexto. `.width` seleciona a largura. O valor é usado para calcular a margem horizontal como `largura * 0.10`, ou seja, 10% da largura disponível.

Essa escolha adapta o espaçamento ao tamanho da tela, em vez de usar sempre uma margem fixa.

#### Estrutura visual

- `Scaffold` cria a estrutura base da página.
- `SingleChildScrollView` permite rolagem vertical quando a lista não cabe na tela.
- `Column` organiza os elementos de cima para baixo.
- `crossAxisAlignment: CrossAxisAlignment.stretch` faz os filhos ocuparem a largura disponível.
- `BarraNavegacao()` reutiliza o menu de navegação.
- `SizedBox` cria espaços entre a barra, o título e a lista.
- `Padding` aplica margens laterais ao título e à área da lista.
- `Text` exibe o título `LISTA DE PERSONAGENS`, centralizado e estilizado com `TextStyle`.

#### Geração dos cartões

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

- `personagens.length` informa quantos personagens existem na lista importada.
- `List.generate(...)` cria uma lista de widgets com a mesma quantidade de elementos.
- `index` é a posição atual, começando em zero.
- `personagens[index]` acessa o personagem daquela posição.
- `CartaoPersonagem(personagem: ...)` envia o objeto ao cartão que desenha seus dados.
- O operador ternário `condição ? valor1 : valor2` escolhe o espaçamento inferior. O último cartão recebe 24 pixels; os demais recebem 38 pixels. Isso evita um espaço final tão grande quanto os espaços entre os cartões.

### Widget `CartaoPersonagem`

Esse widget recebe um objeto `Personagem` e monta sua apresentação.

- `final Personagem personagem` guarda o objeto que será exibido.
- `required this.personagem` torna obrigatório o envio desse objeto.
- `Row` coloca a área reservada à imagem ao lado dos textos.
- `Container(width: 83, height: 95, color: ...)` cria um bloco azul que funciona como espaço visual reservado à imagem.
- `SizedBox(width: 8)` separa o bloco da coluna de textos.
- `Expanded` faz a coluna ocupar o espaço horizontal restante.
- `Column` organiza nome, subtítulo e descrição verticalmente.
- `Text` exibe os campos do modelo e `TextStyle` define a aparência de cada um.

#### Subtítulo opcional

```dart
if (personagem.subtitulo != null)
  Text(personagem.subtitulo!, ...)
```

Esse `if` dentro da lista de filhos é uma condição de coleção do Dart. O widget `Text` só é incluído quando o subtítulo existe.

O operador `!` afirma que `subtitulo` não é nulo naquele ponto, pois a condição anterior já verificou isso.

### Por que essa implementação foi utilizada?

O uso de um modelo `Personagem` permite armazenar os dados separadamente da interface. `List.generate` cria os cartões automaticamente com base na quantidade de elementos, enquanto `CartaoPersonagem` mantém uma apresentação padronizada.

### Observação sobre as imagens

No código enviado, a área à esquerda do cartão é apenas um `Container` colorido. Não há uma chamada a `Image.asset` nessa parte. Portanto, esta implementação reserva espaço para uma imagem, mas ainda não carrega a imagem do personagem.


### Modelo de dados

Para entender a declaração da classe `Personagem`, seus campos obrigatórios e opcionais e a lista de nove registros, consulte [Modelo de personagem](#modelo-de-personagem).

## Página de controles

### Finalidade

A página `ControlesPage` funciona como um manual de instruções. Ela explica quais teclas e botões são usados para movimentar o personagem, pular, levantar os braços, abrir o menu e interagir com objetos e com a lista de compras.

**Importante:** o código enviado apenas apresenta essas instruções na interface do Flutter. Ele não implementa a movimentação, o pulo, os braços, o menu ou as interações do jogo. A lógica dessas ações precisa estar implementada em outro código, provavelmente no próprio jogo.

### Estrutura geral

- `ControlesPage extends StatelessWidget` declara uma tela sem estado mutável no trecho fornecido.
- `Scaffold` fornece a estrutura da página.
- `SingleChildScrollView` permite acessar todas as instruções em telas com pouca altura.
- `Column` empilha a barra de navegação e o conteúdo.
- `crossAxisAlignment: CrossAxisAlignment.start` alinha o conteúdo ao início do eixo horizontal, deixando os textos justificados à esquerda.
- `BarraNavegacao()` inclui o componente de navegação compartilhado.
- `Center` centraliza o título `Lista de Controles`.
- `Padding(padding: EdgeInsets.all(20.0))` cria uma margem interna de 20 pixels em todos os lados do bloco de instruções.

### Organização das instruções

Cada seção segue um padrão: um `Text` para o nome do controle, um `SizedBox` para espaçamento e outro `Text` para explicar a função. Esse padrão foi escolhido para separar visualmente os assuntos e facilitar a leitura.

As seções presentes são:

| Seção | Informação apresentada |
|---|---|
| Movimentação | Teclas W, A, S e D para deslocar o jogador. |
| Pulo | Tecla Espaço, condicionado ao contato do jogador com o chão. |
| Braços | Botões esquerdo e direito do mouse para levantar os braços e alcançar objetos ou escalar obstáculos. |
| Menu | Tecla ESC para abrir o menu, com opções de configurações, retorno ao jogo e retorno ao título. |
| Interação com objetos | Tecla F para interagir com objetos que possuem essa mecânica. |
| Lista de compras | Tecla R para abrir a lista de itens necessários para concluir uma fase. |

### Imagens demonstrativas

As imagens animadas são carregadas com `Image.asset(...)` a partir da pasta `assets/imagens/`.

- `ClipRRect` aplica cantos arredondados ao recorte da imagem.
- `borderRadius: BorderRadius.circular(8)` define o raio do arredondamento.
- `width` e `height` definem uma área de 150 por 150 pixels.
- `BoxFit.contain` faz a imagem caber dentro do espaço, preservando sua proporção e evitando cortes.
- `FilterQuality.none` desativa a suavização da imagem. Essa configuração é útil para imagens em pixel art, pois ajuda a preservar bordas nítidas dos pixels quando a imagem é exibida.

### Por que essa implementação foi utilizada?

Uma página de instruções permite que o jogador consulte os comandos sem precisar iniciar o jogo para descobri-los. A separação por seções, os textos diretos e as animações demonstrativas ajudam a tornar os controles mais fáceis de entender.

### Recursos necessários

Os arquivos `ensinandoBotoes.gif` e `ensinando a pular.gif` precisam existir exatamente nos caminhos informados e estar declarados no `pubspec.yaml`. Nomes com espaços e letras maiúsculas/minúsculas devem corresponder ao nome real do arquivo.

## Página de curiosidades

### Finalidade

A classe `CuriosidadesPage` apresenta uma lista numerada de informações interessantes sobre personagens, referências e decisões relacionadas ao jogo.

### Lista de textos

Dentro do método `build()`, é declarada uma `List<String>` chamada `curiosidades`. Cada elemento da lista é uma curiosidade armazenada como texto.

`List<String>` significa uma lista cujos elementos são do tipo `String`. A lista foi usada porque as informações são sequenciais e podem ser percorridas para gerar os elementos visuais.

Como a lista é declarada dentro de `build()`, ela é criada novamente quando esse método é executado. Para uma lista pequena e estática como a apresentada, isso é simples de entender; se o conteúdo crescer ou precisar ser compartilhado, pode ser interessante movê-la para fora do método ou para um arquivo de dados.

### Estrutura da tela

- `Scaffold` fornece a estrutura básica da página.
- `SingleChildScrollView` permite rolar o conteúdo completo.
- `Column` organiza os elementos verticalmente.
- `BarraNavegacao()` inclui o menu reutilizado nas outras telas.
- `SizedBox(height: 20)` cria espaços entre a navegação, o título e a lista.
- `Text` exibe o título `Lista de Curiosidades`.

### Construção da lista com `ListView.builder`

```dart
ListView.builder(
  shrinkWrap: true,
  physics: const NeverScrollableScrollPhysics(),
  itemCount: curiosidades.length,
  itemBuilder: (context, index) {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 10),
      child: Text(
        '${index + 1}. ${curiosidades[index]}',
        style: const TextStyle(color: Colors.white, fontSize: 14),
      ),
    );
  },
)
```

- `ListView.builder` cria os itens da lista por meio de uma função construtora. É útil quando os elementos seguem o mesmo padrão e são gerados a partir de dados.
- `shrinkWrap: true` faz a lista ocupar a altura necessária para seus conteúdos, em vez de tentar ocupar todo o espaço disponível. Isso é importante porque ela está dentro de outro widget rolável.
- `NeverScrollableScrollPhysics()` desativa a rolagem própria do `ListView`. Assim, a rolagem fica sob responsabilidade do `SingleChildScrollView` externo, evitando duas áreas de rolagem concorrentes.
- `itemCount: curiosidades.length` informa quantos elementos devem ser construídos.
- `itemBuilder` é chamado para construir cada item.
- `context` fornece o contexto daquele widget na árvore.
- `index` informa a posição do item na lista, começando em zero.
- `Padding` aplica margens horizontais e verticais para separar as curiosidades.
- `curiosidades[index]` recupera o texto correspondente à posição atual.

#### Numeração automática

A expressão `'${index + 1}. ${curiosidades[index]}'` soma 1 ao índice porque o Dart começa a contar as posições a partir de zero, enquanto a numeração apresentada ao usuário começa em 1.

A interpolação `${...}` insere tanto o número quanto o texto da curiosidade na string exibida pelo `Text`.

### Por que essa implementação foi utilizada?

`ListView.builder` evita escrever manualmente um widget `Text` para cada curiosidade e permite que a lista seja ampliada apenas adicionando novos textos à coleção. O `SingleChildScrollView` externo mantém a página inteira rolável, enquanto `NeverScrollableScrollPhysics` impede que a lista interna dispute o gesto de rolagem.

## Catálogo de produtos

### Finalidade

A página `CatalogoProdutosPage` apresenta uma coleção de produtos fictícios relacionados ao universo do projeto, exibindo o nome, o preço, a descrição e a imagem de cada produto.

### Modelo `Produto`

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

### Lista `produtos`

A `const List<Produto> produtos` contém os cadastros dos produtos. Cada objeto informa seu nome e caminho de imagem. No código enviado, `descricao` e `preco` estão vazios (`''`) em todos os registros.

Como a lista é `const`, ela e seus elementos são constantes em tempo de compilação. Isso é adequado para um catálogo estático, cujos dados não são alterados durante a execução.

### Página `CatalogoProdutosPage`

A página estende `StatelessWidget`, pois apenas exibe os dados da lista.

- `Scaffold` cria a estrutura básica da tela.
- `backgroundColor: Colors.black` define o fundo preto.
- `SingleChildScrollView` permite rolagem quando há mais produtos do que cabem na altura da tela.
- `Column` organiza barra, título e cartões verticalmente.
- `BarraNavegacao()` reaproveita a navegação compartilhada.
- `Text` mostra o título da seção.
- `Padding` cria margens laterais e separação entre os cartões.

#### Criação dos cartões a partir dos dados

```dart
produtos.map((produto) {
  return Padding(
    padding: const EdgeInsets.only(bottom: 20),
    child: _CartaoProduto(produto: produto),
  );
}).toList()
```

`map()` percorre a lista e transforma cada `Produto` em um widget `_CartaoProduto`. `toList()` converte os resultados em uma lista que pode ser usada na propriedade `children` da `Column`.

### Widget `_CartaoProduto`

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

#### Tratamento de erro da imagem

A propriedade `errorBuilder` define o que será exibido caso a imagem não seja carregada. Nesse caso, o código mostra um `Container` escuro com o ícone `Icons.image_not_supported`.

Esse recurso é importante porque evita que a ausência de um arquivo de imagem resulte em um espaço sem explicação visual.

### Por que essa implementação foi utilizada?

A separação entre modelo, lista de produtos e cartão visual facilita a manutenção. Para inserir um produto, basta acrescentar um objeto à lista; o `map()` cria automaticamente o cartão correspondente.

### Ponto a completar

Como os campos `preco` e `descricao` estão vazios nos registros enviados, os `Text` correspondentes são criados, mas não exibem conteúdo visível. A equipe pode preencher esses campos ou condicionar a exibição dos widgets para que espaços vazios não apareçam no cartão.

## Artigo sobre gamificação

### Finalidade

A classe `ArtigoGamificacaoPage` apresenta um artigo explicativo sobre o conceito de gamificação e sua relação com o projeto Star Level. A tela é aberta pelo botão localizado no bloco de notícias da [página do blog](#página-do-blog).

### Importações

```dart
import 'package:flutter/material.dart';
import '../componentes/barra_navegacao.dart';
```

- `material.dart` fornece os widgets usados para estruturar e formatar a tela.
- `barra_navegacao.dart` permite inserir o componente de navegação compartilhado.

### Classe `ArtigoGamificacaoPage`

A classe estende `StatelessWidget` porque o artigo é composto por conteúdo estático. O construtor `const ArtigoGamificacaoPage({super.key})` permite instanciar a página como constante e encaminha a chave opcional à classe-base.

O método `build(BuildContext context)` retorna a árvore de widgets que forma a página.

### Estrutura da página

- `Scaffold` cria a estrutura básica da tela.
- `backgroundColor: Colors.black` define o fundo preto.
- `SingleChildScrollView` permite rolar o artigo quando o texto ultrapassa a altura da tela.
- `Column` organiza o conteúdo de cima para baixo.
- `crossAxisAlignment: CrossAxisAlignment.stretch` permite que os elementos ocupem a largura horizontal disponível.
- `BarraNavegacao()` reutiliza o menu do restante do aplicativo.
- `Padding` com margem horizontal de 24 pixels afasta o texto das bordas da tela.
- Outra `Column`, alinhada ao início, agrupa título, data e parágrafos do artigo.
- `SizedBox` cria separações verticais entre os elementos.

### Conteúdo e hierarquia visual

O título `Afinal, o que é gamificação?` recebe tamanho de fonte 26 e negrito para indicar o assunto principal. A data `Outubro de 2026` aparece em roxo, com tamanho 14 e peso seminegrito (`FontWeight.w600`).

Os três parágrafos explicam, respectivamente:

1. O que é gamificação e quais elementos de jogos podem ser aplicados em outras atividades.
2. Em quais áreas essa estratégia pode ser utilizada.
3. Como a Star Level explora a gamificação em experiências digitais.

Os parágrafos usam `TextStyle` com cor `Colors.white70`, tamanho 14 e `height: 1.5`. O valor de `height` aumenta a altura das linhas, deixando o texto mais confortável para leitura.

Os textos estão escritos diretamente nos widgets `Text`, em vez de serem carregados de um arquivo ou banco de dados. Isso é suficiente para um artigo fixo e curto, mas uma área de publicação com muitos artigos poderia utilizar modelos de dados e uma fonte de conteúdo separada.

### Por que essa implementação foi utilizada?

A página mantém o artigo independente do blog, facilitando sua leitura e organização. O uso de uma coluna, margens e espaçamentos cria uma hierarquia clara: primeiro o título, depois a data e, por fim, o corpo do texto. O `SingleChildScrollView` garante que todo o conteúdo continue acessível em telas menores.

### Navegação

A tela recebe o visitante por meio de `Navigator.push` chamado no botão do blog. Como essa navegação adiciona uma rota à pilha, a tela anterior permanece disponível para o comando de voltar da plataforma.

## Página do blog

### Finalidade

A página `BlogPage` apresenta uma linha do tempo com etapas do desenvolvimento do projeto Star Level. Também contém um bloco de destaque que direciona o visitante para um artigo sobre gamificação.

Ela é a tela inicial do aplicativo, pois o arquivo `main.dart` define `BlogPage()` na propriedade `home` do `MaterialApp`.

### Imports

```dart
import 'package:flutter/material.dart';
import '../componentes/barra_navegacao.dart';
import 'artigo_gamificacao_page.dart';
```

- `material.dart` disponibiliza os widgets e recursos visuais usados na tela, como `Scaffold`, `Column`, `Text`, `OutlinedButton` e `Navigator`.
- `barra_navegacao.dart` permite reutilizar a barra de navegação no topo da página.
- `artigo_gamificacao_page.dart` importa a tela que será aberta quando o visitante clicar no botão do artigo.

### Classe `BlogPage`

```dart
class BlogPage extends StatelessWidget {
  const BlogPage({super.key});
```

A classe estende `StatelessWidget` porque o conteúdo apresentado é estático: os textos e as seções já estão definidos no código e não são alterados por um estado interno da página. O construtor `const` permite criar o widget como constante quando seus argumentos também são constantes. `super.key` encaminha a chave opcional para a classe-base.

O método `build(BuildContext context)` descreve a interface que o Flutter deve montar.

### Estrutura geral da tela

- `Scaffold` fornece a estrutura básica da página. `backgroundColor: Colors.black` define o fundo preto.
- `SingleChildScrollView` permite rolar o conteúdo verticalmente caso ele seja maior que a área visível.
- `Column` organiza os elementos em sequência vertical.
- `crossAxisAlignment: CrossAxisAlignment.stretch` faz os filhos se estenderem horizontalmente quando possível.
- `BarraNavegacao()` inclui o menu compartilhado, evitando recriar a navegação nesta tela.
- `SizedBox(height: ...)` cria espaços verticais entre a barra, o título, os registros da linha do tempo e o bloco final.
- `Padding` com `EdgeInsets.symmetric(horizontal: 24)` cria margens laterais para o conteúdo do blog.

### Linha do tempo do desenvolvimento

A página possui quatro conjuntos de textos, cada um formado por título, data e descrição:

1. **Início do Desenvolvimento e Arquitetura** — registra a estruturação inicial do aplicativo Flutter e a organização da navegação e das pastas.
2. **Implementação de Controles e Otimização** — descreve a criação da página de controles e os ajustes de nitidez das imagens pixel art.
3. **Modelagem 3D e Integração no Unity** — registra o trabalho de modelagem e texturização no Blender e a integração com o jogo.
4. **Polimento e Acessibilidade da UI** — apresenta melhorias visuais e o suporte a imagens e GIFs.

Os registros foram escritos diretamente no `build()`, com widgets `Text` e espaçadores `SizedBox`. Por isso, são conteúdos estáticos, e a ordem de apresentação corresponde à ordem em que aparecem no código. As datas também são textos fixos, não datas geradas automaticamente.

#### Formatação dos textos

Cada `Text` recebe um `TextStyle` para controlar a aparência:

- `color` define a cor da fonte.
- `fontSize` define o tamanho do texto.
- `fontWeight: FontWeight.bold` aplica negrito.
- `height` controla a altura das linhas e melhora a legibilidade de parágrafos.
- `textAlign: TextAlign.center` centraliza os títulos do bloco de destaque.

A cor `Color(0xFFB800E5)` é usada nas datas para manter a identidade visual roxa do aplicativo. O prefixo `0xFF` representa o canal alfa totalmente opaco no valor ARGB.

### Bloco de destaque de notícias e artigos

Um `Container` agrupa o título, a explicação, o botão e os ícones de redes sociais. Ele utiliza:

- `padding: EdgeInsets.all(24)` para criar espaço interno em todos os lados;
- `BoxDecoration` para configurar o fundo, os cantos e a borda;
- `BorderRadius.circular(12)` para arredondar os cantos;
- `Border.all(...)` para desenhar uma borda roxa de 2 pixels;
- `Column` para organizar o conteúdo verticalmente.

O fundo `Color(0xFF0A0A23)` foi escolhido para manter a aparência escura e retrô do site.

### Botão que abre o artigo

O botão utiliza `OutlinedButton`, escolhido por apresentar uma borda em vez de um preenchimento sólido. Seu estilo é configurado com `OutlinedButton.styleFrom(...)`:

- `side` define a borda branca e sua espessura;
- `shape` usa `RoundedRectangleBorder` para arredondar os cantos;
- `padding` define o espaço interno do botão.

O conteúdo do botão é uma `Column` com dois textos: a identificação `STAR LEVEL / TCC` e o destaque `O QUE É GAMIFICAÇÃO?`. O texto amarelo serve para chamar atenção para o tema do artigo.

#### Navegação com `Navigator.push`

```dart
onPressed: () {
  Navigator.push(
    context,
    MaterialPageRoute(
      builder: (context) => const ArtigoGamificacaoPage(),
    ),
  );
}
```

Quando o botão é pressionado, `onPressed` executa a função. `Navigator.push` coloca uma nova rota sobre a rota atual, e `MaterialPageRoute` define a transição para `ArtigoGamificacaoPage`. O `context` identifica a posição da tela na árvore de widgets e permite localizar o navegador. Como foi usado `push`, a página do blog permanece na pilha de navegação e pode ser reencontrada ao voltar.

### Imagens decorativas de redes sociais

O rodapé do bloco utiliza `Row` para posicionar duas imagens lado a lado. Cada imagem fica dentro de um `Container` com borda e cantos arredondados e é carregada com `Image.asset`.

`width` e `height` definem o tamanho de 20 por 20 pixels, enquanto `FilterQuality.none` evita suavização da imagem, opção útil quando se deseja preservar a aparência pixelada.

**Importante:** no código enviado, os logotipos do Bluesky e do X são apenas imagens decorativas. Eles não estão envolvidos por `InkWell`, `GestureDetector` ou outro controle com ação de clique, portanto não abrem as redes sociais.

### Por que essa implementação foi utilizada?

A página reúne atualizações do desenvolvimento em uma sequência simples de ler, mantém a navegação padronizada com o componente compartilhado e oferece um caminho direto para um conteúdo complementar sobre gamificação. Os widgets de layout separam visualmente os registros e o bloco de destaque sem exigir uma estrutura de dados dinâmica para esse conteúdo fixo.

### Relação com outros arquivos

- A tela é inicializada em [Arquivo principal](#arquivo-principal-main-dart).
- A barra superior é explicada em [Barra de navegação](#componente-da-barra-de-navegacao).
- O botão do bloco especial abre [Artigo sobre gamificação](#artigo-sobre-gamificacao).

## Itens coletáveis

### Finalidade

A página `ItensColetaveisPage` apresenta os objetos coletáveis do jogo, mostrando o nome, a descrição, a qualidade e uma imagem de cada item.

### Modelo `ItemColetavel`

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

### Lista `itensColetaveis`

A lista contém os objetos `ItemColetavel` cadastrados. Cada elemento informa nome, descrição, qualidade e caminho da imagem.

O tipo foi declarado como `final List<ItemColetavel>`. Isso impede que a variável `itensColetaveis` passe a apontar para outra lista, mas **não torna a lista imutável**: seus elementos ainda poderiam ser adicionados ou removidos. Como os dados mostrados são estáticos no código fornecido, uma lista `const` também seria uma opção caso não exista intenção de modificá-la durante a execução.

### Página `ItensColetaveisPage`

A classe estende `StatelessWidget`, pois o trecho não possui estado mutável. Os itens são apresentados a partir da lista declarada no arquivo.

- `Scaffold` fornece a estrutura básica da tela.
- `backgroundColor: Colors.black` define o fundo preto desta página explicitamente.
- `SingleChildScrollView` habilita a rolagem do conteúdo.
- `Column` empilha barra de navegação, título e cartões.
- `crossAxisAlignment: CrossAxisAlignment.stretch` permite que os elementos ocupem a largura disponível.
- `BarraNavegacao()` mantém a navegação consistente com outras páginas.
- `Text` apresenta o título da seção.
- `Padding` cria margens laterais e espaçamento inferior nos cartões.

#### Transformação da lista em cartões

```dart
itensColetaveis.map((item) {
  return Padding(
    padding: const EdgeInsets.only(bottom: 20),
    child: _CartaoItemColetavel(item: item),
  );
}).toList()
```

`map()` percorre a lista e transforma cada item em um cartão. `item` é o elemento atual. `toList()` transforma o resultado em uma lista de widgets para ser usada em `Column.children`.

### Widget `_CartaoItemColetavel`

O sublinhado inicial indica que o widget é privado ao arquivo. Ele recebe um `ItemColetavel` obrigatório e monta o cartão de apresentação.

#### Cartão e layout

- `Container` agrupa o conteúdo e aplica preenchimento interno.
- `BoxDecoration` define o fundo cinza-escuro, os cantos arredondados e a borda roxa.
- `Row` posiciona imagem e informações lado a lado.
- `crossAxisAlignment: CrossAxisAlignment.start` alinha os elementos pelo topo.
- `ClipRRect` recorta a imagem com cantos arredondados.
- `SizedBox(width: 16)` separa a imagem dos textos.
- `Expanded` faz a coluna de informações usar o espaço restante da linha.
- `Column` empilha nome, qualidade e descrição.

#### Carregamento e tratamento de erro da imagem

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

#### Qualidade do item

A qualidade é exibida em um `Container` menor, com fundo roxo translúcido, borda e cantos arredondados. A expressão:

```dart
'Qualidade: ${item.qualidade}'
```

usa interpolação de strings (`${...}`) para inserir o valor do objeto no texto. Assim, cada cartão mostra sua própria qualidade sem precisar de textos fixos diferentes.

`Color(0xFFB800E5).withOpacity(0.2)` cria uma versão da cor roxa com 20% de opacidade para o fundo do marcador.

### Por que essa implementação foi utilizada?

O modelo concentra os dados de cada item, e o cartão reutilizável garante que todos sejam exibidos no mesmo padrão. O uso de `map()` torna simples ampliar a lista: novos itens podem ser incluídos nos dados e serão apresentados automaticamente.

## Página Sobre e integrantes

### Finalidade

A página `SobrePage` apresenta a empresa fictícia/equipe **Star Level**, um texto institucional e os integrantes do TCC, incluindo nome, função, descrição e imagem.

### Modelo de dados: `Integrante`

```dart
class Integrante {
  final String nome;
  final String cargo;
  final String descricao;
  final String? caminhoImagem;

  const Integrante({
    required this.nome,
    required this.cargo,
    required this.descricao,
    this.caminhoImagem,
  });
}
```

- `class Integrante` cria um modelo para representar uma pessoa da equipe. Em vez de trabalhar com vários valores separados, cada integrante é agrupado em um único objeto.
- `final` indica que o valor de cada propriedade só pode ser atribuído uma vez, durante a criação do objeto.
- `String` define que o campo armazena texto.
- `String? caminhoImagem` permite que o caminho seja uma `String` ou `null`. Isso é útil quando um integrante não possui imagem cadastrada.
- `const Integrante(...)` permite criar objetos constantes quando todos os valores são conhecidos antecipadamente.
- `required` exige que `nome`, `cargo` e `descricao` sejam informados ao criar um integrante. `caminhoImagem` é opcional porque não possui `required`.

### Lista `integrantes`

A lista `const List<Integrante> integrantes` reúne os objetos que serão exibidos na página. Cada chamada a `Integrante(...)` cadastra uma pessoa com seus dados.

A lista foi utilizada para separar o conteúdo dos elementos visuais. Para adicionar ou remover uma pessoa, basta alterar os dados da lista, sem criar manualmente um cartão novo para cada integrante.

### Construção da página: `SobrePage`

- `class SobrePage extends StatelessWidget` define a página como um widget sem estado mutável próprio. O conteúdo apresentado é estático no código fornecido.
- `Scaffold` fornece a estrutura básica de uma tela Flutter.
- `SingleChildScrollView` permite rolar a página quando a soma dos conteúdos ultrapassa a altura disponível.
- `Column` organiza os elementos verticalmente.
- `crossAxisAlignment: CrossAxisAlignment.stretch` faz os filhos da coluna ocuparem a largura disponível, quando possível.
- `const BarraNavegacao()` inclui o componente de navegação compartilhado no topo.
- `SizedBox(height: ...)` cria espaçamento vertical entre seções. Foi usado para controlar a separação visual sem inserir elementos decorativos desnecessários.
- `Text` apresenta títulos e textos institucionais.
- `textAlign: TextAlign.center` centraliza os títulos.
- `TextStyle` concentra propriedades de formatação, como cor, tamanho, peso da fonte e altura entre linhas.

### Cartão do texto institucional

O `Padding` aplica margens internas/externas ao conteúdo, conforme o widget em que é colocado. `EdgeInsets.symmetric(horizontal: 20)` aplica espaçamento horizontal igual nos dois lados.

O `Container` agrupa o texto e permite configurar dimensões, espaçamento e decoração. Nesse caso:

- `padding: EdgeInsets.all(20)` cria espaço interno em todos os lados.
- `BoxDecoration` define a aparência do cartão.
- `color: Color(0xFF1E1E1E)` usa uma cor hexadecimal em formato ARGB, com fundo cinza muito escuro.
- `BorderRadius.circular(12)` arredonda os cantos.
- `Border.all(...)` desenha uma borda roxa com espessura de 1,5.

O texto usa `\n\n` para separar parágrafos. Isso mantém o conteúdo em um único widget `Text`, mas cria intervalos visuais entre os trechos.

### Exibição da lista de integrantes

```dart
integrantes.map((integrante) {
  return Padding(
    padding: const EdgeInsets.only(bottom: 20),
    child: _CartaoIntegrante(integrante: integrante),
  );
}).toList()
```

- `map()` percorre cada elemento da lista e transforma cada `Integrante` em um widget.
- `integrante` representa o item atual durante a iteração.
- `_CartaoIntegrante(...)` cria o cartão correspondente àquela pessoa.
- `Padding` adiciona espaço abaixo de cada cartão.
- `toList()` converte o resultado da transformação em uma lista, formato esperado pela propriedade `children` da `Column`.

Essa abordagem evita repetir o mesmo bloco de interface para cada pessoa e mantém todos os cartões com a mesma estrutura.

### Widget `_CartaoIntegrante`

O sublinhado inicial em `_CartaoIntegrante` indica que a classe é privada à biblioteca/arquivo Dart em que foi declarada. Ela foi separada da página principal para que a construção de cada cartão fique isolada e reutilizável dentro desse arquivo.

- `final Integrante integrante` recebe os dados da pessoa que será exibida.
- `required this.integrante` obriga quem cria o cartão a fornecer um integrante.
- `Container` cria o cartão, com preenchimento interno, fundo escuro e borda.
- `Row` organiza a imagem e as informações lado a lado.
- `CrossAxisAlignment.start` alinha os filhos no início do eixo vertical, deixando a imagem e os textos alinhados pelo topo.
- `Expanded` permite que a coluna de textos ocupe o espaço restante da linha, evitando que ela ultrapasse a largura disponível.

#### Imagem opcional e operador `!`

A expressão `integrante.caminhoImagem != null` verifica se existe um caminho de imagem.

- Quando existe, `ClipRRect` recorta a imagem com cantos arredondados e `Image.asset(...)` carrega o arquivo local.
- O operador `!` em `integrante.caminhoImagem!` informa ao Dart que, naquele ramo da condição, o valor não é nulo. A verificação anterior é o que torna essa afirmação coerente.
- `BoxFit.cover` preenche o espaço da imagem, podendo cortar uma parte dela para manter o preenchimento.
- Quando o caminho é nulo, aparece `Icon(Icons.person, ...)`, usado como imagem substituta.

Os textos usam as propriedades do objeto recebido (`integrante.nome`, `integrante.cargo` e `integrante.descricao`), de modo que o mesmo cartão atende a todos os integrantes.

### Por que essa implementação foi utilizada?

O modelo `Integrante` organiza os dados; a lista centraliza os cadastros; e `_CartaoIntegrante` padroniza a apresentação. Isso reduz repetição e facilita atualizar as informações da equipe.

### Recursos necessários

Os caminhos em `caminhoImagem` apontam para arquivos locais. As imagens precisam existir nos caminhos indicados e as pastas correspondentes precisam estar declaradas como assets no `pubspec.yaml`.

## Componente da barra de navegação

### Finalidade

O arquivo `barra_navegacao.dart` define o widget reutilizável `BarraNavegacao`. Ele apresenta a navegação superior do aplicativo Star Level e permite acessar o blog, páginas relacionadas ao jogo, o catálogo e a página Sobre.

O componente é reutilizado por várias páginas. Isso evita implementar um menu diferente em cada tela e mantém a navegação visualmente consistente.

### Imports

```dart
import 'package:flutter/material.dart';
import '../paginas/lista_personagens_page.dart';
import '../paginas/catalogo_produtos_page.dart';
import '../paginas/itens_coletaveis_page.dart';
import '../paginas/controles_page.dart';
import '../paginas/curiosidades_page.dart';
import '../paginas/sobre_page.dart';
import '../paginas/blog_page.dart';
```

O primeiro import disponibiliza os widgets e recursos do Material. Os demais importam as páginas que podem ser abertas pela barra. A classe precisa conhecer essas telas para criar suas instâncias nas funções de navegação.

### Widget `BarraNavegacao`

A classe estende `StatelessWidget` porque, no código fornecido, a barra não mantém estado próprio: ela apenas apresenta opções e responde aos eventos de toque chamando o navegador.

No método `build()`:

- `Container` cria a faixa superior.
- `height: 63` define sua altura.
- `padding: EdgeInsets.symmetric(horizontal: 12)` cria margens internas laterais.
- `color: Color.fromARGB(255, 56, 56, 56)` define o fundo cinza escuro.
- `Row` organiza os elementos horizontalmente.
- `Spacer()` ocupa o espaço livre antes dos links, empurrando o conjunto de opções para a direita.
- `SizedBox(width: 15)` cria separação horizontal entre os elementos.

### Link Blog com `InkWell`

```dart
InkWell(
  onTap: () {
    Navigator.pushReplacement(
      context,
      MaterialPageRoute(builder: (context) => BlogPage()),
    );
  },
  child: const _LinkNavegacao(texto: 'Blog'),
)
```

`InkWell` transforma seu filho em uma área que responde ao toque. `onTap` é a função executada quando o visitante clica no link. Nesse caso, o `Navigator.pushReplacement` substitui a rota atual por `BlogPage`.

Foi usado `pushReplacement` em vez de `push` para não manter a tela anterior na pilha de navegação quando o usuário troca de seção pelo menu. Isso evita acumular várias páginas de navegação como se cada troca fosse uma nova etapa independente.

### Menu suspenso Jogos

O menu é implementado com `PopupMenuButton<String>`. O tipo `String` indica que cada opção selecionável retorna um texto identificador.

Propriedades principais:

- `offset: Offset(0, 50)` desloca o menu suspenso em relação ao botão.
- `color` define o fundo preto do menu.
- `child` define a aparência do controle fechado: um `Row` com o texto `Jogos` e um ícone de seta.
- `itemBuilder` constrói as opções que aparecem quando o menu é aberto.
- `onSelected` recebe o identificador da opção escolhida e chama `_navegarPara(context, value)`.

#### Itens do menu

O `itemBuilder` retorna uma lista de `PopupMenuEntry<String>`:

- `PopupMenuItem<String>(enabled: false, ...)` apresenta `Timmy Build Your Dates` como cabeçalho. Como `enabled` está em `false`, essa linha não funciona como opção selecionável.
- `PopupMenuDivider(height: 1)` desenha uma separação entre o cabeçalho e as opções.
- Os demais `PopupMenuItem<String>` são opções selecionáveis. A propriedade `value` identifica a tela que deve ser aberta.

| Texto da opção | `value` enviado |
|---|---|
| Lista de Personagens | `personagens` |
| Catálogo de Produtos | `produtos` |
| Itens Coletáveis | `itens` |
| Lista de Controles | `controles` |
| Lista de Curiosidades | `curiosidades` |

`Padding` com `EdgeInsets.only(left: 12.0)` recua os textos das opções, criando uma hierarquia visual em relação ao cabeçalho.

### Função `_navegarPara`

```dart
void _navegarPara(BuildContext context, String value) {
  Widget proximaTela;
  if (value == 'produtos') {
    proximaTela = const CatalogoProdutosPage();
  } else if (value == 'itens') {
    proximaTela = const ItensColetaveisPage();
  } else if (value == 'controles') {
    proximaTela = const ControlesPage();
  } else if (value == 'curiosidades') {
    proximaTela = const CuriosidadesPage();
  } else {
    proximaTela = const ListaPersonagensPage();
  }

  Navigator.pushReplacement(
    context,
    MaterialPageRoute(builder: (context) => proximaTela),
  );
}
```

A função recebe o `BuildContext` necessário para navegar e o `String value` que identifica a opção escolhida.

- `Widget proximaTela` declara uma variável que armazenará a página de destino.
- A sequência de `if` e `else if` compara o identificador com cada opção conhecida.
- `proximaTela` recebe a instância da página correspondente.
- O `else` final abre `ListaPersonagensPage` para qualquer valor que não corresponda às quatro opções anteriores. Como a lista atual contém `personagens` como a opção restante, esse caminho atende ao item de personagens.
- `Navigator.pushReplacement` substitui a rota atual pela tela selecionada.
- `MaterialPageRoute` cria a rota que será apresentada pelo Navigator.

O uso de `const` ao criar as páginas é possível porque as classes correspondentes possuem construtores constantes e não recebem dados variáveis nesse momento.

### Link Sobre

Assim como o link Blog, o link Sobre está dentro de um `InkWell`. Ao ser clicado, executa `Navigator.pushReplacement` e apresenta `SobrePage`.

### Texto Produtos: observação importante

O código contém `const _LinkNavegacao(texto: 'Produtos')`, mas esse widget não está dentro de `InkWell` e não possui `onTap`. Portanto, ele aparece visualmente na barra, porém **não navega para o catálogo quando clicado**. O catálogo pode ser acessado pela opção `Catálogo de Produtos` do menu suspenso Jogos, que envia o valor `produtos`.

Se a intenção for fazer o link superior também abrir o catálogo, será necessário envolvê-lo em um controle interativo e configurar a navegação correspondente.

### Widget privado `_LinkNavegacao`

```dart
class _LinkNavegacao extends StatelessWidget {
  final String texto;
  const _LinkNavegacao({required this.texto});
```

O sublinhado no início do nome indica que a classe é privada à biblioteca Dart deste arquivo. Ela recebe um texto obrigatório e o apresenta sempre com a mesma aparência.

- `final String texto` guarda o rótulo do link.
- `required this.texto` exige que o texto seja informado no construtor.
- `Text` desenha o rótulo na tela.
- `TextStyle` define a cor roxa, o tamanho 14 e o peso `FontWeight.w600`.

Esse pequeno widget evita repetir a mesma configuração de fonte e cor nos diferentes itens da barra.

### Por que essa implementação foi utilizada?

A barra centraliza o acesso às páginas mais importantes e é compartilhada por diferentes telas. `PopupMenuButton` agrupa as páginas relacionadas ao jogo sem ocupar espaço com todos os links ao mesmo tempo. `InkWell` fornece áreas clicáveis, enquanto `Navigator` e `MaterialPageRoute` realizam a troca de telas.

### Observação de arquitetura

`BarraNavegacao` importa `BlogPage`, e `BlogPage` também importa `BarraNavegacao`. Isso cria uma dependência nos dois sentidos entre os arquivos. O Dart permite organizar bibliotecas com imports relacionados, mas esse acoplamento pode dificultar a manutenção. Em uma evolução do projeto, uma configuração centralizada de rotas ou uma camada própria de navegação pode reduzir essa dependência direta.

## Componentes e dependências compartilhadas

Esta página reúne componentes e modelos utilizados por mais de uma tela, além de registrar como os arquivos se relacionam.

### Barra de navegação

As páginas incluem o componente com:

```dart
const BarraNavegacao()
```

O código-fonte de `BarraNavegacao` foi disponibilizado e está documentado em [Componente da barra de navegação](#componente-da-barra-de-navegacao). Ele utiliza `PopupMenuButton`, `InkWell` e `Navigator` para permitir a troca entre as páginas. A reutilização evita duplicar o menu em cada tela.

### Modelo `Personagem`

A lista de personagens importa:

```dart
import '../modelos/personagem.dart';
```

O modelo declara os campos `nome`, `descricao` e `subtitulo` (opcional), além da lista constante `personagens`. Consulte [Modelo de personagem](#modelo-de-personagem) para a explicação completa.

### Blog e artigo

`BlogPage` é definido como a tela inicial no `main.dart`. A página do blog utiliza a barra de navegação e contém um botão que abre `ArtigoGamificacaoPage` por meio de `Navigator.push`. Consulte [Página do blog](#pagina-do-blog) e [Artigo sobre gamificação](#artigo-sobre-gamificacao).

### Assets

Os códigos utilizam imagens locais com `Image.asset(...)` e uma fonte personalizada na configuração do tema.

Para que esses recursos funcionem:

1. Os arquivos precisam existir nos caminhos usados pelo código.
2. As pastas/arquivos devem ser declarados na seção `flutter: assets:` do `pubspec.yaml`.
3. A fonte precisa ser declarada na seção `flutter: fonts:` do `pubspec.yaml`, com o mesmo nome de família utilizado em `fontFamily`.
4. Após alterar o `pubspec.yaml`, execute `flutter pub get` no diretório que contém esse arquivo.

Algumas imagens possuem tratamento de falha com `errorBuilder`; outras são carregadas diretamente. A documentação de cada página indica quando esse tratamento aparece.

### Imports relativos

Os imports iniciados por `../` partem da pasta do arquivo atual e sobem um nível antes de entrar na pasta indicada. Por exemplo, uma página dentro de `paginas/` utiliza `../componentes/` para acessar os componentes e `../modelos/` para acessar os modelos.

### Organização sugerida

A árvore abaixo é uma referência construída com base nos caminhos e nomes dos arquivos apresentados. Confirme os nomes reais no repositório antes de usar esta estrutura como inventário definitivo.

```text
lib/
├── main.dart
├── paginas/
│   ├── blog_page.dart
│   ├── artigo_gamificacao_page.dart
│   ├── sobre_page.dart
│   ├── lista_personagens_page.dart
│   ├── itens_coletaveis_page.dart
│   ├── curiosidades_page.dart
│   ├── controles_page.dart
│   └── catalogo_produtos_page.dart
├── componentes/
│   └── barra_navegacao.dart
└── modelos/
    └── personagem.dart
```

---

## Considerações finais

A estrutura documentada separa a inicialização do aplicativo, os modelos de dados, os componentes reutilizáveis e as páginas responsáveis por apresentar as informações. Essa organização facilita a leitura do código, reduz a repetição de elementos visuais e torna mais simples manter ou ampliar o projeto.

As explicações foram elaboradas com base nos trechos de código apresentados pela equipe. Arquivos não fornecidos integralmente, como configurações completas do `pubspec.yaml` ou a implementação interna do jogo, não são descritos como se tivessem sido analisados.
