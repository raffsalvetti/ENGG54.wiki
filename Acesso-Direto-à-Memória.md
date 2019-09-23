## Acesso Direto à Memória(DMA)
### Principais Funções:
* Transferir dados entre memória interna, memória externa, e periféricos embarcados.
* Transferir dados entre EHPI e a memória

O DMA é usado principalmente para transferir dados entre a memoria interna e periféricos. Através dele é possível transferir dados independentemente da CPU, o processador do modulo DPS pode executar tarefas em primeiro plano enquanto o DMA transfere dados em segundo plano. Existem seis canais, cada um permitindo diferentes operações. Cada canal possui uma interrupção associado a um evento e podem ser programados de forma independente.

Os canais associados possuem seus próprios eventos de interrupções. A tabela mostrada a seguir ilustra os eventos de sincronização:
![](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/eventossync.PNG)

### Principais Características:
* Operação independente da CPU.
* Quatro portas padrão, uma para cada fonte de dados: memória de acesso-duplo interna (DARAM), memória de acesso único RAM(SARAM), memória externa e periféricos.
* Uma porta auxiliar para permitir transferências entre EHPI e a memória.
* Seis canais que permitem o controle do DMA observar o contexto de seis blocos independentes de transferência entre as portas padrões.
* Bists de configuração para alta prioridade e baixa prioridade para cada canal.
* Sincronização de eventos. Cada canal pode enviar uma interrupção para a CPU.
* Pode-se colocar o DMA em um estado de baixo consumo(idle).
### Diagrama de Blocos DMA:
![Diagrama DMA](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/DMA.PNG)
#### Portas Utilizadas:
* Quatro portas padrão: O controlador DMA possui uma porta padrão para cada recurso: dual access RAM(DARAM), single access (SARAM), memória externa, e periféricos.
* Portas auxiliares: A quinta porta supor dados transferidos entre a memória e o EHPI. O EHPI não pode acessas as portas periféricas, deve-se armazenar dados em memoria como um buffer temporário. A transferência entre EHPI e as portas de acesso a  memória não utiliza os Canais DMA.
### Requisição DMA vs CPU para acesso a memoria interna:
Para o caso de acesso simultâneo sobre um bloco DARAM na memoria interna a CPU sempre terá prioridade maior em relação ao DMA. A requisição feita a memoria será atendida quando a CPU não fizer mais requisições.
### Programa de Teste:
O programa de teste desenvolvido para testar o componente de Acesso Direto à Memoria consome dados da DARAM e transfere estes para a SDRAM. A ideia é transferir N elementos usando M quadros("frames"-conjunto de bytes). Para tal é utilizado o canal 3.
