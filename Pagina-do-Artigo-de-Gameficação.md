# Artigo sobre gamificação

## Finalidade

A classe `ArtigoGamificacaoPage` apresenta um artigo explicativo sobre o conceito de gamificação e sua relação com o projeto Star Level. A tela é aberta pelo botão localizado no bloco de notícias da [página do blog](Pagina-Blog).

***

<img width="496" height="556" alt="Captura de tela 2026-11-17 203725" src="https://github.com/user-attachments/assets/439a9295-50e8-418e-ae0e-2f5b2ab16f24" />

***

## Importações

```dart
import 'package:flutter/material.dart';
import '../componentes/barra_navegacao.dart';
```

- `material.dart` fornece os widgets usados para estruturar e formatar a tela.
- `barra_navegacao.dart` permite inserir o componente de navegação compartilhado.

## Classe `ArtigoGamificacaoPage`

A classe estende `StatelessWidget` porque o artigo é composto por conteúdo estático. O construtor `const ArtigoGamificacaoPage({super.key})` permite instanciar a página como constante e encaminha a chave opcional à classe-base.

O método `build(BuildContext context)` retorna a árvore de widgets que forma a página.

## Estrutura da página

- `Scaffold` cria a estrutura básica da tela.
- `backgroundColor: Colors.black` define o fundo preto.
- `SingleChildScrollView` permite rolar o artigo quando o texto ultrapassa a altura da tela.
- `Column` organiza o conteúdo de cima para baixo.
- `crossAxisAlignment: CrossAxisAlignment.stretch` permite que os elementos ocupem a largura horizontal disponível.
- `BarraNavegacao()` reutiliza o menu do restante do aplicativo.
- `Padding` com margem horizontal de 24 pixels afasta o texto das bordas da tela.
- Outra `Column`, alinhada ao início, agrupa título, data e parágrafos do artigo.
- `SizedBox` cria separações verticais entre os elementos.

## Conteúdo e hierarquia visual

O título `Afinal, o que é gamificação?` recebe tamanho de fonte 26 e negrito para indicar o assunto principal. A data `Outubro de 2026` aparece em roxo, com tamanho 14 e peso seminegrito (`FontWeight.w600`).

Os três parágrafos explicam, respectivamente:

1. O que é gamificação e quais elementos de jogos podem ser aplicados em outras atividades.
2. Em quais áreas essa estratégia pode ser utilizada.
3. Como a Star Level explora a gamificação em experiências digitais.

Os parágrafos usam `TextStyle` com cor `Colors.white70`, tamanho 14 e `height: 1.5`. O valor de `height` aumenta a altura das linhas, deixando o texto mais confortável para leitura.

Os textos estão escritos diretamente nos widgets `Text`, em vez de serem carregados de um arquivo ou banco de dados. Isso é suficiente para um artigo fixo e curto, mas uma área de publicação com muitos artigos poderia utilizar modelos de dados e uma fonte de conteúdo separada.

## Por que essa implementação foi utilizada?

A página mantém o artigo independente do blog, facilitando sua leitura e organização. O uso de uma coluna, margens e espaçamentos cria uma hierarquia clara: primeiro o título, depois a data e, por fim, o corpo do texto. O `SingleChildScrollView` garante que todo o conteúdo continue acessível em telas menores.

## Navegação

A tela recebe o visitante por meio de `Navigator.push` chamado no botão do blog. Como essa navegação adiciona uma rota à pilha, a tela anterior permanece disponível para o comando de voltar da plataforma.