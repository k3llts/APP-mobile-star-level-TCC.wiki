# Componentes e dependências compartilhadas

## Visão geral

Esta página descreve os elementos utilizados em mais de uma parte do aplicativo e esclarece onde os modelos de dados estão realmente declarados.

## Componente compartilhado: `BarraNavegacao`

O widget `BarraNavegacao`, declarado em `lib/componentes/barra_navegacao.dart`, é reutilizado no topo das páginas. Ele concentra links e o menu de navegação. Consulte [[Barra de Navegação]] para conhecer suas opções e os destinos.

## Modelos de dados e localização real

Nem todos os modelos estão na pasta `modelos/`. No código enviado, a organização é a seguinte:

| Classe | Arquivo em que está declarada | Dados principais |
|---|---|---|
| `Produto` | `paginas/catalogo_produtos_page.dart` | `nome`, `descricao`, `preco`, `caminhoImagem` |
| `ItemColetavel` | `paginas/itens_coletaveis_page.dart` | `nome`, `descricao`, `qualidade`, `preco`, `caminhoImagem` |
| `Personagem` | `paginas/lista_personagens_page.dart` | `nome`, `descricao`, `subtitulo` opcional, `caminhoImagem` opcional |
| `Integrante` | `paginas/sobre_page.dart` | `nome`, `cargo`, `descricao`, `caminhoImagem` opcional |
| `InscricaoNewsletter` | `modelos/inscricao_newsletter.dart` | `tier`, `nome`, `email`, `comidaFavorita`, `dataInscricao` |

Assim, não existe um arquivo separado `modelos/personagem.dart` no pacote analisado. A classe `Personagem` está no próprio arquivo da página de personagens.

## Widgets auxiliares privados

Alguns arquivos também declaram widgets auxiliares que organizam elementos da interface:

- `_LinkNavegacao`, em `barra_navegacao.dart`, padroniza os textos da barra.
- `_CartaoProduto`, em `catalogo_produtos_page.dart`, constrói os cartões de produto.
- `_CartaoItemColetavel`, em `itens_coletaveis_page.dart`, constrói os cartões de itens.
- `_SecaoGamificacao`, em `gamificacao_page.dart`, monta as seções com título e conteúdo.
- `_CartaoIntegrante`, em `sobre_page.dart`, exibe os dados de cada integrante.
- `_NewsletterPageState`, em `newsletter_page.dart`, mantém os campos, a seleção de nível e os registros temporários do formulário.

O prefixo `_` em Dart indica que o identificador é privado à biblioteca/arquivo em que foi declarado.

## Dependências utilizadas

Os arquivos de interface importam `package:flutter/material.dart`, que fornece os widgets e recursos visuais usados no aplicativo. O modelo `InscricaoNewsletter` também importa `dart:convert` para utilizar `JsonEncoder`.

Nos arquivos `lib/` enviados não há chamadas a serviços HTTP, clientes de API ou bibliotecas externas de persistência de dados. A newsletter trabalha com dados locais em memória; consulte [[Página Newsletter]] e [[Modelo InscricaoNewsletter]].

## Recursos de imagens

As páginas fazem referência a imagens locais por meio de `Image.asset()`, usando caminhos dentro de `assets/imagens/`. A pasta de imagens e o `pubspec.yaml` não estavam incluídos no pacote analisado; por isso, não é possível confirmar nesta revisão se todos os caminhos existem e se todos os recursos estão declarados no projeto.
