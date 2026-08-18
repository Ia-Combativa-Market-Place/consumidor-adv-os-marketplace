---
name: triagem-consumidor
description: >
  Primeira parada de todo caso de consumo. Em três perguntas fecha o roteamento: qual LADO (o consumidor
  que move ou o fornecedor que responde), qual VIA (judicial, administrativa no PROCON, ou plataforma
  consumidor.gov.br) e qual RITO (Juizado Especial Cível ou rito comum). Devolve a skill exata que resolve
  e o que precisa ser reunido antes de redigir. Nunca redige peça — encaminha.
  Aciona: caso novo de consumo, por onde começo, é JEC ou vara comum, cabe PROCON, qual skill uso,
  triagem, defendo a empresa, o cliente foi lesado, reclamação de consumidor.
---

# Triagem — consumidor

Nenhuma peça começa antes destas três perguntas. Responder na ordem evita o erro mais caro do
consumo: escolher o rito errado e perder tempo, ou escolher o lado errado da tese.

## 1. Qual lado?

| Sinal no pedido | Lado | Camada |
|---|---|---|
| "meu cliente comprou / contratou / foi cobrado / foi negativado" | **Consumidor** (move) | C1, C3, C4, C5, C6 |
| "somos a empresa / recebi citação / contestar / nosso passivo" | **Fornecedor** (responde) | **C7** + a matéria |
| Ambíguo | **Pergunte.** Não presuma pelo tom | — |

Este plugin é **dual**: toda skill de contencioso traz a tese dos dois lados. Identificar o lado
não muda a matéria — muda qual metade da skill você lê primeiro.

## 2. Qual via?

| Via | Quando faz sentido | Skill |
|---|---|---|
| **Judicial** | Há dano a reparar, urgência, ou a via administrativa já falhou | conforme a matéria |
| **PROCON** | Prática infrativa, sanção administrativa, ou o cliente é a empresa autuada | `procon-defesa-auto-de-infracao` · `procon-dosimetria-e-anulacao` |
| **consumidor.gov.br** | Solução rápida sem litígio; documenta a recusa | `consumidor-gov-br-e-pre-processual` |

⚠️ A tentativa prévia na plataforma **não é condição da ação** e a adesão do fornecedor privado é
**voluntária** — não invente requisito (ver `validador-consumo-vigente`, T10).

## 3. Qual rito?

O divisor **não** é o direito material — é **o objeto da prova**.

| Pergunta | JEC | Rito comum |
|---|---|---|
| Valor até 40 salários mínimos? | sim | acima disso, não |
| Precisa de perícia complexa? | não cabe | sim |
| Quer renunciar ao excedente? | é o preço do JEC (art. 3º, § 3º) | não precisa |
| Parte é incapaz, preso, PJ de direito público, massa falida? | não pode | sim |

→ `competencia-jec-x-comum` fecha o teste. → `rito-jec-consumidor` conduz o rito.

## 4. O que reunir antes de redigir

Sem isto, a peça nasce fraca — independentemente do lado:

- contrato, proposta ou print da oferta (vinculação, art. 30)
- comprovante de pagamento e de cobrança
- protocolo de atendimento e histórico de SAC
- negativa por escrito (ou prova da recusa)
- extrato do cadastro, se houver negativação
- data de cada fato — **prazo em consumo tem três trilhos** (`prazos-decadencia-prescricao-consumo`)

## 5. Antes de qualquer peça

Rode `varredura-jurisprudencial-pre-tese`. Verificar o entendimento atual do tribunal de destino
custa minutos; descobrir na sentença que a tese virou custa o caso.

## Fronteira

Revisional bancária, busca e apreensão e superendividamento de origem bancária → `bancario-adv-os`.
Mérito clínico (oncológico, TEA, OPME, home care) → `direito-medico-adv-os`.
Rito comum genérico → `civel-adv-os`. Liquidação → `calculosjudiciais-adv-os`.
