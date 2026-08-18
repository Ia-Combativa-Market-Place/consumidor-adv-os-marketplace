---
name: rito-jec-consumidor
description: >
  Descreve o rito do Juizado Especial Cível aplicado a causas de consumo: pedido, sessão de
  conciliação, audiência de instrução e julgamento, contagem de prazo em dias úteis, quando o
  advogado é facultativo ou obrigatório, mandato verbal, conciliação não presencial, citação sem
  edital, sentença e o regime de custas sem sucumbência no primeiro grau salvo má-fé. Aciona:
  montar a petição inicial do JEC, explicar o passo a passo do processo ao cliente, calcular
  prazo processual no Juizado, decidir se precisa de advogado, entender custas do primeiro grau.
---

# Rito do JEC em causas de consumo

## Quando esta skill entra
Ao estruturar a petição inicial no JEC, explicar o andamento processual ao cliente ou calcular
prazo/custas dentro do rito.

## Base normativa
Lei 9.099/1995, arts. 9º, 12-A, 14 a 23, 38 a 40, 54 e 55 (anexo `context/lei-9099-jec.md`).

## O pedido
Art. 14: o processo se instaura com pedido escrito ou oral à Secretaria — nome/qualificação/
endereço das partes, fatos e fundamentos de forma sucinta, objeto e valor. Pedido genérico é
lícito quando não for possível determinar de logo a extensão da obrigação (§2º). Pedidos podem
ser alternativos ou cumulados, se conexos e a soma não ultrapassar o limite do art. 3º (art. 15).

## Sessão de conciliação e AIJ
- Registrado o pedido, a Secretaria designa a sessão de conciliação em até 15 dias (art. 16).
- Comparecendo as duas partes de início, a sessão de conciliação se instaura desde logo, dispensados
  registro prévio de pedido e citação (art. 17).
- Não obtida a conciliação, procede-se imediatamente à audiência de instrução e julgamento (AIJ),
  desde que não haja prejuízo à defesa; se não for possível de imediato, é designada para um dos
  15 dias seguintes (art. 27).
- Na AIJ: ouvem-se as partes, colhe-se a prova e profere-se a sentença (art. 28). Documentos
  apresentados por uma parte geram manifestação imediata da parte contrária, sem interromper a
  audiência (art. 29, parágrafo único).

## Prazos em dias úteis
Art. 12-A (Lei 13.728/2018): na contagem de prazo em dias, para qualquer ato processual, inclusive
interposição de recurso, computam-se **somente os dias úteis**. Vale para todo prazo do rito —
contestação, recurso, embargos de declaração.

## Advogado — facultativo até 20 SM, obrigatório acima
Art. 9º: nas causas de valor até 20 salários mínimos, as partes comparecem pessoalmente, podendo
ser assistidas por advogado; acima de 20 SM, a assistência é **obrigatória**. Se uma parte
comparecer assistida por advogado (ou o réu for PJ/firma individual) sem que a lei exija, a outra
parte tem direito a assistência judiciária de órgão instituído junto ao Juizado (§1º). O mandato
ao advogado pode ser **verbal**, salvo quanto a poderes especiais (§3º).

## Citação — sem edital
Art. 18: citação por correspondência com AR em mão própria; para PJ/firma individual, entrega ao
encarregado da recepção, obrigatoriamente identificado; ou por oficial de justiça, independente de
mandado/carta precatória. A citação conterá cópia do pedido, dia/hora e advertência de revelia
(§1º). **Não se fará citação por edital** (§2º) — o comparecimento espontâneo supre falta ou
nulidade da citação (§3º).

## Conciliação não presencial
Art. 22, §2º (Lei 13.994/2020): é cabível a conciliação não presencial, por recursos tecnológicos
de transmissão de sons e imagens em tempo real, com o resultado reduzido a escrito. Art. 23
(mesma redação): se o demandado não comparecer ou recusar-se a participar da tentativa não
presencial, o juiz togado profere sentença.

## Sentença
Art. 38: menciona os elementos de convicção do juiz, com breve resumo dos fatos relevantes,
dispensado o relatório. Não se admite sentença condenatória por quantia ilíquida, ainda que o
pedido seja genérico (parágrafo único). Art. 39: é ineficaz a sentença condenatória na parte que
exceder a alçada. Art. 40: o juiz leigo que dirigiu a instrução submete sua decisão ao juiz
togado, que pode homologar, substituir ou determinar atos probatórios indispensáveis antes de
decidir.

## Custas
Art. 54: acesso ao JEC independe, em primeiro grau, do pagamento de custas, taxas ou despesas.
Art. 55: a sentença de primeiro grau **não condena o vencido em custas e honorários**, ressalvados
os casos de litigância de má-fé. Em segundo grau, o recorrente vencido paga custas e honorários de
10% a 20% do valor da condenação (ou do valor corrigido da causa, se não houver condenação) — ver
`recurso-inominado-turma-recursal`.

## Tese do consumidor
Usar a gratuidade de custas do primeiro grau como parte da estratégia de baixo risco financeiro do
JEC; nas causas até 20 SM, avaliar se vale abrir mão do advogado ou se a complexidade recomenda
assistência (art. 9º, §2º — o juiz pode alertar as partes sobre a conveniência do patrocínio).

## Tese do fornecedor
Contar todo prazo em dias úteis (art. 12-A) e nunca aceitar citação por edital como válida (art.
18, §2º) — se ocorrer, é nulidade a arguir. Na conciliação não presencial, recusar-se a participar
ou não comparecer leva à sentença direta do juiz togado (art. 23) — o comparecimento é estratégico,
não apenas formal.

## Armadilhas
T12 — dias úteis, não corridos. T13 — normalizar espaço em branco ao comparar citação com o anexo
`lei-9099-jec.md` (quebras de linha do HTML do Planalto geram falso negativo em grep literal).

## Fronteira
Preposto e representação do réu pessoa jurídica → `preposto-e-representacao-jec`. Revelia e
contestação → `revelia-e-contestacao-jec`. Cálculo de liquidação → `calculosjudiciais-adv-os`.
