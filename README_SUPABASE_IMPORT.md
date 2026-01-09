Instruções para gerar CSV compatível com Supabase

1) Pré-requisitos
- Node.js instalado (recomendo v14+)

2) O que foi criado
- `tools/convert_pecas_to_supabase.js` : script que lê `js/pecas.csv` e gera `supabase_pecas.csv` na raiz do projeto

3) Como usar
No terminal, na pasta do projeto, rode:

```bash
node tools/convert_pecas_to_supabase.js
```

O script gerará `supabase_pecas.csv` com cabeçalho limpo:
`codigo,descricao,un,fabricante,codigo_fabricante,ncm,cest,localizacao,vlr_custo,lucro_percent,vlr_venda,qtd_min,qtd_max,qtd`

4) Importar no Supabase
- No Supabase UI, vá em Table Editor → Import → CSV e selecione `supabase_pecas.csv`.
- Ajuste tipos de coluna conforme necessário (text, numeric, integer).

Observações:
- O script aplica normalização simples (vírgula decimal -> ponto, remove milhares ".").
- Revise alguns campos numéricos e textos após a importação.
- Se sua tabela tem campos diferentes, edite o `targetHeader` dentro do script para corresponder ao esquema.
 
Novas opções (v2):

 - `tools/convert_pecas_to_supabase_v2.js` gera CSV e SQL (INSERTs) e aceita parâmetros:

```bash
# gerar com nomes de colunas padrão e tabela 'pecas'
node tools/convert_pecas_to_supabase_v2.js

# especificar tabela e colunas (ordem das colunas deve corresponder aos dados)
node tools/convert_pecas_to_supabase_v2.js --table=pecas --columns=codigo,descricao,un,fabricante,codigo_fabricante,ncm,cest,localizacao,vlr_custo,lucro_percent,vlr_venda,qtd_min,qtd_max,qtd
```

Saída:
 - `supabase_pecas.csv` -> pronto para usar no import CSV do Supabase (verifique tipos antes)
 - `supabase_pecas.sql` -> arquivo SQL com `INSERT INTO <table> (...) VALUES (...)` (útil se preferir rodar SQL no Query Editor)

Se o Supabase indicar incompatibilidade, rode o SQL no Query Editor; ao executar, o erro será mais explícito (coluna X tipo Y). Copie esse esquema e me passe que eu ajusto o `--columns` e o tratamento de tipos.

---
Adicional — uso JSON para busca no sistema

Se você quer usar os dados diretamente no sistema para consultas rápidas, gere JSON e inclua no cliente:

1) Gerar JSON
```bash
node tools/convert_pecas_to_json.js
```
Arquivos gerados:
 - `pecas.json`       (array de objetos)
 - `pecas_map.json`   (objeto: codigo -> objeto)
 - `js/pecas_data.js` (arquivo que define `window.PECAS` e `window.PECAS_MAP` para incluir no HTML)

2) Usar em seu sistema (duas opções):
- Incluir diretamente no HTML (sincronamente):
	- Adicione `<script src="js/pecas_data.js"></script>` no seu HTML e então pode fazer buscas com `window.PECAS_MAP['40373']`.

- Buscar dinamicamente (assíncrono):
```js
fetch('/pecas_map.json').then(r=>r.json()).then(map=>{ console.log(map['40373']); });
```

3) Indexação e busca rápida
- `pecas_map.json` permite lookup O(1) por `codigo`.
- Para buscas por descrição, carregue `pecas.json` e faça um filter ou implemente um índice invertido conforme necessário.

Se quiser, eu adapto o formato do JSON (por ex. usar `codigo` numérico ou `sku` em vez de `codigo`) para se encaixar melhor na sua função de busca; cole aqui como você procura atualmente (por `codigo`, por `descricao` parcial, etc.).
