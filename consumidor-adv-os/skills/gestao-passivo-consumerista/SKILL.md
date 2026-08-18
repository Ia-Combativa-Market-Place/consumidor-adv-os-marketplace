---
name: gestao-passivo-consumerista
description: >
  Estrutura a política de gestão de passivo consumerista do fornecedor: o critério objetivo entre
  fazer acordo ou litigar, com foco no preço real de recorrer no JEC (art. 55 da Lei 9.099/1995 —
  sem sucumbência em 1º grau salvo má-fé, mas com custas e honorários de 10% a 20% se o recorrente
  perder em 2º grau), a estratégia de provisionamento de contingência, o uso de CEJUSC e mediação
  pré-processual, e a adesão voluntária ao consumidor.gov.br como alavanca de redução de passivo
  e atenuante em multa administrativa. Aciona quando o fornecedor precisar decidir política de
  acordo em massa, avaliar se compensa recorrer de uma condenação no JEC, ou estruturar programa
  de resposta a reclamações.
---

# Gestão de passivo consumerista

## Quando esta skill entra

O fornecedor tem volume relevante de reclamações ou ações de consumo e precisa de critério
objetivo — não caso a caso — para decidir quando acordar, quando litigar e quando recorrer.

## Base normativa

Lei 9.099/1995, art. 55, capturado verbatim em `context/lei-9099-jec.md`. Resolução CNJ 125/2010
(Política Judiciária Nacional de tratamento adequado de conflitos) e Lei 13.140/2015 (Lei da
Mediação) para CEJUSC. Decreto 8.573/2015 e Decreto 2.181/1997, art. 25, VI (incluído pelo Decreto
10.887/2021), para consumidor.gov.br.

## O preço real de recorrer no JEC — o número que decide a estratégia

Texto do **art. 55, caput, Lei 9.099/1995**: "A sentença de primeiro grau não condenará o vencido
em custas e honorários de advogado, ressalvados os casos de litigância de má-fé. Em segundo grau,
o recorrente, vencido, pagará as custas e honorários de advogado, que serão fixados entre dez por
cento e vinte por cento do valor de condenação ou, não havendo condenação, do valor corrigido da
causa."

Em outras palavras:

- **1º grau:** sem custas nem honorários advocatícios, **salvo litigância de má-fé**. **Perder no
  1º grau é barato** para o fornecedor — não há sucumbência a temer além da própria condenação.
- **2º grau:** se o fornecedor recorrer e **perder**, paga custas **+ honorários de 10% a 20%**
  sobre o valor da condenação (mesmo art. 55).
- **Preparo do recurso:** 48 horas após a interposição, independentemente de intimação, sob pena
  de deserção (art. 42, §1º) — prazo autônomo e curtíssimo, frequentemente perdido por quem trata
  só o prazo recursal de 10 dias (art. 42, caput) como o único a vigiar.

**Consequência para a política de passivo:** recorrer só compensa quando (a) a tese é sólida o
bastante para reverter na Turma Recursal, ou (b) o valor da condenação é alto o suficiente para que
os 10-20% de honorários no pior cenário sejam absorvíveis frente ao risco de criar precedente
desfavorável repetido. Processos de valor baixo com tese fraca: **acordo ou não recorrer** é
matematicamente mais barato que litigar.

**Critério objetivo sugerido para triagem em massa:**

1. Valor da condenação × probabilidade estimada de reversão na Turma Recursal (com base em
   histórico de teses análogas — ver [[demanda-predatoria-e-abuso]] para o risco inverso de
   padronizar demais).
2. Custo esperado de recorrer e perder (10-20% de honorários) versus custo de um acordo imediato.
3. Risco de precedente repetido — um processo isolado de valor baixo pode justificar acordo mesmo
   com tese boa, se o objetivo é conter exposição de imagem ou volume de novas ações.

## CEJUSC e mediação pré-processual

Os Centros Judiciários de Solução de Conflitos e Cidadania (CEJUSC) têm competência para conduzir
e homologar acordos pré-processuais e processuais, com relações de consumo entre os focos
declarados das plataformas digitais de conciliação do Judiciário. Empresas com alto volume de
reclamações (bancos, operadoras, varejo online) costumam ter mutirões e câmaras dedicadas de
CEJUSC — entrar nesse fluxo antes da citação/audiência reduz custo de deslocamento de prepostos e
permite política de acordo padronizada por faixa de valor.

## consumidor.gov.br como alavanca de redução de passivo

A adesão do fornecedor privado ao consumidor.gov.br é **voluntária** — a obrigatoriedade do
Decreto 8.573/2015 recai sobre órgãos/entidades da administração pública federal (migrar suas
próprias plataformas), não sobre empresas privadas. Não há lei que obrigue um fornecedor privado a
se cadastrar.

**Duplo benefício da adesão voluntária:**

1. **Redução de volume de ações.** Resolver a reclamação na plataforma, antes de virar processo,
   reduz diretamente o número de novas ações que entram no passivo.
2. **Atenuante em multa administrativa.** Ter aderido à plataforma Consumidor.gov.br é
   circunstância **atenuante** na dosimetria de multa do PROCON (Decreto 2.181/1997, art. 25, VI,
   incluído pelo Decreto 10.887/2021) — reduz a pena-base em eventual autuação.

Uma vez que a empresa adere voluntariamente, assume o compromisso operacional de responder as
reclamações em prazo definido pela Senacon — o descumprimento reiterado prejudica seus indicadores
públicos de desempenho na plataforma, mas o vínculo de origem continua sendo de **adesão**, não
legal-coercitivo.

## Armadilhas

- **T9** — o prazo de defesa no PROCON **não é mais de 10 dias**. A redação vigente do art. 42 do
  Decreto 2.181/1997, dada pelo Decreto 10.887/2021, ampliou para **20 dias**, contados do
  recebimento da notificação. Confirmar o prazo vigente antes de peticionar em processo
  administrativo — número decorado está defasado.
- **T10** — adesão ao consumidor.gov.br é voluntária, e a tentativa prévia **não é condição da
  ação** — mas o **Tema 1.396/STJ** está afetado (07/10/2025) exatamente sobre se a ausência de
  tentativa extrajudicial prévia afasta o interesse de agir. Declarar a pendência do tema em
  qualquer peça que trate do assunto, nunca afirmar como resolvido. `[VERIFICAR — resultado do
  Tema 1.396/STJ antes de tratar a questão como pacificada]`.
- Não existe valor de multa PROCON fixo em reais — o CDC art. 57 fala em UFIR (extinta); cada
  PROCON usa índice de atualização próprio. Nunca afirmar faixa de multa em reais sem checar o ato
  normativo do PROCON específico do caso.
- Recorrer "por hábito" sem calcular a exposição do art. 55 é o erro mais comum de política de
  passivo mal desenhada — o cálculo acima deve ser feito antes de definir a diretriz, não caso a
  caso sob pressão de prazo.

## Fronteira

Dosimetria completa de multa administrativa e teses de anulação do auto de infração ficam com este
plugin no recorte de processo administrativo PROCON (skills próprias de camada administrativa).
Cálculo de correção monetária aplicada a valores de acordo é `calculosjudiciais-adv-os`. Cobrança
e execução de crédito próprio do fornecedor (não é dano ao consumidor) é `execucao-adv-os`.
