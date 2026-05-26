# CodeConnect

Plataforma web para desenvolvedores publicarem e compartilharem seus projetos. Desenvolvido com HTML5, CSS3 e JavaScript vanilla, sem dependências externas.

## Sobre o Projeto

O CodeConnect é uma aplicação front-end que simula uma rede colaborativa para a comunidade dev. O usuário pode preencher um formulário com informações do projeto (imagem, nome, descrição e tags) e publicá-lo na plataforma.

O projeto foi desenvolvido com foco em praticar conceitos modernos de JavaScript, como Promises, async/await, FileReader API e manipulação dinâmica do DOM.

## Funcionalidades

- **Upload de imagem** — carrega uma imagem via FileReader API e exibe o preview com o nome do arquivo
- **Formulário de projeto** — campos de nome e descrição do projeto
- **Sistema de tags** — adiciona e remove tags com validação assíncrona (simulando uma chamada de API com 1 segundo de delay)
- **Tags disponíveis:** Front-end, Back-end, Full Stack, Mobile, Data Science, DevOps, UI/UX, Game Development
- **Publicar projeto** — submissão assíncrona com delay de 2 segundos e resultado aleatório (sucesso ou falha)
- **Descartar alterações** — reseta todo o formulário ao estado inicial

## Estrutura de Arquivos

```
Projeto_Code_Connect/
├── index.html      # Estrutura da aplicação
├── styles.css      # Estilização e layout
├── scripts.js      # Lógica e interatividade
└── img/            # Ícones SVG e imagens estáticas
```

## Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 | Marcação semântica (`form`, `aside`, `main`, `nav`) |
| CSS3 | Variáveis CSS, Flexbox, tema escuro |
| JavaScript ES6+ | Async/await, Promises, FileReader API, DOM dinâmico |
| Google Fonts | Família tipográfica "Prompt" |
| SVG | Ícones da interface |

## Design

O projeto utiliza um tema escuro com as seguintes variáveis de cor:

| Variável | Valor | Uso |
|---|---|---|
| `--background-color` | `#00090E` | Fundo da página |
| `--items-color` | `#171D1F` | Fundo dos cards e inputs |
| `--primary-color` | `#81FE88` | Cor de destaque (verde neon) |
| `--text-color` | `#E1E1E1` | Texto principal |

Layout em duas colunas: barra lateral de navegação + área de conteúdo principal.

## Como Executar

Não há dependências ou processo de build. Basta abrir o arquivo `index.html` no navegador:

```bash
# Opção 1: abrir direto no navegador
start index.html

# Opção 2: usar um servidor local (ex: VS Code Live Server)
```

## Conceitos Praticados

- **Promises e async/await** para simular chamadas assíncronas a uma API
- **FileReader API** para leitura e preview de arquivos de imagem no browser
- **Manipulação dinâmica do DOM** para adicionar e remover tags em tempo real
- **Delegação de eventos** para gerenciar cliques em elementos criados dinamicamente
- **Variáveis CSS** para centralizar o tema e facilitar manutenção
- **HTML semântico** com uso correto de `<form>`, `<aside>`, `<main>` e `<nav>`
