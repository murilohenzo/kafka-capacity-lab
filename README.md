# Kafka Capacity Lab

**Dois consumidores conseguem processar 100 mil eventos em uma hora?** Essa pergunta deu origem ao Kafka Capacity Lab, um laboratório interativo para estudar como a distribuição dos eventos, a latência e as falhas afetam a capacidade de consumo no Apache Kafka.

O objetivo é ajudar quem desenvolve e opera aplicações orientadas a eventos a **identificar o que limita a vazão e decidir o que testar antes de escalar**. O laboratório permite formular uma hipótese, alterar uma variável por vez e comparar a previsão com o resultado de um teste de carga.

[**Abrir o laboratório no GitHub Pages**](https://murilohenzo.github.io/kafka-capacity-lab/)

## O cenário que motivou o laboratório

Uma aplicação com Apache Camel consome um evento do Kafka, encaminha a operação aos serviços responsáveis e confirma o offset depois que as etapas obrigatórias terminam com sucesso. Enquanto aguarda as respostas, o consumidor ocupa parte do tempo disponível para processar os próximos registros.

Para concluir 100 mil eventos em 60 minutos, sem novas entradas, a aplicação precisa sustentar **27,78 conclusões por segundo**. Se a equipe quiser reservar 12 minutos para imprevistos, a meta sobe para **34,72 conclusões por segundo**.

O laboratório permite investigar por que uma aplicação pode começar acima da vazão mínima e, ainda assim, perder o prazo.

## Por que a distribuição entre partições muda o prazo?

No simulador, selecione **Referência · 2 pods / 2 partições**. Depois, altere o cenário para **Partição quente · 70/30** e abra a aba **Partições**.

Mantenha dois consumidores ativos, um por partição, com latência média de 50 ms, eficiência de 80% e nenhuma entrada adicional. A única mudança é a distribuição dos registros.

| Registros em P0 e P1 | Vazão inicial do grupo | Tempo para zerar a fila | Pendentes após 1 hora |
|---|---:|---:|---:|
| 50.000 e 50.000 | 32 reg/s | 52 min 05 s | 0 |
| 70.000 e 30.000 | 32 reg/s | 1 h 12 min 55 s | 12.400 |

Cada consumidor processa 16 registros por segundo. Na divisão 70/30, a fila menor termina em 31 min 15 s. A partir daí, só o consumidor responsável pela partição maior tem trabalho pendente. A vazão do grupo cai pela metade.

**O que observar no ambiente real?** Acompanhe o volume e o ritmo de conclusão de cada partição. Uma média do grupo pode esconder justamente a fila que determina o tempo total.

## Outras hipóteses para testar

| Pergunta | Experimento | O que observar |
|---|---|---|
| Adicionar pods resolve o atraso? | Dobre os pods e mantenha duas partições. | Quantos consumidores recebem partições e quanto muda a duração. |
| Quanto tempo os serviços podem levar para responder? | Aumente a latência de um serviço por vez. | Em que ponto a aplicação perde a reserva e depois ultrapassa o prazo. |
| O grupo consegue recuperar o atraso após um rollout? | Simule a perda de um pod por dez minutos com novas entradas. | Quanto a fila cresce e quanto tempo leva para voltar a zero. |
| Um lote maior cabe no intervalo entre chamadas de `poll()`? | Varie `max.poll.records` e a latência de cauda. | Quanto do intervalo é consumido pelo processamento e pelas pausas. |

## Como confrontar a simulação com um teste de carga

1. **Registre as condições iniciais.** Anote o backlog por partição, os consumidores ativos, a taxa de entrada e o prazo.
2. **Calibre a rota.** Em **Rota Camel e commit**, escolha **Tempo médio completo medido**. Se a medição já inclui retries e commit, evite descontar esses custos novamente na eficiência.
3. **Compare previsão e execução.** Meça o tempo total, os eventos únicos concluídos e os offsets confirmados por partição. Quando houver diferença, investigue primeiro a fila que demorou mais.
4. **Repita o teste mudando uma variável.** Exporte o cenário em JSON para reproduzir as condições e comparar os resultados.

> [!IMPORTANT]
> O simulador estima quando a fila chega a zero pela primeira vez. Um evento encaminhado com sucesso ao tópico de falhas (DLT) reduz o backlog, mas a operação de negócio pode continuar pendente. Se o SLA exige a conclusão de todas as operações, reconcilie também os eventos da DLT.

## Escopo

O laboratório roda no navegador e usa apenas os parâmetros informados. Para usá-lo offline, baixe o [index.html](index.html) e abra o arquivo em um navegador com JavaScript habilitado. A aba **Guia operacional** reúne as fórmulas, as premissas e as referências técnicas.

Os números do experimento são projeções. O laboratório não se conecta ao cluster nem executa testes de carga. A atribuição real de partições, a concorrência e os limites dos serviços precisam ser verificados no ambiente de teste.

## Licença

Copyright 2026 Murilo Henzo.

Kafka Capacity Lab é distribuído sob a [Apache License, Version 2.0](LICENSE).
