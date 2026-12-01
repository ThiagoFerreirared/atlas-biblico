# Atlas Bíblico

Site público de estudo bíblico enciclopédico — **https://atlas-biblico-beryl.vercel.app/**.

## Estado do acervo (14 de novembro de 2026)

A edição consolidada do PDF **Atlas Bíblico — Aulas 1 a 24** está importada como conteúdo estruturado do site, sem necessidade de consultar o PDF para ler as aulas.

- 24 aulas (5 de fundamentos e 19 sobre Gênesis);
- 77 blocos temáticos, 124 ocorrências de referências cruzadas e 48 perguntas abertas;
- 116 referências bíblicas distintas, com os textos completos da Bíblia Livre (além das paráfrases do PDF);
- 31 temas de debates registrados;
- texto bíblico integral de Gênesis 1 (31 versículos), 2 (25) e 3 (24) — **80 versículos**;
- **69 versículos com cobertura inicial dos estudos:** Gênesis 1:1–31, 2:1–25 e 3:1–13;
- seis módulos de explicações em cada um desses 69 versículos (414 módulos possíveis), contextualizados pelos trechos originais das aulas; o sexto módulo é **Síntese do estudo**;
- **Gênesis 1:1–31, Gênesis 2:1–25 e Gênesis 3:1–13 possuem aprofundamento editorial individual** com explicações passo a passo, termos hebraicos quando relevantes, interpretações comparadas, limites das evidências e sínteses. Os 24 estudos originais seguem preservados no acervo sem provas obrigatórias;
- versículos 3:14–24 disponíveis **para leitura**, sem atribuição indevida de comentário que o PDF não possui. Gênesis 4–50 permanece em preparação.

### Estado do repositório

A branch `main` contém as 24 aulas, 69 estudos aprofundados e os roteiros dos capítulos 1, 2 e 3. GitHub Actions valida o conteúdo e compila o site. A publicação externa é administrada exclusivamente pelo mantenedor, fora deste fluxo de edição.

### Precisão da fonte

O PDF consolidado não é a transcrição literal do chat de estudo. Em várias aulas, uma análise abrange **mais de um versículo**. Gênesis 2 e 3 continuam respeitando os tópicos que o PDF contém. Em **Gênesis 1–3 até 3:13**, o Atlas inclui uma ampliação editorial dos temas presentes nas Aulas 06–24, sem alegar que ela seja transcrição literal da conversa anterior. Ela aprofunda a lógica, limites e exemplos já presentes na fonte. A escrita hebraica usada nesses estudos foi confrontada com o [texto hebraico de Gênesis 1 no Mechon-Mamre](https://mechon-mamre.org/p/pt/pt0101.htm). Se uma informação não puder ser sustentada por essas fontes, não deve aparecer como fato verificado.

**Discrepância identificada no PDF:** o apêndice afirma que o estudo terminou em Gênesis 3:13, mas também conta 12 versículos do capítulo 3 e 68 versículos ao todo. A contagem inclusiva de 3:1–13 é 13, e 31 + 25 + 13 = **69**. O site adota os limites de passagens descritos nas aulas, sem ocultar a divergência.

Não são atribuídas automaticamente pontuações de exercícios anteriores: apenas a Aula 1 tinha resultado histórico registrado 4/4. Os demais resultados não estavam integralmente disponíveis.

## Navegação

- `/` — Biblioteca dos 66 livros e filtros
- `/estudos/` — As 24 aulas consolidadas
- `/estudos/1/` a `/estudos/24/` — Texto integral consolidado da aula, referências com texto bíblico e perguntas
- `/estudos/debates/` — Índice de debates e acompanhamento documentado
- `/livros/genesis/` — Gênesis e capítulos com estudos disponíveis
- `/livros/genesis/1/` a `/livros/genesis/3/` — Leitura contínua ou por versículos, prévia e aulas ligadas
- `/livros/genesis/{capitulo}/{versiculo}/` — Versículo e seis módulos, conexões e retorno ao capítulo
- `/progresso/` — Indicadores de leitura, estudo e revisão espaçada
- `/busca/` — Pesquisa estática em livros, aulas, conexões e Gênesis 1–3

## Funcionalidade

Sem login ou banco de dados no MVP. O progresso individual (leitura, módulos abertos/concluídos e revisão em 1/7/30 dias) é registrado no `localStorage` do navegador. Isso **não sincroniza entre aparelhos** e será perdido se os dados locais forem apagados.

**Decisão editorial:** a experiência principal do Atlas não exibe questões, provas, simulados ou notas. Os seis módulos apresentam explicações e uma síntese final. Os questionários originais permanecem guardados no arquivo estruturado das aulas, sem aparecer na navegação ou interromper a leitura. A fonte integral de cada aula continua disponível em um link discreto, separado dos módulos.

## Fonte e licenciamento

**Estudos:** material consolidado fornecido pelo autor do Atlas, datado de 14/11/2026. Estruturado em `src/data/aulas.js` e associado a trechos em `src/data/cobertura.js`.

**Texto bíblico:** Bíblia Livre (BLIVRE), © 2018 Diego Santos, Mario Sérgio e Marco Teles. Licença [Creative Commons Attribution 3.0 Brasil](https://creativecommons.org/licenses/by/3.0/br/). Fonte original: [Bíblia Livre](https://github.com/blivre/BibliaLivre); distribuição consultada: [biblia.publica](https://github.com/Projeto-Euaggelion/biblia.publica). O texto publicado é o da versão 2018; paráfrases do PDF são indicadas separadamente.

## Desenvolvimento e publicação

Astro 5, exportação estática e conteúdo em JS versionado, sem CMS.

```bash
npm install
npm run dev
npm run build
```

O GitHub Actions valida a curadoria dos 69 versículos, os registros das 24 aulas, as análises aprofundadas, os roteiros de Gênesis 1–3, os 80 versículos de leitura, as 116 passagens cruzadas e a compilação completa. Os testes do repositório não substituem a verificação visual no computador. **Publicação e hospedagem ficam por conta do mantenedor; este projeto não executa nenhuma operação nelas.**

## Atualização posterior à auditoria — Aula 25 (14/11/2026)

**Aula 25: Gênesis 3:14–15**, disponível nos seis módulos de cada versículo e no catálogo de aulas. Total: **25 aulas**, **71 versículos com aprofundamento** e **37 debates registrados**, incluindo os novos DB-034 a DB-039. O acervo original permanece integralmente em `src/data/aulas.js` sem modificações. A Aula 25 fica em `src/data/aulas-novas.js` e é integrada por `src/data/catalogo-aulas.js`, preservando o hash da auditoria histórica. Passagens recém-incluídas com tradução de estudo são identificadas como tal e não devem ser atribuídas à Bíblia Livre. O site continua sem avaliações obrigatórias. A Vercel permanece sob controle do mantenedor.

## Próximos estudos

Aula 26 — **Gênesis 3:16–19**. Os textos de leitura de Gênesis 3:14–24 já estão disponíveis, mas os comentários desse trecho somente serão criados a partir da nova aula real.

Esta versão foi concebida para que novas aulas possam ser adicionadas ao repositório sem recriar manualmente uma página para cada versículo.

## Aula 26 — Gênesis 3:16–19 (16/11/2026)

A Aula 26 amplia o estudo com quatro versículos, preservando os 24 registros originais auditados. O catálogo totaliza **26 aulas**, **75 versículos aprofundados**, **450 módulos de estudo** e **43 questões em investigação**. Os novos debates DB-040 a DB-045 tratam de parto e dor, `teshuqah`, domínio, solo amaldiçoado, vegetação espinhosa e mortalidade. Aulas e conexões não têm avaliações obrigatórias. Próximo trecho: Gênesis 3:20–24. Vercel e publicação permanecem sob controle do mantenedor.

## Aula 27 — Gênesis 3:20–24 (18/11/2026)

A Aula 27 completa o capítulo 3 de Gênesis, com cinco estudos individuais e seus seis módulos. O catálogo passa a **27 aulas**, **80 versículos com aprofundamento** e **480 módulos possíveis**, abrangendo Gênesis 1:1–3:24. Foram preservados integralmente os 24 registros originais auditados em `src/data/aulas.js`. O caderno possui **50 debates**, incluindo DB-046 a DB-052, ainda abertos. A aula distingue expressamente vestes de pele e hipóteses de sacrifício, conhecimento do bem e do mal e releituras da árvore da vida. Textos novos de referência são identificados como traduções de estudo, sem alterar os textos BLIVRE já preservados. Nenhum quiz é obrigatório. Próximo estudo proposto: Gênesis 4:1–5. A Vercel não é alterada pelo projeto.

## Aula 28 — Gênesis 4:1–5 (19/11/2026)

O Atlas possui **28 aulas**, **85 versículos aprofundados** (510 módulos) e **106 versículos para leitura** (Gênesis 1–4 completos). O texto BLIVRE de Gênesis 4 foi adicionado em `src/data/genesis4-texto.js` sob CC BY 3.0 Brasil e sua fonte foi conferida em `https://biblialivreonline.com.br/biblia/genesis/4/`; apenas 4:1–5 têm estudo completo em `src/data/genesis4-profundo.js`. As Aulas 1–24 permanecem auditadas e intactas em `src/data/aulas.js`, com expansão separada em `src/data/aulas-novas.js`. **57 debates** registrados, incluindo DB-053–DB-059. O motivo exato da rejeição da oferta de Caim não é explicitado; nenhuma avaliação obrigatória foi acrescentada. Próxima aula: Gênesis 4:6–8. A Vercel permanece sob controle do mantenedor.

## Aula 29 — Gênesis 4:6–8 (01/12/2026)

O Atlas tem **29 aulas**, **88 versículos aprofundados** (528 módulos) e **106 versículos disponíveis para leitura** (Gênesis 1–4). Gênesis 4:6–8 recebeu os seis módulos por versículo, com estudo aprofundado de *se'et*, *chatta't rovets*, *teshuqah*, *mashal* e da variante 'Vamos ao campo' do versículo 8. O texto BLIVRE do capítulo 4 permanece preservado, e a variante é identificada em comentário como leitura transmitida no Pentateuco Samaritano, Septuaginta, Peshitta e Vulgata. O caderno contém **63 debates** (DB-060–DB-065 recém-abertos). A auditoria das 24 aulas originais permanece intacta. Próxima aula: Gênesis 4:9–12. Nenhuma avaliação obrigatória e nenhuma alteração direta na Vercel.

## Aula 30 — Gênesis 4:9–12 (01/12/2026)

Aula 30 integrada ao Atlas: **30 aulas, 92 versículos com aprofundamento individual**, **552 módulos** e **106 versículos para leitura** (Gênesis 1–4). Os versículos 4:9–12 apresentam o interrogatório de Caim, o plural hebraico *demei* ('sangues'), o clamor do sangue no solo e a condição *na va-nad* (fugitivo e errante). Foram adicionados DB-066 a DB-072 ao caderno, totalizando **70 debates**. Leituras rabínicas de Sanhedrin 4:5 e Rashi são distinguidas do texto original, assim como as diferenças entre hebraico e Septuaginta. Os dados originais das 24 aulas auditadas permanecem intocados em `src/data/aulas.js`. Gênesis 4:13–26 permanece apenas para leitura. Sem questionários obrigatórios. Próxima aula: 4:13–16. A Vercel não é alterada.
