# advrayner.com.br · demonstração

Repositório de demonstração da repaginação do [advrayner.com.br](https://advrayner.com.br), em dezembro de 2026. Tem só material visual e descritivo: prints, logos e paleta. **Não tem código.**

![Página de entrada do advrayner.com.br](prints/procura-de-trabalho/entrada-computador-topo.jpg)

## O que é o site

O advrayner.com.br é o endereço .com.br do escritório de advocacia internacional do Dr. Francis Rayner (marca Rayner Ferreira), que atua no Brasil, em Portugal e na Espanha com foco nos direitos dos imigrantes. É um site estático, sem WordPress.

Até dezembro de 2026 era uma página única de tutorial de visto. Desde 09/12/2026 é uma **cópia estática do [advrayner.com](https://advrayner.com)**, com o visual novo e as mesmas páginas.

## Público

- Principalmente brasileiros que querem ir para Portugal procurar emprego: a página de entrada é o guia do **Visto para Procura de Trabalho** (requisitos, documentos e passo a passo), que já era o assunto do site antigo.
- O mesmo público do advrayner.com nas outras páginas: quem quer morar, trabalhar, estudar ou se aposentar em Portugal ou na Espanha, buscar a nacionalidade portuguesa ou resolver NIF, NISS, AIMA e saída fiscal.

## O que foi repaginado

- A página única virou um site de **46 páginas**, copiadas do .com, com as imagens e os vídeos no próprio servidor do .com.br.
- A página de entrada é a de **Procura de Trabalho**; a página inicial do .com fica em `/inicio/`.
- O WhatsApp de todas as páginas abre com a mensagem "Venho do site advrayner.com.br", para o escritório saber de onde veio o contato.
- Índice dos artigos, carrossel do blog e cartões dos posts funcionam como no .com, mesmo sem WordPress.
- Mapa do site e regras para o Google próprios do .com.br.

Como o .com.br não tem WordPress, uma página que muda no .com só chega aqui quando é copiada de novo.

## Decisões de design

As mesmas do advrayner.com.

### Fontes

- Títulos: **Libre Caslon Display** (grandes) e **Libre Caslon Text** (os demais), com itálico na palavra de destaque.
- Texto, menu e botões: **DM Sans**.

### Paleta

| Papel | Nome | Hex |
|---|---|---|
| Texto, barra, faixas escuras | Marinho | `#0D1B2A` |
| Fundo das seções escuras | Noite | `#16263A` |
| Azul de apoio, links em fundo claro | Azul | `#1F3B5C` |
| Fundo principal | Creme | `#F8F3EC` |
| Caixas e faixas claras | Areia | `#EFE7DA` |
| Destaques, botão principal | Dourado | `#C9A84C` |
| Dourado claro (texto em fundo escuro) | Ouro suave | `#E2C77A` |
| Dourado escuro (texto dourado em fundo claro) | Ouro escuro | `#6E5419` |
| Texto secundário | Ardósia | `#4A5563` |
| Texto secundário no escuro | Névoa | `#B9C6D3` |

![Paleta](marca/paleta.png)

### Botões

O botão principal ("Pedir orçamento" na entrada) é **dourado metálico**, com texto e borda em marinho e um brilho dourado fino. Só ele é cheio; o botão secundário ("Ver o passo a passo") é de contorno. Todo botão tem destino, testado clicando.

### Ilustrações

A entrada abre com a ilustração da Procura de Trabalho (vagas, passaporte e lupa), no traço fino marinho com peças douradas usado em todas as páginas de serviço.

## Páginas principais

| Página | Link | Prints |
|---|---|---|
| Entrada: Visto para Procura de Trabalho | [advrayner.com.br](https://advrayner.com.br/) | [procura-de-trabalho](prints/procura-de-trabalho/) |
| Início (página inicial do .com) | [/inicio/](https://advrayner.com.br/inicio/) | igual ao .com: [prints do .com](https://github.com/OverHorizonPT/advrayner-com-demo/tree/main/prints/inicio) |

As outras páginas (vistos, nacionalidade, Paralegal, blog e serviços) têm os mesmos endereços e o mesmo visual do .com. Os prints delas estão no [repositório do advrayner.com](https://github.com/OverHorizonPT/advrayner-com-demo).

O print do topo da entrada é do próprio .com.br. Os prints do passo a passo, dos documentos e do celular são da mesma página no advrayner.com, de onde o .com.br foi copiado, e por isso têm "mesma-pagina-no-com" no nome.

| Computador | Celular |
|---|---|
| <img src="prints/procura-de-trabalho/entrada-computador-topo.jpg" width="520"> | <img src="prints/procura-de-trabalho/mesma-pagina-no-com-celular.jpg" width="520"> |

![Passo a passo](prints/procura-de-trabalho/mesma-pagina-no-com-computador-passo-a-passo.jpg)

![Documentos](prints/procura-de-trabalho/mesma-pagina-no-com-computador-documentos.jpg)

## Antes e depois

Não há print guardado da página única antiga do .com.br, por isso este repositório não tem a pasta `antes-depois`. O antes e depois do visual está no [repositório do advrayner.com](https://github.com/OverHorizonPT/advrayner-com-demo/tree/main/antes-depois).

## Marca

| | |
|---|---|
| Logo Rayner Ferreira (branca, fundo transparente) | [logo-rayner-ferreira-branco.png](marca/logo-rayner-ferreira-branco.png) |
| Logo sobre o marinho | [logo-rayner-ferreira-fundo-marinho.png](marca/logo-rayner-ferreira-fundo-marinho.png) |
| Paleta | [paleta.png](marca/paleta.png) |

<img src="marca/logo-rayner-ferreira-fundo-marinho.png" width="380" alt="Logo Rayner Ferreira">

## Linha do tempo (2026)

- **09/12** O site de página única vira cópia estática do .com (46 páginas).
- **16/12** Um só número de WhatsApp no site todo.

## Sobre este repositório

- Só tem README, prints e marca. Não tem código-fonte, CSS, JS, PHP, temas, plugins, backups, bancos de dados, senhas, chaves ou dados de clientes.
- Nenhum print mostra a barra do painel do WordPress.
- O site no ar é sempre a referência.
- Sites irmãos: [advrayner.com](https://github.com/OverHorizonPT/advrayner-com-demo), [advrayner.site](https://github.com/OverHorizonPT/advrayner-site-demo) e [imigrar.org](https://github.com/OverHorizonPT/imigrar-org-demo).

Textos, fotos, vídeos, logos e ilustrações pertencem ao escritório: todos os direitos reservados.
