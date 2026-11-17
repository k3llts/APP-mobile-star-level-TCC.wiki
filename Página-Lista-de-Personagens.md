# Lista de Personagens

## Finalidade

O arquivo `paginas/lista_personagens_page.dart` define `ListaPersonagensPage`, uma página que apresenta os personagens principais cadastrados no aplicativo, mostrando nome, subtítulo opcional, descrição e imagem.

<img width="494" height="586" alt="Captura de tela 2026-11-17 203352" src="https://github.com/user-attachments/assets/dccc0284-6f68-4155-a688-0378ae332499" />

***

<img width="463" height="225" alt="Captura de tela 2026-11-17 203400" src="https://github.com/user-attachments/assets/062aec52-83f4-4139-a12b-b76d3f408d62" />

## Modelo `Personagem`

A classe `Personagem` está declarada no próprio arquivo `lista_personagens_page.dart`. **Ela não está em `lib/modelos/personagem.dart` no código enviado.**

Seus atributos são:

| Atributo | Tipo | Obrigatório? |
|---|---|---|
| `nome` | `String` | Sim |
| `descricao` | `String` | Sim |
| `subtitulo` | `String?` | Não |
| `caminhoImagem` | `String?` | Não |

Os campos `subtitulo` e `caminhoImagem` são anuláveis (`?`). Isso permite criar personagens sem subtítulo ou sem caminho de imagem.

## Personagens cadastrados

A lista `personagens`, declarada como `const List<Personagem>`, contém três registros:

| Nome | Subtítulo |
|---|---|
| Timmy (Timóteo) | Protagonista |
| Mr savage | Guru do Amor |
| Nala | Motivação Narrativa |

As descrições explicam a função narrativa de cada personagem: Timmy é o protagonista, Mr. Savage orienta e desafia Timmy e Nala representa a motivação central da jornada.

## Construção da página

`ListaPersonagensPage` estende `StatelessWidget`. O método `build()` usa `MediaQuery.sizeOf(context).width` para calcular a margem horizontal do conteúdo como 10% da largura da tela.

A lista de personagens é percorrida com `List.generate()`. Cada registro é enviado para o widget `CartaoPersonagem`.

## Widget `CartaoPersonagem`

`CartaoPersonagem` recebe um `Personagem` e constrói uma linha com:

- uma moldura de imagem de 166 por 190 pixels;
- o nome do personagem;
- o subtítulo, somente quando não for nulo;
- a descrição.

A imagem é carregada com `Image.asset()` e `FilterQuality.none`, preservando a nitidez da pixel art. Se o caminho estiver ausente ou o recurso não puder ser carregado, é apresentado um ícone de pessoa.

## Observação

Os dados dos personagens são fixos no próprio arquivo Dart. A página não carrega personagens de uma API ou banco de dados.
