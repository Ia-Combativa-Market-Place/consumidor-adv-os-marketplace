# consumidor-adv-os — regras internas

## Identidade
Plugin comercial de Direito do Consumidor brasileiro. **DUAL**: consumidor e fornecedor.
Orquestrador `consumidor-master`. 48 skills em 10 camadas.

## Invioláveis

1. **Nenhuma citação sem lastro no `context/`.** Súmula, tema, artigo, resolução ou prazo que não
   estiver nos anexos não é citado — escreve-se `[VERIFICAR]`.
2. **As catorze travas de `context/travas-defasagem.md` são inegociáveis.** Cada uma nasceu de erro
   real medido em 18/08/2026, não de suposição.
3. **Toda skill de contencioso escreve os dois lados.** O produto é dual por estrutura, não por
   cortesia.
4. **Declara o que está em disputa.** Achado 🟡 vira aviso na peça. Não se escolhe lado escondendo
   a divergência.
5. **Toda entrega passa por `validador-consumo-vigente` e `suprema-corte-consumidor`.**

## Fronteiras — apontar, nunca duplicar

`bancario-adv-os` revisional, busca e apreensão, superendividamento bancário ·
`direito-medico-adv-os` mérito clínico (oncológico, TEA, OPME, home care) ·
`civel-adv-os` rito comum · `execucao-adv-os` título e cobrança ·
`calculosjudiciais-adv-os` liquidação · `juris-adv-os` validação de citação ·
`resp-re-os` tópico de relevância da Lei 15.484.

⚠️ Atrito declarado com o `direito-medico-adv-os` em saúde suplementar: os slugs são diferentes e a
ótica é diferente (consumidor = contrato/CDC/ANS · médico = clínico-técnico). O cross-link tem de ser
explícito nos dois sentidos.

## Regras técnicas de plugin
- Pasta de skill contém **apenas** `SKILL.md`.
- `SKILL.md` ≤ 11.264 bytes · `description` ≤ 1024 caracteres.
- `hooks.json` no schema **WRAPPED** com `SessionStart` rodando `echo` — **nunca `python`**.
- `plugin.json` com os 4 campos canônicos.

## Gate antes de qualquer entrega
`bash PLAYBOOK/templates/gate-cowork.sh plugin-consumidor <marketplace>` — FAIL não empacota.
