# Controle de Reajustes de Fornecedores

Versão standalone (um único arquivo `index.html`) da ferramenta de controle de
reajustes de fornecedores. Não tem servidor: os dados ficam salvos no
`localStorage` do navegador de quem abre a página.

## Como usar

1. Abra o arquivo `index.html` no navegador (ou publique-o com GitHub Pages).
2. Cadastre produtos, lance fases de reajuste e exporte a planilha em Excel.

É preciso estar online na primeira abertura para carregar a biblioteca de
Excel (SheetJS, via CDN), usada na importação e na exportação de `.xlsx`.

## O que a ferramenta faz

- **Abas:** Reajustes (fases parceladas), Produtos (cadastro de produtos) e
  Impactos.
- **Produtos (cadastro):** suba a planilha de produtos (comparativo) na aba
  Produtos. A leitura usa só código, descrição, situação e custo seco,
  mostra prévia antes de salvar e, ao subir de novo, atualiza sem duplicar.
  A lista mostra 20 produtos por página, com busca e filtro por situação.
  Linhas sem custo seco são ignoradas e contadas na prévia. Ao lançar um
  reajuste, o código casa com o cadastro e puxa a descrição e o custo seco
  total; a fase soma em cima dele.
- **Impactos:** cada fase com custo seco, aumento em R$, % de impacto
  (aumento dividido pelo custo seco) e custo após a fase, com busca, filtro
  por fornecedor e totais.
- **Fornecedores:** 95 fornecedores já carregados, com busca digitando o nome
  (sem diferenciar maiúsculas/minúsculas nem acentos) e cadastro de novos
  fornecedores, sem duplicar nomes.
- **Produtos:** código, descrição, fornecedor, custo seco atual e foto do
  produto (miniatura na lista e imagem maior no detalhe). Reajustes são fases
  dentro do produto; não há unidade de medida.
- **Fases:** cada fase tem mês de referência (ex.: out/26, fev/27), situação
  (pendente/aplicada) e um dos três jeitos de lançar o aumento, selecionável
  por fase: valor do aumento em R$ (R$ 600,00 + R$ 100,00 = R$ 700,00), custo
  atual e custo final (aumento calculado) ou porcentagem (16,667% sobre
  R$ 600,00 = R$ 700,00, com três casas decimais). O cálculo aparece antes de
  salvar, e a fase salva mostra o modo usado, o aumento e o custo após a fase.
- **Novo reajuste:** lançar a mesma fase em um ou vários produtos de uma vez
  (aba "Lançar manualmente") ou subir um arquivo Excel (aba "Subir arquivo
  Excel"). A importação não exige padrão fixo: identifica código, descrição,
  fornecedor e custo em qualquer ordem, trata colunas de data como fases,
  ignora linhas vazias e de totais, mostra prévia para conferir e corrigir
  antes de salvar, reaproveita produtos já cadastrados com o mesmo código e
  não duplica fases já lançadas no mesmo mês.
- **Resumo:** produtos, fases, pendentes, vencidas (pendente com mês anterior
  ao atual, destacada) e aumento total, além do resumo por mês.
- **Exportação:** planilha `.xlsx` com as abas Resumo, Itens, Parcelas,
  Por mês, Impactos e Cadastro.

## Dados iniciais

Na primeira abertura, a ferramenta já vem com os 95 fornecedores e com o
produto cadastrado no espaço original (código 01134029, JF METALURGICA -
MULTYMETAL, custo R$ 620,87, fase de +R$ 43,07 aplicada em nov/26 e fase com
custo final de R$ 707,00 pendente em fev/27). Edições feitas no navegador
não voltam para o espaço do Muse nem para este repositório: são locais.

## Estrutura

- `index.html` — toda a ferramenta (HTML, CSS e JavaScript).
