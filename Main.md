# Arquivo principal — `main.dart`

## Finalidade

O arquivo `main.dart` é o ponto de entrada do aplicativo. Ele inicia a execução do Flutter e concentra as configurações gerais da aplicação, como título, tema visual, cor de fundo e tela inicial.

## Código analisado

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

## Explicação dos comandos e estruturas

### Imports

- `import 'package:flutter/material.dart';` importa os componentes do Material disponibilizados pelo Flutter. É por meio dessa biblioteca que o código utiliza classes como `MaterialApp`, `ThemeData`, `Colors` e `StatelessWidget`.
- `import 'paginas/blog_page.dart';` importa o arquivo que contém `BlogPage`, a tela definida como inicial. A separação permite manter a interface dessa página fora do arquivo de inicialização.

### Função `main()` e `runApp()`

- `void main()` declara a função principal do programa. É o ponto a partir do qual a execução começa.
- `runApp(const BlogApp())` entrega o widget raiz ao Flutter para que ele monte a interface. Sem essa chamada, o aplicativo não iniciaria sua árvore de widgets.
- `const BlogApp()` cria a instância do widget como constante, pois sua configuração inicial não precisa ser modificada durante a execução.

### Classe `BlogApp`

- `class BlogApp extends StatelessWidget` declara um widget sem estado interno mutável. Essa escolha é adequada porque o arquivo apenas define configurações gerais; não há nele uma informação que precise ser alterada por interação do usuário.
- `const BlogApp({super.key});` é o construtor da classe. `super.key` encaminha a chave opcional para a classe-base do Flutter, ajudando o framework a identificar widgets na árvore.
- `@override` indica que o método seguinte substitui uma implementação herdada.
- `Widget build(BuildContext context)` descreve os widgets que devem compor a interface. O `BuildContext` representa a posição desse widget na árvore e permite acessar informações do ambiente, como tema e tamanho da tela.

### `MaterialApp`

`MaterialApp` configura a estrutura geral de uma aplicação Flutter que utiliza os padrões visuais Material. Neste código, são definidas estas propriedades:

- `debugShowCheckedModeBanner: false`: oculta a faixa de modo de depuração no canto da tela. Isso deixa a apresentação visual mais limpa durante a execução de desenvolvimento.
- `title: 'Star Level'`: define o título utilizado pelo aplicativo em contextos compatíveis com a plataforma.
- `theme: ThemeData(...)`: concentra configurações visuais que podem ser compartilhadas pelas telas.
- `home: BlogPage()`: determina o widget que será exibido como página inicial.

### `ThemeData`

- `useMaterial3: true` ativa o padrão Material 3 nos componentes que utilizam esse sistema de design.
- `scaffoldBackgroundColor: Colors.black` define preto como cor de fundo padrão dos `Scaffold`, salvo quando uma tela informa outra cor.
- `fontFamily: 'fonte_pixelada_do_undertale_hahaha'` indica a família tipográfica personalizada que o aplicativo pretende utilizar. Para funcionar, a fonte precisa estar corretamente declarada no `pubspec.yaml` e disponível no projeto.

## Por que essa estrutura foi utilizada?

O arquivo mantém a inicialização e as configurações globais em um único lugar. Isso evita repetir o tema e o título em cada página e permite trocar a tela inicial ou ajustar a aparência geral sem precisar modificar todas as telas.

## Relação com a página inicial

A implementação da tela inicial está documentada em [Página do blog](Pagina-Blog). A propriedade `home: BlogPage()` faz com que essa tela apareça assim que o aplicativo é iniciado.