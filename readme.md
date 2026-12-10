# FinTech — Painel Financeiro

Interface web responsiva desenvolvida para o projeto **FinTech**, como atividade avaliativa da **Fase 4** da graduação em Análise e Desenvolvimento de Sistemas (FIAP).

A aplicação apresenta uma tela de painel financeiro pessoal com visão consolidada de saldo, receitas e despesas, filtros visuais de período e tipo, e histórico de movimentações em tabela semântica.

---

## Funcionalidades e Estrutura da Tela

- **Navegação semântica e responsiva:** barra lateral fixa no desktop (`>= 1024px`) com botão **Sair** sempre visível e rolagem independente do conteúdo; em dispositivos móveis, os menus são reagrupados em um **menu hambúrguer** no topo junto ao nome do aplicativo e ao usuário logado.
- **Cards de resumo financeiro:** exibição de **Saldo Total**, **Receitas** e **Despesas** com tipografia fluida (`clamp()`) e layout responsivo em CSS Grid (`1` coluna no mobile e `3` colunas a partir de `768px`).
- **Filtros e histórico de transações:** pílulas de categoria (**Todas**, **Receitas**, **Despesas**), barra de período (**Mês Atual**, **Dia Atual**) e tabela semântica (`<caption>`, `<thead>`, `<tbody>`, `<tfoot>` com `colspan`) com rolagem horizontal isolada em telas pequenas.
- **Identidade visual consistente:** tipografia padronizada com Google Fonts (**Poppins**), paleta neutra de alto contraste, alvos de toque acessíveis (`44px`), efeitos de *hover*/*focus* e ícones da biblioteca **Font Awesome**.

---

## Tecnologias Utilizadas

- **HTML5** (estrutura semântica e tabelas)
- **CSS3** (variáveis CSS, Box Model, Flexbox, CSS Grid, `clamp()` e Media Queries)
- **Tailwind CSS v4** (compilado via `@tailwindcss/cli`)
- **Font Awesome** (ícones via CDN)
- **Google Fonts** (fonte Poppins)

---

## Estrutura de Pastas

```text
.
├── .gitignore
├── readme.md
├── package.json
├── package-lock.json
├── index.html
├── src/
│   └── input.css        # Arquivo de entrada e tema do Tailwind CSS v4
└── css/
    ├── tailwind.css     # Folha de estilos compilada pelo Tailwind CLI
    └── style.css        # Estilos complementares separados do HTML
```

---

## Como Executar o Projeto

### 1. Visualização direta (sem necessidade de instalação)

Como o arquivo `css/tailwind.css` já está compilado e versionado neste repositório, basta:

1. Clonar o repositório ou baixar o arquivo `.zip`.
2. Abrir o arquivo **`index.html`** diretamente no navegador.

### 2. Ambiente de desenvolvimento (opcional — para recompilar o Tailwind)

Caso deseje alterar classes do Tailwind CSS e recompilar o arquivo final:

```bash
# Instalar as dependências do projeto
npm install

# Iniciar o build do Tailwind CSS em modo watch
npm run build
```

---

## Autor

**Jean Duarte Queiroz**  
**RM573800**  
Projeto Acadêmico — FIAP (1TDS)