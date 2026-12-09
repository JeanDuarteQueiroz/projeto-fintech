# FinTech — Dashboard Financeiro Pessoal

Interface web responsiva de gestão financeira pessoal desenvolvida em **HTML5**, **CSS3** e **Tailwind CSS**, projetada para funcionar **100% offline** (sem dependência de conexão com a internet ou JavaScript).

---

## Sobre o Projeto e Finalidade

Este projeto foi desenvolvido como parte da atividade avaliativa de **Desenvolvimento Front-end e Versionamento Git (FIAP)**, tendo como objetivo transformar o protótipo visual desenhado na Fase 2 em uma aplicação funcional, responsiva e versionada no GitHub.

A tela principal (**Home / Visão Geral**) permite ao usuário acompanhar de forma clara e centralizada:

* **Resumo financeiro:** Saldo Total, Receitas e Despesas do período.
* **Histórico de transações:** Listagem detalhada com data, título, descrição, categoria, status e valor.
* **Controles de usabilidade:** Filtros por tipo de movimentação, recorte temporal, alternância de tema (claro/escuro) e proteção de dados sensíveis.

---

## Funcionalidades Implementadas

Todas as interações da página foram construídas exclusivamente com **HTML5 semântico e CSS3 puro** (utilizando seletores `:checked`), garantindo funcionamento imediato ao abrir o arquivo `index.html` diretamente no navegador:

* **Layout Responsivo (Desktop e Mobile):**
  * **Desktop (`>= 1024px`):** Altura travada em `100vh` com barra lateral (*sidebar*) e cabeçalho (*topbar*) fixos, permitindo rolagem apenas na área principal de conteúdo.
  * **Mobile (`< 1024px`):** Adaptação automática para telas menores com barra de navegação fixa no rodapé.
* **Modo Escuro (Dark Mode):** Alternância completa entre tema claro e escuro através do botão com ícone de lua/sol no cabeçalho.
* **Modo Privacidade (Valores Ocultos):** Botão no cabeçalho que substitui todos os valores monetários da tela por máscara criptografada (`R$ ******`).
* **Filtros Dinâmicos no Extrato:**
  * Filtro por tipo de movimentação: **Todas**, **Receitas** e **Despesas**.
  * Filtro por período: **Mês Atual** e **Dia Atual**.
* **Navegação entre Módulos:** Alternância entre a tela **Home** e a visualização de **Recurso em desenvolvimento** para os menus *Transações*, *Investimentos* e *Configuração*.
* **Modal de Novo Lançamento:** Janela sobreposta acionada pelo botão **+ Nova** para simulação de cadastro de receitas e despesas.

---

## Tecnologias Utilizadas

* **HTML5:** Estruturação semântica da interface e ícones em SVG *inline* (evitando falhas de carregamento de imagens externas).
* **CSS3:** Estilização customizada, variáveis de tema, animações suaves e lógica de estado sem JavaScript.
* **Tailwind CSS (Compilado Localmente):** Classes utilitárias e breakpoints responsivos armazenados localmente em `css/tailwind.css` para garantir execução totalmente offline.
* **Git & GitHub:** Controle de versão com histórico de commits estruturados e fluxo de *Pull Request*.

---

## Estrutura de Arquivos

```text
projeto-fintech/
├── index.html          # Estrutura principal da tela e componentes interativos
├── README.md           # Documentação do projeto
└── css/
    ├── tailwind.css    # Utilitários locais do Tailwind CSS (100% offline)
    └── style.css       # Identidade visual, tema escuro e interações em CSS
```

---

## Como Executar o Projeto

Não é necessária nenhuma instalação de dependências, servidor local ou acesso à internet:

1. Faça o download ou clone este repositório:

   ```bash
   git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
   ```
2. Acesse a pasta do projeto e dê um **duplo clique** no arquivo `index.html` (ou abra-o diretamente em qualquer navegador moderno como Chrome, Edge, Firefox ou Safari).

---

## Autor

Desenvolvido por **Jean Duarte Q.** como entrega acadêmica do projeto **FinTech**.