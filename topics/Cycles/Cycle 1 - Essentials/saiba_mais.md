# Saiba mais — Ciclo 1: Essentials

Este arquivo reúne dúvidas comuns e explicações complementares sobre os fundamentos do Linux. Ele acompanha os assuntos do Ciclo 1, do funcionamento geral do sistema operacional à segurança básica.

## 1. Sistemas operacionais

### Todo sistema operacional é software?

Sim. Um sistema operacional é software: um conjunto de componentes que coordena os recursos do computador e oferece serviços para programas e usuários. Ele é armazenado em um dispositivo, como um SSD, e partes dele são carregadas na memória durante a inicialização.

### Um sistema operacional é um único programa?

Normalmente, não. Um sistema operacional reúne vários componentes, como kernel, bibliotecas, serviços, ferramentas de administração e, quando disponível, interface gráfica. Esses componentes trabalham juntos, mas têm responsabilidades diferentes.

### O que é o kernel?

O **kernel** é o componente central que gerencia recursos do sistema, como processadores, memória, dispositivos e sistemas de arquivos. Programas solicitam serviços ao kernel por meio de interfaces definidas, em vez de controlar diretamente o hardware.

### Linux é um sistema operacional ou um kernel?

Tecnicamente, **Linux é o kernel**. Uma distribuição Linux combina o kernel com programas, bibliotecas e ferramentas para formar um sistema completo. No dia a dia, “Linux” também é usado informalmente para se referir a essas distribuições.

### O que é uma distribuição Linux?

Uma **distribuição** reúne o kernel Linux e outros componentes para oferecer um sistema instalável e utilizável. Distribuições como Debian, Ubuntu e Fedora fazem escolhas próprias de programas, configurações, gerenciadores de pacotes e ciclos de atualização.

### Linux é Unix?

Linux não é uma versão do Unix nem contém o kernel Unix. Foi desenvolvido separadamente, mas adota convenções e interfaces associadas à família Unix. Por isso, é descrito como **Unix-like**.

### Por que existem tantas distribuições?

Projetos diferentes fazem escolhas diferentes sobre suporte, facilidade de uso, atualizações, ferramentas e público-alvo. A existência de várias distribuições também é possível porque muitos componentes são desenvolvidos como software livre e podem ser modificados e redistribuídos conforme suas licenças.

## 2. Windows e Linux

### Windows e Linux fazem o mesmo papel?

Ambos podem atuar como sistemas operacionais para computadores pessoais, servidores e outros dispositivos. Eles diferem em arquitetura, componentes, licenças, ferramentas, formas de distribuição e políticas de suporte.

### Windows tem kernel?

Sim. As versões atuais do Windows usam a família de kernels Windows NT. O kernel Linux e o kernel do Windows são projetos diferentes.

### O Linux sempre vem sem programas ou interface gráfica?

Não. Algumas distribuições incluem ambiente gráfico e aplicativos desde a instalação; outras oferecem uma instalação mínima e deixam a escolha dos componentes para o usuário. O que vem instalado depende da distribuição e da edição escolhidas.

### Preciso usar o terminal no Linux?

Não necessariamente. Muitas tarefas podem ser realizadas pela interface gráfica. O terminal é uma opção poderosa para administração, automação e diagnóstico, mas seu uso depende da tarefa e da preferência da pessoa.

### O software livre significa que tudo é gratuito?

Não necessariamente. **Software livre** trata das liberdades de executar, estudar, modificar e redistribuir o programa conforme a licença. Um programa livre pode ser distribuído gratuitamente ou vendido.

### Software livre e código aberto são a mesma coisa?

Os termos se sobrepõem em muitos projetos, mas enfatizam perspectivas diferentes. “Software livre” destaca as liberdades dos usuários; “código aberto” costuma enfatizar a disponibilidade do código e o modelo de desenvolvimento. A licença do programa define quais usos e redistribuições são permitidos.

## 3. BIOS, UEFI e inicialização

### O que acontece quando ligo o computador?

De forma simplificada, o firmware inicializa componentes e procura uma opção de boot. Um bootloader pode então carregar o kernel e, quando configurado, um initramfs. O kernel inicia os recursos essenciais e começa o primeiro processo de espaço de usuário, que prepara o restante do sistema.

A sequência exata depende do firmware, do modo de boot e da configuração do sistema.

### O que é firmware?

Firmware é software associado ao funcionamento de um dispositivo. O firmware da placa-mãe é executado antes do sistema operacional e participa da inicialização do computador.

### Qual é a diferença entre BIOS e UEFI?

BIOS tradicional e UEFI são abordagens de firmware usadas para iniciar computadores. UEFI é a especificação moderna predominante e oferece um processo de boot diferente do BIOS legado. Recursos disponíveis, como Secure Boot, dependem do firmware e da configuração.

### O que é EFI?

EFI, ou *Extensible Firmware Interface*, foi uma especificação anterior que serviu de base para UEFI. Hoje, “EFI” também aparece em nomes como **EFI System Partition** (ESP), a partição que contém arquivos de inicialização usados pelo firmware UEFI.

### O que é POST?

POST significa *Power-On Self-Test*. É um conjunto de verificações realizado durante a inicialização do equipamento. O que é verificado e como os resultados são apresentados depende do fabricante.

### O que é um bootloader?

O bootloader é um programa que participa da inicialização do sistema. Ele localiza e carrega o kernel e pode apresentar opções de boot. GRUB é um exemplo comum em sistemas Linux.

### O computador precisa ter um sistema operacional para ligar?

Não. O computador pode ligar e abrir a configuração do firmware mesmo se não houver um sistema operacional instalado. Sem uma opção inicializável válida, porém, ele não chegará a um sistema operacional utilizável.

## 4. Interface gráfica

### O que é uma interface gráfica?

A interface gráfica, ou GUI (*Graphical User Interface*), permite interagir com o computador usando elementos visuais, como janelas, ícones, menus e botões.

### Interface gráfica é o sistema operacional?

Não. A interface gráfica é uma das formas de interação oferecidas pelo sistema. O sistema operacional inclui outros componentes, como o kernel e serviços. Algumas instalações Linux funcionam sem interface gráfica.

### O que são ambientes de desktop?

Um ambiente de desktop reúne componentes para oferecer uma experiência gráfica completa, normalmente incluindo painel, menus, configurações e aplicativos. GNOME, KDE Plasma, Xfce e Cinnamon são exemplos.

### O que é um gerenciador de janelas?

É um componente que organiza as janelas: sua posição, tamanho e foco. Ele pode fazer parte de um ambiente de desktop ou ser combinado com outros componentes para criar uma experiência gráfica mais simples ou personalizada.

### Posso trocar o ambiente gráfico sem trocar a distribuição?

Em muitas distribuições, sim. É possível instalar outro ambiente gráfico, embora a disponibilidade e o processo de troca dependam da distribuição. Antes de remover componentes, verifique quais pacotes e serviços dependem deles.

### Servidores precisam de interface gráfica?

Não necessariamente. Muitos servidores são administrados por terminal ou remotamente e não precisam de ambiente gráfico. A decisão depende da finalidade e das necessidades de administração.

## 5. Terminal e shell

### Terminal, shell e prompt são a mesma coisa?

Não:

- **Terminal** é o programa que mostra uma interface textual e recebe a digitação.
- **Shell** interpreta comandos, como Bash ou Zsh.
- **Prompt** é o indicador visual que mostra que o shell está pronto para receber um comando.

### O que acontece quando digito um comando?

O terminal recebe os caracteres digitados e os entrega ao shell. O shell interpreta a linha, expande variáveis e padrões quando aplicável, e inicia o programa solicitado ou executa um comando interno. O resultado costuma aparecer no terminal.

### Como o shell encontra comandos como `ls`?

O shell procura programas nos diretórios indicados pela variável `PATH`. Para ver o valor dessa variável, use `echo "$PATH"`. Para localizar um comando, use `command -v ls`.

### Todos os comandos são programas separados?

Não. Alguns comandos são internos ao shell, como `cd` em Bash. Outros são programas executáveis, como `ls`. O comando `type nome-do-comando` pode ajudar a identificar que tipo de comando será executado.

### O terminal é uma linguagem de programação?

O terminal é uma interface. O shell também oferece recursos de programação, como variáveis, condições e loops, que podem ser usados em scripts.

### Posso executar programas gráficos pelo terminal?

Em um ambiente gráfico, muitas vezes é possível iniciar um programa gráfico digitando seu comando no terminal. O programa pode continuar associado à sessão do terminal, dependendo de como for iniciado.

### Como interrompo um comando em execução?

Em muitos casos, `Ctrl + C` envia um sinal de interrupção ao processo em primeiro plano. O programa pode tratar esse sinal ou ignorá-lo; portanto, o resultado depende do programa.

## 6. Sistema de arquivos

### O que é um sistema de arquivos?

É a forma como o sistema organiza e acessa dados armazenados em dispositivos. ext4, Btrfs e XFS são exemplos de sistemas de arquivos usados no Linux.

### O sistema de arquivos é só uma árvore de pastas?

Não exatamente. A árvore de diretórios é a estrutura apresentada aos usuários. O sistema de arquivos também define como os dados e metadados são armazenados e acessados.

### Onde começa a árvore de diretórios do Linux?

Na raiz, representada por `/`. Caminhos absolutos começam por essa raiz.

### `/` e `/root` são a mesma coisa?

Não. `/` é a raiz da hierarquia. `/root` é, normalmente, o diretório pessoal da conta administrativa `root`.

### Para que servem `/home`, `/etc` e `/var`?

- `/home` costuma conter os diretórios pessoais de usuários comuns.
- `/etc` contém muitos arquivos de configuração do sistema e de serviços.
- `/var` contém dados que mudam durante o funcionamento, como logs e caches.

A distribuição pode organizar alguns detalhes de maneiras diferentes.

### Para que servem `/mnt` e `/media`?

São diretórios frequentemente usados como pontos de montagem. `/mnt` costuma ser usado para montagens manuais ou temporárias; `/media` é usado por muitas distribuições para mídias removíveis.

### O que significa “tudo é um arquivo”?

É uma forma resumida de descrever uma convenção importante de sistemas Unix-like: muitos recursos são apresentados por interfaces semelhantes a arquivos. Isso não significa que todos os recursos sejam arquivos comuns armazenados em disco. Por exemplo, `/proc` e `/sys` expõem informações dinamicamente, e `/dev` contém arquivos especiais para dispositivos.

### O que acontece ao apagar um arquivo?

Em geral, o sistema remove a referência ao arquivo e marca o espaço como disponível. Isso não significa que os dados sejam imediatamente apagados fisicamente. Recuperação pode ou não ser possível, dependendo do sistema de arquivos, do dispositivo e de atividades posteriores.

### Um disco é a mesma coisa que um sistema de arquivos?

Não. O disco é o dispositivo físico ou virtual. Um sistema de arquivos organiza dados em uma partição ou em outro tipo de volume que o sistema consegue montar.

## 7. Caminhos absolutos e relativos

### O que é um caminho?

É uma sequência de nomes que indica a localização de um arquivo ou diretório dentro da hierarquia.

### Qual é a diferença entre caminho absoluto e relativo?

Um caminho absoluto começa na raiz `/`, como `/home/iseiko/documentos`. Um caminho relativo é interpretado a partir do diretório atual, como `documentos/anotacoes.txt`.

### Como descubro meu diretório atual?

Use:

```bash
pwd
```

### O que significam `.` e `..`?

`.` representa o diretório atual. `..` representa o diretório pai, ou seja, um nível acima na hierarquia.

### O que significa `~`?

Em shells comuns, como Bash, `~` é expandido para o diretório pessoal do usuário atual. Por exemplo, `~/documentos` indica o diretório `documentos` dentro da pasta pessoal.

### Caminhos relativos podem apontar para locais diferentes?

Sim. Seu significado depende do diretório atual. Por isso, antes de executar operações que alteram arquivos, confira a localização com `pwd` e revise os caminhos usados.

## 8. Usuários, grupos e permissões

### Por que o Linux tem usuários diferentes?

Contas distintas ajudam a separar configurações e arquivos, identificar quem executa processos e controlar o acesso aos recursos. Por exemplo, `iseiko` e `gathddu` podem ter diretórios pessoais e permissões próprios.

### O que é um grupo?

Um grupo reúne usuários para facilitar a concessão de permissões compartilhadas. Uma pessoa pode pertencer a mais de um grupo.

### O que significam `r`, `w` e `x`?

- `r`: leitura;
- `w`: escrita;
- `x`: execução em arquivos; em diretórios, permite atravessá-los e acessar itens por meio deles.

O efeito exato depende de o item ser um arquivo ou diretório.

### Como interpreto as permissões mostradas por `ls -l`?

Depois do caractere que indica o tipo de item, aparecem três grupos de permissões: proprietário, grupo associado e outros usuários. Por exemplo, `-rw-r-----` indica um arquivo comum em que o proprietário pode ler e escrever, o grupo pode ler e os demais não têm permissão.

### Permissões de diretório funcionam como as de arquivo?

Não exatamente. A leitura permite listar nomes; a escrita permite criar, remover ou renomear itens, normalmente junto com execução; execução permite atravessar o diretório. Para acessar um caminho, também pode ser necessário ter permissão de execução nos diretórios que o compõem.

### O que é o usuário `root`?

`root` é a conta administrativa tradicional do Linux, com amplos privilégios. As ações feitas por essa conta podem afetar todo o sistema.

## 9. `sudo` e privilégios administrativos

### Para que serve `sudo`?

`sudo` permite que uma conta autorizada execute um comando com privilégios administrativos, segundo as regras configuradas no sistema. Ele não torna a conta permanentemente `root`.

### Todo usuário pode usar `sudo`?

Não. A autorização depende da configuração da distribuição e do computador.

### Por que não devo usar `sudo` em todos os comandos?

Privilégios elevados aumentam o impacto de erros. Use-os apenas quando uma operação realmente precisar alterar áreas protegidas do sistema.

### A senha não aparece quando digito no `sudo`. O comando travou?

Normalmente, não. Muitos prompts de senha não mostram caracteres nem asteriscos enquanto você digita. Digite a senha e pressione Enter; se houver erro, leia a mensagem apresentada.

## 10. Processos, IPC e sinais

### O que é um processo?

É uma instância de um programa em execução. O mesmo programa pode ter mais de um processo ativo.

### O que é PID?

PID significa *Process ID*. É o identificador numérico atribuído a um processo enquanto ele existe.

### O que é IPC?

IPC significa *Inter-Process Communication*, ou comunicação entre processos. É o conjunto de mecanismos que permite que processos troquem dados ou coordenem suas atividades. Pipes, sockets e memória compartilhada são exemplos.

### O que é um sinal?

É uma notificação enviada a um processo. `Ctrl + C` costuma enviar `SIGINT` ao processo em primeiro plano. `SIGTERM` solicita o encerramento normal; `SIGKILL` encerra o processo sem permitir que ele trate o sinal.

### O comando `kill` sempre mata um processo?

Não. `kill` envia sinais. Por padrão, geralmente envia `SIGTERM`, que dá ao processo a oportunidade de encerrar normalmente.

## 11. Gerenciadores de pacotes

### O que é um gerenciador de pacotes?

É uma ferramenta que instala, atualiza e remove software, registra os pacotes instalados e ajuda a resolver dependências.

### O que é um pacote?

É uma unidade distribuída que contém arquivos de software e metadados, como versão e dependências. O formato e as convenções dependem da distribuição.

### O que é um repositório?

É uma fonte organizada de pacotes que o gerenciador consulta. Prefira fontes confiáveis e compatíveis com a distribuição usada.

### Por que distribuições usam gerenciadores diferentes?

Cada distribuição escolhe seu formato de pacote, seus repositórios e suas ferramentas. Debian e Ubuntu usam APT para administrar pacotes DEB; Fedora usa DNF com pacotes RPM; Arch Linux usa pacman.

### `apt update` instala atualizações?

Não. Em sistemas APT, `apt update` atualiza a lista local de pacotes disponíveis. Atualizar os pacotes instalados é outra operação.

## 12. Pontos de montagem

### O que significa montar um sistema de arquivos?

Significa conectar um sistema de arquivos a um diretório chamado ponto de montagem, tornando seu conteúdo acessível na árvore de diretórios.

### Montar é o mesmo que formatar?

Não. Montar conecta um sistema de arquivos existente. Formatar cria ou substitui um sistema de arquivos e pode apagar dados.

### O que é `/etc/fstab`?

É um arquivo de configuração que descreve sistemas de arquivos que podem ser montados automaticamente ou reconhecidos durante a inicialização. Uma entrada incorreta pode causar problemas no boot; não a altere sem entender cada campo e ter um plano de recuperação.

## 13. Máquinas virtuais

### O que é uma máquina virtual?

É um ambiente que simula um computador e executa um sistema operacional convidado dentro de um sistema hospedeiro, por meio de um hipervisor.

### Qual é a diferença entre host e guest?

O **host** é o sistema instalado no computador físico. O **guest** é o sistema operacional executado dentro da máquina virtual.

### Uma máquina virtual é completamente isolada?

Não. Ela oferece separação útil para testes, mas continua usando recursos do host e pode compartilhar pastas, rede ou dispositivos. Configure esses recursos conscientemente.

### Snapshot substitui backup?

Não. Um snapshot registra o estado da VM em determinado momento, mas pode estar armazenado junto com o disco virtual. Faça backups independentes dos arquivos importantes.

## 14. Dual boot

### O que é dual boot?

É uma configuração em que dois ou mais sistemas operacionais estão instalados no mesmo computador e a pessoa escolhe qual iniciar. Normalmente, apenas um deles fica em execução por vez.

### Dual boot e máquina virtual são a mesma coisa?

Não. No dual boot, a pessoa reinicia o computador para trocar de sistema. Em uma máquina virtual, o sistema convidado roda dentro do sistema hospedeiro.

### O que pode dar errado durante uma instalação em dual boot?

Uma alteração incorreta de partições pode apagar dados ou impedir que um sistema inicie. Um carregador de inicialização configurado incorretamente também pode ocultar opções de boot.

### Como reduzir o risco?

Faça backup dos arquivos importantes, confirme com cuidado qual disco e partição serão alterados e tenha um meio de recuperação. Para começar a estudar, prefira uma máquina virtual.

## 15. Segurança em Linux

### Linux é seguro por ser de código aberto?

Código aberto não garante segurança por si só. A segurança depende também da qualidade do software, da revisão, das atualizações, das configurações e da forma de uso.

### O que é o princípio do menor privilégio?

É a recomendação de conceder a usuários e programas somente as permissões necessárias para suas tarefas. Usar uma conta comum no dia a dia e recorrer ao `sudo` apenas quando necessário são exemplos dessa ideia.

### Por que manter o sistema atualizado?

Atualizações podem corrigir falhas, erros e problemas de compatibilidade. Use os mecanismos recomendados pela distribuição e entenda o que será atualizado.

### Quais hábitos básicos ajudam a proteger o sistema?

Use contas individuais, proteja suas credenciais, instale software de fontes confiáveis, confira permissões, limite serviços desnecessários e mantenha backups dos dados importantes. Nenhuma medida isolada substitui as demais.