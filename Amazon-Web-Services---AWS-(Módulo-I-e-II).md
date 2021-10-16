# Guia de estudo para certificação AWS

# Módulo I - Introdução a AWS

Para entender a arquitetura AWS, precisamos entender alguns conceitos básicos da computação

## O que é um modelo cliente-servidor?
Um cliente pode ser um navegador da Web ou uma aplicação de desktop com o qual uma pessoa interage para fazer solicitações a servidores de computador. 
Um servidor pode ser serviços como o Amazon Elastic Cloud Compute (Amazon EC2), um tipo de servidor virtual.

Por exemplo, suponha que um cliente faça uma solicitação de um artigo de notícias, a pontuação em um jogo online ou um vídeo engraçado. O servidor avalia os detalhes desta solicitação e o cumpre retornando como informações ao cliente.

## O que é computação em nuvem?
A computação em nuvem é a entrega de recursos de TI sob demanda pela Internet com uma definição de preço de pagamento conforme o uso.

## Modelos de implantação para computação em nuvem

Ao selecionar uma estratégia de nuvem, uma empresa deve considerar fatores como componentes de aplicações de nuvens necessárias, ferramentas de gerenciamento de recursos preferenciais e requisitos de infraestrutura de TI legada.

Os três modelos de implantação de computação baseados em nuvem são: em nuvem, no local e híbrido.

### Implantação baseada em nuvem
Em um modelo de implantação baseada em nuvem você pode migrar aplicações existentes para a nuvem ou pode projetar e criar novas aplicações na nuvem. Você pode criar essas aplicações em uma infraestrutura de baixo nível que exige que sua equipe de TI os gerencie. 
Como alternativa, você pode criá-las usando serviços de nível superior que reduzem os requisitos de gerenciamento, arquitetura e dimensionamento da infraestrutura principal.
Por exemplo, uma empresa poderia criar uma aplicação que consiste em servidores virtuais, bancos de dados e componentes de redes totalmente baseados na nuvem.

Características:
1. Execute todas as partes da aplicação na nuvem.
2. Migre aplicações existentes para a nuvem.
3. Projete e crie novas aplicações na nuvem.

### Implantação no local
A implantação no local também é conhecida como uma implantação de nuvem privada. Nesse modelo, os recursos são implantados no local usando ferramentas de virtualização e gerenciamento de recursos.

Por exemplo, você poderia ter aplicações executadas em tecnologia totalmente mantida em seu datacenter local. Embora esse modelo seja muito parecido com a infraestrutura de TI legada, sua incorporação de tecnologias de gerenciamento e virtualização de aplicações ajuda a aumentar a utilização de recursos.

Características:
1. Implante recursos usando ferramentas de virtualização e gerenciamento de recursos.
2. Aumente a utilização de recursos usando tecnologias de gerenciamento e virtualização de aplicações.

### Implantação híbrida
Em uma implantação híbrida, os recursos baseados em nuvem estão conectados à infraestrutura no local. Você pode querer usar essa abordagem em várias situações. Por exemplo, você tem aplicações legadas que são melhores mantidas no local ou as regulamentações governamentais exigem que sua empresa mantenha determinados registros no local.

Suponha que uma empresa queira usar serviços de nuvem que podem automatizar o processamento e a análise de dados em lote. No entanto, a empresa tem várias aplicações legadas que são mais adequadas no local e não serão migradas para a nuvem. Com uma implantação híbrida, a empresa seria capaz de manter as aplicações legadas no local enquanto beneficiários dos serviços de dados e análises executados na nuvem.

Características:
1. Conecte recursos baseados em nuvem à infraestrutura no local
2. Integre recursos baseados em nuvem com aplicações de TI legadas.

### Benefícios da computação em nuvem

1. **Não gastar com despesas iniciais, pague apenas pelo o que usar:** Despesas iniciais se referem a datacenters, servidores físicos e outros recursos nos que você precisaria investir antes de usá-los. Despesas variáveis significam que você paga apenas pelos recursos de computação consumidos em vez de investir muito em datacenters e servidores antes de saber como usá-los.
Ao adotar uma abordagem de computação em nuvem que oferece o benefício de despesas variáveis, as empresas podem implementar soluções inovadoras enquanto economizam em custos.

2. **Sem custo para manter os datacenters:** A computação em datacenters geralmente exige que você gaste mais dinheiro e tempo gerenciando infraestrutura e servidores. 
Um benefício da computação em nuvem é a capacidade de concentrar menos nessas tarefas e mais em suas aplicações e clientes.

3. **Não precisa prever a capacidade do servidor:** Com a computação em nuvem, você não precisa prever a capacidade de infraestrutura necessária antes de implantar uma aplicação. 
Por exemplo, você pode executar instâncias da Amazônia EC2 quando necessário e pagar apenas pelo tempo de computação usada. Em vez de pagar por recursos não usados ou ter que lidar com capacidade limitada, você pode acessar apenas a capacidade necessária. Você também pode aumentar ou reduzir a escala em resposta à demanda.

4. **Velocidade e agilidade:** A flexibilidade da computação em nuvem facilita o desenvolvimento e a implantação de aplicações.
Essa flexibilidade oferece mais tempo para experimentar e inovar. Ao fazer a computação em datacenters, pode levar semanas para obter os novos recursos que você precisa. Em comparação, a computação em nuvem permite que você acesse novos recursos em poucos minutos.

5. **Implantação a nível global:** A presença global da Nuvem AWS permite que vocês implantem para clientes em todo o mundo rapidamente, ao mesmo tempo em que oferece baixa latência. Isso significa que, mesmo se você estiver localizado em uma parte do mundo diferente de seus clientes, os clientes poderão acessar suas aplicações com atrasos mínimos.


# Módulo II - Computação na Nuvem

## Tipos de instância do Amazon EC2
Os tipos de instância do Amazon EC2 são otimizados para tarefas diferentes, ao selecionar um tipo de instância, considere as necessidades específicas de suas cargas de trabalho e aplicações. Isso pode incluir requisitos para recursos de computação, memória ou armazenamento.

### Instâncias de uso geral
Instâncias de uso geral fornecem um equilíbrio de recursos de computação, memória e rede. Você pode usá-las para uma variedade de cargas de trabalho, como: 
* servidores de aplicações
* servidores de jogos
* servidores de back-end para aplicações corporativas
* bancos de dados pequenos e médios.

Suponha que você tenha uma aplicação no qual as necessidades de recursos para computação, memória e rede são aproximadamente equivalentes. Você pode considerar executá-la em uma instância de uso geral porque a aplicação não requer otimização em nenhuma área de recurso único.

### Instâncias otimizadas para computação
Instâncias otimizadas para computação são ideais para aplicações vinculadas à computação que se beneficia de processadores de alta performance. Assim como instâncias de uso geral, você pode usar instâncias otimizadas para computação para cargas de trabalho, como servidores Web, aplicações e jogos.

No entanto, a diferença é que as aplicações otimizadas para computação são ideais para servidores Web de alta performance, servidores de aplicações de computação intensiva e servidores de jogos dedicados. Você também pode usar instâncias otimizadas para computação para cargas de trabalho de processamento em lote que exigem o processamento de muitas transações em um único grupo.

### Instâncias otimizadas para memória
Instâncias otimizadas de memória são projetadas para fornecer desempenho rápido para cargas de trabalho que processam grandes conjuntos de dados na memória. Na computação, a memória é uma área de armazenamento temporário. Ela contém todos os dados e instruções de que uma unidade central de processamento (CPU) precisa ser capaz de realizar ações. Antes que um programa de computador ou aplicação possa ser executado, ele é carregado do armazenamento para a memória. Esse processo de pré-carregamento dá à CPU acesso direto ao programa de computador.

Suponha que você tenha uma carga de trabalho que exija grandes quantidades de dados a ser pré-carregados antes de executar uma aplicação. Esse cenário pode ser um banco de dados de alta performance ou uma carga de trabalho que envolve a execução de processamento em tempo real de uma grande quantidade de dados não estruturados. Esses tipos de casos de uso, considere usar uma instância otimizada para memória. Como instâncias otimizadas para memória permitem que você execute cargas de trabalho com altas necessidades de memória e receba uma grande performance.

### Instâncias de computação acelerada
Instâncias de computação acelerada usam aceleradores de hardware, ou coprocessadores, para executar algumas funções de forma mais eficiente do que é possível no software executado em CPUs. Exemplos dessas funções incluem cálculos de número de ponto flutuante, processamento de gráficos e correspondência de padrões de dados.

Na computação, um acelerador de hardware é um componente que pode agilizar o processamento de dados. Como instâncias de computação acelerada são ideais para cargas de trabalho, como aplicações gráficas, streaming de jogos e streaming de aplicações.

### Instâncias otimizadas para armazenamento
Como instâncias otimizadas para armazenamento são projetadas para cargas de trabalho que exigem alto acesso sequencial de leitura e gravação dos grandes conjuntos de dados no armazenamento local. Exemplos de cargas de trabalho adequado para instâncias otimizadas para armazenamento incluem sistemas de arquivos distribuídos, aplicações de armazenagem de dados e sistemas de processamento de transações on-line de alta frequência (OLTP).

Na computação, a termo operações de entrada/saída por segundo (IOPS) é uma métrica que mede a performance de um dispositivo de armazenamento. Indica quantas operações de entrada ou saída diferentes um dispositivo pode executar em um segundo. Como instâncias otimizadas para armazenamento foram projetadas para fornecer dezenas de milhares de IOPS aleatórias e de baixa latência para aplicações.

Você pode pensar em operações de entrada como dados colocados em um sistema, como registros inseridos em um banco de dados. Uma operação de saída são dados geradas por um servidor. Um exemplo de saída pode ser a análise realizada nos registros em um banco de dados. Se você tiver uma aplicação que tenha um alto requisito de IOPS, uma instância otimizada para armazenamento pode ser melhor desempenho em relação a outros tipos de instância não otimizados para esse tipo de caso de uso.

## Definição de preço da Amazon EC2
Com o Amazon EC2, você paga pelo tempo de computação usada. O Amazon EC2 oferece uma variedade de opções de definição de preço para diferentes casos de uso. Por exemplo, se o seu caso de uso pode suportar interrupções, você pode economizar com instâncias Spot. Você também pode confirmar salvar antecipadamente e bloqueando em um nível mínimo de uso com instâncias reservadas.

Os tipos de preço são:
1. **Sob Demanda:** Instâncias sob demanda são ideais para cargas de trabalho irregulares de curto prazo que não podem ser interrompidas. Não se aplicam custos iniciais ou contratos mínimos. Como instâncias são executadas continuamente até que sejam interrompidas e você paga apenas pelo tempo de computação usada.
Exemplos de casos de uso para instâncias sob demanda demanda incluem desenvolvimento e teste de aplicações e execução de aplicações que tem padrões de uso imprevisíveis. 
Não são recomendadas para cargas de trabalho que duram um ano ou mais, porque essas cargas de trabalho podem ter maior economia de custos usando instâncias reservadas.

2. **Planos de Poupança:**  A AWS oferece Planos de Poupança para vários serviços de computação, incluindo o Amazon EC2. Os Planos de Poupança da Amazônia EC2 permitem reduzir os custos de computação comprometendo-se com uma quantidade consistente de uso de computação por um período de um ou três anos. Esse compromisso de prazo resulta em economias de até 72% em relação aos custos sob demanda.
Qualquer uso até o compromisso é cobrado de acordo com a taxa de Poupança Plano com desconto (por exemplo, 10 USD por hora). Qualquer uso além do compromisso é cobrado de acordo com taxas regulares sob demanda.

3. **Instâncias reservadas:** Instâncias reservadas são um desconto de faturamento aplicado ao uso de instâncias sob demanda em sua conta. Você pode comprar instâncias reservadas padrão e instâncias reservadas conversíveis por um período de um ou três anos, e instâncias reservadas agendadas por um período de um ano. Você obtém uma maior economia de custos com a opção de três anos.
Na final de um período de instância reservada, você pode continuar usando a instância da Amazon EC2 sem interrupção. No entanto, são cobradas taxas sob demanda até executar um dos seguintes procedimentos: uma instância ou comprar uma nova instância reservada que corresponda aos atributos da instância (instância, região, locação e plataforma).

4. **Instâncias spot:** Instâncias spot são ideais para cargas de trabalho com horários de início e término flexíveis ou que podem suportar interrupções. Como instâncias spot usam a capacidade de computação não utilizada da Amazon EC2 e oferecem economia de custos em até 90% de desconto dos preços sob demanda.
Suponha que você tenha um trabalho de processamento em segundo plano que iniciar pode iniciar e interromper conforme necessário (como o trabalho de processamento de dados para uma pesquisa de
cliente). Você deseja iniciar e interromper o trabalho de processamento sem afetar as operações gerais do seu negócio. Se você fizer uma solicitação spot e a capacidade do Amazon EC2 disponível, sua instância spot será iniciada. No entanto, se você fizer uma solicitação spot e a capacidade do Amazon EC2 estar indisponível, a solicitação não será bem-sucedida até que a capacidade fique disponível. A capacidade indisponível pode atrasar o lançamento do trabalho de processamento em segundo plano.
Depois de executar uma instância spot, se a capacidade não está mais disponível ou a demanda por instâncias spot aumentar, sua instância pode ser
interrompida. Isso não pode apresentar problemas para o trabalho de processamento em segundo plano. No entanto, no exemplo anterior de desenvolvimento e teste de aplicações, é provável que você queira evitar interrupções inesperadas. Portanto, escolha um tipo de instância do EC2 diferente que seja ideal para essas tarefas.

5. **Anfitriões dedicados:** Os anfitriões são servidores físicos com capacidade de instância do Amazon EC2 totalmente dedicado ao uso do cliente.
Você pode usar suas licenças de software existentes por soquete, por núcleo ou por VM para ajudar a manter a conformidade com a licença. Você pode comprar anfitriões dedicados sob demanda e reservas de anfitriões dedicados. De todas as opções da Amazon EC2 que foram abordadas, os anfitriões dedicados são os mais caros.