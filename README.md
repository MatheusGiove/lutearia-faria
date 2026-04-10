# Lutearia Faria

Site fictício de uma lutearia (fabricante de violinos) desenvolvido como projeto de estudo de HTML, CSS e JavaScript.

## Sobre o Projeto

A **Lutearia Faria** é uma landing page completa para uma empresa fictícia especializada na fabricação e ajuste de violinos sob medida. O projeto simula um e-commerce real com múltiplas páginas, formulários e interações em JavaScript puro.

## Tecnologias

- HTML5 semântico
- CSS3
- JavaScript (Vanilla JS)
- Google Fonts

## Funcionalidades

- **Menu ativo dinâmico** — o link da página atual é destacado automaticamente via `location.href`
- **Parâmetros de URL** — ao clicar em "Contratar" em um plano, o formulário de orçamento já vem com o produto pré-selecionado usando `URLSearchParams`
- **Animações de entrada** — elementos animam ao entrar na tela com o plugin `SimpleAnime`, controlado pelo atributo `data-anime`
- **Formulário de orçamento** — seleção de violino ou serviço de ajuste com exibição condicional de detalhes

## Páginas

| Página | Descrição |
|---|---|
| `index.html` | Home com apresentação, catálogo e depoimento |
| `servicos.html` | Catálogo completo de violinos |
| `ajustes.html` | Planos de ajuste (Regular e Premium) |
| `contato.html` | Formulário de contato |
| `orcamento.html` | Formulário de finalização de compra |
| `violinos/celestrella.html` | Página do violino Celestrella (R$ 1.999) |
| `violinos/zephyrion.html` | Página do violino Zephyrion (R$ 2.999) |
| `violinos/fideliq.html` | Página do violino Fideliq (R$ 2.499) |

## Conceitos de JS Praticados

- Manipulação do DOM com `querySelectorAll` e `classList`
- Leitura de URL com `location.href` e `URLSearchParams`
- `forEach` em NodeList
- Animações baseadas em `setTimeout` e `visibilitychange`
- Orientação a objetos com `class`

## Estrutura de Pastas

```
lutearia/
├── index.html
├── html/
│   ├── servicos.html
│   ├── ajustes.html
│   ├── contato.html
│   ├── orcamento.html
│   ├── termos.html
│   └── violinos/
│       ├── celestrella.html
│       ├── zephyrion.html
│       └── fideliq.html
├── css/
│   └── style.css
├── js/
│   ├── script.js
│   └── plugins/
│       └── simple-anime.js
├── img/
├── svg/
└── icon/
```
