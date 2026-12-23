## 1 — Compilação do kernel Linux

O kernel é o componente central que gerencia recursos do computador e oferece serviços aos programas. Ele coordena o uso da CPU e da memória, controla dispositivos e implementa partes importantes da rede e dos sistemas de arquivos. Os programas executados fora do kernel — no chamado **espaço de usuário** (*user space*) — solicitam esses serviços por meio de interfaces como as chamadas de sistema (*system calls*).

O kernel Linux é distribuído como código-fonte, que pode ser configurado e compilado para diferentes arquiteturas e necessidades. Compilar um kernel personalizado é uma forma de estudar sua estrutura e produzir uma imagem adequada a um sistema específico. Isso não garante automaticamente melhor desempenho, menor uso de memória ou mais segurança: esses resultados dependem das opções selecionadas, dos dispositivos suportados e dos testes realizados.

### Código-fonte

O código-fonte oficial do kernel pode ser obtido em `kernel.org`. O repositório contém subsistemas e código para muitas arquiteturas e dispositivos.

Alguns diretórios relevantes incluem:

- `arch/`: código específico de arquiteturas, como x86, ARM e RISC-V;
- `drivers/`: drivers para dispositivos e controladores;
- `fs/`: implementação de sistemas de arquivos;
- `kernel/`: partes centrais, como escalonamento e gerenciamento de processos;
- `mm/`: gerenciamento de memória;
- `net/`: componentes de rede;
- `include/`: cabeçalhos usados pelo kernel e por partes do sistema de build.

O código-fonte é extenso e não deve ser tratado como uma coleção de arquivos que se compila manualmente um a um. O sistema de build do kernel, chamado **kbuild**, coordena essa tarefa usando as ferramentas especificadas pela configuração.

### Configuração do kernel

O arquivo `.config`, na raiz do código-fonte, registra as opções de compilação. Ele é produzido e atualizado pelas ferramentas Kconfig. Cada recurso pode ser configurado como:

- `y`: incorporado à imagem do kernel;
- `m`: compilado como módulo carregável;
- `n`: não incluído.

Um recurso incorporado está disponível assim que o kernel o inicializa. Um módulo é armazenado separadamente, normalmente como um arquivo `.ko`, e pode ser carregado quando necessário, desde que suas dependências e o suporte correspondente estejam disponíveis.

É comum começar de uma configuração existente ou de uma configuração padrão e então ajustá-la:

```bash
make defconfig
make menuconfig
```

`make defconfig` cria uma configuração padrão adequada à arquitetura selecionada. `make menuconfig` oferece uma interface textual para revisar as opções; ele requer as bibliotecas de desenvolvimento apropriadas, como `ncurses`.

`make localmodconfig` pode gerar uma configuração a partir dos módulos carregados no sistema atual. Isso pode excluir suporte a dispositivos que não estão ativos ou conectados no momento. Portanto, não é uma forma segura de garantir suporte completo ao hardware, principalmente se o kernel será usado em máquinas diferentes.

### Compilação

A compilação exige ferramentas de desenvolvimento e bibliotecas compatíveis com a versão do kernel. Os requisitos são documentados no código-fonte, por exemplo, em `Documentation/process/changes.rst`.

Para compilar usando múltiplos jobs:

```bash
make -j"$(nproc)"
```

`nproc` informa o número de unidades de processamento disponíveis. Usar todos os jobs pode consumir bastante memória; em máquinas limitadas, pode ser necessário reduzir esse número.

Durante a compilação, mensagens de erro podem indicar dependências ausentes, configurações incompatíveis ou problemas no código. Leia a primeira falha relevante e o contexto anterior, em vez de se concentrar apenas nas últimas linhas da saída.

### Artefatos produzidos

O nome e o local da imagem dependem da arquitetura e da configuração. Em um build x86, um artefato comum é:

```text
arch/x86/boot/bzImage
```

O build também pode produzir módulos `.ko` e o arquivo `System.map`, que associa símbolos do kernel a endereços. `System.map` pode ajudar em diagnósticos, mas não é normalmente necessário para iniciar o kernel.

Para construir módulos externos, também podem ser necessários os cabeçalhos e arquivos de build correspondentes exatamente à versão do kernel. Não confunda esses arquivos com os cabeçalhos instalados para desenvolvimento de programas de espaço de usuário.

### Instalar em uma árvore de sistema, não no host

Em uma distribuição sendo montada, os artefatos devem ser instalados em uma árvore de preparação (*staging area* ou *sysroot*), e não no sistema hospedeiro. Assim, o kernel em construção não substitui o kernel do computador usado para compilar.

Exemplo de preparação para uma árvore de destino:

```bash
export KERNEL_SRC="$HOME/linux"
export DISTRO_ROOT="$HOME/distro/rootfs"

mkdir -p "$DISTRO_ROOT/boot"

cp "$KERNEL_SRC/arch/x86/boot/bzImage" \
   "$DISTRO_ROOT/boot/vmlinuz-custom"

make -C "$KERNEL_SRC" \
    INSTALL_MOD_PATH="$DISTRO_ROOT" \
    modules_install
```

O comando `modules_install` instala os módulos sob a árvore indicada, normalmente em um caminho semelhante a `/lib/modules/<versão-do-kernel>`. O comando não instala por si só a imagem do kernel no destino: ela é copiada separadamente.

A opção `INSTALL_MOD_PATH` é diferente de instalar os módulos diretamente no `/lib/modules` do host. Confira os caminhos antes de executar comandos de instalação.

### Limpeza do build

`make clean` remove arquivos produzidos durante a compilação, normalmente preservando a configuração. `make mrproper` remove também arquivos de configuração e outros resultados gerados; pode apagar o `.config`.

Antes de usar um alvo de limpeza, leia a documentação da versão do kernel e mantenha uma cópia da configuração se ela for importante. A compilação e a instalação devem ser feitas em um ambiente de laboratório, preferencialmente numa máquina virtual, sem substituir o kernel do host.


## 2 — Criação de um sistema de arquivos raiz

O **sistema de arquivos raiz** (*root filesystem* ou *rootfs*) é a estrutura de diretórios que o sistema usa como raiz `/` durante a execução. Ele contém os programas, bibliotecas, configurações e arquivos necessários para iniciar e oferecer as funções planejadas para a distribuição.

Um rootfs mínimo pode ser pequeno, mas ainda precisa ter os componentes que o kernel e os processos de inicialização esperam encontrar. O conteúdo depende do objetivo do sistema: uma imagem de recuperação, um sistema embarcado e um sistema de propósito geral podem ter necessidades diferentes.

### Estrutura básica

Uma hierarquia inicial pode conter diretórios como:

```text
/
├── bin/
├── dev/
├── etc/
├── home/
├── lib/
├── proc/
├── root/
├── run/
├── sbin/
├── sys/
├── tmp/
├── usr/
└── var/
```

Nem todos precisam conter arquivos desde o primeiro momento, mas a estrutura deve ser coerente com os programas incluídos e com a forma como o sistema inicia.

O significado e a organização de alguns diretórios seguem convenções como o Filesystem Hierarchy Standard, embora distribuições possam fazer escolhas diferentes. Por exemplo, em sistemas com *usr merge*, `/bin` e `/sbin` podem ser links simbólicos para diretórios dentro de `/usr`.

### Programas e dependências

Um rootfs precisa conter os executáveis necessários para iniciar o sistema, como o shell e os utilitários escolhidos. Um executável compilado pode depender de bibliotecas compartilhadas. Se essas bibliotecas estiverem ausentes ou incompatíveis, o programa pode não iniciar.

BusyBox reúne muitas ferramentas em um único executável que pode ser chamado por diferentes nomes, frequentemente por links simbólicos. Ele pode simplificar um rootfs pequeno, mas não elimina automaticamente todas as dependências. A configuração estática ou dinâmica do BusyBox depende de como ele foi compilado.

Para inspecionar um executável ELF:

```bash
file caminho/do/executavel
readelf -h caminho/do/executavel
```

Em um ambiente de laboratório confiável, `ldd` pode ajudar a identificar bibliotecas compartilhadas usadas por um executável. Não execute programas de origem desconhecida apenas para inspecioná-los.

### Usuários e configurações mínimas

O conteúdo de `/etc` deve corresponder ao que os programas do sistema esperam. Arquivos importantes podem incluir:

- `/etc/passwd`: informações de contas;
- `/etc/group`: informações de grupos;
- `/etc/hostname`: nome da máquina;
- `/etc/fstab`: sistemas de arquivos que podem ser montados;
- arquivos de configuração de rede, serviços e shell, conforme as ferramentas escolhidas.

Os nomes `iseiko` e `gathddu` podem ser usados em exemplos de contas comuns. Uma configuração real deve usar identificadores, grupos, diretórios pessoais e shells coerentes com a distribuição criada. Não copie arquivos de contas do host sem compreender o conteúdo e as implicações de segurança.

### `/dev`, `/proc`, `/sys` e `/run`

Esses diretórios não são equivalentes a pastas comuns:

- `/dev` contém interfaces para dispositivos e recursos do sistema. Em sistemas modernos, os itens podem ser gerenciados dinamicamente por mecanismos como `devtmpfs` e `mdev`.
- `/proc` apresenta informações fornecidas pelo kernel sobre processos e o sistema.
- `/sys` apresenta informações e interfaces relacionadas ao kernel e aos dispositivos.
- `/run` contém dados voláteis criados durante a execução, como informações de serviços.

Esses sistemas de arquivos especiais são normalmente montados durante a inicialização. Criar manualmente arquivos em `/dev` com `mknod` só é necessário em configurações específicas; em muitos sistemas, os dispositivos são gerenciados dinamicamente.

### `chroot`

`chroot` inicia um processo com uma raiz de diretórios diferente da raiz visível no host:

```bash
chroot DIRETORIO comando
```

É usado em tarefas de manutenção, recuperação e construção de sistemas. Porém, `chroot` **não é, por si só, uma máquina virtual nem um mecanismo completo de isolamento de segurança**. O processo continua compartilhando o kernel do host e pode precisar de sistemas de arquivos e dispositivos configurados para funcionar.

Não execute `chroot` em um diretório de origem desconhecida nem o trate como uma barreira de segurança. Em um ambiente de build, prepare cuidadosamente a árvore e monte apenas os recursos necessários.

### Arquivos de inicialização

Arquivos como `/etc/profile` e configurações pessoais do shell definem variáveis e comportamentos em determinadas sessões. O arquivo carregado depende do shell e do tipo de sessão. Uma configuração destinada ao Bash, por exemplo, pode não ser interpretada da mesma forma por `ash` ou `dash`.

Inclua apenas configurações necessárias para a experiência desejada e documente quais shells são suportados. Scripts de inicialização devem lidar corretamente com falhas e não devem assumir que todos os comandos já estão disponíveis.

### Empacotamento com `tar` e `cpio`

`tar` e `cpio` podem empacotar árvores de arquivos preservando informações necessárias, de acordo com as opções e permissões disponíveis.

`tar` é comum para distribuir arquivos de sistema e código-fonte. `cpio` é frequentemente usado para criar initramfs, pois o kernel pode ler imagens em formato compatível com `newc`.

Ao arquivar um rootfs, é importante preservar proprietários, permissões, links e arquivos especiais quando necessário. Para essas operações, os privilégios e as opções usadas importam. Faça testes com uma árvore de laboratório, nunca com o sistema raiz do host como destino.

### Construção incremental

Um rootfs é mais fácil de diagnosticar quando construído em etapas:

1. criar a hierarquia de diretórios;
2. adicionar os utilitários essenciais;
3. incluir bibliotecas e configurações requeridas;
4. preparar mecanismos de dispositivos e sistemas de arquivos virtuais;
5. configurar a inicialização;
6. testar o rootfs em um ambiente virtual;
7. registrar quais componentes e versões foram incluídos.

Esse processo torna mais claro qual componente está faltando quando o sistema não inicia ou um programa falha.