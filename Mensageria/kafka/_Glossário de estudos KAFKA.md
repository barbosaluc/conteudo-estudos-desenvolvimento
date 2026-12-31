### 1. Fundamentos do Kafka
##### <font color="#de7802">1.1 O que é o Kafka?</font>
É uma plataforma de streaming de eventos, pense nele como um sistema de mensageria distribuído e de alta performance, sua principal função é permitir que aplicações publiquem e consumam fluxos de dados em tempo real, de forma confiável e escalável.
##### <font color="#de7802">1.2 Casos de uso (streaming, integração de sistemas, ETL, event sourcing)</font>
- <font color="#de7802">Streaming de eventos</font> : Esse é o principal uso, ele atua como um barramento de eventos centralizados, onde diferentes aplicações podem enviar (produzir) e receber (consumir) fluxos contínuos de dados em tempo real.
- <font color="#de7802">Interações de sistemas </font>: Ele desacopla os produtores dos consumidores, permitindo que aplicações legadas e modernas se comuniquem sem a necessidade de integrações ponto a ponto complexas. Um sistema publica e o outro consome independentemente de suas tecnologias ou linguagens de programação.
- <font color="#de7802">ETL (Extract Transform Load)</font> : Embora não seja uma ferramenta de ETL tradicional, ele pode Extrair dados de várias fontes, permitindo que sejam transformados (usando o kafka Streams) e em seguida carregar esse dados.
- <font color="#de7802">Event sourcing</font> : Pode armazenar sequência de eventos de forma confiável e ordenada, aplicações podem consumir esses eventos para reconstruir o estado atual, realizar auditorias ou criar novas projeções de dados.

##### <font color="#de7802">1.3 Arquitetural geral (producers, consumers, brokers, clusters)</font>
- <font color="#de7802">Producer</font> : São as aplicações que escrevem dados no Kafka. Eles enviam registros (mensagens) para tópicos específicos.
- <font color="#de7802">Consumers</font> : São as aplicações que leem os dados. Eles se inscrevem em tópicos específicos e processam os registros que chegam. Os consumidores operam em “grupos de consumidores” o que permite que vários consumidores leiam ao mesmo tópico de forma distribuída e paralela, sem processar a mesma mensagem duas vezes dentro do mesmo grupo.
- <font color="#de7802">Brokers</font> : ão os servidores Kafka que formam o cluster, cada broker é responsável por armazenar os dados dos tópicos e servir requisições de produtores e consumidores. Eles trabalham juntos para garantir alta disponibilidade e escalabilidade.
- <font color="#de7802">Clusters</font> : Um conjunto de um ou mais brokers que trabalham juntos. A distribuição dos brokers permite que o Kafka seja tolerante a falhas (se um broker cair, outros podem assumir suas responsabilidades) e altamente escalável (novos brokers podem ser adicionados para aumentar a capacidade).

### 2. Conceitos Essenciais
##### 2.1 [[Tópicos (Topics)]]




