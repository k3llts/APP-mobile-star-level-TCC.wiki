# Página de curiosidades

## Finalidade

A classe `CuriosidadesPage` apresenta uma lista numerada de informações interessantes sobre personagens, referências e decisões relacionadas ao jogo.

<img width="491" height="623" alt="image" src="https://github.com/user-attachments/assets/10f2a0f8-bb3d-4523-ad8a-6d7b99a52111" />


## Lista de textos

Dentro do método `build()`, é declarada uma `List<String>` chamada `curiosidades`. Cada elemento da lista é uma curiosidade armazenada como texto.

`List<String>` significa uma lista cujos elementos são do tipo `String`. A lista foi usada porque as informações são sequenciais e podem ser percorridas para gerar os elementos visuais.

Como a lista é declarada dentro de `build()`, ela é criada novamente quando esse método é executado. Para uma lista pequena e estática como a apresentada, isso é simples de entender; se o conteúdo crescer ou precisar ser compartilhado, pode ser interessante movê-la para fora do método ou para um arquivo de dados.

## Estrutura da tela

- `Scaffold` fornece a estrutura básica da página.
- `SingleChildScrollView` permite rolar o conteúdo completo.
- `Column` organiza os elementos verticalmente.
- `BarraNavegacao()` inclui o menu reutilizado nas outras telas.
- `SizedBox(height: 20)` cria espaços entre a navegação, o título e a lista.
- `Text` exibe o título `Lista de Curiosidades`.

## Construção da lista com `ListView.builder`

```dart
ListView.builder(
  shrinkWrap: true,
  physics: const NeverScrollableScrollPhysics(),
  itemCount: curiosidades.length,
  itemBuilder: (context, index) {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 10),
      child: Text(
        '${index + 1}. ${curiosidades[index]}',
        style: const TextStyle(color: Colors.white, fontSize: 14),
      ),
    );
  },
)
```

- `ListView.builder` cria os itens da lista por meio de uma função construtora. É útil quando os elementos seguem o mesmo padrão e são gerados a partir de dados.
- `shrinkWrap: true` faz a lista ocupar a altura necessária para seus conteúdos, em vez de tentar ocupar todo o espaço disponível. Isso é importante porque ela está dentro de outro widget rolável.
- `NeverScrollableScrollPhysics()` desativa a rolagem própria do `ListView`. Assim, a rolagem fica sob responsabilidade do `SingleChildScrollView` externo, evitando duas áreas de rolagem concorrentes.
- `itemCount: curiosidades.length` informa quantos elementos devem ser construídos.
- `itemBuilder` é chamado para construir cada item.
- `context` fornece o contexto daquele widget na árvore.
- `index` informa a posição do item na lista, começando em zero.
- `Padding` aplica margens horizontais e verticais para separar as curiosidades.
- `curiosidades[index]` recupera o texto correspondente à posição atual.

### Numeração automática

A expressão `'${index + 1}. ${curiosidades[index]}'` soma 1 ao índice porque o Dart começa a contar as posições a partir de zero, enquanto a numeração apresentada ao usuário começa em 1.

A interpolação `${...}` insere tanto o número quanto o texto da curiosidade na string exibida pelo `Text`.

## Por que essa implementação foi utilizada?

`ListView.builder` evita escrever manualmente um widget `Text` para cada curiosidade e permite que a lista seja ampliada apenas adicionando novos textos à coleção. O `SingleChildScrollView` externo mantém a página inteira rolável, enquanto `NeverScrollableScrollPhysics` impede que a lista interna dispute o gesto de rolagem.
