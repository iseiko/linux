# Recursos de Apoio — Ciclo 2: Core

Esta página reúne documentação e referências para aprofundar os assuntos do Ciclo 2. O ciclo aborda ferramentas de shell, estrutura interna do sistema, permissões, montagem, executáveis, inicialização, serviços, processos e pacotes.

Os materiais são complementares às aulas. Muitos manuais são referências técnicas detalhadas; use-os para pesquisar comandos e conceitos específicos, não necessariamente para leitura linear.

> Os comandos e caminhos podem variar conforme a distribuição. Prefira a documentação correspondente ao sistema usado no laboratório.

## Referências gerais

- [Linux man-pages](https://man7.org/linux/man-pages/) — manuais de chamadas de sistema, bibliotecas, formatos de arquivos e comandos.
- [Linux Journey](https://linuxjourney.com/) — explicações introdutórias e exercícios sobre Linux.
- [Filesystem Hierarchy Standard (FHS)](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) — referência sobre a hierarquia de diretórios.
- [Documentação do kernel Linux](https://www.kernel.org/doc/html/latest/) — documentação técnica do kernel e de interfaces do sistema.

## Aula 1 — Shell, ferramentas de texto e edição

### Shell e Bash

- [Manual do Bash](https://www.gnu.org/software/bash/manual/bash.html) — variáveis, expansão, redirecionamento, pipes, funções e scripts.
- [GNU Bash Reference Manual — variáveis e expansão](https://www.gnu.org/software/bash/manual/bash.html#Shell-Expansions) — referência específica sobre as expansões realizadas pelo shell.
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html) — referência para a linguagem de shell padronizada pelo POSIX.

### Comandos e processamento de texto

- [Manual do GNU Coreutils](https://www.gnu.org/software/coreutils/manual/) — documentação de ferramentas como `cat`, `head`, `tail`, `sort` e `wc`.
- [Manual do GNU grep](https://www.gnu.org/software/grep/manual/) — busca de padrões em texto.
- [GNU sed](https://www.gnu.org/software/sed/manual/sed.html) — processamento e transformação de texto.
- [GNU awk](https://www.gnu.org/software/gawk/manual/gawk.html) — processamento de texto estruturado.

### Scripts e qualidade

- [ShellCheck](https://www.shellcheck.net/) — ferramenta para detectar problemas comuns em scripts de shell.
- [ShellCheck Wiki](https://www.shellcheck.net/wiki/) — explicações para avisos e erros encontrados pelo ShellCheck.

### Edição

- [Manual do GNU nano](https://www.nano-editor.org/docs.php) — documentação do editor nano.
- [Documentação do Vim](https://www.vim.org/docs.php) — tutoriais e referência para o editor Vim.

## Aula 2 — Estrutura do Linux, usuários, grupos e permissões

- [Filesystem Hierarchy Standard (FHS)](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) — convenções para diretórios como `/etc`, `/usr`, `/var` e `/dev`.
- [Manual do `passwd`](https://man7.org/linux/man-pages/man5/passwd.5.html) — formato do arquivo `/etc/passwd`.
- [Manual do `shadow`](https://man7.org/linux/man-pages/man5/shadow.5.html) — formato e propósito do arquivo `/etc/shadow`.
- [Manual do `group`](https://man7.org/linux/man-pages/man5/group.5.html) — formato do arquivo `/etc/group`.
- [Manual do `chmod`](https://man7.org/linux/man-pages/man1/chmod.1.html) — alteração de permissões.
- [Manual do `chown`](https://man7.org/linux/man-pages/man1/chown.1.html) — alteração de proprietário e grupo.
- [Manual do `credentials`](https://man7.org/linux/man-pages/man7/credentials.7.html) — credenciais de processos, incluindo UID e GID.
- [Manual do `proc`](https://man7.org/linux/man-pages/man5/proc.5.html) — informações expostas pelo sistema de arquivos `/proc`.

As operações de criação e modificação de contas são administrativas. Consulte também a documentação da distribuição antes de usar ferramentas como `useradd`, `usermod` e `userdel`.

## Aula 3 — Sistemas de arquivos, executáveis e configuração

### Montagem e partições

- [Manual do `mount`](https://man7.org/linux/man-pages/man8/mount.8.html) — montagem de sistemas de arquivos.
- [Manual do `umount`](https://man7.org/linux/man-pages/man8/umount.8.html) — desmontagem.
- [Manual do `fstab`](https://man7.org/linux/man-pages/man5/fstab.5.html) — formato do arquivo `/etc/fstab`.
- [Manual do `lsblk`](https://man7.org/linux/man-pages/man8/lsblk.8.html) — consulta de dispositivos de bloco e partições.

### Executáveis e bibliotecas

- [Manual do `elf`](https://man7.org/linux/man-pages/man5/elf.5.html) — formato ELF usado por muitos executáveis e bibliotecas Linux.
- [System V ABI](https://gabi.xinuos.com/) — especificação de referência para o formato ELF e interfaces binárias.
- [Documentação do GNU Binutils](https://sourceware.org/binutils/docs/) — ferramentas para examinar e manipular objetos e executáveis.
- [Manual do `ldd`](https://man7.org/linux/man-pages/man1/ldd.1.html) — consulta de dependências compartilhadas; não use indiscriminadamente com executáveis não confiáveis.
- [Manual do `ld.so`](https://man7.org/linux/man-pages/man8/ld.so.8.html) — funcionamento do carregador dinâmico.

## Aula 4 — Boot e inicialização do sistema

- [Documentação de administração do kernel Linux](https://www.kernel.org/doc/html/latest/admin-guide/) — tópicos de administração e inicialização do kernel.
- [Manual do GRUB](https://www.gnu.org/software/grub/manual/grub/grub.html) — configuração e uso do bootloader GRUB.
- [Especificações UEFI](https://uefi.org/specifications) — referência para firmware UEFI.
- [Manual do `systemd`](https://www.freedesktop.org/software/systemd/man/latest/) — documentação das units e ferramentas do systemd.
- [Manual do `systemd-boot`](https://www.freedesktop.org/software/systemd/man/latest/systemd-boot.html) — referência para sistemas que usam systemd-boot.

A configuração do boot depende do modo BIOS ou UEFI, do bootloader e da distribuição. Não copie entradas de boot de outro computador sem conferir os dispositivos e caminhos.

## Aula 5 — Serviços, logs, processos e observabilidade

### Serviços e logs

- [Manual do `systemctl`](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — consulta e controle de units em sistemas systemd.
- [Manual do `journalctl`](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — consulta de logs do journal.
- [Documentação do systemd](https://www.freedesktop.org/software/systemd/man/latest/) — referência para serviços, targets, sockets e outras units.

Essas referências são específicas de sistemas que usam systemd. Outras distribuições podem usar ferramentas diferentes para inicialização e serviços.

### Processos e sinais

- [Manual do `ps`](https://man7.org/linux/man-pages/man1/ps.1.html) — consulta de processos.
- [Manual do `top`](https://man7.org/linux/man-pages/man1/top.1.html) — monitoramento interativo de processos.
- [Manual do `kill`](https://man7.org/linux/man-pages/man1/kill.1.html) — envio de sinais a processos.
- [Manual de sinais](https://man7.org/linux/man-pages/man7/signal.7.html) — sinais disponíveis e seus significados.
- [Manual do `jobs`](https://man7.org/linux/man-pages/man1/jobs.1p.html) — controle de jobs da sessão atual do shell.
- [Manual do `proc`](https://man7.org/linux/man-pages/man5/proc.5.html) — informações sobre processos expostas em `/proc`.

## Aula 6 — Software, dependências, pacotes e máquinas virtuais

### Gerenciadores de pacotes

- [Manual do APT](https://manpages.debian.org/apt.8) — gerenciamento de pacotes em Debian e Ubuntu.
- [Documentação do DNF](https://dnf.readthedocs.io/en/latest/) — gerenciamento de pacotes em Fedora e sistemas compatíveis.
- [Pacman — ArchWiki](https://wiki.archlinux.org/title/Pacman) — referência para o gerenciador de pacotes do Arch Linux.
- [Manual do `dpkg-deb`](https://manpages.debian.org/dpkg/dpkg-deb.1.en.html) — inspeção e extração de pacotes `.deb`.

Os comandos e formatos não são intercambiáveis. Sempre confirme a distribuição e consulte a documentação correspondente antes de instalar ou remover pacotes.

### Máquinas virtuais

- [Manual do VirtualBox](https://www.virtualbox.org/manual/) — criação e configuração de VMs.
- [Documentação do QEMU](https://www.qemu.org/docs/master/) — emulação e virtualização com QEMU.
- [Documentação do KVM](https://www.linux-kvm.org/page/Documents) — informações sobre KVM no Linux.

## Como aproveitar os recursos

- Consulte primeiro o material da aula e use as referências para aprofundar uma dúvida específica.
- Para comandos, a página de manual costuma explicar opções, argumentos e comportamento.
- Verifique se a documentação se aplica à sua distribuição e à versão instalada.
- Prefira testar comandos administrativos em uma máquina virtual.
- Não execute comandos que modifiquem permissões, partições, boot ou serviços sem compreender o efeito.
- Ao compartilhar logs ou exemplos, remova dados pessoais e informações sensíveis.

## Observação sobre os links

Links externos podem mudar, e algumas ferramentas variam entre distribuições. Se um link estiver indisponível, procure o título do documento no site oficial do projeto ou use o comando `man` no sistema em que está trabalhando.