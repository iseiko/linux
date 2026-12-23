

O **boot** é o processo que leva o computador de um estado desligado até um sistema operacional em funcionamento. Ele é uma sequência de etapas: cada componente prepara o ambiente e transfere o controle para o próximo.

## 1. Boot e inicialização do sistema

### 1.1. Firmware: BIOS ou UEFI

Quando o computador é ligado, a CPU começa a executar instruções definidas pela plataforma. O firmware da placa-mãe inicializa componentes essenciais e procura uma opção de inicialização.

Os computadores podem usar firmware baseado em BIOS tradicional ou UEFI. UEFI é a abordagem moderna mais comum, mas os detalhes variam entre máquinas.

No modo UEFI, o firmware pode localizar uma **EFI System Partition** (ESP), uma partição especial que contém arquivos de inicialização. No modo BIOS tradicional, o processo de inicialização costuma envolver código associado ao setor de boot do disco.

Não é correto reduzir todos os detalhes de BIOS e UEFI a uma única sequência fixa: o modo de boot, a configuração e o hardware influenciam o processo.

### 1.2. Bootloader

O **bootloader** é responsável por iniciar o kernel. Em muitos sistemas Linux, o GRUB é usado como bootloader.

O bootloader pode apresentar um menu para escolher entre sistemas operacionais ou versões de kernel. Depois, localiza os arquivos necessários, carrega o kernel e, quando configurado, carrega também o **initramfs**.

### 1.3. Kernel e initramfs

O **kernel** é carregado na memória e começa a inicializar o hardware, gerenciar memória, configurar dispositivos e preparar o ambiente para os programas.

O **initramfs** é um sistema de arquivos temporário carregado durante o boot. Ele contém ferramentas e módulos necessários em etapas iniciais, por exemplo, para localizar e montar o sistema de arquivos raiz. Nem toda configuração usa initramfs da mesma maneira, mas ele é comum em distribuições Linux.

Depois que o sistema de arquivos raiz real está disponível, o processo de boot passa a usar esse sistema como a raiz `/`.

### 1.4. O processo `init` e PID 1

Após inicializar os componentes essenciais, o kernel inicia o primeiro processo de espaço de usuário. Esse processo recebe PID 1.

Em muitas distribuições modernas, o PID 1 é `systemd`. Outras podem usar implementações diferentes de `init`.

O processo PID 1 é especial: participa da inicialização do sistema e adota processos que ficam sem um processo pai. A implementação de `init` também pode iniciar serviços e preparar o sistema para uso.

### 1.5. Serviços e alvos do systemd

Em sistemas que usam `systemd`, o comando `systemctl` permite consultar e controlar unidades. Uma **unit** pode representar um serviço, um socket, um dispositivo, um ponto de montagem, um temporizador ou outro recurso gerenciado.

Um **serviço** é um tipo de unit que representa um programa ou processo em segundo plano. `systemd` também organiza metas chamadas **targets**, que agrupam recursos e representam estados do sistema. Por exemplo, um target pode corresponder a um ambiente multiusuário ou gráfico.

Para consultar o estado geral do sistema:

```bash
systemctl status
```

Para consultar um serviço específico:

```bash
systemctl status nome-do-servico
```

O nome real do serviço depende da distribuição e dos programas instalados.

Para listar unidades de serviço em execução:

```bash
systemctl list-units --type=service
```

`systemctl` só se aplica a sistemas que usam systemd como gerenciador de serviços. Em outros sistemas, os comandos e ferramentas são diferentes.

### Sequência resumida

Uma visão geral do processo é:

1. O firmware inicializa componentes e seleciona uma opção de boot.
2. O bootloader localiza e carrega o kernel.
3. O kernel inicializa recursos essenciais.
4. O initramfs pode preparar o acesso ao sistema de arquivos raiz.
5. O kernel inicia o processo PID 1.
6. O sistema inicia serviços e prepara o ambiente de login ou a interface gráfica.

Essa sequência é uma simplificação didática. Há detalhes adicionais, como firmware de dispositivos, módulos, políticas de segurança e configuração específica da distribuição.

### Consultar logs do boot

Em sistemas com systemd, `journalctl` consulta os registros mantidos pelo journal.

Para mostrar mensagens do boot atual:

```bash
journalctl -b
```

Para mostrar apenas mensagens de prioridade de erro ou mais críticas:

```bash
journalctl -b -p err
```

A disponibilidade e a persistência dos logs dependem da configuração do sistema. Em sistemas sem systemd, outra ferramenta pode ser usada.

### Problemas de inicialização

Problemas de boot podem ocorrer em diferentes etapas. Exemplos incluem:

- o firmware não encontrar um dispositivo de inicialização;
- o bootloader não encontrar o kernel;
- falhas ao carregar o initramfs;
- o sistema não conseguir montar a raiz;
- um serviço essencial falhar durante a inicialização.

A mensagem exibida e os logs ajudam a localizar a etapa do problema. Não altere o bootloader, partições ou arquivos em `/boot` sem entender o efeito e ter um meio de recuperação.