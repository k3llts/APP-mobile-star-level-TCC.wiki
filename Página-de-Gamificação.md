# Página de Gamificação

## Finalidade

O arquivo `paginas/gamificacao_page.dart` define `GamificacaoPage`, uma página informativa sobre o jogo **Timmy: Build Your Dates** e a proposta de gamificação do projeto. Ela é acessada pela opção “Gamificação” do menu “Jogos” em [[Barra de Navegação]].

Esta página é diferente de `ArtigoGamificacaoPage`: a página de gamificação apresenta o projeto e a narrativa do jogo; o artigo apresenta uma explicação geral do conceito de gamificação.

## Importações e classe

```dart
import 'package:flutter/material.dart';
import '../componentes/barra_navegacao.dart';

class GamificacaoPage extends StatelessWidget {
  // ...
}
```

A classe estende `StatelessWidget`. No `build()`, `MediaQuery.sizeOf(context).width` é utilizado para adaptar o espaçamento horizontal: em telas com mais de 800 pixels de largura, a margem é proporcional à largura; em telas menores, utiliza 20 pixels.

## Seções de conteúdo

A página monta quatro blocos por meio do widget auxiliar privado `_SecaoGamificacao`:

| Seção | Conteúdo apresentado |
|---|---|
| Introdução | Objetivo do trabalho e relação entre o jogo e o comércio eletrônico. |
| Sinopse | Apresentação da jornada de Timmy e do papel de Mr. Savage. |
| Narrativa | Explicação do distanciamento entre Timmy e Nala e da busca por encontros especiais. |
| Descrição do Projeto | Resumo do jogo, da exploração, dos puzzles e da relação com produtos comerciais. |

## Widget `_SecaoGamificacao`

O widget recebe dois parâmetros obrigatórios:

- `titulo`: texto exibido como título da seção;
- `conteudo`: texto principal da seção.

Ele retorna um `Container` com fundo cinza-escuro, borda roxa e cantos arredondados. Dentro dele, utiliza `Column`, `Text` e `Divider` para organizar o título e o conteúdo.

## Observações sobre o conteúdo

Os textos são constantes declaradas no próprio arquivo. A página não consulta uma fonte externa nem implementa as mecânicas do jogo.

O nome da plataforma parceira aparece com grafias diferentes no próprio código (como “Sakkola” e “Sakolla”). Recomenda-se padronizar essa grafia no conteúdo Dart. A narrativa atual menciona **Nala** como personagem relacionada a Timmy.
