# Kafka Capacity Lab

[**Abrir o simulador**](https://murilohenzo.github.io/kafka-capacity-lab/) · [Executar localmente](#executar-localmente) · [Como interpretar os resultados](#como-interpretar-os-resultados)

Quanto tempo um grupo de consumidores leva para processar 100 mil eventos? O Kafka Capacity Lab estima a vazão e o tempo para zerar o backlog de um tópico Kafka. Você pode comparar a distribuição entre partições, a latência de uma rota Apache Camel, a frequência de commit e o efeito de perder um pod.

O simulador roda no navegador, em um único arquivo HTML com CSS e JavaScript. Os cálculos usam os dados informados por você. A aplicação não acessa o cluster, não lê mensagens e não altera configurações.

## Primeiro experimento

1. Abra o [Kafka Capacity Lab](https://murilohenzo.github.io/kafka-capacity-lab/) e mantenha o cenário **Referência · 2 pods / 2 partições**.
2. Em **Visão geral**, observe o tempo para zerar a fila e a meta de conclusão.
3. Em **Parâmetros**, selecione **Partição quente · 70/30** e abra **Partições**.
4. Compare as duas filas. Use **Restaurar** para voltar à referência.

Os dois cenários têm 100.000 registros, dois consumidores ativos, latência média de 50 ms, eficiência de 80% e nenhuma entrada adicional. O prazo é de 60 minutos. Uma reserva de 20% antecipa a meta para 48 minutos.

| Distribuição | Vazão inicial | Tempo para zerar | Pendentes aos 60 min |
|---|---:|---:|---:|
| 50.000 / 50.000 | 32 reg/s | 52 min 05 s | 0 |
| 70.000 / 30.000 | 32 reg/s | 1 h 12 min 55 s | 12.400 |

Cada consumidor processa 16 registros por segundo. No segundo cenário, a fila menor termina em 31 min 15 s. O consumidor responsável pela partição maior ainda precisa terminar sozinho. Por isso, a mesma vazão inicial pode levar a resultados diferentes no prazo.

## O que testar

| Pergunta | Onde investigar |
|---|---|
| Vou cumprir o SLA mesmo com novas entradas? | **Visão geral** mostra a vazão mínima, a reserva e o saldo no prazo. |
| Como uma chave muito frequente afeta a fila? | **Partições** permite comparar distribuição equilibrada, concentração na P0 e contagens manuais. |
| Qual latência a rota pode tolerar? | **Latência e commit** compara a duração estimada para várias latências e frequências de confirmação. |
| Quanto custa uma indisponibilidade? | **Resiliência** mostra o efeito de retries, backoff, DLT, perda de pod e interrupção total. |
| O lote cabe no intervalo entre polls? | **Tuning Kafka** estima o orçamento de tempo e gera um exemplo de YAML para Camel Spring Boot. |
| Como verificar a estimativa em um teste de carga? | **Guia operacional** reúne fórmulas, métricas, hipóteses e referências técnicas. |

## Como interpretar os resultados

Para uma primeira estimativa, use a latência média completa por registro, em milissegundos, e a eficiência como fração. Com 80% de eficiência, use 0,8 nas fórmulas.

- **Consumidores ativos** = menor valor entre o número de partições e o total de consumidores do grupo.
- **Capacidade por consumidor** = 1.000 × eficiência ÷ latência média. Se houver teto global de processamento, o modelo divide esse limite igualmente entre consumidores ativos.
- **Vazão mínima** = backlog inicial ÷ prazo em segundos + novas entradas por segundo.
- **Tempo para zerar em regime constante** = maior tempo entre as filas dos consumidores. Para cada fila com saldo positivo, divida o backlog pela capacidade líquida após descontar as entradas. Se essa capacidade for zero ou negativa, a fila não converge.

### Calibrar com medições

Em **Rota Camel e commit**, selecione **Tempo médio completo medido**. Inclua os custos de processamento, retries e commit amortizado. Desconte na eficiência somente perdas que ainda não entraram nessa média.

Compare a projeção com a duração observada, o número de eventos únicos concluídos e os offsets confirmados por partição. Repita o teste com a distribuição de chaves e a concorrência esperadas em produção.

> [!IMPORTANT]
> A simulação termina na primeira drenagem da fila. Um registro encaminhado à DLT com publicação confirmada reduz o backlog e precisa de reconciliação separada. Se o SLA exige sucesso de negócio para cada evento, acompanhe também os registros enviados à DLT.

### Limites do modelo

- A atribuição das partições é simulada em rodízio. Confira a atribuição real do grupo e o volume por partição. Criar novas partições não redistribui o histórico.
- O paralelismo entre serviços pressupõe chamadas independentes. Teste a capacidade dos serviços, dos pools de conexão e da infraestrutura antes de extrapolar a vazão.
- O orçamento conservador de poll usa a maior latência entre a média e a cauda informadas. Ele não representa o P99 do lote. Compare com o maior intervalo observado entre chamadas de `poll()`.
- O YAML é um ponto de partida. Confira a versão do Camel, o tratamento de erros e a confirmação explícita dos offsets na rota.

## Executar localmente

Baixe o [index.html](https://github.com/murilohenzo/kafka-capacity-lab/blob/main/index.html) e abra o arquivo em um navegador com JavaScript habilitado. Também é possível servir o projeto localmente com Python 3.

```bash
git clone https://github.com/murilohenzo/kafka-capacity-lab.git
cd kafka-capacity-lab
python -m http.server 8000 --bind 127.0.0.1
```

Acesse [http://127.0.0.1:8000](http://127.0.0.1:8000). O projeto dispensa instalação de pacotes e etapa de compilação.

## Salvar e compartilhar cenários

- **Cenários** salva cópias no navegador e permite comparar uma simulação salva com a atual.
- **Exportar** gera JSON para reabrir a simulação ou CSV para analisar partições e topologias. Para carregar um JSON, use **Cenários**.
- **Imprimir / PDF** gera um resumo do cenário ativo.

Os cenários salvos no navegador dependem da origem do site. Para passar da versão local para a versão publicada, exporte e importe o JSON. Revise os dados antes de compartilhar arquivos ou abrir uma issue pública.

## Publicação

A branch `main` contém o código-fonte e a documentação. O [GitHub Pages](https://murilohenzo.github.io/kafka-capacity-lab/) publica a raiz da branch `gh-pages`. Para atualizar o site, leve a versão validada do `index.html` para essa branch e acompanhe a [execução do deploy](https://github.com/murilohenzo/kafka-capacity-lab/actions).

## Referências

- [Apache Kafka 4.1 · Configurações do consumidor](https://kafka.apache.org/41/configuration/consumer-configs/)
- [Apache Kafka 4.1 · Monitoramento](https://kafka.apache.org/41/operations/monitoring/)
- [Apache Camel 4.18.x · Kafka e commit manual](https://camel.apache.org/components/4.18.x/kafka-component.html)
- [Apache Camel 4.18.x · Multicast](https://camel.apache.org/components/4.18.x/eips/multicast-eip.html)
