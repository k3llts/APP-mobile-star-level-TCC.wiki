# Página do Blog

## Finalidade

A classe BlogPage é responsável por apresentar o blog de desenvolvimento do projeto Star Level.

A página reúne atualizações sobre o desenvolvimento do aplicativo e do jogo, apresentando informações sobre a arquitetura do projeto, implementação de controles, modelagem 3D, integração com Unity e melhorias na interface.

***

<img width="494" height="592" alt="Captura de tela 2026-11-17 203519" src="https://github.com/user-attachments/assets/f7b752aa-9f12-4161-b8da-e750392939e8" />

***

Além disso, disponibiliza uma seção de artigos especiais sobre tecnologia e gamificação, com acesso à página do artigo sobre gamificação, e uma área de inscrição na newsletter para que os usuários possam receber novidades por e-mail.

***

<img width="485" height="596" alt="Captura de tela 2026-11-17 203526" src="https://github.com/user-attachments/assets/1684f38b-c3a8-477f-9d9b-1446670c3b6a" />

***

## Importações

```dart
import 'package:flutter/material.dart';
import '../componentes/barra_navegacao.dart';
import 'artigo_gamificacao_page.dart';
import 'newsletter_page.dart';
```

- `material.dart` fornece os widgets de interface e navegação.
- `barra_navegacao.dart` inclui o menu superior.
- `artigo_gamificacao_page.dart` é o destino do botão do artigo em destaque.
- `newsletter_page.dart` é o destino do botão da mailing list.

## Estrutura da tela

A página utiliza `Scaffold` com fundo preto e um `SingleChildScrollView`, permitindo rolar o conteúdo vertical. A coluna principal apresenta:

1. `BarraNavegacao` no topo.
2. O título “BLOG DE DESENVOLVIMENTO”.
3. Quatro registros textuais da linha do tempo, todos identificados como outubro de 2026:
   - Início do Desenvolvimento e Arquitetura;
   - Implementação de Controles e Otimização;
   - Modelagem 3D e Integração no Unity;
   - Polimento e Acessibilidade da UI.
4. Um bloco “NOTÍCIAS E ARTIGOS ESPECIAIS”, com botão que abre `ArtigoGamificacaoPage` por meio de `Navigator.push()`.
5. Imagens dos ícones do Bluesky e do X, utilizadas como elementos visuais.
6. A seção “NEWS AND UPDATES”, com um botão que abre `NewsletterPage` por meio de `Navigator.push()`.

## Navegação para o artigo

O botão “O QUE É GAMIFICAÇÃO?” utiliza `Navigator.push()` e `MaterialPageRoute` para abrir `ArtigoGamificacaoPage`. Diferentemente da troca feita pela barra de navegação, essa chamada empilha uma nova rota.

## Navegação para a newsletter

O botão “STAR LEVEL / TIMMY MAILING LIST” abre `NewsletterPage`. A página de formulário permite selecionar um nível de notícias e preencher nome, e-mail e comida favorita.

## Imagens sociais

Os arquivos `Bluesky_Logo.webp` e `X_logo.png` são carregados com `Image.asset()`. No código enviado, essas imagens não estão envolvidas em um botão ou link; portanto, funcionam como elementos visuais, não como links para os perfis sociais.

## Observações

A linha do tempo é escrita diretamente no código por meio de widgets `Text`; não existe, neste arquivo, uma lista de registros carregada de banco de dados ou de API. A newsletter também é uma demonstração local: ela gera JSON, mas não envia mensagens. Consulte [[Página Newsletter]].
