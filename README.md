# Skills para código que mexe com dinheiro

Os plugins do Claude Code que eu uso todo dia para pôr agentes de IA para escrever código que
lida com valores e registros, e saber quando o resultado está certo.

O agente escreve código depressa, e eu preciso saber se posso confiar nele. Um revisor que só
lê aprova a função que soma certo em todos os exemplos e apaga, em silêncio, a linha que não
reconheceu. Uma sessão longa termina e leva junto a dúvida que ninguém respondeu. Num extrato, num
livro contábil ou num registro de cartório, esse erro custa caro e aparece tarde.

Cada plugin resolve um problema só e roda no meu dia a dia. Os números de uso no fim desta
página vêm dos meus próprios registros.

## Instalação (30 segundos)

### 1. Adicione o catálogo

```bash
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
```

### 2. Instale os que quiser

```bash
claude plugin install lens-review@claude-skills-public
claude plugin install wrap-up@claude-skills-public
claude plugin install second-opinion@claude-skills-public
claude plugin install desktop-statusline@claude-skills-public
```

### 3. Reinicie o Claude Code. Pronto.

<details>
<summary><strong>No app Desktop, e para atualizar</strong></summary>

Rode os comandos acima no terminal do computador; o app Desktop lê as mesmas configurações. Os
plugins aparecem no **+** ao lado da caixa de mensagem, em **Plugins**. Funciona em sessões
locais; em sessões WSL ou SSH os plugins não carregam.

Para atualizar:

```bash
claude plugin marketplace update claude-skills-public
claude plugin update <plugin>@claude-skills-public
```

</details>

## Por que estes plugins existem

Cada um nasceu de uma falha que se repetia comigo no Claude Code.

### #1: O agente diz que está pronto, e não está

**O problema.** Os testes passam, o revisor leu o diff e aprovou. Aí entra o extrato real, com a
linha duplicada e o centavo que não divide, e a conta sai errada. Esse erro só aparece quando
alguém roda o código com a entrada feia.

**A solução:** [`lens-review`](lens-review/). Depois do commit, um único subagente forte ataca a
mudança de um ângulo escolhido pelo tipo dela (dados, regressão ou sistema), **rodando** o
código numa cópia dos dados. Ele desliga cada proteção nova para ver se algum teste percebe e
pergunta o que acontece com a entrada que ninguém previu. Devolve a lista do que atacou e com
que execução, e a sessão reproduz cada achado antes de corrigir. Dispara sozinho quando a
mudança carrega dados reais ou grava onde o usuário guarda dados sem outra cópia.

Medi isso numa mudança real de 1.534 linhas. Uma lente Opus achou os 3 bloqueadores que cinco
revisores Sonnet tinham achado em três rodadas, e mais 3 que destruiriam dados e que eles
deixaram passar. Custou entre 1,4 e 2,4 vezes menos.

### #2: A sessão acaba e o que se sabia some

**O problema.** Depois de duas horas com o agente sobra um commit que não subiu, uma pergunta
que ficou para "depois" e um aprendizado que só existe na conversa. Vem o `/clear` e a próxima
sessão começa do zero.

**A solução:** [`wrap-up`](wrap-up/). Fecha a sessão em seis passos, cada um com um critério de
pronto. Uma pendência só passa para a próxima sessão com um motivo escrito: uma decisão que só
você pode tomar, trabalho que não cabe, ou algo que depende de terceiro. Cada merge passa por
cinco vereditos (testes, revisão, critério, como desfazer, fechamento do issue). O relatório
final é escrito para quem não estava na sessão.

### #3: A sessão se convence do próprio raciocínio

**O problema.** Depois de muito tempo numa decisão, o agente (e você) só enxerga os argumentos
que já tinha. Pedir "revise isso" à mesma sessão traz de volta a mesma conclusão.

**A solução:** [`second-opinion`](second-opinion/). Um subagente novo, que não viu a conversa,
recebe só a pergunta e as evidências, forma o próprio veredito e depois ataca a posição da
sessão. Os dois discutem até chegar a um consenso ou até acabar o número de rodadas.

### #4: O contexto acaba sem aviso

**O problema.** No app Desktop não dá para ver quanto do contexto e dos limites de uso já foi
gasto, até a sessão compactar no meio de um trabalho.

**A solução:** [`desktop-statusline`](desktop-statusline/). Uma faixa acima da caixa de
mensagem mostra a pasta, o contexto usado e os limites de 5 horas e semanal, em verde, amarelo
ou vermelho. É um *mod*, código que roda dentro do Claude Code com as suas permissões: leia
`desktop-statusline/hooks/register.tsx` antes de instalar se quiser conferir. Requer Claude Code
2.1.286 ou mais novo.

## Referência

**Você chama**

- **[wrap-up](wrap-up/)**: `/wrap-up:wrap-up`, antes de `/clear` ou `/compact`. Usado em 161
  sessões.
- **[second-opinion](second-opinion/)**: `/second-opinion:second-opinion` discute até
  consenso (no máximo 3 respostas); `once` dá uma opinião só; `consensus 5` permite até 5.
  Usado em 107 sessões.

**O agente chama sozinho quando a tarefa pede (ou você chama)**

- **[lens-review](lens-review/)**: `/lens-review:lens-review`, depois do commit de uma mudança
  que mexe com dados reais. Usado em 121 sessões.

**Sempre ligado**

- **[desktop-statusline](desktop-statusline/)**: a faixa de status do app Desktop.

Os números contam as sessões em que a versão privada de cada skill rodou, de 24/09 a 11/12/2026.
As versões deste repositório são cópias genéricas, sem a minha estrutura privada (fila de
trabalho, execução autônoma). A data da cópia está no README de `lens-review` e `wrap-up`; a
`second-opinion` foi sincronizada em 11/12/2026. `lens-review` e `second-opinion` usam modelos
fortes (Opus; Fable na `second-opinion`, com Opus de reserva) em esforço alto, então gastam mais
que uma resposta comum.

---

Feito por [Tarcísio Abbud](https://github.com/Tarcisio-Abbud). Licença MIT.
