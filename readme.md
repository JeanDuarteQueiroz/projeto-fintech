# FinTech — Painel Financeiro

Interface web responsiva desenvolvida para o projeto **FinTech**, como atividade avaliativa da **Fase 4** da graduação em Análise e Desenvolvimento de Sistemas (FIAP).

A aplicação apresenta uma tela de painel financeiro pessoal com visão consolidada de saldo, receitas e despesas, histórico de movimentações em tabela semântica e formulário para novos lançamentos.

---

## Funcionalidades e Estrutura da Tela

- **Navegação semântica e responsiva:** menu em barra lateral no desktop (`>= 1024px`) adaptado para navegação horizontal no topo em dispositivos móveis.
- **Cards de resumo financeiro:** exibição clara de **Saldo Total**, **Receitas** e **Despesas** em layout responsivo com CSS Grid (`1` coluna no mobile e `3` colunas a partir de `768px`).
- **Histórico de transações:** tabela semântica (`<caption>`, `<thead>`, `<tbody>`, `<tfoot>` com `colspan`) com badges de status, destaque de valores de entrada/saída e rolagem horizontal em telas pequenas.
- **Formulário de nova transação:** campos estruturados com `<fieldset>`, `<legend>`, `<label>`, `<input>` (`text`, `number`, `date`), `<select>` e botões de ação (`submit` e `reset`).
- **Identidade visual consistente:** tipografia padronizada com Google Fonts (**Poppins**), paleta neutra de alto contraste e ícones da biblioteca **Font Awesome**.

---

## Tecnologias Utilizadas

- **HTML5** (estrutura semântica, tabelas e formulários)
- **CSS3** (variáveis CSS, Box Model, Flexbox, CSS Grid e Media Queries)
- **Tailwind CSS v4.1** (compilado via `@tailwindcss/cli`)
- **Font Awesome** (ícones via CDN)
- **Google Fonts** (fonte Poppins)

---

## Estrutura de Pastas

```text
.
├── .gitignore
├── README.md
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
Projeto acadêmico — FIAP (1TDS • Fase 4)