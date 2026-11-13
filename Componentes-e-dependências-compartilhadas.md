# Componentes e dependências compartilhadas

Esta página reúne componentes e modelos utilizados por mais de uma tela, além de registrar como os arquivos se relacionam.

## Barra de navegação

As páginas incluem o componente com:

```dart
const BarraNavegacao()
```

O código-fonte de `BarraNavegacao` foi disponibilizado e está documentado em [Componente da barra de navegação](Barra-de-Navegacao). Ele utiliza `PopupMenuButton`, `InkWell` e `Navigator` para permitir a troca entre as páginas. A reutilização evita duplicar o menu em cada tela.

## Modelo `Personagem`

A lista de personagens importa:

```dart
import '../modelos/personagem.dart';
```

O modelo declara os campos `nome`, `descricao` e `subtitulo` (opcional), além da lista constante `personagens`. Consulte [Modelo de personagem](Modelo-Personagem) para a explicação completa.

## Blog e artigo

`BlogPage` é definido como a tela inicial no `main.dart`. A página do blog utiliza a barra de navegação e contém um botão que abre `ArtigoGamificacaoPage` por meio de `Navigator.push`. Consulte [Página do blog](Blog) e [Artigo sobre gamificação](Artigo-Gamificacao).

## Assets

Os códigos utilizam imagens locais com `Image.asset(...)` e uma fonte personalizada na configuração do tema.

Para que esses recursos funcionem:

1. Os arquivos precisam existir nos caminhos usados pelo código.
2. As pastas/arquivos devem ser declarados na seção `flutter: assets:` do `pubspec.yaml`.
3. A fonte precisa ser declarada na seção `flutter: fonts:` do `pubspec.yaml`, com o mesmo nome de família utilizado em `fontFamily`.
4. Após alterar o `pubspec.yaml`, execute `flutter pub get` no diretório que contém esse arquivo.

Algumas imagens possuem tratamento de falha com `errorBuilder`; outras são carregadas diretamente. A documentação de cada página indica quando esse tratamento aparece.

## Imports relativos

Os imports iniciados por `../` partem da pasta do arquivo atual e sobem um nível antes de entrar na pasta indicada. Por exemplo, uma página dentro de `paginas/` utiliza `../componentes/` para acessar os componentes e `../modelos/` para acessar os modelos.

## Organização sugerida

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
