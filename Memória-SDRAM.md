Synchronous dynamic random-access memory (memória de acesso aleatório dinâmica síncrona, SDRAM) é uma memória de acesso dinâmico randômico (DRAM) que é sincronizada com o barramento do sistema ou, mais precisamente, com a transição de subida do clock da placa-mãe. Permite uma operação mais justa com a CPU pois a CPU saberá exatamente quando os dados estarão disponíveis.
Ao analisar o código obtido pelo fabricante da placa TMS320C5502 eZdsp foi observado, que o código relacionado a memória SDRAM não estava demonstrando se a memória estava de fato funcionando, pois um trecho do código não respondia adequadamente após compilado.
O trecho abaixo retirado do arquivo main.c mostra que após executado o programa, deveria ao final mostrar uma mensagem erro ou teste executado com sucesso, mas por uma razão ou outra esse trecho não está sendo executada e logo não obtemos confirmação alguma por parte do código.

```C
if ( TestFail != 0 )
    {
        /* Print error message */
        printf( "     FAIL... error code %d... quitting\n", TestFail );
    }
    else
    {
        /* Print pass message */
        printf( "    PASS\n" );
        printf( "\n***ALL Tests Passed***\n" );
    }
```

Devido a essa situação, foram analisadas outras formas de como deveríamos solucionar este problema e após algumas tentativas chegamos a uma solução simples mas muito eficaz. Foram utilizados alguns trechos do código da função LED, com o intuito dos próprios LEDs da placa nos auxiliasse na confirmação de funcionamento do código, já que o código original de memória não estava funcionando. segue abaixo a modificação:

```C
#include "stdio.h"
#include "ezdsp5502.h"
#include "sdram_test.h"
#include "ezdsp5502_i2cgpio.h"

//extern Int16 sdram_test( );

int  TestFail    = (int)-1;   

void StopTest()
{
    //SW_BREAKPOINT;
    //EZDSP5502_waitusec(100000);
    return;
}

/*
 *
 *  main( )
 *
 */
void main( void )
{
    /* Initialize BSL */
    EZDSP5502_init( );

    EZDSP5502_I2CGPIO_configLine(  LED0, OUT );
    EZDSP5502_I2CGPIO_configLine(  LED1, OUT );
    EZDSP5502_I2CGPIO_writeLine(   LED0, LOW );
    EZDSP5502_I2CGPIO_writeLine(   LED1, LOW );
    /* Display test ID */
    printf( "\nTesting SDRAM...\n");

    /* Call test function */
    TestFail = sdram_test( );
    //TestFail = 171;
    printf( "    wtf1\n" );
    /* Check for test fail */
    if ( TestFail != 0 )
    {
        /* Print error message */
        printf( "     FAIL... error code %d... quitting\n", TestFail );
        EZDSP5502_I2CGPIO_writeLine(   LED0, HIGH );
    }
    else
    {
        /* Print pass message */
        printf( "    PASS\n" );
        printf( "\n***ALL Tests Passed***\n" );
        EZDSP5502_I2CGPIO_writeLine(   LED1, HIGH );
    }

    StopTest();
}
```

Para que de fato funcionasse esse artifício, tivemos que colocar a biblioteca da função LED, declarar cada função que seria executada e ao final incluir na função if as instruções de ligar diferentes LEDs para determinadas confirmações ou de erro ou de execução com sucesso.
Por fim, foram testadas essas novas instruções e foram obtidos os resultados com sucesso e além disso foi possível de fato comprovar que a memória está funcionando de maneira adequada.