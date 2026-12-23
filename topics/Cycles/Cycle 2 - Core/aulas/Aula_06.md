
## 1. Software, dependências e pacotes

### Programa, pacote e gerenciador de pacotes

Um **programa** é o software que realiza uma tarefa. Um **pacote** é uma unidade preparada para distribuição e instalação, com arquivos e metadados necessários para que o gerenciador de pacotes administre aquele software.

Um pacote pode conter:

- executáveis;
- bibliotecas;
- arquivos de configuração;
- documentação;
- metadados, como nome, versão e dependências;
- scripts executados durante etapas de instalação ou remoção.

Nem todo pacote contém todos esses elementos. O formato e as regras dependem da distribuição.

O **gerenciador de pacotes** instala, atualiza e remove pacotes, acompanha quais arquivos pertencem a cada pacote e ajuda a resolver dependências. Repositórios são fontes de pacotes mantidas pela distribuição ou por outros fornecedores.

### Dependências

Um programa pode depender de bibliotecas ou de outros programas para funcionar. Essas necessidades são chamadas de **dependências**.

Por exemplo, um programa compilado pode depender de uma biblioteca compartilhada. O gerenciador de pacotes normalmente identifica e instala as dependências disponíveis nos repositórios. Se uma dependência estiver ausente ou for incompatível, o programa pode falhar ao iniciar.

Instalar bibliotecas manualmente em locais do sistema pode criar conflitos com os pacotes administrados pela distribuição. Prefira usar o gerenciador de pacotes e os repositórios apropriados.

### Formatos de pacotes

| Formato | Distribuições que o utilizam | Extensão comum |
| --- | --- | --- |
| DEB | Debian, Ubuntu e derivadas | `.deb` |
| RPM | Fedora, RHEL e derivadas | `.rpm` |
| Pacote do Arch | Arch Linux | `.pkg.tar.zst` |
| APK | Alpine Linux | `.apk` |

O formato do pacote não é, por si só, o gerenciador de pacotes. Por exemplo, APT instala pacotes DEB em sistemas Debian e Ubuntu, enquanto `dnf` trabalha com RPM no Fedora.

Não se deve instalar diretamente um pacote apenas porque sua extensão é conhecida. Pacotes podem depender de versões específicas, convenções e configurações da distribuição.

### Repositórios e atualizações

Um repositório é uma fonte de pacotes que o gerenciador consulta. Repositórios oficiais são mantidos pela distribuição e integrados aos seus processos de atualização.

Ao instalar software, o gerenciador pode:

1. localizar o pacote nos repositórios configurados;
2. verificar sua versão e metadados;
3. identificar dependências;
4. apresentar uma lista do que será instalado, atualizado ou removido;
5. baixar e instalar os arquivos;
6. registrar o resultado no banco de dados local de pacotes.

Leia o resumo apresentado antes de confirmar uma operação administrativa. Repositórios de terceiros podem fornecer versões diferentes e precisam ser avaliados quanto à confiança e compatibilidade.

### Exemplos de gerenciadores

Em Debian e Ubuntu, APT é usado para administrar pacotes:

```bash
sudo apt update
sudo apt install nome-do-pacote
```

Em Fedora, é comum usar DNF:

```bash
sudo dnf install nome-do-pacote
```

No Arch Linux, é comum usar pacman:

```bash
sudo pacman -S nome-do-pacote
```

Esses comandos pertencem a famílias diferentes de distribuições. Use os comandos correspondentes ao seu sistema e consulte a documentação oficial.

## Inspecionando um pacote DEB

Um arquivo `.deb` é um pacote Debian. Ele é baseado no formato `ar` e contém arquivos de controle e os arquivos que serão instalados. A estrutura interna exata pode variar.

Para listar o conteúdo sem instalar o pacote:

```bash
dpkg-deb --contents pacote.deb
```

Para consultar informações e dependências declaradas:

```bash
dpkg-deb --info pacote.deb
```

Para extrair os arquivos para um diretório de laboratório sem instalá-los no sistema:

```bash
mkdir -p extraido
dpkg-deb --extract pacote.deb extraido
```

A extração não registra o pacote no gerenciador de pacotes nem resolve suas dependências. Não execute os arquivos extraídos sem verificar sua origem e entender o que fazem.

Ferramentas de baixo nível, como `ar` e `tar`, também podem ser usadas para estudar a estrutura de alguns pacotes, mas os nomes e formatos dos arquivos internos dependem da versão do formato. Para inspeção comum, prefira as ferramentas próprias da distribuição.

### Instalar, extrair e compilar não são a mesma coisa

- **Instalar um pacote** registra seus arquivos no gerenciador de pacotes e pode executar etapas de configuração.
- **Extrair um pacote** apenas copia seu conteúdo para um diretório; não configura o sistema nem registra a instalação.
- **Compilar a partir do código-fonte** transforma código-fonte em executáveis ou bibliotecas usando ferramentas de build. O processo pode exigir dependências, configuração e instalação manual.

Compilar um programa não significa que ele será automaticamente integrado ao gerenciador de pacotes. Por isso, quando disponível, o pacote da distribuição costuma ser mais simples de manter e atualizar.

### Remover e consultar pacotes

O gerenciador de pacotes mantém informações sobre os softwares instalados. Use-o para instalar, atualizar ou remover pacotes, em vez de apagar manualmente arquivos espalhados pelo sistema.

A forma de consultar, atualizar e remover pacotes varia entre distribuições. Antes de confirmar uma remoção, leia a lista de pacotes que também serão removidos: outros programas podem depender deles.

## Máquina virtual como laboratório

Uma máquina virtual permite experimentar um sistema operacional convidado dentro do sistema principal, chamado hospedeiro. Ela é útil para aprender instalação de pacotes, configuração de serviços e administração sem modificar diretamente o sistema instalado no computador físico.

A VM também tem limites:

- utiliza memória, processador e armazenamento do host;
- pode ter desempenho ou acesso a dispositivos diferente do sistema nativo;
- erros ainda podem apagar dados dentro do disco virtual;
- snapshots não substituem backups dos arquivos importantes.

### Boas práticas para o laboratório

- Use uma VM dedicada às atividades de estudo.
- Faça snapshots antes de mudanças importantes, quando o hipervisor oferecer esse recurso.
- Não compartilhe pastas do host sem necessidade.
- Evite copiar comandos destrutivos para o terminal sem compreender cada opção.
- Mantenha uma cópia dos arquivos importantes fora do disco virtual.
- Consulte o sistema operacional convidado antes de usar comandos específicos de uma distribuição.

Snapshots ajudam a retornar o estado da VM a um ponto anterior, mas não são equivalentes a backups independentes. Se o disco virtual for danificado ou apagado, os snapshots armazenados junto dele também podem ser perdidos.