
## 1. Montagem de sistemas de arquivos e particionamento

Um disco é um dispositivo físico de armazenamento. Ele pode ser dividido em **partições**, que são regiões lógicas independentes do dispositivo. Uma partição pode conter um sistema de arquivos, como ext4, Btrfs, XFS ou FAT32.

A tabela de partições descreve como o disco está dividido. Esquemas comuns incluem GPT e MBR. A escolha e a configuração dependem do hardware, do firmware e do sistema operacional.

> Particionar, formatar e montar são operações diferentes. Particionar divide o disco; formatar cria um sistema de arquivos e pode apagar dados; montar conecta um sistema de arquivos existente à hierarquia de diretórios.

### Montar um sistema de arquivos

O Linux apresenta os arquivos em uma única hierarquia que começa em `/`. Para acessar os arquivos de uma partição, seu sistema de arquivos é normalmente montado em um diretório chamado **ponto de montagem**.

Por exemplo, se uma partição for montada em `/mnt/dados`, seus arquivos serão acessíveis por esse caminho. `/mnt` e `/media` são diretórios frequentemente usados como pontos de montagem, mas não são dispositivos de armazenamento.

Para consultar dispositivos e sistemas de arquivos:

```bash
lsblk -f
```

Para consultar montagens ativas:

```bash
findmnt
```

O comando `mount` pode conectar um sistema de arquivos a um ponto de montagem. A forma geral é:

```bash
sudo mount DISPOSITIVO PONTO_DE_MONTAGEM
```

Os nomes de dispositivos variam entre computadores. Não substitua `DISPOSITIVO` por um nome escolhido ao acaso: primeiro identifique a partição corretamente e confirme que você entende a operação. Não execute comandos de montagem ou formatação em discos reais sem orientação adequada e backup dos dados importantes.

Para desmontar:

```bash
sudo umount PONTO_DE_MONTAGEM
```

Antes de desmontar, feche programas que estejam usando o dispositivo e confirme que gravações foram concluídas. Se o sistema disser que o dispositivo está ocupado, algum processo ainda pode estar usando arquivos dentro dele.

### Montagem automática e `/etc/fstab`

`/etc/fstab` é um arquivo de configuração que descreve sistemas de arquivos que podem ser montados automaticamente ou reconhecidos durante a inicialização.

Cada entrada pode especificar:

- o dispositivo ou identificador do sistema de arquivos;
- o ponto de montagem;
- o tipo de sistema de arquivos;
- as opções de montagem;
- campos relacionados à verificação e à ordem de montagem.

Uma entrada incorreta pode causar falhas ou atrasos durante a inicialização. Por isso, não altere `/etc/fstab` sem entender a configuração atual e ter uma forma de recuperação.

Para identificar sistemas de arquivos e consultar seus UUIDs:

```bash
lsblk -f
```

UUIDs costumam ser usados em configurações porque identificam sistemas de arquivos sem depender diretamente da ordem em que os dispositivos aparecem. O conteúdo do arquivo e as opções apropriadas variam conforme o sistema.

### Particionamento: conceitos e riscos

Particionar pode ser necessário ao instalar sistemas operacionais, separar dados ou configurar volumes. A operação exige identificar corretamente o disco e planejar o espaço necessário.

Os nomes dos dispositivos podem ser diferentes, por exemplo:

```text
/dev/sda
/dev/sda1
/dev/nvme0n1
/dev/nvme0n1p1
```

A nomenclatura depende do tipo de dispositivo e da configuração. Nunca presuma que um disco terá sempre o mesmo nome nem execute comandos de particionamento ou formatação sem confirmar o alvo.

Antes de modificar partições:

- faça backup dos dados importantes;
- confira o modelo, o tamanho e as partições do dispositivo;
- entenda se a operação preserva ou apaga os dados;
- prefira praticar em uma máquina virtual ou imagem de disco de laboratório.

## 2. Executáveis, bibliotecas e configuração

### Programas e executáveis

Um **programa** é um conjunto de instruções e dados que realiza uma tarefa. Um executável pode ser um binário compilado, um script interpretado ou outro formato reconhecido pelo sistema.

Um **processo** é uma instância de um programa em execução. O arquivo executável fica armazenado; o processo usa memória e recursos do sistema enquanto está ativo.

Para obter uma indicação do tipo de arquivo:

```bash
file /bin/ls
```

A saída depende da distribuição e da arquitetura. Em sistemas Linux, muitos executáveis compilados usam o formato ELF (*Executable and Linkable Format*).

O kernel não executa qualquer arquivo apenas porque ele existe. É necessário que o formato seja reconhecido, que o arquivo tenha permissões apropriadas e que suas dependências estejam disponíveis.

### Bibliotecas

Uma **biblioteca** reúne código que pode ser reutilizado por diferentes programas. Isso evita que cada programa precise carregar uma cópia própria de todas as funcionalidades comuns.

Bibliotecas podem ser:

- **Estáticas**: seu código é incorporado ao executável durante a ligação (*linking*).
- **Compartilhadas**: ficam em arquivos separados e podem ser carregadas por vários programas em tempo de execução.

Em muitos sistemas Linux, bibliotecas compartilhadas têm nomes terminados em `.so`, como `libc.so.6`. O nome e a versão usados dependem da distribuição e da arquitetura.

### Ligação e dependências

Durante a compilação, o linker combina o código do programa com as bibliotecas necessárias. Em programas que usam bibliotecas compartilhadas, parte dessa resolução acontece quando o programa é iniciado.

Se uma biblioteca necessária estiver ausente ou não for compatível, o programa pode falhar ao iniciar. A mensagem de erro pode mencionar uma biblioteca ou símbolo não encontrado.

Para consultar informações sobre um executável ELF, `readelf` pode exibir detalhes sem executar o programa:

```bash
readelf -h /bin/ls
```

Em programas confiáveis, `ldd` pode mostrar dependências compartilhadas:

```bash
ldd /bin/ls
```

Não use `ldd` indiscriminadamente em executáveis de origem desconhecida. Em certas situações, a análise pode envolver a execução de código. Para arquivos não confiáveis, prefira ferramentas de inspeção estática apropriadas, como `readelf`, e não execute o programa.

### Configuração de programas

Programas podem obter configurações de diferentes fontes, como:

- argumentos informados na linha de comando;
- variáveis de ambiente;
- arquivos de configuração;
- valores padrão incorporados ao programa;
- serviços do sistema.

Arquivos de configuração de todo o sistema costumam ficar em `/etc`. Configurações específicas do usuário podem ficar dentro de seu diretório pessoal, frequentemente em arquivos ou diretórios cujo nome começa com ponto.

Um programa pode usar mais de uma dessas fontes. A ordem de precedência depende do programa. Consulte a documentação específica antes de alterar configurações.

### Programas, bibliotecas e gerenciadores de pacotes

Em uma distribuição Linux, um pacote normalmente instala arquivos em locais definidos pela política da distribuição, como executáveis, bibliotecas, páginas de manual e arquivos de configuração.

O gerenciador de pacotes mantém registros dos arquivos instalados e acompanha dependências. Isso facilita atualizar ou remover programas sem procurar e apagar arquivos manualmente.

Evite remover manualmente bibliotecas ou arquivos instalados pelo gerenciador de pacotes. Outros programas podem depender deles. Prefira usar o gerenciador apropriado à distribuição.

### Diagnóstico inicial de executáveis

Quando um programa não inicia, verifique:

1. O arquivo existe e o caminho está correto?
2. O usuário tem permissão para executá-lo?
3. O formato e a arquitetura são compatíveis?
4. As bibliotecas necessárias estão instaladas?
5. O arquivo de configuração contém opções válidas?
6. A mensagem de erro aponta para uma dependência ou recurso ausente?

Comandos como `file`, `readelf` e as ferramentas de diagnóstico da distribuição podem ajudar a investigar sem alterar o sistema.