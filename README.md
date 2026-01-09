# Controle de Estoque e Balcão (HTML + Tailwind + JS)

Pequeno sistema com interface para controle de estoque e uma tela dedicada de `Balcão` (vendas balcão), inspirado em um sistema de PDV.

Páginas principais:

- `index.html` - painel principal de estoque (CRUD de itens)
- `search.html` - página de busca dedicada
- `balcao.html` - interface de Balcão (vendas) com filtros à esquerda, lista central, painel de ações à direita

Scripts:

- `js/app.js` - lógica geral do inventário (localStorage, CRUD, import/export, toasts)
- `js/search.js` - lógica da página de busca
- `js/balcao.js` - lógica da tela de balcão (pesquisa, seleção e ações rápidas)

Como testar:

- Abra `balcao.html` no navegador para ver a interface do balcão.
- Os dados são lidos do `localStorage` (chave `inventory_v1`).

Próximos passos sugeridos:

- Ajustar cores e ícones para ficar mais idêntico ao screenshot original
- Conectar a API/DB para persistência centralizada
- Implementar exportação completa de vendas / geração de orçamentos
