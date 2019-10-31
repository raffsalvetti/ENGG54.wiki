# Teoria

O filtro Vibrato é um efeito muito comum e relativamente simples, mas que pode ser usado como base para chegar a vários outros efeitos através de modificações, como por exemplo Chorus, Flange e Reverb ou reduzido para um caso mais simples como o Echo ou Delay, todos esses filtros citados possuem similaridades entre si.

## Delay

O Delay é um filtro muito simples, consiste simplesmente em atrasar a entrada de um valor fixo, como:

* y[n] = x[n - k]  

Sendo k um valor constante de atraso.

## Echo

A partir do Delay é possível produzir o Echo, adicionando a componente sem atraso na equação, juntamente com a versão atrasada. Desse modo criando a sensação de estar ouvindo duas versões defasadas do mesmo som:

* y[n] = x[n] + x[n - k]  

Sendo k novamente um valor constante de atraso.

## Vibrato

Para tornar esse filtro mais sofisticado, podemos fazer com que o atraso deixe de ser constante e passe a ser variável, tendo seu valor ditado por uma função do tempo, como por exemplo uma senóide no caso do vibrato. esse filtro produz uma sensação de oscilação no som:

* y[n] = x[n - f(x)]  
* y[n] = x[n - k - j*sin(x)]  

## Chorus e Flange

Chorus e Flange podem ser produzidos através de fórmulas parecidas, mas com parâmetros diferentes. Chorus tenta reproduzir a existência de mais de uma voz ou instrumento, tocando juntos e com oscilações de atraso e amplitude. Flange produz o efeito de uma pequena defasagem entre os sinais, que varia no tempo gerando um som característico que era produzido no passado intencionalmente aumentando ou reduzindo a velocidade de um tocador de fita em algum canal, interagindo mecanicamente com a fita.

* y[n] = a\*x[n] + b\*x[n - k] + c\*x[n - f(x)]  

Onde a, b, c, k podem ou não ser constantes e inclusive podem ser zero, dependendo do efeito e da complexidade desejada. Para Flange os atrasos e a variação de amplitude tendem a ser menores que para Chorus.

## Reverb

O Reverb simula um Echo que continua vibrando e decaindo em amplitude ao longo do tempo, para isso faz uso de realimentação das saídas anteriores na entrada e portando deixa de ser um filtro FIR e passa a ser um do tipo IIR, isso é implementado através da soma de componentes atrasadas da saída.

# Implementação

O filtro aqui implementado é alguma espécie de Chorus, e tem a fórmula:

* y[n] = f(x)\*a\*x[n] + f(x)\*b\*x[n - k] + f(x)\*c\*x[n - g(x)]  

Onde tanto f(x) quanto g(x) são senóides suavizadas por um filtro média móvel e com frequências e amplitudes diferentes. f(x) atua variando a amplitude e g(x) atua variando o atraso.

Na prática, f(x) e g(x) são implementadas em LUT (Look-Up Table), gerada previamente por um script em Python, e para atingir as frequências e amplitudes diferentes são utilizados incrementos diferentes em ponteiros e fatores multiplicativos respectivamente.

A cada iteração a saída recebe a entrada atual com peso 0.5 (a), somada com a entrada atrasada por um valor constante da ordem de 20 milissegundos com peso 0.25 (b) e com mais uma parcela que representa um atraso oscilante senoidal suavizado da ordem de 2,5 milissegundos para mais ou para menos, com peso 0.25 (c).

A implementação no DSP utiliza áudio com taxa de amostragem de 32 KHz e resolução de amostra de 16 bits em ponto fixo.

# Código

O código em Python será utilizado aqui para simplificar a explicação, mas a versão em C própria para DSP está disponível no repositório.  
Este programa recebe como argumento o nome do arquivo WAV a ser filtrado e gera um arquivo WAV de saída contendo o áudio filtrado.

```python
import numpy as np
from numpy.fft import rfft
from scipy.io.wavfile import write
from scipy.io.wavfile import read
from math import sin, pi
import sys

input = []
output = []
temp_input = []

filename = str(sys.argv[1])

sr, temp_input = read(filename)

#parametros de configuracao

TABLE_SIZE = sr
TABLE_AVERAGE = round(0.01875*sr)               #aumentar esse numero aumenta o tamanho do atraso fixo
TABLE_WIDTH = round(0.0025*sr)                  #aumentar esse numero aumenta a variacao no tempo do delay
TABLE_MAX = TABLE_AVERAGE + TABLE_WIDTH         #nao deve ser alterado
A = 0.5                                         #peso da entrada nao alterada
B = 0.25                                        #peso da entrada com atraso fixo
C = 0.25                                        #peso da entrada com atraso variavel
TABLE_STEP = 3                                  #aumentar esse numero aumenta a frequencia de variacao do delay
AMP_STEP = 8                                    #aumentar esse numero aumenta a frequencia de variacao da amplitude
M = 0.7                                         #aumentar esse numero torna a oscilacao mais proxima de uma senoide
N = 0.3                                         #aumentar esse numero suaviza a oscilacao

#look-up table

lookUpTable = [0]*TABLE_SIZE
lookUpTable[0] = TABLE_AVERAGE

for n in range(1, TABLE_SIZE):
    lookUpTable[n] = round( (TABLE_AVERAGE + TABLE_WIDTH*sin( ((2*pi)/TABLE_SIZE)*n ))*M + N*lookUpTable[n-1] )

#filtro

tablePtr = 0
ampPtr = 0

for i in range(len(temp_input)):
    input.append(np.int16(round(temp_input[i])))
    if i < TABLE_MAX:
        output.append(input[i])
    else:
        output.append(np.int16(round( ((lookUpTable[ampPtr]/TABLE_MAX + 1)/2) * (temp_input[i]*A + temp_input[i-TABLE_AVERAGE]*B + temp_input[i-lookUpTable[tablePtr]]*C) )))
        tablePtr = tablePtr + TABLE_STEP
        ampPtr = ampPtr + AMP_STEP
        if tablePtr > TABLE_SIZE-1:
            tablePtr = tablePtr - TABLE_SIZE
        if ampPtr > TABLE_SIZE-1:
            ampPtr = ampPtr - TABLE_SIZE

write('output.wav', sr, np.array(output))

print("OK")
```

O mais importante aqui é compreender os parâmetros utilizados e seu efeito no filtro:

* TABLE_SIZE: É o tamanho da lookup table, quanto maior for, permite utilizar oscilações de frequências maiores, se o tamanho for igual a taxa de amostragem, a menor frequência possível será de 1 Hz.  
* TABLE_AVERAGE: Na prática é o valor constante e fixo de atraso chamado de k, em torno do qual a oscilação acontece.  
* TABLE_WIDTH: Amplitude da oscilação, quanto maior, maiores serão as variações de atraso e amplitude.  
* TABLE_MAX: Valor máximo de atraso, calculado pelo próprio script, para evitar acessos fora da array e sons desconfortáveis.  
* A: Peso da entrada não alterada.  
* B: Peso da entrada com atraso fixo.  
* C: Peso da entrada com atraso variável.  
* TABLE_STEP: Aumentar esse número aumenta a frequência de variação do atraso (se 3, a frequência é 3 vezes a presente na lookup table).  
* AMP_STEP: Aumentar esse número aumenta a frequência de variação da amplitude (se 8, a frequência é 8 vezes a presente na lookup table).  
* M = 0.7: Aumentar esse número torna a oscilação mais próxima de uma senóide (peso do seno na média móvel).  
* N = 0.3: Aumentar esse número suaviza a oscilação (Peso da entrada anterior da lookup table na média móvel).  

# Referências adicionais

* [1. Digital Guitar Effects Unit and Amplifier](https://digitalcommons.calpoly.edu/eesp/179/ "Digital Guitar Effects Unit and Amplifier")  
* [2. Implementation of digital audio effects for electric guitar on DSP platform](https://ieeexplore.ieee.org/abstract/document/6143741 "Implementation of digital audio effects for electric guitar on DSP platform")  