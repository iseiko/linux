# 1 — Otimização, segurança e finalização

Antes de distribuir uma versão, é necessário verificar se ela inicializa, se os componentes funcionam juntos e se os riscos conhecidos foram tratados. Otimização e hardening devem ser feitos com medições e testes, sem remover funcionalidades essenciais por suposição.

## Testes da distribuição

Os testes devem cobrir o fluxo completo, não apenas a compilação individual de cada programa:

- a imagem inicia no ambiente alvo;
- o kernel encontra e monta o sistema de arquivos raiz;
- o processo PID 1 inicia corretamente;
- os usuários e permissões esperados estão configurados;
- os serviços iniciam e falham de forma observável;
- a rede funciona conforme o objetivo da imagem;
- instalação, atualização e remoção de pacotes produzem o resultado esperado;
- falhas previsíveis geram mensagens úteis.

Execute testes em máquinas virtuais ou hardware de laboratório. Use mais de uma configuração quando a distribuição pretender suportar diferentes dispositivos.

## Auditoria de segurança

Uma auditoria inicial pode verificar:

- quais serviços estão ativos e por que são necessários;
- quais portas estão abertas;
- permissões de arquivos e diretórios;
- contas, grupos e privilégios administrativos;
- origem e versão dos pacotes;
- chaves, senhas ou tokens que não devem estar na imagem;
- mecanismos de atualização e verificação de integridade;
- dependências conhecidas por apresentar falhas.

A auditoria deve considerar o objetivo e o modelo de ameaça da distribuição. Um sistema de laboratório, uma imagem embarcada e um servidor público têm necessidades diferentes.

Não inclua credenciais pessoais ou segredos na imagem, no repositório ou em scripts. Verifique artefatos gerados, arquivos de configuração e histórico do controle de versão.

## Hardening

**Hardening** é a redução de riscos por meio de configurações e escolhas de software. Algumas medidas comuns são:

- incluir apenas serviços e programas necessários;
- executar serviços com privilégios mínimos;
- limitar o acesso remoto;
- usar permissões adequadas;
- manter componentes atualizados;
- remover ferramentas de desenvolvimento que não são necessárias na imagem final;
- habilitar mecanismos de segurança compatíveis com o propósito do sistema;
- registrar eventos relevantes sem expor dados sensíveis.

Desabilitar componentes sem compreender suas funções pode comprometer o boot, atualizações ou recuperação. Registre cada mudança e valide o funcionamento depois dela.

## Otimização e tamanho da imagem

Otimização deve partir de um objetivo mensurável, como tempo de boot, consumo de memória ou tamanho da imagem. Compare resultados antes e depois da mudança, sob condições semelhantes.

O tamanho pode ser reduzido por meio de:

- remoção de pacotes realmente desnecessários;
- escolha de componentes adequados ao perfil da imagem;
- compressão apropriada;
- eliminação de arquivos temporários e artefatos de build;
- revisão de bibliotecas e recursos incluídos.

Uma imagem menor não é necessariamente mais rápida nem mais segura. Remover símbolos de depuração pode reduzir o tamanho, mas tornar o diagnóstico de falhas mais difícil. Mantenha artefatos de depuração separados quando forem importantes.

## Documentação e instalador

A documentação da versão deve informar:

- objetivo e público da distribuição;
- arquiteturas e requisitos suportados;
- como obter e verificar a imagem;
- como inicializar ou instalar;
- limitações conhecidas;
- como atualizar e recuperar o sistema;
- como relatar problemas.

Um instalador deve identificar claramente o disco ou destino selecionado, explicar operações destrutivas e pedir confirmação antes de apagar ou sobrescrever dados. Erros precisam ser apresentados de forma explícita, sem declarar sucesso quando a instalação falhou.

## Versionamento e critérios de release

Use uma convenção de versões documentada e mantenha um changelog com mudanças relevantes. Identifique cada build de forma reproduzível, incluindo versões do kernel, pacotes e ferramentas.

Antes de publicar uma versão:

1. execute os testes definidos;
2. valide os artefatos e metadados;
3. confirme que a documentação corresponde à versão;
4. produza checksums;
5. revise os arquivos para excluir segredos e dados pessoais;
6. registre problemas conhecidos e mudanças.

A finalização é um processo verificável, não apenas a geração de uma imagem que inicia uma vez.


# 2 — Distribuição e deployment

Publicar uma distribuição envolve mais do que hospedar um arquivo ISO. É preciso oferecer artefatos verificáveis, instruções claras, suporte para usuários, um processo de atualização e informações sobre como o projeto será mantido.

## Artefatos de lançamento

Um lançamento pode incluir:

- imagem de instalação ou de live system;
- arquivos de checksum;
- assinaturas digitais, quando disponíveis;
- notas da versão;
- documentação de instalação e recuperação;
- código-fonte e informações sobre as licenças;
- lista de limitações conhecidas.

Mantenha os nomes dos arquivos e a versão consistentes entre a imagem, as notas e os metadados do repositório.

## Checksums e assinaturas

Um checksum permite detectar se um arquivo recebido corresponde a um valor publicado. Por exemplo, `sha256sum` pode calcular SHA-256:

```bash
sha256sum arquivo.iso
```

O usuário pode calcular o checksum do arquivo baixado e compará-lo ao valor publicado pelo projeto. Essa verificação só é útil se o valor esperado vier de uma fonte confiável.

Uma assinatura digital permite verificar a autenticidade do arquivo ou dos metadados usando uma chave pública confiável. Documente como obter e verificar essa chave. Não publique a chave privada usada para assinar os lançamentos.

Checksum e assinatura cumprem funções diferentes: checksum detecta diferenças em relação a um valor conhecido; assinatura também pode estabelecer que o valor foi publicado por quem controla a chave correspondente.

## Hospedagem e deployment

Escolha um local de hospedagem que permita disponibilizar arquivos e metadados de maneira confiável. Para cada versão, mantenha uma estrutura previsível e evite substituir silenciosamente um arquivo já publicado por outro com o mesmo nome.

Se o projeto oferecer atualizações, defina:

- como os clientes encontram versões novas;
- como verificam autenticidade e integridade;
- quais versões recebem atualizações;
- como uma atualização interrompida será recuperada;
- como mudanças incompatíveis serão comunicadas.

Deployment também inclui como a distribuição é instalada ou inicializada no ambiente pretendido. Instruções para máquina virtual, hardware físico e sistemas embarcados podem ser diferentes e devem ser identificadas claramente.

## Documentação e comunidade

A documentação deve acompanhar a versão publicada e incluir instruções que tenham sido testadas. Explique pré-requisitos, limitações, processo de instalação, configuração inicial e formas de recuperar o sistema.

Uma comunidade saudável precisa de canais claros para:

- relatar bugs;
- fazer perguntas;
- propor mudanças;
- consultar decisões e status do projeto;
- encontrar o código de conduta, quando aplicável.

Peça que relatórios de problemas incluam informações úteis, como versão, arquitetura, passos para reproduzir e logs relevantes. Oriente as pessoas a remover dados sensíveis dos logs antes de compartilhá-los.

## Contribuições e licença

Antes de aceitar ou distribuir contribuições, defina como elas serão propostas, revisadas e testadas. Documente padrões de código, processo de revisão e requisitos de testes.

A distribuição inclui componentes de diferentes projetos. Cada componente pode ter sua própria licença e obrigações, como preservar avisos de copyright, fornecer textos de licença ou disponibilizar código-fonte correspondente. Mantenha um inventário de componentes e consulte as licenças originais; não presuma que todo software livre tenha as mesmas condições.

## Sustentabilidade e planejamento

Um projeto sustentável precisa definir quem mantém os builds, revisa problemas, publica atualizações e acompanha falhas de segurança. Se o projeto não puder manter uma versão, essa situação deve ser comunicada claramente.

Defina também:

- política de suporte e fim de vida;
- responsáveis por publicar lançamentos;
- critérios para aceitar mudanças;
- frequência ou condições de atualização;
- processo para retirar uma versão problemática;
- forma de preservar código e documentação.

Marketing e divulgação devem descrever com precisão o que a distribuição suporta. Evite prometer compatibilidade, segurança ou desempenho que não tenham sido testados.

Um lançamento confiável é resultado de builds reproduzíveis, testes, documentação, verificações de integridade e um plano de manutenção após a publicação.