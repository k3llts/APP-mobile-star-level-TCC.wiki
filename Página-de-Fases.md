Página de Fases

## Finalidade

A página `FasesPage` apresenta as fases do jogo Star Level por meio de cartões que exibem o título, o período comemorativo, uma descrição e uma imagem correspondente a cada fase.

Atualmente, são apresentadas três fases: **A Caça aos Ovos**, relacionada à Páscoa; **As Mãos do Cupido**, relacionada ao Dia dos Namorados; e **A época mais linda**, relacionada ao Natal.

As imagens podem ser selecionadas para abrir uma visualização ampliada, permitindo também aumentar e movimentar a imagem.

***

<img width="480" height="510" alt="Captura de tela 2026-11-26 173446" src="https://github.com/user-attachments/assets/e2873b40-cf41-4ddb-a54e-998af9aa3356" />

***

<img width="472" height="506" alt="Captura de tela 2026-11-26 173456" src="https://github.com/user-attachments/assets/e92fc098-a8db-45b9-9387-de7bda5b7e53" />

***

<img width="477" height="546" alt="Captura de tela 2026-11-26 173504" src="https://github.com/user-attachments/assets/a0dfc4ea-7982-47b7-96dd-f67a0eb304cf" />

***

## Imports

- `package:flutter/material.dart` fornece os widgets, componentes visuais, recursos de layout e funcionalidades utilizadas na página.
- `../../componentes/barra_navegacao.dart` importa o componente `BarraNavegacao`, responsável pela navegação compartilhada do aplicativo.

## Classe Fase

A classe `Fase` representa os dados de cada fase do jogo.

Ela possui quatro atributos:

- `titulo`: armazena o nome da fase.
- `periodo`: informa a data comemorativa relacionada à fase.
- `descricao`: contém a apresentação e a história da fase.
- `caminhoImagem`: armazena o caminho da imagem correspondente à fase.

O construtor utiliza `const` e exige o preenchimento de todos os atributos por meio de `required`.

## Lista de fases

A constante `fases` contém uma lista de objetos do tipo `Fase`, com três registros:

| Título | Período | Imagem |
|---|---|---|
| A Caça aos Ovos | Páscoa | `assets/imagens/fases/pascoa.png` |
| As Mãos do Cupido | Dia dos Namorados | `assets/imagens/fases/namorados.png` |
| A época mais linda | Natal | `assets/imagens/fases/natal.png` |

Cada registro possui uma descrição própria, apresentando o contexto da aventura de Timmy no mercado Sakolla.

## Classe FasesPage

A classe `FasesPage` é responsável pela estrutura principal da página e utiliza `StatelessWidget`, pois não possui estados internos que precisam ser atualizados.

### Funcionamento

Primeiramente, o código utiliza `MediaQuery.sizeOf(context).width` para obter a largura da tela e adaptar o espaçamento horizontal conforme o tamanho do dispositivo.

Em seguida, apresenta:

1. Um `Scaffold` com fundo preto.
2. Uma `SingleChildScrollView`, que permite rolar a página verticalmente.
3. O componente `BarraNavegacao`.
4. O título principal "FASES DO JOGO".
5. Uma lista de cartões criada a partir dos registros da lista `fases`.

O método `map()` percorre cada fase e cria um cartão utilizando o widget `_CartaoFase`.

### Responsividade

O espaçamento horizontal dos cartões é definido de acordo com a largura da tela:

- Quando a largura é superior a 800 pixels, utiliza 15% da largura da tela como margem horizontal.
- Quando a largura é igual ou inferior a 800 pixels, utiliza 20 pixels de margem.

## Classe _CartaoFase

A classe `_CartaoFase` é um widget privado responsável pela construção visual de cada cartão de fase.

Ela recebe um objeto `Fase` por meio do atributo `fase` e utiliza suas informações para preencher o conteúdo apresentado.

### Estrutura do cartão

Cada cartão possui:

- **Imagem:** apresentada na parte superior, com altura de 240 pixels.
- **Título:** mostra o nome da fase.
- **Período:** identifica a comemoração relacionada à fase.
- **Descrição:** apresenta o texto explicativo da aventura.

O cartão utiliza um fundo cinza-escuro (`#1E1E1E`), bordas arredondadas e uma borda roxa (`#B800E5`).

### Visualização ampliada da imagem

O método `_mostrarImagemAmpliada(BuildContext context)` é responsável por abrir uma janela de diálogo utilizando `showDialog()`.

Dentro dessa janela, o widget `InteractiveViewer` permite:

- Ampliar a imagem com zoom.
- Reduzir o tamanho da imagem.
- Movimentar a imagem pela área de visualização.

Também existe um botão com o ícone de fechar (`Icons.close`), que utiliza `Navigator.of(context).pop()` para encerrar a janela.

A abertura da imagem é acionada pelo `GestureDetector`, que detecta o toque do usuário sobre a imagem do cartão.

### Tratamento de imagens ausentes

O widget `Image.asset()` utiliza `errorBuilder` para apresentar uma alternativa visual quando a imagem não consegue ser carregada.

Nesse caso, são exibidos um ícone de paisagem e a mensagem "Imagem da fase em breve".

## Recursos visuais

A página utiliza principalmente as seguintes cores:

- Preto (`Colors.black`): fundo principal.
- Cinza-escuro (`#1E1E1E`): fundo dos cartões.
- Roxo (`#B800E5`): bordas e divisórias.
- Roxo-claro (`#D455F5`): identificação dos períodos.
- Cinza-claro: textos das descrições.

## Imagens utilizadas

As imagens das fases estão organizadas no diretório `assets/imagens/fases/`:

- `pascoa.png`
- `namorados.png`
- `natal.png`

Os arquivos precisam estar disponíveis nos caminhos informados no código e devidamente declarados na configuração de assets do `pubspec.yaml`.

## Considerações finais

A página `FasesPage` organiza e apresenta as três fases do jogo Star Level em cartões individuais, utilizando informações armazenadas na classe `Fase`.

A implementação também oferece adaptação de espaçamento para diferentes larguras de tela e visualização ampliada das imagens.

**Observação:** este código é responsável pela apresentação das fases. A lógica de execução das fases, movimentação do personagem, coleta de itens e progressão do jogo não está implementada neste arquivo.