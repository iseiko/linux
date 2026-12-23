# Saiba mais — Ciclo 3: Advanced

Este arquivo reúne dúvidas comuns e aprofundamentos sobre a construção de uma distribuição Linux. Os tópicos acompanham o plano do Ciclo 3: kernel, root filesystem, boot, ferramentas, rede, pacotes, finalização e publicação.

## 27. Compilação do kernel Linux

### Por que compilar um kernel próprio?

Compilar o kernel permite estudar sua configuração e produzir uma imagem adequada a um alvo definido. Isso não garante automaticamente desempenho melhor ou maior segurança. Um kernel customizado pode deixar de suportar hardware necessário se opções importantes forem omitidas.

### O que é `.config`?

É o arquivo que registra as opções de configuração do kernel. As ferramentas Kconfig o geram e validam. Uma opção pode ser incorporada (`y`), compilada como módulo (`m`) ou desabilitada (`n`).

### Qual é a diferença entre built-in e módulo?

Um recurso built-in é incluído na imagem do kernel. Um módulo é compilado separadamente e pode ser carregado quando necessário, desde que o kernel e o sistema de arquivos ofereçam suporte.

### `make localmodconfig` cria uma configuração adequada para qualquer computador?

Não. Ele pode basear a configuração nos módulos carregados na máquina em que é executado. Dispositivos que não estão ativos podem ser omitidos, então o resultado não é necessariamente portátil nem adequado a outros alvos.

### O que produzem `make clean` e `make mrproper`?

São alvos de limpeza do sistema de build. `make mrproper` remove mais artefatos, inclusive a configuração `.config`; preserve uma cópia antes de executá-lo. Consulte a documentação da versão do kernel para confirmar o comportamento.

### O que é `System.map`?

É um arquivo que associa símbolos do kernel a endereços. Pode ajudar em diagnósticos, mas não é normalmente necessário para o boot.

### Como instalar módulos no rootfs sem alterar o host?

Use `INSTALL_MOD_PATH` apontando para a árvore de staging da distribuição ao executar `modules_install`. Copie a imagem do kernel separadamente para o destino desejado e confira todos os caminhos antes de instalar.

### Posso usar os módulos de outro kernel?

Em geral, módulos precisam corresponder à versão e à configuração do kernel ao qual se destinam. Misturar versões incompatíveis pode impedir o carregamento dos módulos.

## 28. Criação de um sistema de arquivos raiz

### O que é um rootfs?

É a hierarquia de arquivos que será usada como raiz `/` pelo sistema em execução. Contém programas, bibliotecas, configurações e outros arquivos necessários ao propósito da distribuição.

### Quais diretórios são necessários?

Depende dos componentes incluídos. Um sistema mínimo ainda precisa de estrutura coerente para inicialização, ferramentas, configurações e interfaces de kernel. Não existe uma única lista suficiente para todas as distribuições.

### BusyBox elimina todas as dependências?

Não necessariamente. BusyBox pode reunir várias ferramentas em um executável e pode ser compilado de forma estática ou dinâmica. A configuração escolhida determina quais dependências externas ainda serão necessárias.

### Para que servem `/dev`, `/proc` e `/sys`?

São pontos usados para sistemas de arquivos especiais: `/dev` expõe interfaces de dispositivos; `/proc` apresenta informações sobre processos e kernel; `/sys` expõe informações e interfaces relacionadas a dispositivos e ao kernel. A forma de montá-los e gerenciá-los depende do sistema.

### Preciso criar manualmente todos os arquivos de `/dev` com `mknod`?

Não em todos os sistemas. `devtmpfs` e ferramentas como `mdev` podem gerenciar dispositivos dinamicamente. `mknod` é apropriado apenas para configurações que realmente exigem nós de dispositivo estáticos.

### O que significa usar `chroot`?

`chroot` inicia um processo com uma raiz de diretórios diferente da raiz visível no host. É útil para manutenção ou builds, mas não é, por si só, uma máquina virtual nem um mecanismo completo de isolamento de segurança.

### Por que o usuário e os grupos do rootfs precisam ser planejados?

Programas e serviços dependem de identidades e permissões coerentes. Contas como `iseiko` e `gathddu` podem aparecer em exemplos de usuários comuns; uma distribuição real deve definir seus próprios UIDs, GIDs, grupos, shells e diretórios pessoais, sem copiar credenciais do host.

### `tar` e `cpio` servem para a mesma coisa?

Ambos podem empacotar árvores de arquivos, mas têm formatos e usos distintos. `tar` é comum para arquivos de distribuição e backups; `cpio` no formato adequado é frequentemente usado para initramfs. Preserve permissões, proprietários, links e arquivos especiais conforme a necessidade.

## 29. Bootloader e inicialização customizada

### Qual é o papel do bootloader?

Localizar e carregar o kernel e, quando aplicável, o initramfs. O bootloader também pode apresentar opções de boot e parâmetros para o kernel.

### GRUB funciona em qualquer dispositivo?

Não. GRUB é usado em muitos PCs, mas plataformas e sistemas embarcados podem usar outros bootloaders, como U-Boot. A escolha depende da arquitetura, do firmware e do hardware.

### O que é initramfs?

É uma árvore de arquivos temporária carregada pelo bootloader junto com o kernel. Pode conter drivers e ferramentas necessárias para localizar e montar a raiz definitiva.

### O que o parâmetro `root=` faz?

Indica ao kernel qual dispositivo ou sistema de arquivos deve ser usado como raiz. O valor precisa corresponder ao layout real do sistema; um parâmetro incorreto pode impedir que a raiz seja encontrada.

### O processo PID 1 é só um script de boot?

Não necessariamente. PID 1 é o primeiro processo de espaço de usuário iniciado pelo kernel. Pode ser um sistema de init completo ou uma implementação mínima, mas precisa lidar corretamente com sinais, processos órfãos e encerramento.

### Como diagnostico uma falha de boot?

Determine em qual etapa o problema ocorre: firmware, bootloader, carregamento do kernel, initramfs, montagem da raiz ou inicialização de PID 1. Confira mensagens e logs disponíveis e mantenha uma opção de recuperação antes de substituir uma configuração funcional.

## 30. Integração de ferramentas essenciais

### Como escolher quais ferramentas incluir?

Parta do objetivo da distribuição. Um sistema embarcado, uma imagem de recuperação e um ambiente de desenvolvimento têm requisitos diferentes. Cada programa deve justificar seu tamanho, dependências e superfície de manutenção.

### Posso compilar no computador host e copiar o executável?

Somente se arquitetura, ABI, bibliotecas e demais dependências forem compatíveis. Para gerar executáveis para outro alvo, pode ser necessária uma cadeia de compilação cruzada.

### O que é ligação estática e dinâmica?

Na ligação estática, parte do código das bibliotecas é incorporada ao executável. Na dinâmica, o programa depende de bibliotecas externas disponíveis em tempo de execução. A escolha afeta tamanho, manutenção e dependências.

### Como o BusyBox disponibiliza vários comandos?

Um mesmo executável pode ser invocado por nomes diferentes, frequentemente por links simbólicos. O applet correspondente precisa estar habilitado na configuração do BusyBox.

### Posso substituir uma ferramenta GNU por BusyBox sem verificar scripts?

Não é seguro presumir compatibilidade total. As opções e comportamentos podem diferir. Teste scripts com a implementação realmente incluída na distribuição.

### Por que criar links simbólicos?

Links podem disponibilizar nomes de comandos ou apontar para arquivos organizados em outro local. Verifique o destino e confirme que o link é criado dentro da árvore do rootfs, não acidentalmente no host.

## 31. Configuração de rede e serviços básicos

### O kernel configura sozinho o endereço IP?

Não. O kernel fornece a pilha de rede e os drivers, mas ferramentas e serviços de espaço de usuário configuram interfaces, endereços, rotas e DNS.

### Qual é a diferença entre IP estático e DHCP?

Em uma configuração estática, valores como endereço, prefixo e gateway são definidos manualmente. Com DHCP, um cliente solicita configurações a um servidor da rede, que pode fornecer endereço, rota e DNS.

### Para que servem interface, gateway e DNS?

A interface conecta o sistema à rede; o endereço IP identifica a interface naquela rede; a rota indica por onde enviar tráfego; o gateway padrão encaminha tráfego destinado a outras redes; DNS traduz nomes de domínio em endereços IP.

### `ip link set ... up` torna a rede funcional?

Ele pode habilitar administrativamente a interface, mas não configura por si só endereço, rota ou DNS. A conectividade depende de vários componentes.

### É seguro editar `/etc/resolv.conf` diretamente?

Depende da configuração. O arquivo pode ser gerenciado por DHCP, NetworkManager ou outro serviço e ser sobrescrito. Identifique quem controla DNS antes de editar.

### Devo iniciar um servidor SSH por padrão?

Somente se o acesso remoto for necessário. Serviços expostos aumentam a superfície de ataque. Configure autenticação, atualizações e restrições de rede antes de habilitá-los.

### Qual firewall devo usar?

A escolha depende da distribuição, do kernel e das ferramentas adotadas. `nftables` e `iptables` são tecnologias diferentes, e regras incorretas podem bloquear acesso legítimo ou permitir tráfego indesejado. Teste em ambiente virtual e mantenha um plano de recuperação.

## 32. Gerenciamento de pacotes customizado

### O que um gerenciador de pacotes precisa controlar?

No mínimo, precisa identificar pacotes e versões, instalar e remover arquivos, acompanhar dependências, registrar o estado local e tratar conflitos.

### Por que manter uma lista de arquivos de cada pacote?

Ela permite saber quais arquivos pertencem a cada pacote e ajuda a removê-los sem apagar arquivos de outros componentes. Também permite detectar conflitos durante instalação e atualização.

### Como evitar extração de arquivos fora do rootfs?

Valide os caminhos internos do pacote antes de extraí-lo. Rejeite caminhos absolutos e componentes `..` que possam escapar do diretório de destino.

### Para que servem metadados e repositórios?

Metadados descrevem pacotes e suas dependências. Um repositório organiza os pacotes e publica índices para que o cliente encontre versões disponíveis.

### Checksum é o mesmo que assinatura?

Não. Um checksum detecta diferença em relação a um valor esperado. Uma assinatura digital permite verificar a autenticidade e integridade usando uma chave pública confiável. Se checksum e pacote vierem de uma fonte comprometida, o checksum sozinho não prova a origem.

### Por que scripts de instalação são arriscados?

Eles podem executar ações com privilégios elevados e alterar o sistema. Prefira operações declarativas quando possível; quando scripts forem necessários, mantenha-os curtos, revisáveis e testados.

## 33. Otimização, segurança e finalização

### Como saber se uma otimização ajudou?

Defina uma medida, como tempo de boot, tamanho da imagem ou consumo de memória. Compare antes e depois em condições semelhantes e confirme que as funções necessárias continuam funcionando.

### Uma imagem menor é sempre melhor?

Não. Remover ferramentas, documentação ou símbolos de depuração pode reduzir o tamanho, mas tornar o sistema mais difícil de manter ou diagnosticar. A decisão depende do objetivo.

### O que é hardening?

É reduzir riscos por meio de configurações e escolhas de software, como limitar serviços, aplicar o menor privilégio, restringir acesso remoto e manter componentes atualizados.

### O que devo auditar antes de lançar?

Revise contas e permissões, serviços ativos, portas, origem dos pacotes, atualização, configurações de segurança e conteúdo da imagem. Verifique também se segredos ou dados pessoais foram incluídos por engano.

### Como testar um sistema customizado?

Teste o fluxo completo: boot, montagem da raiz, PID 1, serviços, rede e operações de pacotes. Use máquinas virtuais e registre falhas conhecidas. Compilar sem erro não prova que o sistema funciona em execução.

### O que um instalador deve fazer diante de uma operação destrutiva?

Identificar claramente o destino, explicar o que será apagado ou alterado e solicitar confirmação. Em caso de falha, deve reportar o erro explicitamente, sem apresentar sucesso enganoso.

## 34. Distribuição e deployment

### O que deve acompanhar um lançamento?

A imagem, notas da versão, instruções de instalação e recuperação, informações de suporte, checksums e, quando disponível, assinaturas digitais e informações sobre licenças.

### Para que serve um checksum publicado?

Permite comparar o arquivo baixado com um valor de referência e detectar corrupção ou alteração. A confiança depende de obter o valor esperado por um canal confiável.

### O que uma assinatura digital acrescenta?

Permite verificar que um arquivo ou índice foi assinado por quem controla uma chave confiável e que o conteúdo não foi alterado depois da assinatura. A distribuição precisa explicar como obter e confiar na chave pública.

### Posso substituir uma imagem publicada mantendo o mesmo nome?

Evite fazê-lo. Substituir silenciosamente um artefato dificulta reproduzir problemas e invalida checksums e referências existentes. Publique uma nova versão ou identifique claramente a substituição.

### O que é necessário para manter uma distribuição?

Definir quem publica builds, corrige falhas, revisa contribuições, mantém documentação e comunica o fim de suporte. Um plano de manutenção deve dizer quais versões recebem atualizações e por quanto tempo.

### Como tratar licenças de componentes incluídos?

Mantenha um inventário dos componentes e das licenças correspondentes. Cada licença pode impor obrigações diferentes; não presuma que todos os componentes de código aberto têm as mesmas condições.

### O que ajuda uma comunidade a contribuir?

Instruções claras para relatar problemas e propor mudanças, processo de revisão documentado, testes reproduzíveis e comunicação transparente sobre limitações e decisões.