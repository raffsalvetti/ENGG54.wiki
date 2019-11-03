# Filtro Fuzz ou Distorção (Overdrive)
***

A forma mais prática para criar um filtro de distorção é cortar ou clipar a amplitude do sinal de saída. No domínio analógico isso pode ser feito usando restritores e diodos. No domínio digital, isso é realizado através de um overflow aplicado da saída do filtro.  
O overflow acontece quando valor do sinal é maior que o valor permitido pelo tipo de dado usado. Normalmente o overflow não é desejado e é evitado no design do projeto de processamento digital de sinais. 

O filtro foi implementado no MATLAB, da seguinte maneira:  

    [x,Fs] = audioread('./sample2.wav'); 
    a = 10;
    m = 0.15;

    y = x(:,1);  
    x = y;

    for i=1:length(x)  
        q = x(i)/abs(x(i));
        y(i) = q*(1-exp(a*(q*x(i))));
        y(i) = m * y(i) + (1 - m) * x(i);
    end

    sound(y,Fs);

No DSP o codigo foi modificado da seguinte forma:  

    Int16 filtro1(const Int16 *input, Int16 sample) {
        float alpha = 10; 
        float mix = 0.15; 
        Int16 q = input[sample] / abs( input[sample] );
        q = q * ( 1 - exp( alpha * ( q * input[sample] ) ) );
        return mix * q + (1 - mix) * input[sample];
    }

Na função os parâmetros de operação do filtro são dados por **alpha** e **mix**, que controlam o **nível de distorção** e a **proporção mistura dos sinais** (distorcido e original) respectivamente.
 - **alpha** é um escalar que é multiplicado ao sinal para dar amplitude ao sinal (distorção)
 - **mix** também é um escalar que multiplica ambos os sinais de forma invertida, possibilitando dosar a interferência (peso) de cada componente no sinal de saída.
O código do programa pode ser encontrado [aqui](https://github.com/raffsalvetti/ENGG54/tree/master/filtros_desenvolvidos/overdrive)