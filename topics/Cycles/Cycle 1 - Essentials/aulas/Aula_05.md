
## 1. Programa e processo

Um **programa** é um conjunto de instruções armazenado em um arquivo. Um editor de texto instalado no computador, por exemplo, é um programa.

Um **processo** é um programa em execução. Quando você abre o editor, o sistema cria um processo para executá-lo. Se abrir duas janelas independentes, pode haver mais de um processo associado ao mesmo programa.

Enquanto está ativo, um processo usa recursos do sistema, como tempo de CPU, memória e acesso a arquivos ou dispositivos. O sistema operacional acompanha esses processos e organiza o acesso aos recursos.

> **Em resumo:** o programa é o arquivo com as instruções; o processo é uma instância dessas instruções em execução.


## 2. PID e relação entre processos

Cada processo recebe um identificador chamado **PID** (*Process ID*). Esse número permite que o sistema e os usuários identifiquem um processo específico.

Processos também podem ter relações entre si. Um processo pode iniciar outro; nesse caso, o processo que iniciou é chamado de **pai**, e o novo processo é chamado de **filho**. Essa relação pode ser consultada com ferramentas de visualização de processos.

Para listar processos da sessão atual:

```bash
ps
```

Para visualizar mais processos e detalhes:

```bash
ps aux
```

A saída pode incluir o usuário dono do processo, o PID, o consumo de recursos e o comando que iniciou o processo. O formato exato depende das opções e da implementação da ferramenta.

Para procurar processos pelo nome de um programa:

```bash
pgrep -a nome_do_programa
```

Substitua `nome_do_programa` por um nome real, como `firefox`, caso esteja em execução.


## 3. Primeiro plano, segundo plano e jobs

Um processo executado no terminal pode ocupar o **primeiro plano** (*foreground*). Enquanto ele estiver rodando, o shell pode não aceitar um novo comando naquela sessão.

O shell também permite iniciar alguns comandos em **segundo plano** (*background*), acrescentando `&` ao final:

```bash
sleep 60 &
```

O comando `sleep` aguarda o tempo indicado. O `&` solicita que ele seja iniciado em segundo plano, liberando o prompt para outros comandos.

Para listar trabalhos iniciados pela sessão atual do shell:

```bash
jobs
```

Um *job* é um trabalho acompanhado pelo shell. Nem todo processo do sistema é um job da sessão atual.

Você pode suspender temporariamente um programa em primeiro plano pressionando `Ctrl + Z`. Isso não encerra o processo: suspende o job. Depois, `bg` tenta retomá-lo em segundo plano e `fg` traz um job de volta ao primeiro plano:

```bash
bg
fg
```

Esses comandos se aplicam aos jobs da sessão atual e podem não ser úteis para processos iniciados fora daquele terminal.

![Exemplo de jobs](../../../../.resources/jobs.png)


## 4. O que é IPC?

**IPC** significa *Inter-Process Communication*, ou comunicação entre processos. É o conjunto de mecanismos que permite que processos troquem dados ou coordenem suas atividades.

Um exemplo simples de IPC é um **pipe**. No shell, o caractere `|` conecta a saída de um comando à entrada de outro:

```bash
ps aux | grep firefox
```

Nesse exemplo, a saída de `ps aux` é enviada para `grep`, que seleciona as linhas que contêm `firefox`.

Pipes são apenas um exemplo. Sistemas operacionais também oferecem outros mecanismos de comunicação, como sinais, arquivos, sockets e memória compartilhada. Cada mecanismo atende a necessidades diferentes.


## 5. Sinais

Um **sinal** é uma notificação enviada a um processo para indicar que algo aconteceu ou solicitar uma ação. Sinais podem ser enviados pelo sistema, pelo terminal ou por um usuário autorizado.

Ao pressionar `Ctrl + C` em um terminal, normalmente é enviado ao processo em primeiro plano o sinal `SIGINT`, que solicita a interrupção. Muitos programas encerram sua execução ao receber esse sinal.

Outro sinal comum é `SIGTERM`. Ele solicita que o processo termine, dando a ele a oportunidade de finalizar tarefas ou limpar recursos:

```bash
kill -TERM PID
```

Substitua `PID` pelo número real do processo. Por exemplo, se o PID fosse `1234`:

```bash
kill -TERM 1234
```

Apesar do nome, `kill` é usado para enviar sinais; não significa necessariamente encerrar o processo à força.

O sinal `SIGKILL` encerra um processo sem dar a ele a oportunidade de finalizar corretamente. Ele deve ser reservado para situações em que o processo não responde a uma solicitação normal de encerramento:

```bash
kill -KILL PID
```

> Antes de enviar um sinal, confira o PID e o comando associado ao processo. Encerrar o processo errado pode causar perda de trabalho ou interromper um serviço.


## 6. Gerenciadores de pacotes

Um **gerenciador de pacotes** é uma ferramenta usada para instalar, atualizar, consultar e remover softwares de uma distribuição Linux.

Um pacote normalmente contém arquivos do programa e informações necessárias para instalá-lo. Pode incluir também metadados, como versão, descrição, licença e dependências.

As distribuições organizam os pacotes em **repositórios**, que são fontes de software mantidas pelo projeto da distribuição ou por outros fornecedores. O gerenciador consulta esses repositórios para encontrar e obter pacotes.

Exemplos de ferramentas usadas por diferentes distribuições:

| Família ou distribuição | Ferramenta comum | Exemplo de instalação             |
| ----------------------- | ---------------- | --------------------------------- |
| Debian                  | `apt`            | `sudo apt install nome-do-pacote` |
| Fedora                  | `dnf`            | `sudo dnf install nome-do-pacote` |
| Arch Linux              | `pacman`         | `sudo pacman -S nome-do-pacote`   |

Os comandos e nomes dos pacotes podem variar entre distribuições. Use a ferramenta correspondente ao seu sistema e consulte a documentação da distribuição.


## 7. Dependências

Um programa pode depender de outros componentes para funcionar, como bibliotecas ou ferramentas compartilhadas. Essas necessidades são chamadas de **dependências**.

O gerenciador de pacotes acompanha as dependências e, em geral, instala os pacotes necessários junto com o programa solicitado. Isso reduz a necessidade de localizar e instalar cada componente manualmente.

Instalar programas baixados de fontes desconhecidas ou misturar repositórios incompatíveis pode causar problemas de segurança ou de funcionamento. Prefira os repositórios oficiais da distribuição, a menos que tenha um motivo claro para usar outra fonte.


## 8. Cuidados ao instalar e remover programas

Antes de confirmar uma operação, leia o resumo apresentado pelo gerenciador de pacotes. Ele informa quais pacotes serão instalados, atualizados ou removidos.

Também é importante:

- usar repositórios confiáveis;
- verificar se o nome do pacote corresponde ao programa desejado;
- evitar comandos administrativos copiados de fontes que você não conhece;
- manter o sistema atualizado de acordo com as recomendações da distribuição;
- entender que remover um pacote pode afetar outros programas que dependem dele.

