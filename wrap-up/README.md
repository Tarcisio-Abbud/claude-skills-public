# wrap-up

**O problema:** uma sessão longa com um agente de IA termina com coisa solta: um commit que não
subiu, uma dúvida que ninguém respondeu, um aprendizado que só existe na conversa. Aí vem o
`/clear` e tudo some. A próxima sessão redescobre o que já se sabia, ou pior, não descobre.

**O que faz:** `/wrap-up:wrap-up` fecha a sessão em seis passos, cada um com um critério de
"feito" verificável:

1. **Inventário:** o que mudou no git e o que a conversa decidiu; uma única pergunta resolve os
   pontos que ficaram no ar.
2. **Aprendizados e pendências:** cada aprendizado vai para o lugar certo (docs do repositório
   ou memória). Uma pendência só sobrevive à sessão com um motivo registrado: **decisão** que só
   você pode dar, **esforço** que não cabe, ou **dependência** de terceiro. "Faço depois" não é
   motivo.
3. **Documentação:** README e docs refletem o que o código faz agora.
4. **Verificação:** roda os testes, ou cita a execução que já rodou.
5. **Portão de versionamento:** cada commit, push e merge decidido agora. Cada PR recebe um
   resumo com cinco vereditos (testes, revisão, critério, como desfazer, fechamento do issue). O
   merge só é recomendado com os cinco verdes.
6. **Relatório fixo**, escrito para quem não estava na sessão, e **uma** recomendação de próximo
   passo (`/clear`, `/compact` ou continuar), já com a frase para abrir a próxima conversa.

## Exemplo

```text
você: /wrap-up:wrap-up
claude: Inventário — branch instalments, 1 commit não enviado (split em parcelas), 18 testes
        verdes. Ponto em aberto: o centavo que sobra vai para a primeira ou a última parcela?
        Seu contador responde semana que vem. Registro como pendência (dependência: contador)?
você: sim
claude: […]
        **Window:** desde o início da sessão
        **What changed**
        - split(amount, n) — divide um valor em parcelas que somam exatamente o total
          - was: não havia divisão em parcelas
          - now: centavos inteiros, a sobra vai para as primeiras parcelas
          - gain: nenhuma parcela perde ou ganha centavo  ·  risk: regra a confirmar com o contador
        **1 closed · 0 carried · 0 new · 1 blocked · 0 discarded**
        […]
        Recomendo /clear: nada ficou só na conversa.
```

## Instalar

```text
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
claude plugin install wrap-up@claude-skills-public
```

Arquivos: `skills/wrap-up/SKILL.md` (os seis passos), `GATE.md` (o portão e os cinco
vereditos), `REPORT.md` (o modelo do relatório).

Versão enxuta da skill que fecha as sessões do autor desde outubro de 2026, sem a fila de
trabalho privada dele. Sincronizada em 2026-12-11.
