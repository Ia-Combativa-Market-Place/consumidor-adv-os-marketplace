# Travas de defasagem — leia ANTES de citar qualquer coisa

> Cada trava abaixo nasceu de um erro **real, medido** na pesquisa de 18/08/2026 — não é lista genérica.
> Três delas corrigiram erro do próprio coordenador do build ou do brief.
> ⚠️ O conhecimento de treino do modelo é anterior a boa parte disto. **A fonte vence a memória, sempre.**

| # | Trava | O que erra quem confia na memória |
|---|---|---|
| **T1** | **Súmula 469/STJ está CANCELADA** desde 11/04/2018. A vigente é a **608/STJ**: "Aplica-se o CDC aos contratos de plano de saúde, **salvo os administrados por entidades de autogestão**." | Citar a 469 é citar enunciado morto — e "esquecer" a exceção da autogestão, que hoje é letra da súmula. **Nunca** descrever a 608 como se fosse sobre "coletivos empresariais". |
| **T2** | **"Súmula 194/STJ" para corte de serviço público por débito pretérito NÃO EXISTE.** A Súmula 194 real trata de prescrição contra construtor por defeito de obra. | A regra do corte **não é sumulada** — é jurisprudência reiterada. O **Tema 699/STJ** cobre só o subcaso de fraude no medidor. Citação fantasma que se propaga entre fontes secundárias. |
| **T3** | **Cobertura fora do rol da ANS exige os CINCO requisitos CUMULATIVOS da ADI 7265/STF** (Pleno, j. 18/09/2025): (i) prescrição de médico/odontólogo assistente habilitado; (ii) inexistência de negativa expressa da ANS ou pendência de PAR; (iii) ausência de alternativa terapêutica no rol; (iv) eficácia e segurança por medicina baseada em evidências **de alto nível**; (v) registro na **Anvisa**. | O § 13 do art. 10 da Lei 9.656 diz "ou" — mas a ADI tem efeito vinculante e **endureceu** o teste. Redigir só com a Lei 14.454/2022 é redigir para perder: a defesa da operadora tem a ADI 7265 como tese central. O ônus é de quem pede (CPC 373). |
| **T4** | **STF Tema 987 vale na redação PÓS-EMBARGOS de 17/06/2026**: responsabilidade **solidária** com excludente de "dúvida razoável após análise de diligência qualificada"; ilícito civil **contra a honra volta ao regime do art. 19**; art. 19 preservado para e-mail, videoconferência fechada, mensageria privada e provedores sem interferência no fluxo; **"presunção (relativa) de culpa"**. | Parar na versão de mérito de 27/06/2025 entrega tese superada. **O prazo de 60 dias do dever de cuidado corre da publicação da ata dos embargos — NUNCA afirmar uma data de vencimento.** |
| **T5** | **Não hardcodar o número da RN do Anexo do rol.** A base é a **RN 465/2021**, mas o Anexo muda: vale a **RN 671/2026** desde 01/07/2026; a **RN 678/2026** só entra em vigor em **01/09/2026**. | Citar "a RN do rol" com número fixo envelhece em semanas. Citar a base + mandar conferir a versão vigente do Anexo na ANS. |
| **T6** | **Repetição em dobro (art. 42, § único / Tema 929) tem MODULAÇÃO**: dispensa má-fé apenas para cobranças **a partir de 30/03/2021**. | Aplicar a regra nova a cobrança de 2019 é erro de data de corte — anteriores seguem o regime antigo (exige má-fé). |
| **T7** | **Reclamação ao STJ contra acórdão de Turma Recursal NÃO CABE mais desde 2016.** | Premissa comum e desatualizada. Do JEC: **REsp não cabe**; **RE cabe**. |
| **T8** | **Demanda predatória: o ato é a Recomendação CNJ 159/2024** (+ **Tema 1.198/STJ**), **não** a Recomendação CNJ 127/2022. | A 127/2022 não trata de litígio de consumo. Erro que estava no próprio brief deste plugin e foi corrigido pela pesquisa. |
| **T9** | **O prazo de defesa no PROCON não é mais de 10 dias.** | Conferir o prazo vigente antes de peticionar — número decorado está defasado. |
| **T10** | **Adesão do fornecedor privado ao consumidor.gov.br é VOLUNTÁRIA**, e a tentativa prévia **não é condição da ação**. O **Tema 1.396/STJ** está afetado — declarar a pendência, não fingir que está resolvido. | Afirmar obrigatoriedade de adesão, ou que faltaria interesse de agir sem tentativa prévia, é inventar requisito. |
| **T11** | **Convenção de Montreal/Varsóvia limita só o dano MATERIAL** (Tema 210/STF). Dano **moral** segue o CDC, com reparação integral. | Aplicar o teto da Convenção ao dano moral é errar a favor da companhia aérea. |
| **T12** | **No JEC: prazos em dias ÚTEIS** (art. 12-A, Lei 13.728/2018) · **MEI, ME e EPP PODEM propor** (art. 8º, § 1º, II, redação da LC 147/2014 — o inciso que citava a Lei 9.841/1999 está revogado) · **embargos de declaração INTERROMPEM** o prazo · **preposto dispensa vínculo empregatício** (art. 9º, § 4º) · **não cabe reconvenção** (cabe pedido contraposto) · **não cabe intervenção de terceiro** (mata a denunciação da lide) · **não cabe rescisória** · preparo em **48 horas**. | Contar prazo corrido, achar que só pessoa física propõe, ou tentar denunciar a lide no JEC. |
| **T13** | **Ao conferir citação contra os anexos deste `context/`, normalize o espaço em branco antes de comparar.** O HTML do Planalto quebra linha no meio da frase. | Grep de frase literal dá **falso negativo**: `"vinte salários mínimos"` retorna zero num arquivo onde o art. 9º está íntegro. Verificado ao vivo em 18/08/2026. |

| **T14** | **O art. 940 do CC tem DUAS hipóteses, não três.** Literal: quem demanda por dívida já paga *sem ressalvar as quantias recebidas* → **dobro do cobrado**; quem *pede mais do que for devido* → **equivalente do excesso exigido**. Ressalva final: "salvo se houver prescrição". | **Não existe hipótese de "dívida não vencida"** — é confusão comum, e foi o único erro crítico que passou pelo build desta camada. Passou porque o Código Civil **não estava no corpus** e a skill se apoiou em memória, achando o texto "pacífico". |

## Lição estrutural — de onde o erro entra

As duas auditorias jurídicas deste plugin acharam três erros críticos. **Todos os três nasceram no
mesmo lugar: um dispositivo citado sem anexo contra o qual conferir.**

- Dispositivo inexistente (art. 3º, § 4º do Decreto 11.034) → o decreto *estava* no corpus, mas o
  parágrafo foi presumido.
- Inciso trocado (CDC art. 51, XI em vez de I e IV) → o CDC estava no corpus e o corpo do texto já
  ressalvava, mas o **cabeçalho em negrito** ficou errado — e cabeçalho é o que se copia.
- Hipótese inventada (art. 940 do CC) → o CC **não estava** no corpus.

Por isso o `context/` ganhou, depois do build, `codigo-civil-consumo.md` e `cpc-consumo.md`.
**Regra que fica:** se um dispositivo não tem anexo, ele não é "pacífico" — ele é não verificado.
"Texto estável" é como a memória se disfarça de fonte.

## Regra de ouro

Se um número, súmula, tema ou resolução **não estiver confirmado** nos anexos deste `context/`,
a skill **declara a incerteza e manda conferir** — nunca preenche com memória. Enunciado inventado
em peça é dano ao cliente do comprador, e o comprador pagou justamente para não correr esse risco.
