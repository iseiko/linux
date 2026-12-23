# 1 — Bootloader e inicialização customizada

O bootloader participa do processo que carrega o kernel e transfere o controle para ele. Em uma distribuição customizada, configurar o boot exige coordenar o firmware, o bootloader, os arquivos de kernel, o initramfs e o sistema de arquivos raiz.

Os detalhes dependem de a máquina iniciar em modo BIOS ou UEFI, da arquitetura, do sistema de arquivos usado e da forma como a imagem de distribuição é organizada.

## GRUB

GRUB é um bootloader usado por muitas distribuições. Ele pode apresentar um menu de inicialização e carregar kernels, initramfs e outros componentes compatíveis.

A configuração do GRUB inclui entradas de menu e instruções sobre onde encontrar os arquivos de inicialização. Uma entrada pode indicar:

- o kernel a carregar;
- o initramfs associado, se houver;
- parâmetros a passar ao kernel;
- o sistema de arquivos que contém esses arquivos.

Os nomes e caminhos variam conforme a distribuição. Não copie uma configuração de outra máquina sem verificar partições, UUIDs, caminhos e modo de firmware.

## Parâmetros do kernel

O bootloader pode passar parâmetros ao kernel. Alguns controlam a localização do sistema de arquivos raiz; outros ativam mensagens de diagnóstico ou configuram recursos específicos.

O parâmetro `root=` indica ao kernel qual dispositivo ou sistema de arquivos deve ser usado como raiz. Outros parâmetros, como os relacionados ao console, dependem do hardware e do objetivo do sistema.

Um parâmetro inválido pode impedir a inicialização ou deixar o sistema sem o comportamento esperado. Consulte a documentação do kernel e do bootloader antes de alterar parâmetros.

## Initramfs

O **initramfs** é um arquivo compactado contendo uma árvore de arquivos carregada temporariamente durante o início do sistema. Ela fornece ferramentas e módulos necessários antes que a raiz definitiva esteja acessível.

Um initramfs customizado pode incluir:

- utilitários para detectar dispositivos;
- módulos do kernel;
- scripts de inicialização;
- ferramentas para localizar e montar o sistema de arquivos raiz.

A imagem precisa ser construída em um formato que o kernel reconheça. `cpio` no formato `newc` é uma forma comum de gerar initramfs. A ordem e as opções de arquivamento são importantes; siga a documentação correspondente à versão do kernel.

## Scripts de inicialização

Depois de iniciar o kernel, o processo de espaço de usuário precisa começar. O primeiro processo recebe PID 1 e é responsável por estabelecer o ambiente inicial e iniciar os serviços definidos pelo sistema.

Um sistema mínimo pode usar um script de inicialização simples, enquanto distribuições maiores normalmente usam um sistema de init com gerenciamento de serviços. O script deve lidar com montagens, dispositivos e falhas de forma controlada.

Não confunda um script de shell comum com um gerenciador de serviços completo. Um PID 1 precisa tratar corretamente sinais e processos órfãos, além de coordenar o encerramento do sistema.

## BIOS, UEFI e U-Boot

Em máquinas x86, BIOS tradicional e UEFI seguem caminhos diferentes para encontrar o bootloader. UEFI normalmente usa uma EFI System Partition (ESP), formatada de modo compatível, que contém executáveis EFI.

U-Boot é um bootloader comum em sistemas embarcados e placas de desenvolvimento. Sua configuração depende da plataforma, da arquitetura e do layout da mídia. Instruções destinadas a GRUB em um PC não devem ser aplicadas diretamente a uma placa que usa U-Boot.

## Diagnóstico de falhas de boot

Investigue o ponto em que o processo para:

- Se o firmware não encontra uma opção de boot, verifique modo de firmware e dispositivo.
- Se o bootloader abre, mas não encontra o kernel, confira os caminhos e a configuração.
- Se o kernel inicia, mas não encontra a raiz, confira os parâmetros, drivers e initramfs.
- Se o kernel monta a raiz, mas o sistema não chega a um login, investigue o processo PID 1 e os scripts ou serviços iniciais.

Mantenha uma opção de boot funcional quando testar uma nova entrada. Faça as alterações em uma máquina virtual ou imagem de laboratório e tenha um meio de recuperação antes de modificar o bootloader de um computador real.

# 2 — Integração de ferramentas essenciais

Uma distribuição precisa de ferramentas de espaço de usuário para que as pessoas possam interagir com o sistema e para que os processos de inicialização realizem suas tarefas. Integrar essas ferramentas significa escolher os programas, compilar ou obter versões compatíveis, instalar seus arquivos no rootfs e garantir que dependências e configurações estejam corretas.

## Escolhas de ferramentas

As ferramentas devem corresponder ao propósito da distribuição. Um sistema embarcado pode priorizar tamanho reduzido; uma máquina de desenvolvimento pode incluir compiladores e depuradores; um sistema de recuperação pode incluir ferramentas de diagnóstico.

O BusyBox combina diversas ferramentas comuns em um único executável. Dependendo da configuração, ele pode oferecer comandos como `sh`, `ls`, `mount`, `grep` e `vi`. Esses comandos costumam ser disponibilizados por links simbólicos que apontam para o executável BusyBox.

BusyBox não é equivalente a todas as implementações completas dessas ferramentas. Opções e comportamentos podem diferir. Scripts devem usar apenas funcionalidades que a versão incluída oferece.

## Compilação e integração

Um programa pode ser obtido como pacote compatível ou compilado a partir do código-fonte. Compilar exige identificar:

- versão e origem do código;
- compilador e ferramentas de build necessários;
- bibliotecas e cabeçalhos requeridos;
- opções de configuração;
- arquitetura alvo;
- local de instalação dentro do rootfs.

Para compilar para uma arquitetura diferente da máquina de build, é necessária uma cadeia de compilação cruzada (*cross-compilation*) configurada para o alvo. Compilar no host e copiar os executáveis para outro sistema não garante compatibilidade.

Ao instalar um programa em uma árvore de staging, use o diretório de destino fornecido pelo sistema de build, quando disponível. O objetivo é instalar os arquivos sob o rootfs, sem modificar acidentalmente o sistema host.

## Bibliotecas estáticas e compartilhadas

Um executável pode incorporar suas dependências por meio de ligação estática ou depender de bibliotecas compartilhadas presentes no rootfs.

- **Estático:** pode simplificar a implantação por reduzir dependências em tempo de execução, mas tende a aumentar o tamanho do executável e exige atenção a atualizações de bibliotecas incorporadas.
- **Compartilhado:** permite que vários programas usem as mesmas bibliotecas, mas requer que versões e caminhos estejam corretos no sistema final.

Não assuma que “estático” significa totalmente independente do sistema. O comportamento depende das bibliotecas, do programa e de recursos externos usados.

## Categorias de ferramentas

Uma distribuição pode incluir ferramentas de várias categorias:

- shell e utilitários de arquivos;
- editor de texto;
- ferramentas de rede, como `iproute2`;
- cliente e servidor de acesso remoto, se necessários;
- ferramentas de diagnóstico e observabilidade;
- compiladores e ferramentas de desenvolvimento, quando o sistema for destinado a desenvolvimento.

OpenSSH, `curl`, `wget`, `htop`, `tmux`, `gcc`, `make` e `git` têm requisitos e tamanhos distintos. Não é necessário incluir tudo: cada ferramenta deve justificar sua presença.

## Links simbólicos e compatibilidade

Um link simbólico aponta para outro caminho. Links podem disponibilizar nomes de comandos ou organizar arquivos:

```bash
ln -s busybox ls
```

Esse exemplo cria um link chamado `ls` para o arquivo `busybox` no diretório atual. O comportamento só será apropriado se o BusyBox estiver configurado para reconhecer o nome usado. Verifique se o link já existe antes de criá-lo e use caminhos de destino coerentes com o layout final.

Links incorretos podem produzir comandos quebrados ou ciclos de referências. Evite criar links no sistema host quando a intenção for preparar o rootfs: trabalhe explicitamente dentro da árvore de staging.

## Dependências e inventário

Mantenha um inventário com cada ferramenta, sua versão, origem, opções de compilação e dependências. Isso facilita reconstruir o sistema e diagnosticar erros.

Para cada executável, verifique:

- se foi compilado para a arquitetura correta;
- se tem o formato esperado;
- se suas bibliotecas estão presentes;
- se os links simbólicos necessários existem;
- se os arquivos de configuração e permissões estão corretos.

A integração deve ser testada no sistema final ou em uma máquina virtual com configuração semelhante. O fato de um programa funcionar no host não prova que suas dependências estão presentes no rootfs.