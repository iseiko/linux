
## 1. Serviços, logs e observabilidade

### Processos em segundo plano e daemons

Um **processo em segundo plano** executa sem depender de uma interação contínua com o usuário em um terminal. Um **daemon** é um tipo de processo que normalmente oferece uma função contínua, como atender conexões de rede ou agendar tarefas.

Os termos “daemon” e “serviço” são relacionados, mas não são sinônimos perfeitos. **Serviço** costuma descrever uma função ou unidade administrada pelo sistema; **daemon** descreve um processo que trabalha em segundo plano. Um serviço pode ser composto por mais de um processo, e nem todo processo em segundo plano é um serviço do sistema.

### systemd e systemctl

Muitas distribuições usam `systemd` para inicializar e gerenciar serviços. `systemctl` é a ferramenta de linha de comando usada para consultar e controlar unidades do systemd.

Para consultar o estado de um serviço:

```bash
systemctl status nome-do-servico
```

Para iniciar um serviço até que ele seja parado ou o sistema seja reiniciado:

```bash
sudo systemctl start nome-do-servico
```

Para pará-lo:

```bash
sudo systemctl stop nome-do-servico
```

Para solicitar uma reinicialização:

```bash
sudo systemctl restart nome-do-servico
```

Para consultar se a inicialização automática está habilitada:

```bash
systemctl is-enabled nome-do-servico
```

Para habilitar ou desabilitar o início automático:

```bash
sudo systemctl enable nome-do-servico
sudo systemctl disable nome-do-servico
```

Esses comandos afetam a configuração do sistema. Antes de parar, reiniciar ou desabilitar um serviço, entenda para que ele serve e quais programas dependem dele.

`systemctl` é específico de sistemas com systemd. Distribuições que usam outros sistemas de inicialização têm ferramentas diferentes.

### Logs e `journalctl`

Um **log** é um registro de eventos produzidos por programas e pelo sistema. Logs podem ajudar a entender quando um serviço iniciou, quais erros ocorreram e quais eventos antecederam uma falha.

Em sistemas com systemd, `journalctl` consulta o journal:

```bash
journalctl
```

Para mostrar as mensagens do boot atual:

```bash
journalctl -b
```

Para consultar mensagens associadas a um serviço:

```bash
journalctl -u nome-do-servico
```

Para acompanhar novas mensagens em tempo real:

```bash
journalctl -f
```

Pressione `Ctrl + C` para parar o acompanhamento.

Para limitar a saída a mensagens de erro ou mais críticas:

```bash
journalctl -p err
```

As opções de persistência e retenção de logs dependem da configuração do sistema. Outras aplicações também podem registrar logs em arquivos, muitas vezes dentro de `/var/log`.

### Diagnóstico inicial

Ao investigar um serviço que não funciona:

1. Consulte seu estado com `systemctl status`.
2. Leia a mensagem de erro completa, incluindo detalhes próximos ao horário da falha.
3. Consulte os logs do serviço com `journalctl -u`.
4. Verifique se a configuração usada pelo serviço é válida.
5. Confirme se as dependências e os recursos necessários estão disponíveis.
6. Evite reiniciar repetidamente sem investigar a causa.

Os logs podem conter nomes de usuários, endereços, caminhos ou outros dados sensíveis. Não publique registros sem verificar se eles incluem informações privadas.

## 2. Processos, sinais e controle de execução

### Processo, PID e processo pai

Um **processo** é um programa em execução. Cada processo tem um identificador numérico chamado **PID** (*Process ID*).

Um processo que inicia outro é chamado de **processo pai**; o processo iniciado é um **processo filho**. Essa relação ajuda a entender como programas e serviços criam outros processos.

Para listar processos:

```bash
ps
```

Para ver uma lista mais ampla, incluindo processos de outros usuários:

```bash
ps aux
```

As opções de `ps` seguem convenções históricas e variam entre sistemas. Consulte `man ps` para entender as opções disponíveis.

Para procurar um processo pelo nome:

```bash
pgrep -a nome-do-programa
```

O resultado pode conter mais de uma correspondência. Confira o PID e o comando antes de agir.

### Primeiro plano, segundo plano e jobs

Um processo iniciado no **primeiro plano** ocupa o terminal enquanto está em execução. O shell normalmente só volta a mostrar o prompt quando o programa termina ou é suspenso.

Para iniciar um comando em segundo plano, acrescente `&`:

```bash
sleep 60 &
```

O shell informa o job e, em geral, seu PID. Para consultar os jobs iniciados pela sessão atual:

```bash
jobs
```

Um job é acompanhado pelo shell atual; não representa necessariamente todos os processos do sistema.

`Ctrl + Z` suspende temporariamente um programa em primeiro plano. `bg` tenta retomá-lo em segundo plano e `fg` traz um job para o primeiro plano:

```bash
bg
fg
```

Esses comandos atuam sobre jobs da sessão atual.

### Sinais

Um **sinal** é uma notificação enviada a um processo. Pode informar que ocorreu um evento ou solicitar que o processo realize uma ação, como encerrar.

`Ctrl + C`, em geral, envia `SIGINT` ao processo em primeiro plano. Muitos programas encerram sua execução ao recebê-lo.

`SIGTERM` solicita o encerramento normal. O processo pode responder, terminar tarefas e liberar recursos:

```bash
kill -TERM PID
```

Substitua `PID` pelo identificador correto do processo.

`SIGKILL` encerra o processo sem permitir que ele trate o sinal ou faça uma finalização normal. Use-o apenas quando o processo não responder a uma solicitação normal:

```bash
kill -KILL PID
```

Apesar do nome, `kill` é um comando para enviar sinais; nem toda chamada a `kill` encerra o processo à força.

Antes de enviar um sinal, confira o PID e o comando associado:

```bash
ps -p PID -o pid,user,comm,args
```

Não use um PID copiado de uma consulta antiga sem verificar se ele ainda corresponde ao processo desejado. PIDs podem ser reutilizados depois que um processo termina.

### Controle de processos e serviços

`ps`, `top` e ferramentas semelhantes mostram informações sobre processos:

```bash
top
```

`top` atualiza a lista de processos e mostra indicadores de uso de CPU e memória. Pressione `q` para sair.

Para um serviço gerenciado por systemd, prefira consultar e controlá-lo por `systemctl`, em vez de encerrar manualmente um dos processos que o compõem. Encerrar o processo diretamente pode deixar o serviço em um estado inesperado ou fazer com que ele seja reiniciado automaticamente.