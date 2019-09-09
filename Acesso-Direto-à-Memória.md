## Acesso Direto à Memória(DMA)
O DMA é usado principalmente para transferir data entre a memoria interna e periféricos. Como o DMA consegue transferir data independentemente da CPU, o processador do modulo DPS pode executar tarefas em primeiro plano enquanto o DMA transfere dados em segundo plano. Existe seis canais Dma, cada um permitindo diferentes operações. Cada canal possui uma interrupção associado a um evento. Além disso podem ser programados de forma independente.

### Principais Funções:
* Transferir dados entre memória interna, memória externa, e periféricos embarcados.
* Transferir dados entre EHPI e a memória
### Principais Características:
* Operação independente da CPU.
* Quatro portas padrão, uma para cada fonte de dados: memória de acesso-duplo interna (DARAM), memória de acesso único RAM(SARAM), memória externa e periféricos.
* Uma porta auxiliar para permitir transferências entre EHPI e a memória.
* Seis canais que permitem o controle do DMA observar o contexto de seis blocos independentes de transferência entre as portas padrões.
* Bists de configuração para alta prioridade e baixa prioridade para cada canal.
* Sincronização de eventos. Cada canal pode enviar uma interrupção para a CPU.
* Pode-se colocar o DMA em um estado de baixo consumo(idle).

