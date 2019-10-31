# Descrição da utilidade dos scripts

## extrairAmostras.py

Abre um arquivo WAV e gera como saída todas as amostras do áudio separadas por vírgula, pode gerar saída impressa na tela, para por exemplo ser consumida por outro programa via pipe, ou gerar em arquivo no formato CSV.

```shell
#para imprimir na tela
python3 extrairAmostras.py -p nome_do_arquivo.wav
#para imprimir em arquivo
python3 extrairAmostras.py -f nome_do_arquivo.wav
```

## remontarWAV.py

Abre um arquivo CSV ou consome da entrada padrão por um pipe por exemplo, com esses dados gera um arquivo WAV a partir dos valores como amostras.

```shell
#para ler da entrada padrão
python3 remontarWAV.py -p taxa_de_amostragem nome_do_arquivo.wav
#para ler de arquivo
python3 remontarWAV.py -f taxa_de_amostragem nome_do_arquivo.wav
```

## gerarTabela.py

Utilitário para quebrar um arquivo WAV em vários pedaços de tamanho inteiro formatados como arrays de constantes em estilo C, reduz o trabalho humano na programação. Recebe como entrada arquivo WAV e gera um arquivo texto com as arrays.

## filtroExemploVibrato.py

Código do filtro implementado no exemplo 1 (vibrato), possui descrição em página na wiki. 