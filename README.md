# Bipou

Consulta rápida, no celular, de produtos que chegam ao caixa sem um código de
barras utilizável: caixa de uvas sem a fita do GTIN, etiqueta de pesagem
dobrada sobre o código, chinelo sem a etiqueta da sola.

Procura pelo nome, toca no produto/variante e mostra o código em tela cheia
para o scanner de mão ler direto da tela. Produto pesável mostra o código
interno enorme em Code 128, com o nome do sistema em destaque para conferir
com a etiqueta: a sequência é **peso → X → escanear**.

## Usar e ajuda

- **App:** https://badwolf3001.github.io/bipou/
- **Ajuda:** botão **Ajuda** no topo do app, com instalação no Android/iPhone,
  uso no caixa, Filtrado/Categorias, Fora da prateleira, selo À REVISAR,
  cadastro rápido, exportar alterações, Grupos e atualização da lista.

## Como funciona

- **PWA offline-first**, HTML/CSS/JavaScript sem biblioteca externa.
  A primeira abertura precisa de internet para baixar o app e a lista;
  depois ele abre offline com a última lista central guardada no aparelho.
- **Lista central** em `produtos.json`, publicada junto da página
  (GitHub Pages). Ao abrir, o app mostra o cache local imediatamente e tenta
  atualizar em segundo plano; há botão **Atualizar lista** e o rodapé mostra
  versão/data da central e o estado online/offline.
- **Camadas separadas no aparelho:** itens centrais são somente leitura;
  cadastros locais, favoritos, recentes e usos nunca são apagados por uma
  atualização central.
- **Dois modos de operar:** correndo no caixa, o cadastro captura o mínimo e
  nasce marcado **À revisar**; com calma, revisa nome, nome do sistema e
  variante e desmarca. Item à revisar pode entrar na lista central como
  provisório (ex.: lista de hortifruti transcrita de foto): aparece com
  selo À REVISAR, entra na fila de revisão de todos os aparelhos e a
  correção feita no celular volta por exportação para o merge do curador.
- **PK lógica = `tipo + código`** (`ean + GTIN`; `peso + código interno sem
  zeros à esquerda`). Se uma atualização central colide com um cadastro local
  diferente, o conflito vai para uma **fila de revisão** — sem travar o uso —
  e o merge local permite usar o central, manter o local ou montar o
  resultado campo a campo.
- **Grupos** (ex.: SAC, de sacolas) mostram 2 códigos empilhados na mesma
  tela, para bipar em sequência sem voltar à busca. Cada espaço tem um
  seletor para escolher/trocar o produto na hora, e a última escolha fica
  guardada. Grupo é preferência de cada aparelho: não entra na lista central
  nem na exportação de produtos, e trocar o seletor não conta como uso.
  São só 2 espaços: no teste real, com 3 o código de barras ficava pequeno
  demais. Grupo antigo de 3 abre com 2, sem apagar a terceira escolha.
  Editar um produto trocando o código (ex.: corrigir um GTIN provisório)
  migra as escolhas dos grupos e o favorito/usos para o código novo.
  A tela do grupo não mantém a tela ligada (bateria); a individual mantém.
- **Fora da prateleira:** lista avulsa central em `inativos.json`, só com as
  PKs de produtos temporariamente sem estoque (ex.: hoje só tem ameixa
  nacional). O item some da busca, das categorias e dos grupos, mas fica
  guardado na aba **Fora da prateleira** para voltar quando houver estoque.
  Marcar no aparelho gera alteração local exportável; o curador publica só
  esse arquivo pequeno, sem tocar na lista de produtos.
- **Exportar alterações** gera um JSON datado com os itens locais
  (incluindo os à revisar, marcados), pelo compartilhar do Android quando
  disponível, com download como reserva. A curadoria e o merge na lista
  central são manuais, pelo conferidor-merge.

## Arquivos

| Arquivo | Papel |
|---|---|
| `index.html` | O app inteiro (HTML/CSS/JavaScript, sem biblioteca externa). |
| `produtos.json` | Lista central curada, só com itens reais; provisórios vão marcados À revisar. |
| `inativos.json` | Lista avulsa fora da prateleira: só PKs temporariamente sem estoque. |
| `manifest.webmanifest` | Manifesto do PWA instalável. |
| `service-worker.js` | Cache versionado, network-first com fallback offline. |
| `icons/` | Ícones do app (SVG + PNG 192/512 + maskable). |
| `RELATORIO-TESTES.md` | O que foi verificado localmente e o que só o celular/Pages confirma. |

## Formato da lista central

```json
{
  "versao": 2,
  "atualizadoEm": "2026-12-21T00:26:33-03:00",
  "categorias": ["Hortifruti"],
  "itens": []
}
```

Cada item: `id` estável, `nome`, `nomeSistema` (exatamente como impresso na
etiqueta de peso; obrigatório nos pesáveis), `variante`, `categoria`,
`tipo` (`ean` ou `peso`), `codigo` (GTIN ou código interno sem zeros à
esquerda), `apelidos`, `obs`, `revisar`, `status`, `criado`, `alterado`.
Favoritos, usos, recentes e grupos são dados locais de cada aparelho e ficam
fora da central de propósito.

## Governança

Leitura para quem conhece o link; escrita e curadoria somente do mantenedor.
Nada de senha, token ou dado pessoal neste repositório.

