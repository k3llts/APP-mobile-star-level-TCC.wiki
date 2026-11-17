# Página de controles

## Finalidade

A página `ControlesPage` funciona como um manual de instruções. Ela explica quais teclas e botões são usados para movimentar o personagem, pular, levantar os braços, abrir o menu e interagir com objetos e com a lista de compras.

***

<img width="497" height="629" alt="Captura de tela 2026-11-17 203940" src="https://github.com/user-attachments/assets/f55091e0-ddf6-4a24-945a-d0b3f58f5a75" />

***

**Importante:** o código enviado apenas apresenta essas instruções na interface do Flutter. Ele não implementa a movimentação, o pulo, os braços, o menu ou as interações do jogo. A lógica dessas ações precisa estar implementada em outro código, provavelmente no próprio jogo.

## Estrutura geral

- `ControlesPage extends StatelessWidget` declara uma tela sem estado mutável no trecho fornecido.
- `Scaffold` fornece a estrutura da página.
- `SingleChildScrollView` permite acessar todas as instruções em telas com pouca altura.
- `Column` empilha a barra de navegação e o conteúdo.
- `crossAxisAlignment: CrossAxisAlignment.start` alinha o conteúdo ao início do eixo horizontal, deixando os textos justificados à esquerda.
- `BarraNavegacao()` inclui o componente de navegação compartilhado.
- `Center` centraliza o título `Lista de Controles`.
- `Padding(padding: EdgeInsets.all(20.0))` cria uma margem interna de 20 pixels em todos os lados do bloco de instruções.

## Organização das instruções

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

## Imagens demonstrativas

As imagens animadas são carregadas com `Image.asset(...)` a partir da pasta `assets/imagens/`.

- `ClipRRect` aplica cantos arredondados ao recorte da imagem.
- `borderRadius: BorderRadius.circular(8)` define o raio do arredondamento.
- `width` e `height` definem uma área de 150 por 150 pixels.
- `BoxFit.contain` faz a imagem caber dentro do espaço, preservando sua proporção e evitando cortes.
- `FilterQuality.none` desativa a suavização da imagem. Essa configuração é útil para imagens em pixel art, pois ajuda a preservar bordas nítidas dos pixels quando a imagem é exibida.

## Por que essa implementação foi utilizada?

Uma página de instruções permite que o jogador consulte os comandos sem precisar iniciar o jogo para descobri-los. A separação por seções, os textos diretos e as animações demonstrativas ajudam a tornar os controles mais fáceis de entender.

## Recursos necessários

Os arquivos `ensinandoBotoes.gif` e `ensinando a pular.gif` precisam existir exatamente nos caminhos informados e estar declarados no `pubspec.yaml`. Nomes com espaços e letras maiúsculas/minúsculas devem corresponder ao nome real do arquivo.
