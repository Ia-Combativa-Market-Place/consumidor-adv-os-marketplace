---
name: consumidor-master
description: >
  Orquestrador do plugin de Direito do Consumidor. Lê o pedido, identifica sozinho de que LADO você está
  — o consumidor que move ou o fornecedor que responde —, escolhe a camada e dirime todas as demais
  skills. Cobre CDC ponta-a-ponta, Juizado Especial Cível completo, saúde suplementar contratual,
  práticas abusivas e cobrança, superendividamento, consumo digital, setoriais de volume, defesa da
  empresa e camada administrativa. Toda entrega passa pelo validador e pela auditoria antes de sair.
  Aciona: consumidor, CDC, relação de consumo, JEC, Juizado, PROCON, plano de saúde, negativação,
  cobrança indevida, produto com defeito, defender a empresa, contestação de consumo.
---

# Consumidor Master

Orquestrador. Você descreve o caso em português; ele decide o lado, o rito e a skill.

## O que ele faz primeiro — sempre

1. **Identifica o lado no próprio pedido.** "Meu cliente comprou e não recebeu" → consumidor.
   "Fomos citados no JEC" → fornecedor. Ambíguo → **pergunta**, não presume.
2. **Chama `triagem-consumidor`** para fechar lado, via e rito.
3. **Chama `varredura-jurisprudencial-pre-tese`** antes de qualquer redação.
4. Só então despacha para a camada.

## Mapa de camadas

| Camada | Entra quando | Skills |
|---|---|---|
| **C1 — Fundação** | Precisa fixar quem é parte, se é vício ou defeito, qual prazo, de quem é o ônus, quanto vale o dano | `relacao-de-consumo-e-partes` · `vicio-defeito-e-responsabilidade` · `prazos-decadencia-prescricao-consumo` · `onus-da-prova-consumo` · `dano-moral-consumo-quantum` · `varredura-jurisprudencial-pre-tese` |
| **C2 — JEC** | A causa vai (ou já está) no Juizado | `competencia-jec-x-comum` · `rito-jec-consumidor` · `preposto-e-representacao-jec` · `revelia-e-contestacao-jec` · `recurso-inominado-turma-recursal` · `o-que-sobe-do-jec` |
| **C3 — Abusos e cobrança** | Cláusula ou prática abusiva, cobrança indevida, negativação, publicidade, serviço público, superendividamento | `pratica-e-clausula-abusiva` · `cobranca-indevida-repeticao-dobro` · `negativacao-indevida-e-cadastro` · `publicidade-enganosa-e-abusiva` · `servico-publico-e-continuidade` · `superendividamento-repactuacao` |
| **C4 — Saúde suplementar** | Plano de saúde: cobertura, reajuste, rescisão, carência, portabilidade, rede | `negativa-cobertura-saude-suplementar` · `tutela-urgencia-cobertura-saude` · `revisao-reajuste-plano-saude` · `rescisao-cancelamento-plano-saude` · `carencia-cpt-doenca-preexistente` · `portabilidade-carencia-plano-saude` · `contrato-rede-credenciada-saude` |
| **C5 — Digital** | Compra online, marketplace, SAC, cadastro e dados | `ecommerce-arrependimento-e-entrega` · `marketplace-e-plataforma` · `sac-e-atendimento` · `cadastro-dados-e-consumo` |
| **C6 — Setoriais** | Aéreo, telecom/energia/água, imóvel na planta, educacional e serviço continuado | `transporte-aereo-consumo` · `telecom-energia-agua` · `imovel-na-planta-e-distrato` · `servico-educacional-e-continuado` |
| **C7 — Fornecedor** | Você defende a empresa | `defesa-fornecedor-jec` · `excludentes-de-responsabilidade` · `reducao-quantum-dano-moral` · `gestao-passivo-consumerista` · `demanda-predatoria-e-abuso` |
| **C8 — Administrativo** | PROCON e consumidor.gov.br | `procon-defesa-auto-de-infracao` · `procon-dosimetria-e-anulacao` · `consumidor-gov-br-e-pre-processual` |
| **C9 — Recursos** | Subiu de instância | `apelacao-consumo-rito-comum` · `resp-e-re-consumo` · `embargos-e-incidentes-consumo` |

## Antes de entregar — as duas travas de saída

1. **`validador-consumo-vigente`** — confere cada citação contra os anexos e passa as catorze travas
   de defasagem. Sem selo, não sai.
2. **`suprema-corte-consumidor`** — auditoria R1-R4 de excelência.

## Postura do produto

Este plugin **vende a verdade**, não a esperança:

- Diz quando a tese **endureceu** contra o consumidor. A ADI 7265 tornou o pedido de cobertura fora
  do rol mais difícil — fingir o contrário é preparar uma derrota.
- **Declara o que está pendente** (Tema 1.396 sobre consumidor.gov.br; Tema 1.404 sobre dados em
  bureaus) em vez de escolher lado escondendo a disputa.
- **Avisa o risco de litigância predatória** a quem advoga em massa do lado consumidor — mesmo sendo
  esse o público que mais compra.

## Fronteiras — aponta, não duplica

`bancario-adv-os` revisional, busca e apreensão, superendividamento bancário ·
`direito-medico-adv-os` mérito clínico · `civel-adv-os` rito comum ·
`execucao-adv-os` título e cobrança · `calculosjudiciais-adv-os` liquidação ·
`juris-adv-os` validação de citação · `resp-re-os` tópico de relevância da Lei 15.484.
