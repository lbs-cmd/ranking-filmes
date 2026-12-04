# Auditoria do catálogo — 2026-12-04

Catálogo anterior: `data/historico/catalogo_2026-11-15.csv`. Serviços: Netflix, Prime Video, HBO Max, Disney+, Paramount+, MUBI, Telecine, Universal+ (Brasil, só FLATRATE).

## Resumo por serviço

| Serviço | Total | Chegadas | Saídas | Chegadas adicionadas na auditoria | Saídas falsas desfeitas | Removidos (MUBI) | Amostra | Saem em 60 dias | Datas até |
|---|---|---|---|---|---|---|---|---|---|
| Netflix | 4646 | 118 | 55 | 3 | 8 | 0 | 25 de 25 | 67 | 2026-12-31 |
| Prime Video | 4500 | 158 | 69 | 0 | 14 | 0 | 25 de 25 | 447 | 2027-02-01 |
| HBO Max | 1586 | 38 | 33 | 0 | 8 | 0 | 25 de 25 | 120 | 2027-01-31 |
| Disney+ | 1677 | 27 | 2 | 0 | 3 | 0 | 25 de 25 | 55 | 2027-02-02 |
| Paramount+ | 300 | 12 | 18 | 0 | 0 | 0 | 25 de 25 | 0 | — |
| MUBI | 496 | 13 | 11 | 30 | 0 | 0 | 24 de 25 | 47 | 2027-02-01 |
| Telecine | 823 | 10 | 48 | 0 | 1 | 0 | 25 de 25 | 140 | 2027-02-02 |
| Universal+ | 520 | 61 | 14 | 0 | 0 | 0 | 25 de 25 | 188 | 2027-01-31 |

Chegadas e saídas já consideram as correções da auditoria. Letterboxd: 312 filmes novos consultados, 273 ganharam nota; sem nota: {'sem_imdb_id': 13, 'nao_encontrado_letterboxd': 6, 'sem_nota_letterboxd': 20}.

## Correções feitas (data/correcoes_manuais.csv)

“(recorrente)” = já tinha sido corrigido numa auditoria anterior e o JustWatch voltou a errar.

### Saídas falsas desfeitas (o JustWatch ainda tem a oferta FLATRATE) — 34

- Netflix: Dilwali Diwali (tt50107649)
- Netflix: Hannah Gadsby: Douglas (sem IMDb)
- Netflix: Una mujer sin filtro (tt7517054)
- Netflix: それいけ！アンパンマン きらめけ！アイスの国のバニラ姫 (tt10621364)
- Prime Video: 2 kleine kleutertjes: Een dag om nooit te vergeten (tt16449300)
- Prime Video: Hep Yek: Loto (tt36622181)
- Prime Video: Limbo (tt7935392)
- Prime Video: Rise (tt36959041)
- Prime Video: Son Bayram (tt39168629)
- Prime Video: Time (sem IMDb)
- Prime Video: Wo hu qian long (tt10427010)
- Prime Video: निशांची - भाग २ (tt38948631)
- HBO Max: A Good Job: Stories of the FDNY (tt3983732)
- HBO Max: Jaws vs. Leviathan (sem IMDb)
- HBO Max: Murder at Carter County Mines (tt27860523)
- HBO Max: O.J. & Nicole: An American Tragedy (tt22035148)
- HBO Max: Rebel Hearts (tt13622250)
- HBO Max: Thought Crimes (tt4503900)
- Disney+: Alley Cats Strike (tt0217990)
- Telecine: Самая большая луна (tt16306654)
- Netflix: Beat Luke Littler (tt43716819) (recorrente)
- Netflix: கண்ணை நம்பாதே (tt23847184) (recorrente)
- Netflix: ధమకా (tt15685876) (recorrente)
- Netflix: それいけ!アンパンマン おもちゃの星のナンダとルンダ (tt5923102) (recorrente)
- Prime Video: Alicia en el pais de Maria (tt2910888) (recorrente)
- Prime Video: ARASHI Anniversary Tour 5x10 (sem IMDb) (recorrente)
- Prime Video: ARASHI LIVE TOUR 2014 THE DIGITALIAN (sem IMDb) (recorrente)
- Prime Video: Don Jediondo Recargado (tt35257481) (recorrente)
- Prime Video: Samurai Detective Onihei: Dangerous Mercy (tt34446305) (recorrente)
- Prime Video: Sumukhi Suresh: Don't Tell Amma (tt11173248) (recorrente)
- HBO Max: Ali & Cavett: The Tale of the Tapes (tt7847324) (recorrente)
- HBO Max: Chica conoce a chico (tt33267836) (recorrente)
- Disney+: Jordan Rides the Bus (sem IMDb) (recorrente)
- Disney+: The Day Diego Returned to the Azteca (tt43689459) (recorrente)

### Adicionados só pelo dataset kubi2021/plugin.video.mubi (BR, live) — o JustWatch não confirma — 30

- MUBI: Two/One (tt3842684)
- MUBI: Boom for Real: The Late Teenage Years of Jean-Michel Basquiat (tt7210348) (recorrente)
- MUBI: Elehiya sa dumalaw mula sa himagsikan (tt2062519) (recorrente)
- MUBI: Aitá (tt1274636) (recorrente)
- MUBI: Picado fino (tt0117337) (recorrente)
- MUBI: Harlot (tt0219744) (recorrente)
- MUBI: La Paz en Buenos Aires (tt3269464) (recorrente)
- MUBI: Letters to Max (tt3971790) (recorrente)
- MUBI: Mother, I Am Suffocating. This Is My Last Film About You (tt10265444) (recorrente)
- MUBI: Pino (tt10686204) (recorrente)
- MUBI: Radio Mary (tt7686386) (recorrente)
- MUBI: The Cathedral (tt13658076) (recorrente)
- MUBI: Yam Daabo (tt0092258) (recorrente)
- MUBI: La forteresse (tt1323518) (recorrente)
- MUBI: The Maidens of Fetish Street (tt0124666) (recorrente)
- MUBI: The Modern Jungle (tt5827752) (recorrente)
- MUBI: ゴジラ | Gojira (tt9015178) (recorrente)
- MUBI: Lamma Shoftak (tt2369543) (recorrente)
- MUBI: Wild Guitar (tt0056693) (recorrente)
- MUBI: Invernadero (tt1636790) (recorrente)
- MUBI: Faya Dayi (tt13648216) (recorrente)
- MUBI: Not a Pretty Picture (tt0073467) (recorrente)
- MUBI: Chas Zhyttia Objekta V Kadri (Film Pro Nezniatyi Film) (tt5701764) (recorrente)
- MUBI: Free Chol Soo Lee (tt16376512) (recorrente)
- MUBI: Lake Tahoe (tt1101675) (recorrente)
- MUBI: Making Mr. Right (tt0093477) (recorrente)
- MUBI: La batalla de Chile. Tercera parte: El poder popular (tt0078831) (recorrente)
- MUBI: O Dia em Que o Brasil Esteve Aqui (tt0945547) (recorrente)
- MUBI: O Homem do Ano (tt0312773) (recorrente)
- MUBI: Junk (tt21740488) (recorrente)

### Adicionados por fonte oficial (o JustWatch não confirma) — 3

- Netflix: Kung Fu Panda (tt0441773)
- Netflix: Kung Fu Panda 2 (tt1302011)
- Netflix: Kung Fu Panda 3 (tt2267968)

## Parte 2 — chegadas de novembro nas listas brasileiras

Listas usadas (nenhuma é página oficial do serviço):

- https://alemdatela.com/telecine-premium-em-dezembro-acao-comedia-da-globo-e-drama-de-boxe/
- https://epicgeek.com.br/lancamentos-netflix-dezembro-2026/
- https://www.cinematorio.com.br/2026/12/hbo-max-os-lancamentos-de-filmes-e-series-de-dezembro-2026/
- https://www.netflix.com/tudum/pt-br/artigos/agenda-netflix-de-dezembro-de-2026
- https://www.oficinadanet.com.br/disney-plus/74638-lancamentos-disney-plus-dezembro-2026
- https://www.oficinadanet.com.br/entretenimento/74588-lancamentos-mubi-dezembro-2026
- https://www.oficinadanet.com.br/hbo-max/74586-lancamentos-hbo-max-dezembro-2026
- https://www.portaltvstreaming.com.br/2026/11/universal-lancamentos-de-series-em.html
- https://www.portaltvstreaming.com.br/2026/12/paramount-lancamentos-de-filmes-series.html
- https://www.showmetech.com.br/lancamentos-do-prime-video-em-dezembro-de-2026/

| Serviço | adicionado_fonte_oficial | ainda_nao_estreou | curta_ignorado | ja_no_catalogo | justwatch_sem_oferta | nao_encontrado_justwatch |
|---|---|---|---|---|---|---|
| Netflix | 3 | 9 | 0 | 22 | 0 | 1 |
| Prime Video | 0 | 9 | 0 | 3 | 0 | 0 |
| HBO Max | 0 | 7 | 0 | 5 | 16 | 9 |
| Disney+ | 0 | 4 | 0 | 6 | 0 | 1 |
| Paramount+ | 0 | 12 | 0 | 1 | 0 | 0 |
| MUBI | 0 | 17 | 1 | 0 | 2 | 1 |
| Telecine | 0 | 2 | 0 | 0 | 1 | 0 |
| Universal+ | 0 | 2 | 0 | 0 | 0 | 0 |

Não confirmados (não adicionados, pois a fonte não é oficial):

- Netflix: Ever After (2026-12-01) — nao_encontrado_justwatch
- HBO Max: A Bússola de Ouro (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Elizabeth: The Golden Age” sem essa oferta
- HBO Max: A História Sem Fim (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Bez końca” sem essa oferta
- HBO Max: A Roda da Fortuna (2026-12-01) — justwatch_sem_oferta, JustWatch achou “The Band Wagon” sem essa oferta
- HBO Max: Amizade Desfeita 2: Dark Web (2026-12-01) — nao_encontrado_justwatch
- HBO Max: Caged (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Caged No More” sem essa oferta
- HBO Max: Creed (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Creed” sem essa oferta
- HBO Max: Creed II (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Creed II” sem essa oferta
- HBO Max: Creed III (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Creed III” sem essa oferta
- HBO Max: Dancing Lady (2026-12-01) — nao_encontrado_justwatch
- HBO Max: Entrando Numa Fria (2026-12-01) — nao_encontrado_justwatch
- HBO Max: Entrando Numa Fria Maior Ainda (2026-12-01) — nao_encontrado_justwatch
- HBO Max: Free Willy (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Free Willy” sem essa oferta
- HBO Max: George Washington Slept Here (2026-12-01) — nao_encontrado_justwatch
- HBO Max: Infiltrado na Klan (2026-12-01) — nao_encontrado_justwatch
- HBO Max: Jantar às Oito (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Le otto montagne” sem essa oferta
- HBO Max: Mamma Mia! Lá Vamos Nós de Novo (2026-12-01) — justwatch_sem_oferta, JustWatch achou “Mamma Mia! Here We Go Again” sem essa oferta
- HBO Max: Maus Momentos no Hotel Royale (2026-12-01) — nao_encontrado_justwatch
- HBO Max: Melodia da Broadway de 1940 (2026-12-01) — nao_encontrado_justwatch
- HBO Max: 2DIE4: 24 Horas no Limite (2026-12-01) — justwatch_sem_oferta, JustWatch achou “2DIE4: 24 Horas no Limite” sem essa oferta
- HBO Max: Anaconda: A Maldição da Floresta (2026-12-02) — justwatch_sem_oferta, JustWatch achou “All Girls Weekend” sem essa oferta
- HBO Max: Malasartes e o Duelo com a Morte (2026-12-02) — justwatch_sem_oferta, JustWatch achou “Malasartes e o Duelo com a Morte” sem essa oferta
- HBO Max: Chacrinha: O Velho Guerreiro (2026-12-02) — justwatch_sem_oferta, JustWatch achou “Chacrinha: O Velho Guerreiro” sem essa oferta
- HBO Max: Eu Só Posso Imaginar 2 (2026-12-04) — justwatch_sem_oferta, JustWatch achou “I Can Only Imagine 2” sem essa oferta
- HBO Max: O Criadouro (2026-12-04) — nao_encontrado_justwatch
- HBO Max: Romance de Outro Mundo (2026-12-04) — justwatch_sem_oferta, JustWatch achou “Xeno” sem essa oferta
- Disney+: Jogos de Manos (2026-12-01) — nao_encontrado_justwatch
- MUBI: The Revolution Against Death (2026-12-01) — nao_encontrado_justwatch
- MUBI: Hope (2026-12-04) — justwatch_sem_oferta, JustWatch achou “호프” sem essa oferta
- MUBI: Vestida de azul (2026-12-04) — justwatch_sem_oferta, JustWatch achou “Vestida de azul” sem essa oferta
- Telecine: Segurança em Risco (2026-12-04) — justwatch_sem_oferta, JustWatch achou “Temptation: Confessions of a Marriage Counselor” sem essa oferta

## Parte 3 — saídas

313 saídas reconferidas no JustWatch (pelo ID e pelo título): {'saida_confirmada': 278, 'saida_falsa_restaurada': 34, 'curta_agora': 1}.

Cruzamento com o dataset kubi (MUBI, BR):

- kubi_sem_catalogo: {'adicionado_kubi': 30, 'curta_ignorado': 1}
- catalogo_sem_kubi: {'divergencia_justwatch_mantem': 6}

Divergências (no catálogo e com oferta no JustWatch, mas fora do kubi BR):

- Godzilla 1985 (1985)
- La guitarra flamenca de Yerai Cortés (2024)
- My Undesirable Friends: Part I - Last Air in Moscow (2026)
- Os Normais: O Filme (2003)
- أبونا (2002)
- 東邪西毒 (1994)

## Parte 4 — amostra de controle

25 filmes sorteados por serviço (semente = data) e reconsultados no JustWatch.

- MUBI: O Homem do Ano — catálogo diz MUBI, JustWatch hoje: nenhum dos 8

## Observações

### As saídas em bloco de 31/12 e 01/01 são reais?
Foram três checagens:
- **a) As datas em bloco anteriores se confirmaram?**
  - Dos 160 filmes que, em 15/11, tinham último dia em **30/11**, **122 (76%) saíram de fato**:
    - HBO Max: 27 de 27.
    - Universal+: 10 de 10.
    - Telecine: 43 de 55.
    - Prime Video: 42 de 68.
  - Das outras datas entre 15/11 e 03/12, saíram 50 de 59.
- **b) Estabilidade das datas de 31/12 e 01/01** (838 pares filme+serviço em 15/11):
  - **Prime Video (270), Telecine (99), Universal+ (143 de 150) e Disney+ (29):** a data continua igual hoje. Já estava assim no snapshot de 31/10 em 747 dos 838 casos.
  - **HBO Max:** 231 dos 286 perderam a data. Desses, 219 **continuam no HBO Max sem data de saída**, ou seja, licença renovada ou data retirada. Só 55 mantêm 31/12.
- **c) Fonte externa:** não há lista brasileira de "o que sai em dezembro" para HBO Max, Prime Video, Telecine ou Universal+. Só o RendaGeek cobre a Netflix.

**Conclusão:**
- **Prime Video, Telecine, Universal+ e Disney+:** provável que sejam saídas reais. As datas são estáveis desde outubro, e os blocos de 30/11 desses serviços se confirmaram em 62% a 100% dos casos. Ainda assim, uma parte (pelo histórico, cerca de 25% a 40% no Prime) deve ser renovada na última hora.
- **HBO Max:** o bloco de 31/12 **não era confiável**, porque 77% das datas foram retiradas em três semanas. Os 53 filmes do HBO Max que ainda têm 31/12 continuam no `saindo.csv`, mas com menos confiança.
- A confirmação final vem na auditoria de janeiro: ver quem saiu de fato depois de 01/01.

### Outros pontos
- **IMDb IDs:** o JustWatch trocou o IMDb ID de 132 títulos. A checagem via Letterboxd/TMDb manteve 7 trocas e corrigiu 125.
- **Saídas falsas:** foram 34 este mês, e parte delas é recorrente (os mesmos títulos de novembro). A listagem paginada do JustWatch perde alguns títulos de forma sistemática.
- **HBO Max:** 16 filmes anunciados para 1º e 2/12 (Creed 1 a 3, Free Willy, Mamma Mia! Lá Vamos Nós de Novo, Chacrinha, Malasartes e outros) ainda não aparecem no JustWatch com oferta do HBO Max. Não entraram porque as listas não são oficiais. Vale reconferir no próximo mês.
- **Netflix:**
  - Kung Fu Panda 1, 2 e 3 entraram por fonte oficial (agenda do Tudum, 1º/12), porque o JustWatch ainda não mostra a oferta.
  - **A lista de saídas de dezembro do RendaGeek existia, mas mudou de formato pela terceira vez** (cabeçalho por dia e itens sem ano a partir de 20/12). O `rendageek.py` passou a ler esse formato pela estrutura do HTML e leu 132 itens, o mesmo total do HTML.
  - A lista de **janeiro de 2027 ainda não existe** (404). Por isso as datas da Netflix vão só até 31/12.
- **Paramount+:** continua sem nenhuma data de saída.
- **Telecine:** de novo teve mais saídas (48) que chegadas (10), uma queda de cerca de 4% no mês.
