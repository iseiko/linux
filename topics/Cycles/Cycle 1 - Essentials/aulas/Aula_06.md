
## 1. Discos, partições e sistemas de arquivos

Um computador pode ter um ou mais dispositivos de armazenamento, como SSDs, HDs e pendrives. Um dispositivo pode ser dividido em **partições**, que são divisões lógicas usadas para organizar o armazenamento.

Para que o Linux possa acessar os arquivos de uma partição, ela normalmente precisa conter um sistema de arquivos reconhecido pelo sistema, como ext4, Btrfs ou FAT32.

Porém, ter uma partição e um sistema de arquivos não significa que seus arquivos já estejam visíveis na árvore de diretórios. Em geral, o sistema de arquivos precisa ser **montado**.


## 2. O que significa montar?

**Montar** é conectar um sistema de arquivos a um diretório existente, chamado **ponto de montagem**. Depois disso, o conteúdo do dispositivo pode ser acessado por esse diretório.

Por exemplo, uma partição poderia ser montada em `/mnt/dados`. Os arquivos dessa partição seriam acessados como parte da hierarquia normal do Linux.

O ponto de montagem é um diretório. Enquanto o sistema de arquivos estiver montado, o conteúdo do diretório vem do dispositivo conectado a ele. Por isso, arquivos que existiam anteriormente naquele diretório podem ficar temporariamente ocultos até a desmontagem.

> Montar não é o mesmo que formatar. Montar conecta um sistema de arquivos existente à árvore de diretórios; formatar cria ou substitui um sistema de arquivos e pode apagar dados.


## 3. `/mnt` e `/media`

`/mnt` e `/media` são diretórios frequentemente usados como pontos de montagem, mas não são dispositivos de armazenamento por si mesmos.

- `/mnt` costuma ser usado por administradores ou usuários para montagens temporárias e manuais.
- `/media` é usado por muitas distribuições para mídias removíveis, como pendrives e cartões de memória.

A forma como dispositivos removíveis são montados pode variar entre distribuições e ambientes gráficos.


## 4. Consultar dispositivos e montagens

Para listar dispositivos de armazenamento, partições e pontos de montagem, use:

```bash
lsblk
```

Para visualizar os sistemas de arquivos e seus identificadores:

```bash
lsblk -f
```

Para ver os sistemas de arquivos atualmente montados:

```bash
findmnt
```

Esses comandos são úteis para consultar informações. Os nomes dos dispositivos, como `/dev/sda1` ou `/dev/nvme0n1p1`, variam entre computadores e podem mudar conforme o hardware ou a configuração.

Não presuma que um dispositivo tenha sempre o mesmo nome. Confirme as informações antes de executar qualquer operação que altere uma partição.


## 5. Montar e desmontar um sistema de arquivos

O comando `mount` conecta um sistema de arquivos a um ponto de montagem. Um exemplo genérico é:

```bash
sudo mount DISPOSITIVO PONTO_DE_MONTAGEM
```

Por exemplo, `DISPOSITIVO` poderia ser uma partição identificada pelo sistema, e `PONTO_DE_MONTAGEM` um diretório existente.

A sintaxe é apresentada aqui para explicar o conceito. Não substitua os valores por dispositivos reais sem antes identificar corretamente a partição e entender o efeito da operação.

Para desconectar um sistema de arquivos, usa-se `umount`:

```bash
sudo umount PONTO_DE_MONTAGEM
```

Antes de desmontar um dispositivo removível, feche os arquivos e programas que estejam usando-o e aguarde a conclusão de cópias ou gravações. Vale usar o comando `sync` para sincronizar todas as alterações feitas antes de desmontar o dispositivo.

Se o sistema informar que o dispositivo está ocupado, algum processo pode ainda estar usando arquivos ou diretórios dentro da montagem. Não force a remoção sem compreender o que está mantendo o dispositivo em uso.


## 6. O arquivo `/etc/fstab`

O arquivo `/etc/fstab` contém informações sobre sistemas de arquivos que o sistema pode montar automaticamente ou reconhecer durante a inicialização.

Cada linha descreve informações como:

- o dispositivo ou identificador do sistema de arquivos;
- o ponto de montagem;
- o tipo de sistema de arquivos;
- opções de montagem;
- informações relacionadas à verificação e à ordem de montagem.

Uma entrada incorreta pode causar falhas ou atrasos durante a inicialização. Por isso, não edite `/etc/fstab` sem entender a configuração e ter uma forma de recuperar o sistema.

Em vez de usar nomes de dispositivos que podem variar, configurações frequentemente identificam sistemas de arquivos por UUID. O comando abaixo pode ajudar a consultar esses identificadores:

```bash
lsblk -f
```

A edição prática de `/etc/fstab` deve ser feita em um ambiente de laboratório, com cópia de segurança e instruções específicas para a distribuição usada.

## 7. O que é uma máquina virtual?

Uma **máquina virtual** (VM) é um computador simulado por software. Ela executa um sistema operacional guest dentro de um sistema operacional host.

- **Hospedeiro (host):** o sistema operacional instalado diretamente no computador físico.
- **Convidado (guest):** o sistema operacional que roda dentro da máquina virtual.

Por exemplo, uma pessoa pode usar Linux como sistema convidado dentro de uma VM executada em um computador com Windows como sistema hospedeiro.

Um **hipervisor** é o software que cria e gerencia máquinas virtuais. Exemplos incluem VirtualBox, VMware, Hyper-V e QEMU/KVM. A disponibilidade e o funcionamento dessas ferramentas dependem do sistema operacional e do hardware.

## 8. Vantagens e limites das máquinas virtuais

Uma máquina virtual é útil para:

- estudar Linux sem substituir o sistema principal;
- testar configurações e programas em um ambiente separado;
- experimentar sem particionar o disco físico;
- criar snapshots para retornar a um estado anterior;
- executar mais de um sistema operacional ao mesmo tempo.

Uma VM também tem limites:

- usa parte da memória, do processador e do armazenamento do computador hospedeiro;
- pode ter desempenho inferior ao de um sistema instalado diretamente no hardware;
- o suporte a certos dispositivos, como placas de vídeo ou periféricos específicos, pode ser limitado;
- snapshots ajudam a recuperar o estado da VM, mas não substituem cópias de segurança dos arquivos importantes.

Para tarefas introdutórias, uma VM costuma ser uma opção mais segura do que modificar partições do computador principal.

## 9. O que é dual boot?

**Dual boot** é uma configuração em que dois sistemas operacionais estão instalados no mesmo computador e o usuário escolhe qual iniciar quando liga a máquina.

Por exemplo, Windows e Linux podem estar instalados no mesmo computador. Normalmente, cada sistema ocupa uma ou mais partições, e um carregador de inicialização apresenta as opções disponíveis.

No dual boot, os dois sistemas podem estar instalados no mesmo computador, mas normalmente apenas um deles está em execução por vez. Para usar os dois simultaneamente, é necessário iniciar um deles como sistema hospedeiro e executar o outro em uma máquina virtual.

## 10. Vantagens, limites e riscos do dual boot

O dual boot pode ser útil quando você precisa de acesso direto ao hardware ou quer usar cada sistema com desempenho próximo ao nativo.

No entanto, configurar dual boot envolve riscos e exige mais cuidado:

- alterações nas partições podem causar perda de dados;
- um erro durante a instalação pode sobrescrever o sistema ou os arquivos existentes;
- atualizações ou alterações no carregador de inicialização podem afetar as opções de boot;
- recursos como inicialização rápida do Windows podem interferir no acesso compartilhado a partições;
- o espaço de armazenamento precisa ser planejado para ambos os sistemas.

Antes de modificar partições, faça backup dos arquivos importantes e confirme que você tem um meio de recuperação. Se estiver aprendendo, prefira começar com uma máquina virtual.

> **Atenção:** não execute comandos de particionamento, formatação ou instalação em um disco real sem instruções específicas, backup verificado e certeza sobre o dispositivo selecionado.

## 11. Comparação entre VM e dual boot

| Aspecto | Máquina virtual | Dual boot |
| --- | --- | --- |
| Sistemas em execução | Podem ser usados simultaneamente: host e guest | Normalmente um sistema por vez |
| Alterações no disco físico | Em geral, não exige particionar o disco para instalar o guest | Geralmente exige planejar ou alterar partições |
| Desempenho | Compartilha recursos com o host e pode ter mais limitações | Geralmente oferece acesso mais direto ao hardware |
| Segurança para experimentos | Facilita testar em um ambiente separado | Um erro pode afetar partições e sistemas instalados |
| Uso indicado | Estudos, testes e laboratórios | Uso nativo quando há necessidade de desempenho ou acesso direto |


