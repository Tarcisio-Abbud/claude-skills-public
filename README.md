# claude-skills-public

Plugins do Claude Code que eu uso todo dia para pôr agentes de IA para trabalhar em código que
mexe com dinheiro e registros, e confiar no resultado.

Sou Tarcísio Abbud. Trabalho com IA aplicada a finanças e cartórios, e construo minhas
ferramentas com o Claude Code, sem ser programador de formação. O que aprendi é que o agente
escreve rápido; a parte difícil é saber quando a saída está certa. Estes plugins são os
controles que fui montando para isso, medidos em uso real.

## Os plugins

| Plugin | O problema que resolve | Uso real* |
|---|---|---|
| [`lens-review`](lens-review/) | Revisor que só lê aprova código que soma certo nos exemplos e apaga dado na entrada feia. Um subagente ataca a mudança **rodando** o código, de um ângulo escolhido pelo tipo da mudança. | 121 sessões |
| [`wrap-up`](wrap-up/) | Sessão longa termina com commit não enviado, dúvida sem resposta e aprendizado que só existe na conversa. Fecha a sessão em seis passos com relatório fixo e um portão de merge de cinco vereditos. | 161 sessões |
| [`second-opinion`](second-opinion/) | A sessão fica presa na própria linha de raciocínio. Um subagente novo, que não viu a conversa, recebe só a pergunta e as evidências, forma o próprio veredito e depois ataca o da sessão. | 107 sessões |
| [`desktop-statusline`](desktop-statusline/) | No app Desktop não dá para ver quanto do contexto e dos limites já foi usado. Uma faixa acima da caixa de mensagem mostra isso em verde, amarelo ou vermelho. | — |

\* Sessões em que a versão privada da skill rodou, de 24/09 a 11/12/2026, contadas nos
registros do Claude Code. As cópias públicas são versões genéricas, sem a minha estrutura
privada (fila de trabalho, execução autônoma); a data da cópia está no README de `lens-review` e `wrap-up`; `second-opinion` foi
sincronizado em 2026-12-11.

### Um número que guiou o desenho

Numa mudança real de 1.534 linhas, **uma** revisão com Opus, instruída a rodar o código e
perguntar "o que acontece com a entrada que ninguém listou?", achou os três bloqueadores que
cinco revisores Sonnet acharam em três rodadas. Achou também mais três que destruiriam dados e
que eles deixaram passar, gastando entre 1,4 e 2,4 vezes menos. É por isso que o `lens-review`
usa um agente só, forte, e manda executar em vez de ler.

## Instalar

No Claude Code:

```text
/plugin marketplace add Tarcisio-Abbud/claude-skills-public
/plugin install lens-review@claude-skills-public
/plugin install wrap-up@claude-skills-public
/plugin install second-opinion@claude-skills-public
/plugin install desktop-statusline@claude-skills-public
```

Instale só os que quiser e reinicie o Claude Code depois.

### No app Desktop

O caminho garantido é o terminal do computador; o Desktop lê as mesmas configurações:

```text
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
claude plugin install lens-review@claude-skills-public
```

(repita o `install` para cada plugin). Depois os plugins aparecem no **+** ao lado da caixa de
mensagem, em **Plugins**. Funciona em sessões locais; em sessões WSL ou SSH os plugins não
carregam.

### Atualizar

```text
claude plugin marketplace update claude-skills-public
claude plugin update <plugin>@claude-skills-public
```

## Como chamar

```text
/lens-review:lens-review                    # também dispara sozinho quando a mudança mexe com dados reais
/wrap-up:wrap-up                            # antes de /clear ou /compact
/second-opinion:second-opinion              # discute até consenso, no máximo 3 respostas
/second-opinion:second-opinion once         # uma opinião só
/second-opinion:second-opinion consensus 5  # até consenso, no máximo 5 respostas
```

`lens-review` e `second-opinion` usam modelos fortes (Opus; Fable no `second-opinion`, com Opus
de reserva) em esforço alto, então gastam mais que uma resposta comum. O `desktop-statusline`
é um *mod*: código que roda dentro do Claude Code com as suas permissões. Leia
`desktop-statusline/hooks/register.tsx` antes de instalar se quiser conferir; ele requer Claude
Code 2.1.286 ou mais novo.

## Licença

MIT
