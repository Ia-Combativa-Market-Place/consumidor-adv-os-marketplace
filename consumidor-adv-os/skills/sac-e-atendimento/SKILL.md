---
name: sac-e-atendimento
description: >
  Estrutura tese em cima do descumprimento do SAC — Decreto 11.034/2022 (nunca citar o
  revogado Decreto 6.523/2008): prazos de resposta, canais e horário mínimo de atendimento
  telefônico, acessibilidade, gravação e histórico obrigatórios, vedação de repetir a demanda
  já registrada, cancelamento com efeito imediato. Cobre o descumprimento como tese do
  consumidor (falha de serviço, inversão de ônus da prova) e como risco administrativo do
  fornecedor (autuação PROCON). Aciona: SAC não resolveu ou não respondeu no prazo, empresa
  fez o cliente repetir a reclamação, cancelamento não foi efetivado de imediato, dúvida sobre
  gravação de ligação como prova, defesa de fornecedor autuado por falha no SAC.
---

# SAC e atendimento ao consumidor

## Quando esta skill entra
Falha no atendimento eletrônico ou telefônico do fornecedor — prazo, canal, gravação,
repetição de demanda, ou cancelamento não efetivado — de um lado ou de outro.

## Base normativa
Decreto 11.034/2022 (anexo `context/decreto-11034-sac.md`) — **vigente**; regulamenta o CDC
quanto ao SAC. **Revogou o Decreto 6.523/2008** (art. 17) — citar o 6.523 como norma vigente é
erro de defasagem.

## Obrigações do Decreto 11.034/2022 — e a tese de cada lado

| Obrigação | Artigo | Tese do consumidor quando descumprida | Risco administrativo do fornecedor |
|---|---|---|---|
| Acesso 24h/7 dias por ao menos 1 canal | art. 4º | Falha de serviço (CDC art. 14) | Autuação PROCON (art. 16 do decreto → CDC art. 56) |
| Atendimento telefônico ≥ 8h/dia, com opção humana | art. 5º, I | Idem | Idem |
| Tempo máximo de espera para atendente e para transferência ao setor competente definitivo | art. 5º, III | Reforça a falha de resolutividade | Idem |
| Resposta em até **7 dias corridos** do registro | art. 13, caput | Mora no dever de informação | Idem |
| Vedado exigir repetição da demanda já registrada | art. 10 | Reforça alegação de descaso/desorganização | Idem |
| Gravação da ligação mantida **90 dias** (art. 12, §3º) | art. 12, §3º | Ônus da prova pode se inverter contra quem não preservou a gravação | Fiscalização pode exigir a gravação |
| Histórico do atendimento mantido **2 anos** | art. 12, §5º | Prova de reclamações reiteradas — agravante de dano moral e de dosimetria PROCON | Idem |
| Cancelamento com efeito **imediato**, independente de adimplência (salvo processamento técnico) | art. 14, II | Cobrança pós-cancelamento vira ilícito autônomo (CDC art. 42, parágrafo único) | Autuação + risco de repetição em dobro |
| Vedada publicidade durante espera sem consentimento | art. 4º, §5º | — | Autuação |

## Acessibilidade e princípios do tratamento
Art. 6º: acessibilidade obrigatória em todos os canais do SAC. Art. 8º: tratamento garante
tempestividade, segurança, privacidade e resolutividade, observados dignidade, boa-fé,
transparência, eficiência, eficácia, celeridade e cordialidade (parágrafo único).

## Acompanhamento das demandas
Art. 12: direito do consumidor de acompanhar toda demanda por registro numérico. §1º: acesso ao
histórico sem ônus. §2º, I: histórico enviado em até **5 dias corridos** da solicitação.

## Tese do consumidor
Somar o descumprimento de qualquer obrigação da tabela à falha de serviço do CDC art. 14
(responsabilidade objetiva); usar a ausência de gravação/histórico como fato que pesa contra o
fornecedor na prova; cobrança após pedido de cancelamento não atendido de imediato é cobrança
indevida autônoma, sujeita à repetição em dobro (CDC art. 42, parágrafo único — ver T6 sobre a
modulação temporal dessa regra).

## Tese do fornecedor
Documentar o cumprimento pontual de cada obrigação (prazo de resposta, gravação preservada,
histórico mantido) como prova de diligência; para autuação PROCON, verificar se a fiscalização
observou o rito próprio do decreto de sanções antes de aplicar multa; **art. 1º, parágrafo único**
(Decreto 11.034/2022): "os órgãos ou as entidades reguladoras considerarão o porte do fornecedor do
serviço regulado" — argumento de proporcionalidade em setores regulados.
⚠️ O art. 3º do decreto é frase única (gratuidade do acesso ao SAC) e **não tem parágrafos** — citar
"art. 3º, § 4º" é dispositivo inexistente.

## Armadilhas
Citar o Decreto 6.523/2008 como se estivesse vigente é erro de defasagem — foi expressamente
revogado pelo art. 17 do Decreto 11.034/2022. O decreto **não fixa** um número exato de "vedação
de transferência sem resolução": o que existe é o tempo máximo de espera para transferência ao
setor competente (art. 5º, III, "b") somado à vedação de repetir a demanda (art. 10) — não
parafrasear como se houvesse um artigo único e literal com esse nome.

## Fronteira
Cobrança indevida e repetição em dobro após cancelamento não efetivado →
`cobranca-indevida-repeticao-dobro`. Gestão de passivo, política de acordo × litigar e defesa
administrativa em PROCON → `gestao-passivo-consumerista`.
