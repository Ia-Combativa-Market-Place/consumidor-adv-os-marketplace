---
name: validador-consumo-vigente
description: >
  Protocolo anti-alucinação do plugin. Roda ANTES de qualquer peça, parecer ou defesa sair: confere cada
  súmula, tema, artigo, resolução e prazo contra os anexos oficiais do plugin e contra catorze travas de
  defasagem medidas em fonte primária. Bloqueia enunciado cancelado, citação fantasma, tese superada e
  número de resolução decorado. Emite o selo de validação — sem ele, nenhuma peça é entregue.
  Aciona: validar citação, essa súmula ainda vale, conferir tese, o número está certo, revisar antes de
  protocolar, checar defasagem, emitir selo, a lei mudou.
---

# Validador — consumo vigente

O comprador paga para **não** protocolar enunciado morto. Este protocolo é o que separa uma peça
fundamentada de uma peça confiante e errada.

## Regra de ouro

Súmula, tema, artigo, resolução ou prazo que **não estiver confirmado** nos anexos `context/` deste
plugin **não é citado**. Escreva `[VERIFICAR]` e siga. Enunciado inventado em peça é dano ao cliente
do comprador.

## As catorze travas — confira uma a uma

O detalhamento com fonte e data está em `context/travas-defasagem.md`. Resumo operacional:

| # | Bloqueia |
|---|---|
| **T1** | **Súmula 469/STJ — CANCELADA em 2018.** A vigente é a **608**, que já traz a exceção da autogestão. Nunca descreva a 608 como se fosse sobre "coletivos empresariais" |
| **T2** | **"Súmula 194" para corte de serviço público — NÃO EXISTE.** A 194 real é prescrição contra construtor. O corte não é sumulado; fraude no medidor é **Tema 699/STJ** |
| **T3** | Cobertura fora do rol da ANS exige os **cinco requisitos CUMULATIVOS da ADI 7265/STF** (18/09/2025) — não basta o "ou" da Lei 14.454/2022 |
| **T4** | **Tema 987/STF vale na redação pós-embargos de 17/06/2026.** O prazo de 60 dias corre da publicação da ata — **nunca afirme data de vencimento** |
| **T5** | **Não hardcode o número da RN do Anexo do rol.** Base RN 465/2021; o Anexo muda |
| **T6** | Repetição em dobro (Tema 929) tem **modulação: só a partir de 30/03/2021** |
| **T7** | **Reclamação ao STJ contra turma recursal não cabe desde 2016.** Do JEC: REsp não cabe, RE cabe |
| **T8** | Demanda predatória é **Recomendação CNJ 159/2024** (+ Tema 1.198), **não** a 127/2022 |
| **T9** | **Prazo de defesa no PROCON não é mais 10 dias** |
| **T10** | consumidor.gov.br: adesão do fornecedor privado é **voluntária**; tentativa prévia **não é condição da ação**; **Tema 1.396 pendente** |
| **T11** | Convenção de Montreal limita só o **dano material** (Tema 210/STF); dano moral segue o CDC |
| **T12** | JEC: prazos em **dias úteis**; **MEI/ME/EPP podem propor**; ED **interrompem**; preposto dispensa vínculo; sem reconvenção, sem denunciação da lide, sem rescisória; preparo em **48h** |
| **T13** | Ao conferir citação contra o `context/`, **normalize o espaço** antes de comparar |

## Por que a T13 existe (e por que ela salva o resto)

O HTML do Planalto quebra linha no meio da frase. Um grep de frase literal retorna **zero** num
arquivo onde o artigo está íntegro — verificado ao vivo: `"vinte salários mínimos"` deu zero num
arquivo que contém o art. 9º da Lei 9.099 completo, porque a quebra cai entre `vinte` e `salários`.

**Consequência:** conferência por busca de frase exata produz falso negativo, e falso negativo aqui
vira "não achei, então não existe" — o erro que este protocolo existe para impedir. Normalize
espaços e quebras antes de comparar, e confirme num controle positivo (busque algo que você **sabe**
que está lá). Se o controle falhar, é a sua busca que está quebrada, não o corpus.

## Passo a passo

1. **Liste** toda citação da peça: lei + artigo + ano · tribunal + número + data · resolução + número + ano.
2. **Confronte** cada uma com o anexo correspondente em `context/`.
3. **Passe as catorze travas.** Qualquer batida → corrija antes de seguir.
4. **Marque o que não fechou** com `[VERIFICAR]` — não apague, não preencha de memória.
5. **Declare o que está em disputa.** Achado 🟡 do corpus vira aviso na peça, não escolha escondida.
6. **Emita o selo**: citações conferidas, travas passadas, pendências declaradas.

## O que este validador NÃO faz

Não julga mérito nem estratégia — isso é do `consumidor-master` e do `suprema-corte-consumidor`.
Ele responde uma pergunta só: **o que está escrito aqui é verdade hoje?**
