# Barra de Navegação

## Finalidade

O arquivo `componentes/barra_navegacao.dart` define o widget reutilizável `BarraNavegacao`. Ele apresenta uma barra horizontal no topo das páginas e centraliza parte da navegação do aplicativo.

A classe estende `StatelessWidget`, pois não mantém estado próprio.

## Importações

O arquivo importa `material.dart` e as páginas para as quais o menu pode navegar:

- `ListaPersonagensPage`;
- `CatalogoProdutosPage`;
- `ItensColetaveisPage`;
- `ControlesPage`;
- `CuriosidadesPage`;
- `SobrePage`;
- `BlogPage`;
- `GamificacaoPage`.

## Estrutura visual

O método `build()` retorna um `Container` com altura de 63 pixels, espaçamento horizontal interno de 12 pixels e fundo cinza (`Color.fromARGB(255, 56, 56, 56)`). Dentro dele, um `Row` organiza os elementos da barra.

O componente `_LinkNavegacao` é um widget privado que padroniza a aparência dos textos: cor roxa, tamanho 14 e peso semibold.

## Elementos e comportamento

### Blog

O texto “Blog” está dentro de um `InkWell`. Ao ser acionado, utiliza `Navigator.pushReplacement()` para substituir a tela atual por `BlogPage`.

### Jogos

O texto “Jogos” abre um `PopupMenuButton<String>`. O menu contém um cabeçalho desabilitado com o nome “Timmy Build Your Dates” e as seguintes opções:

| Opção | Destino |
|---|---|
| Gamificação | `GamificacaoPage` |
| Lista de Personagens | `ListaPersonagensPage` |
| Catálogo de Produtos | `CatalogoProdutosPage` |
| Itens Coletáveis | `ItensColetaveisPage` |
| Lista de Controles | `ControlesPage` |
| Lista de Curiosidades | `CuriosidadesPage` |

O callback `onSelected` encaminha o valor escolhido para `_navegarPara()`. Esse método identifica a opção e cria a página correspondente. Em seguida, utiliza `Navigator.pushReplacement()` para substituir a página atual.

### Produtos

O texto “Produtos” aparece diretamente no `Row`, sem `InkWell`, `GestureDetector` ou callback. Portanto, **esse texto isolado não realiza navegação** no código atual. O catálogo pode ser aberto pela opção “Catálogo de Produtos” dentro do menu “Jogos”.

### Sobre

O texto “Sobre” está dentro de um `InkWell`. Ao ser acionado, substitui a página atual por `SobrePage`.

## `pushReplacement()` e `push()`

A barra utiliza `Navigator.pushReplacement()` para trocar a página atual. Isso substitui a rota que estava aberta, em vez de apenas empilhar uma nova rota sobre ela.

## Observação

A barra é incluída nas páginas por meio de `const BarraNavegacao()`. Sua reutilização evita duplicar o código do menu em cada tela.
