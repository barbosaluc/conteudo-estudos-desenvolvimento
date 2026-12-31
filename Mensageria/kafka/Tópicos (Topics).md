Um tópico é uma categoria ou canal lógico onde as mensagens são publicadas e armazenadas no Apache Kafka.
Exemplo:
- Tópico `transacoes` - guarda eventos de transações financeiras.
- Tópico `clientes` - guarda eventos sobre clientes.
- Tópico `estoque` - guarda eventos sobre movimentações de estoque.
###### Como funciona um Tópico
Um tópico é dividido em partições (partitions), que são as unidades físicas onde as mensagens ficam armazenadas.
````
Tópico: transacoes
 ├── Partição 0 → [offset 0][offset 1][offset 2]
 ├── Partição 1 → [offset 0][offset 1]
 └── Partição 2 → [offset 0][offset 1][offset 2][offset 3]
````
Cada mensagem dentro de uma partição recebe um número sequencial chamado offset.
###### Características principais dos Tópicos

| Conceito   | Descrição                                                                                       |
| ---------- | ----------------------------------------------------------------------------------------------- |
| Nome       | Identifica o canal (ex: `pagamentos`, `logs`, `pedidos`).                                       |
| Partições  | Dividem o tópico para paralelismo e escalabilidade.                                             |
| Offsets    | identificam a posição de cada mensagem dentro da partição.                                      |
| Replicação | Cada partição pode ser replicada em vários brokers para garantir tolerância a falhas.           |
| Retenção   | Kafka mantém as mensagens por um tempo configurável, mesmo após serem consumidas. (Ex: 7 dias). |
###### Pontos importantes
- **<font color="#de7802">Tópicos são imutáveis</font>:** uma vez que uma mensagem é gravada, ela **não é alterada nem removida** (até a política de retenção apagá-la).
- **<font color="#de7802">Vários consumidores podem ler o mesmo tópico</font>** sem interferir entre si.
- **<font color="#de7802">Um produtor pode escrever em vários tópicos</font>**, e **um consumidor pode assinar vários tópicos**.