# Kafka Capacity Lab

O **Kafka Capacity Lab** é um laboratório interativo para estudar o desempenho de consumidores Apache Kafka. Seu objetivo é ajudar equipes de desenvolvimento, arquitetura e operação a entender o que limita a vazão, estimar a capacidade necessária e escolher quais hipóteses validar em testes de carga.

[**Abrir o laboratório**](https://murilohenzo.github.io/kafka-capacity-lab/) · [Usar offline](#usar-offline) · [Licença](LICENSE)

## O que o laboratório permite investigar

| Pergunta | O que comparar |
|---|---|
| O grupo consegue acompanhar a produção de eventos? | Taxa de entrada, vazão de processamento e evolução do backlog. |
| O que determina o tempo para concluir o trabalho pendente? | Volume por partição, capacidade de cada consumidor e prazo disponível. |
| Quando aumentar o paralelismo ajuda? | Partições disponíveis, consumidores ativos e limites dos serviços chamados pela aplicação. |
| Como a latência afeta o consumo? | Tempo de processamento, chamadas externas e frequência de confirmação dos offsets. |
| Como o grupo se recupera de uma falha? | Novas tentativas, pausas de rebalanceamento e tempo para recuperar o atraso. |
| O lote cabe no intervalo entre chamadas de `poll()`? | Tamanho do lote, latência de cauda e pausas durante o processamento. |

## Como conduzir um experimento

1. **Defina a pergunta.** Escolha o indicador que vai orientar a decisão, como tempo para zerar o backlog, vazão sustentável ou margem até o prazo.
2. **Estabeleça uma referência.** Informe o volume pendente, a taxa de entrada, a distribuição entre partições e a latência de processamento. Use medições do ambiente quando disponíveis.
3. **Isole uma variável.** Salve a referência em **Cenários**, altere um parâmetro e compare os resultados. Observe tanto a projeção do grupo quanto a das partições individuais.
4. **Valide a hipótese.** Reproduza as condições em um teste de carga e compare os tempos, os eventos únicos concluídos e os offsets confirmados por partição.

A opção **Exportar** gera um arquivo JSON para reproduzir o experimento e arquivos CSV para analisar os resultados. Use **Imprimir / PDF** para compartilhar um resumo das premissas e projeções.

## Como interpretar os resultados

A vazão inicial mostra quanto o grupo consegue processar enquanto há trabalho disponível. À medida que algumas filas se esvaziam, a vazão total pode cair. Por isso, vale investigar qual consumidor concentra o trabalho restante e quanto tempo levará para concluí-lo.

O simulador considera a primeira vez em que todas as filas chegam a zero. Um evento enviado a um tópico de falhas (DLT) pode sair do backlog e continuar pendente para o negócio. Avalie separadamente a conclusão das operações e a confirmação dos offsets.

Os resultados são estimativas calculadas no navegador. O laboratório não se conecta ao cluster, não altera configurações e não executa testes de carga. Consulte o **Guia operacional** para conhecer as fórmulas, as premissas e as limitações do modelo.

## Usar offline

Baixe o arquivo [`index.html`](index.html) e abra-o em um navegador com JavaScript habilitado. O simulador funciona sem instalar dependências ou iniciar um servidor.

Os cenários salvos ficam no navegador. Para transferi-los entre a versão online e a local, exporte o JSON em uma delas e importe-o em **Cenários** na outra.

## Licença

Copyright 2026 Murilo Henzo.

O Kafka Capacity Lab é distribuído sob a [Apache License, Version 2.0](LICENSE).
