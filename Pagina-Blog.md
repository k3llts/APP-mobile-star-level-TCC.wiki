# Página do blog

## Finalidade

A página `BlogPage` apresenta uma linha do tempo com etapas do desenvolvimento do projeto Star Level. Também contém um bloco de destaque que direciona o visitante para um artigo sobre gamificação.

Ela é a tela inicial do aplicativo, pois o arquivo `main.dart` define `BlogPage()` na propriedade `home` do `MaterialApp`.

## Imports

```dart
import 'package:flutter/material.dart';
import '../componentes/barra_navegacao.dart';
import 'artigo_gamificacao_page.dart';
```

- `material.dart` disponibiliza os widgets e recursos visuais usados na tela, como `Scaffold`, `Column`, `Text`, `OutlinedButton` e `Navigator`.
- `barra_navegacao.dart` permite reutilizar a barra de navegação no topo da página.
- `artigo_gamificacao_page.dart` importa a tela que será aberta quando o visitante clicar no botão do artigo.

## Classe `BlogPage`

```dart
class BlogPage extends StatelessWidget {
  const BlogPage({super.key});
```

A classe estende `StatelessWidget` porque o conteúdo apresentado é estático: os textos e as seções já estão definidos no código e não são alterados por um estado interno da página. O construtor `const` permite criar o widget como constante quando seus argumentos também são constantes. `super.key` encaminha a chave opcional para a classe-base.

O método `build(BuildContext context)` descreve a interface que o Flutter deve montar.

## Estrutura geral da tela

- `Scaffold` fornece a estrutura básica da página. `backgroundColor: Colors.black` define o fundo preto.
- `SingleChildScrollView` permite rolar o conteúdo verticalmente caso ele seja maior que a área visível.
- `Column` organiza os elementos em sequência vertical.
- `crossAxisAlignment: CrossAxisAlignment.stretch` faz os filhos se estenderem horizontalmente quando possível.
- `BarraNavegacao()` inclui o menu compartilhado, evitando recriar a navegação nesta tela.
- `SizedBox(height: ...)` cria espaços verticais entre a barra, o título, os registros da linha do tempo e o bloco final.
- `Padding` com `EdgeInsets.symmetric(horizontal: 24)` cria margens laterais para o conteúdo do blog.

## Linha do tempo do desenvolvimento

A página possui quatro conjuntos de textos, cada um formado por título, data e descrição:

1. **Início do Desenvolvimento e Arquitetura** — registra a estruturação inicial do aplicativo Flutter e a organização da navegação e das pastas.
2. **Implementação de Controles e Otimização** — descreve a criação da página de controles e os ajustes de nitidez das imagens pixel art.
3. **Modelagem 3D e Integração no Unity** — registra o trabalho de modelagem e texturização no Blender e a integração com o jogo.
4. **Polimento e Acessibilidade da UI** — apresenta melhorias visuais e o suporte a imagens e GIFs.

Os registros foram escritos diretamente no `build()`, com widgets `Text` e espaçadores `SizedBox`. Por isso, são conteúdos estáticos, e a ordem de apresentação corresponde à ordem em que aparecem no código. As datas também são textos fixos, não datas geradas automaticamente.

### Formatação dos textos

Cada `Text` recebe um `TextStyle` para controlar a aparência:

- `color` define a cor da fonte.
- `fontSize` define o tamanho do texto.
- `fontWeight: FontWeight.bold` aplica negrito.
- `height` controla a altura das linhas e melhora a legibilidade de parágrafos.
- `textAlign: TextAlign.center` centraliza os títulos do bloco de destaque.

A cor `Color(0xFFB800E5)` é usada nas datas para manter a identidade visual roxa do aplicativo. O prefixo `0xFF` representa o canal alfa totalmente opaco no valor ARGB.

## Bloco de destaque de notícias e artigos

Um `Container` agrupa o título, a explicação, o botão e os ícones de redes sociais. Ele utiliza:

- `padding: EdgeInsets.all(24)` para criar espaço interno em todos os lados;
- `BoxDecoration` para configurar o fundo, os cantos e a borda;
- `BorderRadius.circular(12)` para arredondar os cantos;
- `Border.all(...)` para desenhar uma borda roxa de 2 pixels;
- `Column` para organizar o conteúdo verticalmente.

O fundo `Color(0xFF0A0A23)` foi escolhido para manter a aparência escura e retrô do site.

## Botão que abre o artigo

O botão utiliza `OutlinedButton`, escolhido por apresentar uma borda em vez de um preenchimento sólido. Seu estilo é configurado com `OutlinedButton.styleFrom(...)`:

- `side` define a borda branca e sua espessura;
- `shape` usa `RoundedRectangleBorder` para arredondar os cantos;
- `padding` define o espaço interno do botão.

O conteúdo do botão é uma `Column` com dois textos: a identificação `STAR LEVEL / TCC` e o destaque `O QUE É GAMIFICAÇÃO?`. O texto amarelo serve para chamar atenção para o tema do artigo.

### Navegação com `Navigator.push`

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

## Imagens decorativas de redes sociais

O rodapé do bloco utiliza `Row` para posicionar duas imagens lado a lado. Cada imagem fica dentro de um `Container` com borda e cantos arredondados e é carregada com `Image.asset`.

`width` e `height` definem o tamanho de 20 por 20 pixels, enquanto `FilterQuality.none` evita suavização da imagem, opção útil quando se deseja preservar a aparência pixelada.

**Importante:** no código enviado, os logotipos do Bluesky e do X são apenas imagens decorativas. Eles não estão envolvidos por `InkWell`, `GestureDetector` ou outro controle com ação de clique, portanto não abrem as redes sociais.

## Por que essa implementação foi utilizada?

A página reúne atualizações do desenvolvimento em uma sequência simples de ler, mantém a navegação padronizada com o componente compartilhado e oferece um caminho direto para um conteúdo complementar sobre gamificação. Os widgets de layout separam visualmente os registros e o bloco de destaque sem exigir uma estrutura de dados dinâmica para esse conteúdo fixo.

## Relação com outros arquivos

- A tela é inicializada em [Main](Main).
- A barra superior é explicada em [Barra de navegação](Barra-de-Navegacao).
- O botão do bloco especial abre [Artigo sobre gamificação](Artigo-Gamificacao).
