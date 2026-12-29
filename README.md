# Olá, sou Kleiber Ferreira

Este é meu portfólio de aplicações. Aqui compartilho os projetos que desenvolvo para resolver problemas do dia a dia.

## Projetos

[Sistema de Ponto](#sistema-de-ponto) · [Sistema de Estoque](#sistema-de-estoque) · [Gerenciador de Discos](#gerenciador-de-discos)

### Sistema de Ponto

Desenvolvi uma aplicação web para registrar jornadas de trabalho e ajudar o RH a acompanhar a frequência e fechar as folhas de ponto.

- **Registro de jornada** — marcação de entradas e saídas e consulta ao histórico.
- **Rotina do RH** — gestão de funcionários, análise de justificativas e acompanhamento do banco de horas.
- **Fechamento de períodos** — conferência das marcações e geração de folhas de ponto em PDF.

Atuei na arquitetura e no desenvolvimento da aplicação, da interface à persistência dos registros e à geração dos relatórios.

**Tecnologias** — Python, SQLite, JavaScript, HTML e CSS.

#### Demonstração com dados fictícios

Cada recorte destaca os campos principais para leitura no celular. Toque no recorte ou em **Abrir imagem em tamanho original** para ver a tela completa.

**Menu recolhível** — O botão antes do título da página recolhe e expande o menu. O cabeçalho fica compacto e visível durante a rolagem. No computador, os ícones continuam disponíveis. O navegador guarda a preferência.

[![Menu lateral recolhido no cadastro de funcionários fictícios](imagens/sistema-de-ponto/menu-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/menu.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/menu.png)

**Jornadas por vigência** — O RH define quando cada jornada começa. O exemplo mostra uma escala 5×2 com duas faixas de horário. O cálculo preserva as batidas e as jornadas anteriores.

[![Configuração de carga semanal com data de vigência e motivo](imagens/sistema-de-ponto/escala-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/escala.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/escala.png)

**Feriados por unidade** — Na versão 1.9.0, o RH pode cadastrar ou transferir um feriado em várias unidades de uma vez. A mudança remove a data anterior somente nas unidades selecionadas. Se a nova data já estiver ocupada, o sistema preserva os registros e avisa o RH.

[![Edição de feriado em duas unidades fictícias pelo celular](imagens/sistema-de-ponto/feriados-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/feriados.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/feriados.png)

**Exclusão de feriados** — O RH seleciona uma ou mais unidades e confere a data antes de excluir. As folhas já fechadas preservam o calendário do fechamento.

[![Exclusão de um feriado em duas unidades fictícias](imagens/sistema-de-ponto/delete-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/delete.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/delete.png)

**Meu ponto** — Em feriados sem expediente na unidade, os botões de registro ficam desabilitados. O histórico continua disponível.

[![Registro desabilitado no feriado municipal e histórico fictício](imagens/sistema-de-ponto/meu-ponto-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/meu-ponto.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/meu-ponto.png)

**Jornada sem intervalo** — O RH confirma a entrada e o fim do expediente, informa o abono autorizado e registra o motivo. Ao voltar do histórico, a folha mantém a linha consultada.

[![Exemplo de jornada sem intervalo com abono zero](imagens/sistema-de-ponto/jornada-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/jornada.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/jornada.png)

**Validação de justificativas** — O RH analisa solicitações de atraso ou marcação faltante e decide se deve validar, devolver ou recusar.

[![Três justificativas prontas para análise, com as ações Validar, Devolver e Recusar](imagens/sistema-de-ponto/validacao-de-justificativas-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/validacao-de-justificativas.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/validacao-de-justificativas.png)

**Correção de abonos** — Na versão 1.10.0, o RH pode corrigir a duração de um atraso já abonado em uma folha aberta. O histórico registra os valores anterior e novo e o motivo da correção. As batidas e os anexos ficam preservados.

[![Correção fictícia de um abono de 90 para 45 minutos](imagens/sistema-de-ponto/abono-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/abono.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/abono.png)

**Encerrar sem alteração** — Na versão 1.8.0, o RH pode dispensar a resposta a um pedido de marcação ainda pendente. O histórico registra o motivo e o responsável. As batidas originais ficam preservadas.

[![Encerramento de uma solicitação fictícia sem alterar a entrada](imagens/sistema-de-ponto/encerrar-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/encerrar.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/encerrar.png)

**Fechamento do período** — O RH confere as 42 horas previstas na semana de exemplo, as horas trabalhadas e os saldos antes de finalizar as folhas e exportá-las em PDF.

[![Duas folhas finalizadas, uma pendência e as opções de exportação em PDF](imagens/sistema-de-ponto/fechamento-do-periodo-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/fechamento-do-periodo.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/fechamento-do-periodo.png)

**Banco de horas** — A consulta abre com funcionários ativos. O RH pode escolher inativos ou todos para conferir saldos, créditos e débitos. Em telas menores, os valores ficam agrupados por funcionário para facilitar a leitura sem rolagem horizontal.

[![Saldos fictícios do período, valores a pagar, débito e lançamento de crédito](imagens/sistema-de-ponto/banco-de-horas-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/banco-de-horas.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/banco-de-horas.png)

**Folha finalizada** — A folha individual reúne as marcações diárias, as horas previstas e trabalhadas e o saldo do período após o fechamento.

[![Folha fictícia finalizada com cinco dias de marcações e saldo positivo de uma hora](imagens/sistema-de-ponto/folha-finalizada-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/folha-finalizada.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/folha-finalizada.png)

**Relatório gerado em PDF** — Na versão 1.10.1, a coluna de ocorrências distingue a jornada sem abono do atraso justificado com horas abonadas. Quando os detalhes ultrapassam a página, o PDF inclui um anexo.

[![Recorte da folha exportada em PDF com as marcações fictícias e o resumo de horas](imagens/sistema-de-ponto/relatorio-gerado-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/relatorio-gerado.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-ponto/relatorio-gerado.png)

### Sistema de Estoque

Desenvolvi uma central web para organizar o estoque por unidade, da identificação dos itens à conferência dos saldos e ao registro de entregas.

- **Contagem Diária** — importação de listas em CSV, contagem cega com leitura de QR e aprovação, com recontagem dos itens divergentes.
- **Balanço de Estoque** — contagem por rua e prateleira, consolidação de rodadas, filtros de acompanhamento e exportação em CSV para o ERP Solution.
- **Etiquetas QR** — geração a partir de CSV, com modelo A4 e layouts personalizáveis. A prévia mostra as medidas da página e das etiquetas e oferece uma folha para teste de alinhamento.
- **Entregas** — registro de retiradas e entregas a partir de requisições e DANFEs em PDF, com assinatura, impressão em lote e histórico de notas excluídas. A consulta do PDF original e a impressão da via assinada têm permissões próprias. Quando a leitura do vendedor falha, a importação aceita o código manual e consulta o histórico.
- **Pré-Entrega e Entrega Técnica** — checklists de equipamentos com grupos, fotos, assinaturas, aprovação e PDFs. Novos itens podem ser cadastrados de uma só vez em várias unidades, preservando as verificações específicas de cada uma.
- **Central de Usuários** — atribui um perfil por módulo e define as unidades autorizadas. O Administrador tem acesso total. A exclusão de DANFEs e a consulta ao histórico são permissões do perfil de Entregas.
- **Minha conta** — alteração de nome, senha e aparência. O modo escuro tem prévia imediata e a preferência salva acompanha a conta nas telas do sistema.

Atuei na arquitetura e no desenvolvimento da interface, dos fluxos de estoque, dos controles de acesso e do processamento dos documentos.

**Versão** — 1.9.7

**Tecnologias** — Node.js, SQLite, JavaScript, HTML, CSS e Python para processamento de PDFs.

#### Demonstração do estoque com dados fictícios

Cada recorte destaca os campos principais para leitura no celular. Toque no recorte ou em **Abrir imagem em tamanho original** para ver a tela completa.

**Central de operações** — apresenta os módulos disponíveis para a conta autenticada.

[![Cinco atalhos da central de operações na conta de demonstração](imagens/sistema-de-estoque/central-de-operacoes-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/central-de-operacoes.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/central-de-operacoes.png)

**Contagem Diária** — o estoquista registra as quantidades após identificar os produtos pelo QR. O saldo de referência fica oculto durante a coleta.

[![Progresso da contagem cega com quatro produtos contados, dois pendentes e a ação de ler QR](imagens/sistema-de-estoque/contagem-diaria-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/contagem-diaria.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/contagem-diaria.png)

**Balanço de Estoque** — o painel mostra a proporção de itens conformes e divergentes, com filtros por balanço, linha de produto, funcionário, rua e alocação.

[![Gráfico do balanço fictício com seis itens conformes, dois divergentes e assertividade de 75%](imagens/sistema-de-estoque/dashboard-do-balanco-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/dashboard-do-balanco.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/dashboard-do-balanco.png)

**Etiquetas QR com régua** — a prévia mostra as dimensões da página e de cada etiqueta junto à folha.

[![Régua da folha A4 com as dimensões da página e das etiquetas QR, seguida de exemplos de etiquetas](imagens/sistema-de-estoque/etiquetas-qr-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/etiquetas-qr.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/etiquetas-qr.png)

**Entregas** — o painel filtra requisições e notas fiscais, exibe o progresso de entrega e reúne a importação de PDFs e a impressão em lote.

[![Três requisições fictícias com quantidades entregues e situação de cada entrega](imagens/sistema-de-estoque/entregas-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/entregas.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/entregas.png)

**Código do vendedor na importação da DANFE** — quando o PDF não informa um código que o sistema consiga ler, o campo aparece no arquivo pendente. O código digitado é consultado na Central de Usuários e, se necessário, no histórico das unidades autorizadas.

[![Campo para informar o código do vendedor em uma DANFE fictícia](imagens/sistema-de-estoque/codigo-vendedor-danfe-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/codigo-vendedor-danfe.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/codigo-vendedor-danfe.png)

**Exclusão de DANFEs na lista** — em Entrega de Mercadoria, quem tem permissão na unidade pode excluir uma nota ao lado de **Abrir NF** ou selecionar várias na coluna **Excluir**. A confirmação mostra as notas do lote. Notas com entrega registrada ficam protegidas.

[![Confirmação para excluir duas DANFEs fictícias de unidades diferentes](imagens/sistema-de-estoque/danfe-exclusao-lote-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/danfe-exclusao-lote.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/danfe-exclusao-lote.png)

**Matrícula do funcionário** — na Central de Usuários, a matrícula associa o código do vendedor ao nome completo da conta. O filtro de Entregas aceita código ou nome, lista os funcionários ativos primeiro e inclui os inativos com notas no histórico visível.

[![Campo Matrícula em uma conta fictícia da Central de Usuários](imagens/sistema-de-estoque/matricula-do-funcionario-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/matricula-do-funcionario.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/matricula-do-funcionario.png)

**Filtros nas contas cadastradas** — abra o menu de um cabeçalho para ordenar de A a Z ou de Z a A, ou para selecionar os valores exibidos. A busca no menu reduz as opções exibidas. A tabela é filtrada ao clicar em **Aplicar filtro**.

[![Menu de unidades autorizadas com ordenação e caixas de seleção](imagens/sistema-de-estoque/usuarios-filtros-de-coluna-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/usuarios-filtros-de-coluna.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/usuarios-filtros-de-coluna.png)

**Permissões por perfil** — a lista abre com todos os perfis recolhidos. Clique no nome para ver ou ocultar os módulos e as telas daquele perfil, em árvore. Linhas verdes indicam perfis ativos e linhas vermelhas indicam perfis inativos. A mesma convenção de cores é usada na lista de contas.

[![Módulos em negrito com telas indentadas em um perfil de demonstração no tema escuro](imagens/sistema-de-estoque/perfis-arvore-tema-escuro-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/perfis-arvore-tema-escuro.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/perfis-arvore-tema-escuro.png)

[Ver a lista com todos os perfis recolhidos](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/perfis-recolhidos.png)

**Ícones de Entrega de Mercadoria** — a impressora e a lixeira do lote aparecem juntas acima da lista. Em cada nota elegível, a lixeira fica ao lado de **Abrir NF**.

[![Ícone de lixeira ao lado de Abrir NF em uma nota fictícia](imagens/sistema-de-estoque/danfe-acoes-compactas-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/danfe-acoes-compactas.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/danfe-acoes-compactas.png)

##### Pré-Entrega Técnica em várias unidades

1. Em **Itens do checklist**, abra o modelo da **Agrointer Matriz** e adicione o item fictício **Validar número de série / chassi** ao grupo **Identificação do equipamento**. Marque **Agrointer Uberaba** e **Agromonta** em **Salvar novos itens também em** e use **Salvar modelo**.

   [![Recorte da Matriz com Uberaba e Agromonta marcadas para receber a validação de chassi](imagens/sistema-de-estoque/checklist-varias-unidades-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/checklist-varias-unidades.jpg)

   [Abrir imagem da Matriz em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/checklist-varias-unidades.jpg)

2. Abra o modelo de **Agrointer Uberaba**. A validação de chassi aparece no checklist junto com o item próprio **Medir a pressão dos pneus na vistoria local**.

   [![Recorte de Uberaba com a validação de chassi e a conferência local de pressão dos pneus](imagens/sistema-de-estoque/checklist-uberaba-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/checklist-uberaba.jpg)

   [Abrir imagem de Uberaba em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/checklist-uberaba.jpg)

3. Abra o modelo de **Agromonta**. A unidade recebeu a mesma validação de chassi e manteve o item próprio **Conferir kit de sinalização da unidade**.

   [![Recorte de Agromonta com a validação de chassi e a conferência local do kit de sinalização](imagens/sistema-de-estoque/checklist-agromonta-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/checklist-agromonta.jpg)

   [Abrir imagem da Agromonta em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/checklist-agromonta.jpg)


**Edição de um item existente** — na versão 1.9.1, é possível editar um item e salvar com outras unidades marcadas. A edição é aplicada à unidade aberta. As unidades marcadas recebem os itens novos, quando houver.

[![Prévia do checklist fictício da Matriz com a confirmação de salvamento e o item de identificação editado](imagens/sistema-de-estoque/checklist-edicao-191-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/checklist-edicao-191.jpg)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/checklist-edicao-191.jpg)


**Central de Usuários** — em **Perfis**, marque as ações liberadas para cada módulo. Em **Usuários → Editar**, selecione um perfil por módulo, marque as unidades autorizadas e salve.

[![Perfis por módulo e unidades autorizadas nas três contas fictícias da Central de Usuários](imagens/sistema-de-estoque/central-de-usuarios-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/central-de-usuarios.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/central-de-usuarios.png)

Na conta de demonstração abaixo, Mariana é **Aprovador** na Contagem Diária e **Financeiro** em Entregas. O Balanço de Estoque fica como **Sem acesso**.

[![Seleção dos perfis Aprovador e Financeiro com as respectivas unidades autorizadas](imagens/sistema-de-estoque/perfis-por-modulo-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/perfis-por-modulo.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/perfis-por-modulo.png)

**Financeiro** — pode importar DANFEs, localizar notas assinadas e imprimir a via assinada.

[![Ações Importar DANFE e Imprimir DANFE assinada no perfil Financeiro](imagens/sistema-de-estoque/danfes-assinadas-financeiro-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/danfes-assinadas-financeiro.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/danfes-assinadas-financeiro.png)

**Vendedor** — pode consultar o PDF original e imprimir a via assinada nas unidades autorizadas. O print da versão 1.7.0 mostra o rótulo **Consultar PDF** usado na época.

[![Ações Consultar PDF e Imprimir DANFE assinada no perfil Vendedor na versão 1.7.0](imagens/sistema-de-estoque/danfes-assinadas-vendedor-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/danfes-assinadas-vendedor.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/danfes-assinadas-vendedor.png)

**Aparência** — cada usuário pode experimentar o modo escuro e salvar sua preferência em Minha conta.

[![Opção Escuro selecionada na área de aparência da conta de demonstração](imagens/sistema-de-estoque/aparencia-escura-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/aparencia-escura.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/aparencia-escura.png)

**Relatório de contagem** — o relatório gerado após a aprovação compara as quantidades contadas com os saldos do sistema e destaca as diferenças.

[![Resumo fictício com seis itens, duas divergências e os valores contados ao lado do saldo](imagens/sistema-de-estoque/relatorio-de-contagem-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/relatorio-de-contagem.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/sistema-de-estoque/relatorio-de-contagem.png)

### Gerenciador de Discos

Desenvolvi uma ferramenta de terminal para formatar pendrives e gerenciar discos e partições no Windows. A ferramenta reúne operações de armazenamento em um menu e mostra o dispositivo e o efeito da ação antes de pedir confirmação.

- **Consulta** — lista discos e partições e ajuda a distinguir unidades USB do disco do sistema.
- **Formatação e particionamento** — oferece NTFS, exFAT e FAT32 conforme o tamanho do volume e permite criar, redimensionar ou excluir partições.
- **Controle de operações** — protege discos do sistema, exige confirmação específica e revalida a identidade e o layout do disco antes de alterar o dispositivo.

A suíte inclui 33 verificações com discos simulados, incluindo cancelamento, troca de dispositivo e registro de falhas.

**Tecnologias** — Windows PowerShell 5.1 e módulo Storage do Windows.

#### Demonstração com discos simulados

Cada recorte destaca os campos principais para leitura no celular. Toque no recorte ou em **Abrir imagem em tamanho original** para ver a tela completa.

**Menu principal** — reúne as opções de consulta, formatação e gestão de partições.

[![Recorte do menu com opções para listar discos, formatar e gerenciar partições](imagens/gerenciador-de-discos/menu-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/gerenciador-de-discos/menu.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/gerenciador-de-discos/menu.png)

**Lista de discos** — mostra um disco do sistema protegido, um SSD externo e um pendrive, todos com modelos e identificadores fictícios.

[![Disco de sistema protegido, SSD externo e pendrive em uma lista simulada](imagens/gerenciador-de-discos/lista-de-discos-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/gerenciador-de-discos/lista-de-discos.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/gerenciador-de-discos/lista-de-discos.png)

**Confirmação de formatação** — mostra o dispositivo, a partição, o sistema de arquivos e a frase exigida para confirmar. Na demonstração, a operação é cancelada.

[![Resumo simulado de formatação em exFAT e mensagem de cancelamento](imagens/gerenciador-de-discos/confirmacao-de-formatacao-recorte.jpg)](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/gerenciador-de-discos/confirmacao-de-formatacao.png)

[Abrir imagem em tamanho original](https://raw.githubusercontent.com/kleibercf/kleibercf/main/imagens/gerenciador-de-discos/confirmacao-de-formatacao.png)
