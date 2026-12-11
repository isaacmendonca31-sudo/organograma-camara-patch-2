# Organograma interativo — protótipo patch 2 (links nos cards)

Protótipo para avaliação, **não é a versão oficial**. A versão em produção é a do
repositório `organograma-camara-goiania`, publicada no site da Câmara.

## O que este protótipo testa

Ícone de link no canto superior direito dos cards que têm página própria no site
da Câmara, a partir da lista "Unidades e seus contatos" da página Institucional
(https://www.goiania.go.leg.br/institucional#organograma):

- **Seta de link externo** (com pulso suave para chamar atenção): abre a página
  da unidade em nova aba.
- **Ícone de PDF em cinza e branco**: baixa o documento de contatos da
  Presidência e das diretorias.

Clicar no card continua expandindo/recolhendo os subordinados; só o ícone
redireciona. Cards sem página não mostram ícone.

## Cards com link neste protótipo

| Card | Destino |
|---|---|
| Coordenadoria do Canal Cidadania | https://www.goiania.go.leg.br/canalcidadania |
| Comissões Legislativas | https://www.goiania.go.leg.br/institucional/comissoes-permanentes |
| Gerência de Software (GSOF) | https://www.goiania.go.leg.br/institucional/organograma/gerencia-de-software-gsof |
| Coordenadoria da Escola do Legislativo | https://www.goiania.go.leg.br/institucional/organograma/escola-legislativa |
| Gabinetes Parlamentares | https://www.goiania.go.leg.br/institucional/parlamentares |
| Ouvidoria Especial da Mulher | https://www.goiania.go.leg.br/institucional/organograma/ouvidoria-da-mulher |
| Gabinete da Presidência | PDF de contatos da Presidência e das diretorias |

Observação: a página das Comissões mostra a composição e os membros de cada
comissão, mas não traz telefone/e-mail das comissões.

## Onde mexer

- **Adicionar/trocar um link:** tabela `LINKS_OFICIAIS` em
  `js/dados-organograma.js` (chave = nome do card; `tipo: 'pdf'` para documento).
- **Visual do ícone e do pulso:** seção "ÍCONE DE LINK DA UNIDADE" no fim de
  `css/organograma.css`. O pulso desliga em hover/foco e para quem usa
  "reduzir movimento" no sistema.
- **Renderização do ícone:** `criarCard` em `js/organograma-core.js`.

O restante do código é idêntico ao da versão oficial.
