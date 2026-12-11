# Tarefas do projeto QuitaSimples

O projeto no catálogo do NAS é `quitasimples`, conforme `.tarefas-project`. Use o quadro no terminal e o JSON para automações.

```sh
./agents/backlog board
./agents/backlog task list --json
./agents/backlog task view BRU-N --json
tarefas --projects
```

Troque `BRU-N` pelo ID do card. Fora da worktree, selecione `tarefas --project quitasimples`. `TAREFAS_HOST` seleciona outro alias SSH autenticado. Em caso de falha de conexão, trate a operação como indisponível e confira o destino antes de repetir uma escrita. As tarefas residem no NAS.

Use o cliente `tarefas` já instalado no ambiente da equipe. Confirme o acesso autenticado com uma consulta real ao projeto.

## Operação durante o piloto

O Linear continua como fila oficial até o corte coordenado. Use o NAS para consultas e testes de escrita explicitamente autorizados. Identifique os cards criados para teste e execute cada card oficial em uma única fila. As automações existentes seguem no Linear durante o piloto. Preserve identificadores antigos, links, critérios de QA e evidências.
