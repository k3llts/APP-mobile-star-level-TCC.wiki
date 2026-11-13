# Componente da barra de navegação

## Finalidade

O arquivo `barra_navegacao.dart` define o widget reutilizável `BarraNavegacao`. Ele apresenta a navegação superior do aplicativo Star Level e permite acessar o blog, páginas relacionadas ao jogo, o catálogo e a página Sobre.

O componente é reutilizado por várias páginas. Isso evita implementar um menu diferente em cada tela e mantém a navegação visualmente consistente.

## Imports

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

## Widget `BarraNavegacao`

A classe estende `StatelessWidget` porque, no código fornecido, a barra não mantém estado próprio: ela apenas apresenta opções e responde aos eventos de toque chamando o navegador.

No método `build()`:

- `Container` cria a faixa superior.
- `height: 63` define sua altura.
- `padding: EdgeInsets.symmetric(horizontal: 12)` cria margens internas laterais.
- `color: Color.fromARGB(255, 56, 56, 56)` define o fundo cinza escuro.
- `Row` organiza os elementos horizontalmente.
- `Spacer()` ocupa o espaço livre antes dos links, empurrando o conjunto de opções para a direita.
- `SizedBox(width: 15)` cria separação horizontal entre os elementos.

## Link Blog com `InkWell`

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

## Menu suspenso Jogos

O menu é implementado com `PopupMenuButton<String>`. O tipo `String` indica que cada opção selecionável retorna um texto identificador.

Propriedades principais:

- `offset: Offset(0, 50)` desloca o menu suspenso em relação ao botão.
- `color` define o fundo preto do menu.
- `child` define a aparência do controle fechado: um `Row` com o texto `Jogos` e um ícone de seta.
- `itemBuilder` constrói as opções que aparecem quando o menu é aberto.
- `onSelected` recebe o identificador da opção escolhida e chama `_navegarPara(context, value)`.

### Itens do menu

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

## Função `_navegarPara`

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

## Link Sobre

Assim como o link Blog, o link Sobre está dentro de um `InkWell`. Ao ser clicado, executa `Navigator.pushReplacement` e apresenta `SobrePage`.

## Texto Produtos: observação importante

O código contém `const _LinkNavegacao(texto: 'Produtos')`, mas esse widget não está dentro de `InkWell` e não possui `onTap`. Portanto, ele aparece visualmente na barra, porém **não navega para o catálogo quando clicado**. O catálogo pode ser acessado pela opção `Catálogo de Produtos` do menu suspenso Jogos, que envia o valor `produtos`.

Se a intenção for fazer o link superior também abrir o catálogo, será necessário envolvê-lo em um controle interativo e configurar a navegação correspondente.

## Widget privado `_LinkNavegacao`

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

## Por que essa implementação foi utilizada?

A barra centraliza o acesso às páginas mais importantes e é compartilhada por diferentes telas. `PopupMenuButton` agrupa as páginas relacionadas ao jogo sem ocupar espaço com todos os links ao mesmo tempo. `InkWell` fornece áreas clicáveis, enquanto `Navigator` e `MaterialPageRoute` realizam a troca de telas.

## Observação de arquitetura

`BarraNavegacao` importa `BlogPage`, e `BlogPage` também importa `BarraNavegacao`. Isso cria uma dependência nos dois sentidos entre os arquivos. O Dart permite organizar bibliotecas com imports relacionados, mas esse acoplamento pode dificultar a manutenção. Em uma evolução do projeto, uma configuração centralizada de rotas ou uma camada própria de navegação pode reduzir essa dependência direta.
