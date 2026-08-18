# consumidor-adv-os

**Sistema operacional do advogado de Direito do Consumidor brasileiro — os dois lados.**

Você descreve o caso em português. O `consumidor-master` identifica sozinho se você **move** a ação
pelo consumidor ou **defende** o fornecedor, escolhe o rito e chama a skill certa.

## O que cobre

| Camada | Conteúdo |
|---|---|
| Fundação CDC | Partes, vício × defeito, os três trilhos de prazo, ônus da prova, dano moral e quantum |
| Juizado Especial Cível | Competência, rito, preposto, revelia, recurso inominado, o que sobe e o que não sobe |
| Práticas abusivas e cobrança | Cláusula abusiva, cobrança indevida e repetição em dobro, negativação, publicidade, serviço público, superendividamento |
| Saúde suplementar | Cobertura, tutela de urgência, reajuste, rescisão, carência, portabilidade, rede credenciada |
| Consumo digital | E-commerce e arrependimento, marketplace e plataforma, SAC, cadastro e dados |
| Setoriais de volume | Transporte aéreo, telecom/energia/água, imóvel na planta, educacional e serviço continuado |
| Lado fornecedor | Contestação padrão, excludentes, redução de quantum, gestão de passivo, demanda predatória |
| Administrativo | PROCON (defesa, dosimetria, anulação) e consumidor.gov.br |
| Recursos | Apelação, REsp e RE, embargos e incidentes |

## Por que ele é diferente

**É dual de verdade.** Toda tese de contencioso nasce em par — ataque e defesa. Quem advoga para o
consumidor escreve melhor sabendo como a empresa vai contestar; quem defende a empresa precisa saber
o que vem pela frente.

**Não inventa citação.** O plugin carrega a lei-seca capturada do Planalto e um protocolo de
validação com catorze travas de defasagem — cada uma nascida de um erro real, medido em fonte primária.
Enunciado cancelado, citação fantasma e tese superada são bloqueados antes da peça sair.

**Vende a verdade.** Diz quando a tese endureceu contra o consumidor, declara o que ainda está em
disputa nos tribunais, e avisa sobre o risco de litigância predatória a quem advoga em massa.

## Como usar

```
/consumidor          abre o caso — o master decide o resto
/triagem-consumo     fecha lado, via e rito
/jec                 conduz no Juizado
/defender-empresa    o lado fornecedor
/plano-saude         saúde suplementar pela ótica do contrato
/validar-consumo     confere toda citação antes de protocolar
/auditar-peca        auditoria R1-R4, inclusive o ataque adversário
```

## Aviso

Ferramenta de apoio ao advogado. Não substitui análise profissional, não emite parecer vinculante e
não dispensa a conferência das fontes. A responsabilidade técnica pela peça é de quem a assina.
