# Página Sobre e integrantes

## Finalidade

A página `SobrePage` apresenta a empresa fictícia/equipe **Star Level**, um texto institucional e os integrantes do TCC, incluindo nome, função, descrição e imagem.

***

<img width="490" height="627" alt="Captura de tela 2026-11-26 173745" src="https://github.com/user-attachments/assets/aeae4b0d-d2f4-4f9b-a6ec-ab31013b55d8" />

***

<img width="472" height="215" alt="Captura de tela 2026-11-26 173759" src="https://github.com/user-attachments/assets/fb78413c-2182-4176-9d74-a5de3e6c1348" />

***

<img width="492" height="200" alt="Captura de tela 2026-11-17 203001" src="https://github.com/user-attachments/assets/090fa731-1ed2-423f-b0fa-4d57a3959c62" />

***

<img width="474" height="177" alt="Captura de tela 2026-11-17 203007" src="https://github.com/user-attachments/assets/08ef38d6-07df-4d8d-a5e8-508416c75483" />

***

<img width="481" height="150" alt="Captura de tela 2026-11-17 203014" src="https://github.com/user-attachments/assets/90625584-0076-490d-83b7-fdcfda6300c5" />

***

<img width="474" height="156" alt="Captura de tela 2026-11-17 203019" src="https://github.com/user-attachments/assets/b61726cc-61f5-44de-b6f6-82e7b8780552" />

## Modelo de dados: `Integrante`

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

## Lista `integrantes`

A lista `const List<Integrante> integrantes` reúne os objetos que serão exibidos na página. Cada chamada a `Integrante(...)` cadastra uma pessoa com seus dados.

A lista foi utilizada para separar o conteúdo dos elementos visuais. Para adicionar ou remover uma pessoa, basta alterar os dados da lista, sem criar manualmente um cartão novo para cada integrante.

## Construção da página: `SobrePage`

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

## Cartão do texto institucional

O `Padding` aplica margens internas/externas ao conteúdo, conforme o widget em que é colocado. `EdgeInsets.symmetric(horizontal: 20)` aplica espaçamento horizontal igual nos dois lados.

O `Container` agrupa o texto e permite configurar dimensões, espaçamento e decoração. Nesse caso:

- `padding: EdgeInsets.all(20)` cria espaço interno em todos os lados.
- `BoxDecoration` define a aparência do cartão.
- `color: Color(0xFF1E1E1E)` usa uma cor hexadecimal em formato ARGB, com fundo cinza muito escuro.
- `BorderRadius.circular(12)` arredonda os cantos.
- `Border.all(...)` desenha uma borda roxa com espessura de 1,5.

O texto usa `\n\n` para separar parágrafos. Isso mantém o conteúdo em um único widget `Text`, mas cria intervalos visuais entre os trechos.

## Exibição da lista de integrantes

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

## Widget `_CartaoIntegrante`

O sublinhado inicial em `_CartaoIntegrante` indica que a classe é privada à biblioteca/arquivo Dart em que foi declarada. Ela foi separada da página principal para que a construção de cada cartão fique isolada e reutilizável dentro desse arquivo.

- `final Integrante integrante` recebe os dados da pessoa que será exibida.
- `required this.integrante` obriga quem cria o cartão a fornecer um integrante.
- `Container` cria o cartão, com preenchimento interno, fundo escuro e borda.
- `Row` organiza a imagem e as informações lado a lado.
- `CrossAxisAlignment.start` alinha os filhos no início do eixo vertical, deixando a imagem e os textos alinhados pelo topo.
- `Expanded` permite que a coluna de textos ocupe o espaço restante da linha, evitando que ela ultrapasse a largura disponível.

### Imagem opcional e operador `!`

A expressão `integrante.caminhoImagem != null` verifica se existe um caminho de imagem.

- Quando existe, `ClipRRect` recorta a imagem com cantos arredondados e `Image.asset(...)` carrega o arquivo local.
- O operador `!` em `integrante.caminhoImagem!` informa ao Dart que, naquele ramo da condição, o valor não é nulo. A verificação anterior é o que torna essa afirmação coerente.
- `BoxFit.cover` preenche o espaço da imagem, podendo cortar uma parte dela para manter o preenchimento.
- Quando o caminho é nulo, aparece `Icon(Icons.person, ...)`, usado como imagem substituta.

Os textos usam as propriedades do objeto recebido (`integrante.nome`, `integrante.cargo` e `integrante.descricao`), de modo que o mesmo cartão atende a todos os integrantes.

## Por que essa implementação foi utilizada?

O modelo `Integrante` organiza os dados; a lista centraliza os cadastros; e `_CartaoIntegrante` padroniza a apresentação. Isso reduz repetição e facilita atualizar as informações da equipe.

## Recursos necessários

Os caminhos em `caminhoImagem` apontam para arquivos locais. As imagens precisam existir nos caminhos indicados e as pastas correspondentes precisam estar declaradas como assets no `pubspec.yaml`.
