# Saiba mais — Ciclo 2: Core

Este arquivo reúne dúvidas comuns e aprofundamentos sobre o funcionamento interno e a administração de sistemas Linux. Os tópicos acompanham o plano do Ciclo 2, desde o shell e os arquivos até o boot, os serviços e os pacotes.

## 16. Shell

### Qual é a diferença entre shell e terminal?

O terminal é a interface textual. O shell é o programa que interpreta os comandos digitados e mantém o ambiente da sessão.

### O que é `PATH`?

`PATH` é uma variável de ambiente com uma lista de diretórios onde o shell procura executáveis. Os diretórios são separados por `:`. Consulte seu valor com `echo "$PATH"` e localize um comando com `command -v nome`.

### O que são variáveis de ambiente?

São valores nomeados disponibilizados a processos. Por exemplo, `HOME` costuma indicar o diretório pessoal e `PATH` define diretórios de busca. Uma variável de shell só é herdada por programas filhos quando é exportada.

### Por que as aspas importam?

O shell interpreta espaços e caracteres especiais antes de iniciar um programa. Aspas duplas preservam espaços, mas permitem algumas expansões, como `$HOME`. Aspas simples preservam literalmente o conteúdo. Colocar variáveis entre aspas, como `"$HOME/meus arquivos"`, evita que espaços se transformem em argumentos separados.

### O que são `stdin`, `stdout` e `stderr`?

São os fluxos padrão de entrada, saída normal e saída de erro. Por convenção, seus descritores são `0`, `1` e `2`. Um programa pode ler do teclado, escrever resultados na tela e enviar erros por um fluxo separado.

### Qual é a diferença entre `>` e `>>`?

`>` redireciona a saída padrão e normalmente substitui o conteúdo existente no destino. `>>` acrescenta ao final. O operador `<` direciona um arquivo para a entrada de um comando.

### O que faz `2>`?

Redireciona o fluxo de erro padrão. Por exemplo, `comando 2> erros.txt` grava as mensagens de erro no arquivo indicado.

### O que faz o pipe `|`?

Conecta a saída padrão de um comando à entrada padrão de outro. Em `comando1 | comando2`, o resultado de `comando1` é processado por `comando2`.

### O shell sempre executa o que está depois de `|`?

Ele inicia os comandos conectados como uma pipeline. O estado final normalmente reflete o último comando; Bash tem a opção `pipefail` para tratar falhas ocorridas em comandos anteriores da pipeline.

## 17. Ferramentas de texto e scripts

### Quando devo usar `cat` e quando devo usar `less`?

`cat` é conveniente para exibir arquivos curtos ou concatenar arquivos. `less` permite navegar em arquivos longos sem imprimir tudo de uma vez.

### Como procuro texto ignorando maiúsculas e minúsculas?

Com `grep -i`, por exemplo: `grep -i "erro" arquivo.log`. `grep` interpreta padrões como expressões regulares; use `grep -F` para buscar texto literalmente.

### O que faz `tail -f`?

Mostra novas linhas acrescentadas a um arquivo enquanto ele é atualizado, recurso útil para acompanhar logs. `Ctrl + C` interrompe o acompanhamento.

### O que é um script de shell?

É um arquivo de texto com comandos interpretados por um shell. Scripts registram tarefas para que possam ser executadas novamente de modo consistente.

### Para que serve o shebang?

É a primeira linha de um script executável, como `#!/usr/bin/env bash`, que indica qual interpretador deve executá-lo. Se o script for iniciado com `bash arquivo.sh`, o interpretador é escolhido explicitamente e o shebang não determina essa execução.

### Como um script recebe argumentos?

Em Bash, `$1`, `$2` e seguintes representam argumentos posicionais; `$#` informa quantos argumentos foram passados; `"$@"` representa cada argumento separadamente. Use `"$@"` para preservar argumentos que contenham espaços.

### O que significa o código de saída de um comando?

É um valor que indica o resultado da execução. Por convenção, `0` costuma indicar sucesso e valores diferentes de `0` indicam falha ou outra condição. Em Bash, `$?` contém o código do último comando executado.

### É seguro executar scripts encontrados na internet?

Não sem verificar. Leia o script, confirme sua origem e entenda os comandos antes de executá-lo, especialmente se ele pedir `sudo`.

## 18. Edição de arquivos de texto

### Qual editor devo usar?

Depende do ambiente e da tarefa. `nano` costuma ser simples para iniciantes; `vi` e `vim` são editores modais e podem ser eficientes depois que seus modos e comandos são compreendidos.

### O que significa um editor ser modal?

Em um editor modal, teclas têm funções diferentes conforme o modo atual. No Vim, por exemplo, há um modo normal para navegação e comandos e um modo de inserção para digitar texto.

### Por que fazer backup antes de editar uma configuração?

Uma alteração incorreta pode impedir um serviço ou o próprio sistema de funcionar. Uma cópia permite comparar ou recuperar o conteúdo anterior. Para arquivos do sistema, entenda também como validar a configuração antes de reiniciar serviços.

### Posso editar qualquer arquivo com meu usuário?

Não. Arquivos em áreas do sistema podem pertencer a `root` ou a outra conta de serviço. Não use privilégios administrativos automaticamente; confirme a necessidade e o caminho antes de editar.

## 19. Estrutura do Linux

### `/proc` e `/sys` armazenam arquivos comuns no disco?

Não. São sistemas de arquivos virtuais que apresentam informações e interfaces fornecidas pelo kernel. Seu conteúdo é criado dinamicamente e não corresponde, em geral, a arquivos comuns gravados em uma partição.

### O que existe em `/dev`?

Arquivos especiais usados como interfaces para dispositivos e recursos do sistema, como terminais e dispositivos de armazenamento. Eles não são necessariamente arquivos comuns com conteúdo armazenado no disco.

### Para que serve `/run`?

Contém dados voláteis usados por processos e serviços desde a inicialização, como informações de execução e sockets.

### `/bin` e `/usr/bin` são sempre diretórios independentes?

Não. Em diversas distribuições modernas, `/bin` pode ser um link simbólico para `/usr/bin`, como parte de uma organização conhecida como *usr merge*. A estrutura depende da distribuição.

### O que é essencial em um sistema funcional?

Depende do objetivo. Um sistema mínimo precisa ao menos de um kernel compatível, um root filesystem utilizável, um processo de inicialização e as ferramentas necessárias para chegar ao estado pretendido. Um sistema de recuperação e um desktop têm requisitos diferentes.

## 20. Usuários, grupos e permissões

### O kernel identifica usuários pelo nome?

O kernel trabalha com identificadores numéricos como UID e GID. Nomes como `iseiko` e `gathddu` são resolvidos por serviços de identidade, que podem consultar arquivos locais ou outras fontes configuradas.

### `/etc/passwd` contém as senhas em texto?

Não. Em configurações modernas, o campo correspondente costuma conter um marcador, enquanto hashes de senha e informações relacionadas ficam em `/etc/shadow`, cujo acesso é restrito.

### Como os grupos ajudam no controle de acesso?

Permitem conceder permissões a um conjunto de usuários. Por exemplo, `iseiko` e `gathddu` podem pertencer a um grupo de projeto com acesso a arquivos compartilhados, se o sistema estiver configurado dessa forma.

### O que significa o bit SUID?

Em um executável compatível, SUID pode fazer com que o processo use a identidade efetiva do proprietário do arquivo durante a execução. Isso é poderoso e pode aumentar riscos; não habilite SUID em programas arbitrários.

### O que significa SGID?

Em executáveis, SGID pode influenciar o grupo efetivo do processo. Em diretórios, costuma fazer com que novos itens herdem o grupo do diretório, facilitando a colaboração.

### Para que serve o sticky bit?

Em diretórios compartilhados com escrita, restringe quem pode remover ou renomear arquivos. `/tmp` costuma usar sticky bit para que usuários possam criar arquivos sem poder apagar livremente os arquivos uns dos outros.

### O que acontece com permissões de execução em um diretório?

`x` permite atravessar o diretório e acessar itens por meio dele. Sem essa permissão, um usuário pode não conseguir acessar um arquivo mesmo conhecendo seu nome.

## 21. Montagem e particionamento

### Qual é a diferença entre disco, partição e sistema de arquivos?

O disco é o dispositivo de armazenamento; uma partição é uma divisão lógica do dispositivo; um sistema de arquivos organiza dados dentro de uma partição ou volume. Para acessar os dados, o sistema de arquivos normalmente é montado em um ponto da árvore.

### O que faz `mount`?

Conecta um sistema de arquivos a um ponto de montagem. Isso não é o mesmo que formatar: formatar cria ou substitui um sistema de arquivos e pode apagar dados.

### Por que `umount` às vezes diz que o dispositivo está ocupado?

Algum processo pode estar usando arquivos dentro da montagem ou ter aquele diretório como diretório atual. Feche os programas relacionados e investigue o uso antes de forçar qualquer ação.

### Para que serve `/etc/fstab`?

Descreve sistemas de arquivos que o sistema pode montar automaticamente ou reconhecer no boot. Uma entrada incorreta pode causar atrasos ou falhas; mantenha cópia da configuração e tenha um plano de recuperação antes de editá-la.

### Por que os exemplos de dispositivos não devem ser copiados cegamente?

Nomes como `/dev/sda1` e `/dev/nvme0n1p1` dependem do hardware e da configuração. Identifique o dispositivo com ferramentas como `lsblk -f` e confirme o alvo antes de qualquer operação que altere dados.

## 22. Executáveis, bibliotecas e configuração

### Qual é a diferença entre um executável e um processo?

O executável é um arquivo com instruções. O processo é uma instância desse programa em execução, com estado e recursos próprios.

### O que é ELF?

ELF (*Executable and Linkable Format*) é um formato usado por muitos executáveis, objetos e bibliotecas em sistemas Linux. A arquitetura e o tipo do arquivo podem ser consultados com ferramentas como `file` e `readelf`.

### O que é uma biblioteca compartilhada?

É um arquivo de código reutilizável que pode ser carregado por vários programas. Muitas bibliotecas compartilhadas em Linux têm nomes terminados em `.so`.

### O que acontece se uma biblioteca estiver faltando?

O carregador dinâmico pode não conseguir iniciar o programa e apresentar uma mensagem informando que uma biblioteca ou símbolo não foi encontrado. Use o gerenciador de pacotes para identificar e instalar dependências compatíveis.

### Qual é a diferença entre ligação estática e dinâmica?

Na ligação estática, parte do código das bibliotecas é incorporada ao executável. Na dinâmica, o programa usa bibliotecas separadas disponíveis em tempo de execução. Cada abordagem tem trade-offs de tamanho, atualização e dependências.

### Onde ficam os arquivos de configuração?

Configurações do sistema costumam ficar em `/etc`; configurações pessoais frequentemente ficam dentro do diretório pessoal do usuário. O local e a prioridade dependem do programa.

## 23. Boot e inicialização do sistema

### Qual é a sequência geral de boot?

Em uma visão simplificada: firmware, bootloader, kernel, initramfs quando usado e processo de espaço de usuário PID 1. Em seguida, o sistema inicia os serviços e prepara o ambiente de login.

### O kernel inicia o initramfs?

O bootloader carrega o kernel e pode carregar também o initramfs. O kernel executa a etapa inicial e usa o conteúdo do initramfs para preparar recursos necessários, como localizar a raiz real. O fluxo específico depende da configuração.

### O que é PID 1?

É o primeiro processo de espaço de usuário iniciado pelo kernel. Ele participa da inicialização e da gestão de processos órfãos. Pode ser `systemd` ou outra implementação de init, conforme a distribuição.

### O que são units e targets do systemd?

Uma unit é um recurso administrado pelo systemd, como serviço, montagem, socket ou dispositivo. Um target agrupa units e representa um estado ou conjunto de recursos do sistema.

### O GRUB é obrigatório?

Não. GRUB é um bootloader comum, mas existem outras opções. A escolha depende do hardware, do modo de boot e do objetivo do sistema.

## 24. Serviços, logs e observabilidade

### Daemon e serviço são sinônimos?

Não exatamente. **Daemon** descreve normalmente um processo que trabalha em segundo plano. **Serviço** descreve uma função ou unidade administrada pelo sistema. Um serviço pode envolver mais de um processo, e nem todo daemon é necessariamente um serviço do sistema.

### O que é systemd?

É um conjunto de componentes que, em muitas distribuições, inclui o processo de inicialização e um gerenciador de serviços. Outras distribuições podem usar sistemas diferentes.

### Para que serve `systemctl`?

Em sistemas com systemd, permite consultar e controlar units. `systemctl status nome.service` mostra informações sobre uma unidade; iniciar, parar ou habilitar serviços pode exigir privilégios administrativos.

### O que é um log?

É um registro de eventos gerado por programas e pelo sistema. Logs ajudam a investigar falhas, mas podem conter informações sensíveis. Remova dados privados antes de compartilhá-los.

### Como consulto logs com `journalctl`?

Em sistemas com journal do systemd, `journalctl -b` mostra registros do boot atual e `journalctl -u nome.service` filtra por unidade. A disponibilidade e a retenção dependem da configuração.

### O que significa observabilidade?

É a capacidade de entender o estado interno do sistema a partir de sinais disponíveis, como logs, métricas e estado dos serviços. Uma mensagem clara e registros suficientes ajudam a diagnosticar problemas.

## 25. Processos, sinais e controle de execução

### Qual é a diferença entre um job e um processo?

Processo é uma instância em execução. Job é uma tarefa acompanhada pelo shell da sessão atual. Nem todo processo do sistema aparece em `jobs`.

### O que fazem `fg` e `bg`?

`fg` traz um job da sessão atual para primeiro plano; `bg` tenta continuar um job suspenso em segundo plano.

### `Ctrl + Z` encerra o programa?

Não. Normalmente suspende o processo em primeiro plano e devolve o controle ao shell. O job pode depois ser retomado com `fg` ou `bg`.

### Quando devo usar `SIGTERM` e `SIGKILL`?

Comece por `SIGTERM`, que solicita encerramento normal. Use `SIGKILL` somente quando o processo não responder, pois ele não permite limpeza ou tratamento do sinal.

### Como confirmo que estou sinalizando o processo certo?

Confira o PID, usuário e comando com `ps` ou outra ferramenta de consulta imediatamente antes de enviar o sinal. PIDs podem ser reutilizados depois que um processo termina.

## 26. Software, dependências, pacotes e máquinas virtuais

### Um pacote é apenas um arquivo compactado?

É uma unidade de distribuição que pode conter arquivos e metadados, como versão, dependências e scripts. Formatos de pacote também definem convenções e se integram ao gerenciador de pacotes da distribuição.

### Instalar, extrair e compilar são a mesma coisa?

Não. Instalar registra e configura um pacote com o gerenciador; extrair apenas copia seu conteúdo; compilar transforma código-fonte em artefatos executáveis. Extrair um pacote não resolve dependências nem registra sua instalação.

### Por que não devo instalar pacotes de qualquer distribuição?

Pacotes podem depender de versões, bibliotecas e convenções específicas. Misturar fontes incompatíveis pode quebrar dependências ou sobrescrever arquivos do sistema.

### O que significa dependência?

É um componente necessário para um programa funcionar. Pode ser uma biblioteca, outro programa ou uma versão específica. O gerenciador de pacotes tenta resolver dependências declaradas.

### Para que serve uma máquina virtual no laboratório?

Permite testar instalações e configurações dentro de um sistema convidado, sem alterar diretamente o sistema principal. Ainda assim, faça cópias dos dados importantes e entenda que operações destrutivas podem apagar o disco virtual.