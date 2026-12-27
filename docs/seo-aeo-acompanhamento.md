# SEO e AEO: acompanhamento editorial

## Base consultada em 19/10/2026

Search Console, pesquisa Web, período visível de 05 a 17/10/2026:
169 impressões, 1 clique, CTR de 0,6% e posição média de 20,8.
Consultas mais frequentes: “licitação aberta o que é” (19 impressões),
“o que é licitação aberta” (14) e “desocupação imóvel leilão” (10).
Esses números são agregados e não medem o efeito das mudanças desta branch.

Na aba Páginas do mesmo período: licitação aberta, 80 impressões e nenhum
clique; desocupação, 27 e nenhum clique; dívidas, 20 e nenhum clique;
verificação do leiloeiro, 16 impressões e 1 clique. O volume ainda é pequeno
para atribuir diferenças a uma alteração de título ou estimar conversão.

O título do verbete de licitação aberta foi ajustado no PR #11. Não trocar
novamente com base no mesmo período anterior à publicação.

## Base consultada em 27/12/2026

Exportações do Search Console (Desempenho, pesquisa Web, últimos 3 meses:
05/10 a 25/12/2026; Indexação de páginas até 24/12/2026).

| Período | Cliques | Impressões | CTR | Posição média |
| --- | --- | --- | --- | --- |
| 31/10 a 27/11 | 5 | 1.001 | 0,50% | 25,8 |
| 28/11 a 25/12 | 7 | 1.355 | 0,52% | 18,9 |

Indexação em 24/12: 263 páginas indexadas e 79 não indexadas (32 com
redirecionamento, 22 com `noindex`, 25 rastreadas e não indexadas). O salto de
133 para 263 indexadas ocorreu em 21/12, coincidente com as páginas de
`/imoveis/caixa/`; a exportação geral não lista as URLs indexadas.

As listas por motivo mostram que blog e dicionário não aparecem entre os dois
grupos abaixo:

- `noindex` (22): todas páginas de cidade com menos de 3 imóveis, bloqueio
  intencional, e nenhuma está no `sitemap-imoveis.xml`.
- Rastreada e não indexada (25): 22 páginas de imóvel, 2 de cidade (Sarandi e
  Cianorte) e 1 do app (`app.argosleiloes.com.br/imovel/22`). Hipótese: pouco
  conteúdo próprio nas páginas do catálogo. No app, quem não tem conta vê só a
  tela de entrada.

Blog: 1.447 impressões e 3 cliques. Dicionário: 1.215 e 5. Home: 42 e 6.
`/imoveis/caixa/`: 5 impressões, ainda cedo para avaliar. Celular concentra 11
dos 14 cliques. Nenhuma consulta exportada tem clique: os cliques vieram de
consultas que o Google omite por privacidade.

Leituras por página:

- `/blog/minha-casa-minha-vida-solteiro/`: 414 impressões, posição 5,8, 2
  cliques. CTR baixa para a posição, mas as consultas visíveis ("solteiro pode
  participar do minha casa minha vida") batem com o título. Sem descompasso
  concreto, título e descrição ficam como estão.
- `/blog/imovel-de-leilao-ocupado-desocupacao/` e `/dicionario/imissao-na-posse`:
  "desocupação imóvel leilão" (101 impressões, posição 65) e variações com
  "imissão na posse", "prazo para desocupar" e "acordo de desocupação", todas
  além da posição 55. A distância é de conteúdo, não de snippet: fica como
  pauta de reescrita do redator do blog, com apuração.
- `/dicionario/leilao-sfi` (96 impressões, posição 9,6 a 15,9, nenhum clique) e
  `/dicionario/licitacao-aberta` (144, posição 8,5, nenhum clique): consultas
  "o que é leilão SFI da Caixa" e "o que é licitação aberta".

Mudanças de 27/12/2026:

1. Descrição dos verbetes do dicionário: deixou de juntar a definição curta ao
   primeiro parágrafo e cortar com reticências no meio da frase. Agora usa
   frases inteiras até 155 caracteres (`metaDescription` no enriquecimento
   substitui, se preenchido). Vale para os 58 verbetes. Hipótese: um trecho
   completo responde a pergunta "o que é" no próprio resultado e reduz a
   chance de o Google reescrever o snippet.
2. Título do verbete Leilão SFI: de "Leilão SFI: o que é no leilão da Caixa"
   para "Leilão SFI da Caixa: o que é e como são as rodadas". Hipótese: casa
   com "o que é leilão SFI da Caixa" e destaca a informação das rodadas.
   O título de licitação aberta não foi trocado; só a descrição mudou com o
   item 1.

Medir em 28 dias equivalentes após o novo rastreamento, por página.

## Próxima leitura dos dados

Após o Google rastrear as páginas alteradas e acumular dados, comparar períodos
equivalentes de 28 dias, separando página, consulta, dispositivo e país.
Usar impressão, posição e intenção da consulta para interpretar a CTR;
posição média agregada não é a posição fixa de uma página.

- Confirmar que o sitemap foi lido e verificar a cobertura das três novas URLs.
- Inspecionar a URL canônica escolhida pelo Google quando houver divergência.
- Priorizar páginas com impressões recorrentes e intenção compatível.
- Alterar título ou descrição quando houver um descompasso concreto com a busca.
- Registrar data e hipótese de cada mudança; não trocar todos os títulos juntos.
- Não usar uma meta description como promessa de que o Google exibirá aquele texto.

## Recursos disponíveis para citações externas

- `/recursos/checklist-antes-do-lance/`: roteiro público imprimível.
- `/recursos/custo-total-imovel-leilao/`: conta didática com premissas explícitas.
- `/editorial/`: autoria institucional, critérios e canal para correções.

Uma eventual apresentação desses materiais a publicações de educação financeira
ou moradia exige escolha de destinatários e coordenação real. Não há parceiros,
backlinks ou contatos obtidos por esta implementação. Não comprar links, fabricar
depoimentos ou oferecer citações em troca de links que transmitam sinais de ranking.

## Limites de AEO

HTML público, respostas claras e fontes identificáveis facilitam a compreensão,
mas não garantem citações por assistentes, indexação ou posições na busca.
Não existe um schema que assegure presença em respostas de IA. Manter os dados
estruturados coerentes com o conteúdo visível; não atribuir revisão a uma pessoa
sem confirmação de identidade e da participação dela no artigo.

## Catálogo público de imóveis da Caixa (21/10/2026)

Mudança: páginas indexáveis por imóvel, cidade e estado em `/imoveis/caixa/`,
geradas no build a partir do catálogo público do app, com `RealEstateListing`,
`BreadcrumbList`, canonical, Open Graph, data da consulta, fonte e aviso de
confirmação no canal oficial. Novas páginas institucionais: `/como-funciona/`
(com FAQ), `/sobre/`, `/contato/` e `/metodologia/`. A home passou a abrir com
"Encontre imóveis da Caixa sem pagar assinatura" e busca pública.

Hipótese: consultas de cauda longa com cidade e tipo ("apartamento Caixa
Curitiba", "imóveis da Caixa em Londrina") passam a ter páginas que respondem
diretamente. Medir por 28 dias após a indexação, separando `/imoveis/caixa/`
das demais páginas no Search Console.

Pendências externas:

- Enviar `https://www.argosleiloes.com.br/sitemap-imoveis.xml` no Search
  Console e no Bing Webmaster Tools (o robots.txt já aponta os dois sitemaps).
- Criar o Deploy Hook da `main` na Vercel e salvar em `VERCEL_DEPLOY_HOOK_URL`.
- Preencher `GA4_ID` em `lp/medicao.js` e marcar `lead_submit` como evento-chave.
- Quando o app abrir sem login, evitar conteúdo duplicado: as páginas do app
  devem apontar canonical para a página pública equivalente ou ficar `noindex`.
