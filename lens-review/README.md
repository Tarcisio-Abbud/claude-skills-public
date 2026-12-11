# lens-review

**O problema:** quando um agente de IA escreve código que mexe com dinheiro ou com registros
reais, ler o diff não basta. Um revisor que só lê aprova a função que soma certo em todos os
exemplos e apaga em silêncio a linha que não reconheceu. O erro só aparece quando alguém roda
o código com a entrada feia.

**O que faz:** depois que a mudança é commitada, um único subagente (Opus, esforço alto) ataca
ela de um ângulo, **rodando** o código, não lendo:

| Tipo de mudança | Ângulo | O ataque |
|---|---|---|
| conta ou transformação sobre dados reais | **data** | alimenta com entrada real, duplicada e feia, e olha o que sai |
| reescrita de um arquivo existente | **regression** | tabela MANTÉM / MOVE / CAI de cada comportamento contra a base |
| qualquer outra (contrato, máquina de estados) | **system** | acha a costura onde duas partes precisam concordar e nenhuma está errada sozinha |

Ele desliga cada guarda nova numa cópia e roda os testes (se continuar verde, é achado),
interrompe e repete cada escrita de dados e lê o que ficou, e pergunta o que o código faz com a
entrada que ninguém listou. Devolve um **inventário de ataques**: cada ataque, o artefato que
tocou e a execução que prova que rodou. A sessão reproduz cada achado antes de corrigir.
"Não achei nada" sem inventário conta como falha, não como aprovação.

## Quando dispara

Sozinho, quando a mudança commitada (ou o que ela grava ao rodar):

1. carrega **dados reais** (clientes, extratos, livros, registros), não exemplos. Conta sobre
   esses dados (arredondar, ratear, conciliar valores) leva o ângulo **data**;
2. grava num **diretório de dados do usuário** que não tem outra cópia.

O `CLAUDE.md` ou `AGENTS.md` do repositório pode trocar essa lista. Texto (README, comentário)
não passa pela lente.

A lente nunca roda contra os dados vivos: trabalha numa cópia ou amostra, e o inventário cita
cada execução por comando e contagem, sem colar registro real no PR.

## Exemplo

```text
você: importa o extrato do banco e rateia a tarifa entre as parcelas. commita.
claude: […] commit 3f2a1c0. A mudança faz conta sobre dados reais:
        lente "data" disparada, base main, custo estimado ~150k tokens.
lente: DEFEITO — parcela com tarifa de R$ 0,01 em 3 vezes: o rateio dá 0,00 + 0,00 + 0,00,
       a tarifa some. Reproduzido: python3 -c "…" → [0.00, 0.00, 0.00].
claude: reproduzi, corrigi (o centavo vai para a primeira parcela), teste novo cobre.
```

## Por que um só agente, e por que Opus

Medido num caso real, uma mudança de 1.534 linhas numa ferramenta que grava a fila de
trabalho. Uma única lente Opus achou os três bloqueadores que uma campanha de cinco revisores
Sonnet tinha achado em três rodadas. Achou também mais três que destruiriam dados e que a
campanha deixou passar. Gastou 144 mil tokens, entre 1,4 e 2,4 vezes menos que a campanha, e
gerou um relatório para triar em vez de doze. O que fez a diferença foi a instrução "o que o
código faz com a entrada que ninguém listou?": foi assim que a lente achou um classificador que
engolia em silêncio todo formato desconhecido.

## Instalar

```text
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
claude plugin install lens-review@claude-skills-public
```

Uso manual: `/lens-review:lens-review`. Arquivos: `skills/lens-review/SKILL.md` (o
procedimento), `BRIEF.md` (o que a lente recebe), `agents/lens.md` (a lente).

Cópia pública de uma skill de uso diário, sincronizada em 2026-12-11.
