# Diagrama de Classes (Domínio)

Este diagrama descreve o **modelo conceitual** do projeto: quais são as entidades principais, que informações cada uma guarda e como elas se relacionam. Ele representa o domínio (o jogo, seu conteúdo e o blog), e não a estrutura exata do código Flutter.

<img width="1600" height="1042" alt="WhatsApp Image 2026-11-17 at 20 16 54" src="https://github.com/user-attachments/assets/24b35ea4-4d87-40f9-b112-3ad29f751631" />

## Visão geral

O sistema gira em torno de três grupos de entidades:

- **Conteúdo do jogo:** `Fase`, `Personagem`, `Controle`, `Curiosidade`, `Narrativa`
- **Itens e produtos:** `Coletavel` e `Produto`
- **Comunicação e equipe:** `Blog`, `Usuario` e `Colaborador`

O `Personagem` é a entidade mais conectada: participa de fases e narrativas, possui controles e curiosidades e pode estar associado a um produto.

## Classes

Todas as classes seguem o mesmo padrão: atributos com informações descritivas e métodos `Exibir...()` que retornam o valor de cada atributo.

| Classe | Atributos | Responsabilidade |
|---|---|---|
| **Fase** | Nome, Descricao, Periodo | Representa uma fase do jogo e o período em que ela se passa. |
| **Personagem** | Nome, Imagem, Perfil, Descricao, FuncaoJogo | Representa um personagem, com seu perfil e o papel que desempenha no jogo. |
| **Controle** | Nome, Botao, Funcao, Imagem | Representa um comando do jogo: qual botão é usado e para que serve. |
| **Curiosidade** | Nome, Descricao | Guarda uma curiosidade sobre uma fase ou sobre um personagem. |
| **Narrativa** | Nome, Descricao, Sinopse, Narrativa | Representa a história do jogo, com sinopse e texto completo. |
| **Coletavel** | Nome, Qualidade, Preco | Representa um item colecionável, com sua qualidade (raridade) e preço. |
| **Produto** | Nome, Imagem, Descricao, Preco | Representa um produto (item de catálogo) que pode ser exibido ao público. |
| **Blog** | Atualizacoes, Data, Descricao | Publica atualizações sobre as narrativas do projeto. |
| **Usuario** | Nome, Email, Preferencia (boolean) | Pessoa cadastrada para receber atualizações. Possui os métodos `CadastrarUsuario()` e `AtualizarDados()`. |
| **Colaborador** | Nome, Descricao, Funcao, Imagem | Integrante da equipe que participa de uma narrativa. |

## Relacionamentos

A multiplicidade aparece ao lado de cada classe no diagrama e indica **quantas instâncias daquela classe** participam da relação.

### Em torno da Fase

| Relação | Leitura | Multiplicidade |
|---|---|---|
| Fase **possui** Curiosidade | Uma fase pode ter várias curiosidades. | Fase: 0..3 · Curiosidade: 0..* |
| Personagem **participa** de Fase | Cada personagem participa de 1 a 3 fases; cada fase está ligada a um personagem. | Fase: 1..3 · Personagem: 1..1 |
| Fase **possui** Coletavel (composição) | Cada fase possui exatamente 3 coletáveis, que existem em função dela. | Fase: 1..1 · Coletavel: 3..3 |
| Fase **apresenta** Produto | Uma fase apresenta de 1 a 3 produtos; um produto pode aparecer em várias fases. | Fase: 1..* · Produto: 1..3 |

### Em torno do Personagem

| Relação | Leitura | Multiplicidade |
|---|---|---|
| Personagem **possui** Curiosidade | Um personagem pode ter várias curiosidades; cada curiosidade pertence a no máximo um personagem. | Curiosidade: 0..1 · Personagem: 0..* |
| Personagem **possui** Controle | Um personagem possui ao menos um controle; cada controle pertence a um único personagem. | Personagem: 1..1 · Controle: 1..* |
| Personagem **está associado** a Produto | Associação opcional nos dois sentidos. | Personagem: 0..1 · Produto: 0..1 |
| Personagem **participa** de Narrativa | Cada personagem participa de 1 a 3 narrativas. | Personagem: 1..1 · Narrativa: 1..3 |

### Itens, narrativa e blog

| Relação | Leitura | Multiplicidade |
|---|---|---|
| Produto **representa** Coletavel | Um produto representa vários coletáveis; cada coletável é representado por um único produto. | Coletavel: 0..* · Produto: 1..1 |
| Colaborador **participa** de Narrativa | Uma narrativa pode ter vários colaboradores; cada colaborador participa de uma narrativa. | Narrativa: 1..1 · Colaborador: 0..* |
| Blog **publica atualizações sobre** Narrativa | O blog cobre uma ou mais narrativas; cada narrativa tem no máximo um blog. | Narrativa: 1..* · Blog: 0..1 |
| Usuario **recebe atualizações de** Blog | O usuário acompanha as publicações do blog. | Blog: 0..* · Usuario: 0..1 |

## Resumo do fluxo

1. A **Fase** é o eixo do jogo: reúne personagem, curiosidades, produtos e coletáveis.
2. O **Personagem** tem seus **controles**, **curiosidades** e participa de **narrativas**.
3. A **Narrativa** conta a história e conta com **colaboradores** da equipe.
4. O **Blog** publica atualizações sobre as narrativas, e o **Usuario** cadastrado as recebe.

## Correspondência aproximada com o código Flutter

| Classe do domínio | Equivalente no código (`lib/`) |
|---|---|
| Personagem | `Personagem` / `ListaPersonagensPage` |
| Produto | `Produto` / `CatalogoProdutosPage` |
| Coletavel | `ItemColetavel` / `ItensColetaveisPage` |
| Colaborador | `Integrante` / `SobrePage` |
| Controle | `ControlesPage` |
| Curiosidade | `CuriosidadesPage` |
| Blog | `BlogPage` |
| Usuario | `InscricaoNewsletter` / `NewsletterPage` |
| Fase, Narrativa | Sem classe própria no código analisado |
