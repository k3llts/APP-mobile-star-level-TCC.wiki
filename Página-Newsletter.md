# Página Newsletter

## Finalidade

O arquivo `paginas/newsletter_page.dart` define `NewsletterPage`, uma tela com formulário para coletar informações de demonstração sobre o interesse do visitante em receber novidades do projeto.

***

<img width="494" height="638" alt="Captura de tela 2026-11-17 204046" src="https://github.com/user-attachments/assets/2eda69c5-f8df-44e3-a9dc-0a1c5f450e7d" />

***

A página é aberta pelo botão de mailing list localizado no final da [[Pagina Blog]].

## Importações

```dart
import 'package:flutter/material.dart';
import '../componentes/barra_navegacao.dart';
import '../modelos/inscricao_newsletter.dart';
```

A tela utiliza a barra de navegação e o modelo `InscricaoNewsletter`, responsável por converter os dados preenchidos em uma estrutura compatível com JSON.

## Tipo de widget e estado

`NewsletterPage` estende `StatefulWidget`, pois a tela precisa atualizar informações enquanto o usuário interage com o formulário. O estado é mantido em `_NewsletterPageState`.

O estado contém:

- `_formKey`: chave para validar o formulário;
- `_nomeController`: controlador do campo de nome;
- `_emailController`: controlador do campo de e-mail;
- `_comidaController`: controlador do campo de comida favorita;
- `_tierSelecionado`: nível de notícias selecionado, inicialmente `NORMAL`;
- `_registrosJson`: lista local que recebe os mapas gerados pelas inscrições durante a vida dessa instância da tela.

Os três `TextEditingController` são liberados no método `dispose()`.

## Níveis de inscrição

A interface permite escolher uma das quatro opções:

| Valor armazenado | Texto apresentado |
|---|---|
| `MINIMO` | MINIMO — Me avise apenas quando o jogo for lançado. NADA MAIS. |
| `NORMAL` | NORMAL — Quero receber o boletim de desenvolvimento, novos personagens e novidades do Sakolla. |
| `SUPER` | SUPER — ME MANDE ATUALIZAÇÕES INSTANTÂNEAS SOBRE QUALQUER PROJETO DA STAR LEVEL! |
| `TRUCK FREAK` | ROMÂNTICO NATO — Me manda qualquer coisa cara, eu só quero ajudar o Timmy. |

A opção `NORMAL` fica selecionada inicialmente. O método `_buildOpcaoTier()` cria as opções com `InkWell`, ícones de radio e `setState()` para atualizar o nível escolhido.

## Campos do formulário

| Campo | Obrigatório? | Validação |
|---|---|---|
| Nome | Não | Nenhuma validação específica. |
| E-mail | Sim | Não pode estar vazio e precisa conter `@` e `.`. |
| Comida favorita | Não | Nenhuma validação específica. |

O método `_buildCampoTexto()` cria os `TextFormField`. O campo de e-mail utiliza `TextInputType.emailAddress`. A validação é simples: verifica a presença de `@` e `.`; não é uma validação completa de endereços de e-mail.

## Método `_enviarInscricao()`

Quando o visitante aciona “ENVIAR”, o método verifica `_formKey.currentState!.validate()`. Se a validação passar:

1. Cria um objeto `InscricaoNewsletter` com o nível escolhido e os valores dos campos sem espaços excedentes nas extremidades (`trim()`).
2. Define `dataInscricao` usando `DateTime.now().toIso8601String()`.
3. Converte o objeto para `Map` com `toJson()` e adiciona o resultado a `_registrosJson` por meio de `setState()`.
4. Abre um `Dialog` que apresenta o JSON da inscrição usando `toJsonString()`.
5. Ao fechar o diálogo, limpa os campos de nome, e-mail e comida favorita.

***

<img width="467" height="371" alt="Captura de tela 2026-11-17 204335" src="https://github.com/user-attachments/assets/0d794999-549e-4739-9d4e-b6b86c13f211" />

***

## Limitação importante: não há envio real

Apesar de a interface utilizar expressões como “inscreva-se” e “receber por e-mail”, o código analisado **não envia e-mails nem armazena inscrições fora da memória do aplicativo**. Não há chamada HTTP, integração com serviço de newsletter, banco de dados ou armazenamento local persistente.

A lista `_registrosJson` existe somente em memória enquanto a instância do estado permanece ativa. O diálogo mostra o JSON gerado; isso serve como demonstração da conversão dos dados.

Antes de utilizar o formulário como inscrição real, será necessário implementar uma integração de backend ou serviço de newsletter e revisar o texto de consentimento e privacidade exibido na tela.
