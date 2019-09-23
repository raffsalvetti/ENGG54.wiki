O kit eZdsp5502 conta com um display OLED de 96x16 pixels, que permite o usuário exibir imagens (Ex: informações de algum processo, mensagens de debug, etc...).
Para comunicação entre o DSP e o controlador do display (SSD1306), é utilizado o barramento I2C, sendo o endereço 0x3C pertencente ao controlador do display.

![Display OLED](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/i2c_oled.png)

### **INICIANDO UM PROJETO COM DISPLAY**

Para iniciarmos o uso do display, precisamos adicionar os seguintes headers:
* ezdsp5502.h
* ezdsp5502_i2c.h
* ezdsp5502_gpio.h
* csl_gpio.h

-> Os headers que começam com "ezdsp" são encontrados no site da Spectrum Digital, bem como alguns exemplos. O header "csl" é encontrado tanto no site da Spectrum Digital quanto no próprio site da Texas Instruments.

## Funções disponíveis:
 ### -------> ezdsp5502.h:
                Int16 EZDSP5502_init( ): Inicializa a placa (comunicação I2C, GPIO, etc...);
                void EZDSP5502_wait( Uint32 usec ): executa um laço FOR com o intuito de gerar um atraso na execução. O valor-limite deste laço é dado por *usec*;
                void EZDSP5502_waitusec( Uint32 usec ): Similar à função anterior, com uma multiplicação do atraso por 16;
### -------> ezdsp5502_i2c.h:
                Int16 EZDSP5502_I2C_init(): Inicializa o barramento I2C;
                Int16 EZDSP5502_I2C_close(): Desativa o barramento I2C;
                Int16 EZDSP5502_I2C_read( Uint16 i2c_addr, Uint16* data, Uint16 len );
                Int16 EZDSP5502_I2C_write( Uint16 i2c_addr, Uint16* data, Uint16 len) : Manda os *len* bytes de dados apontados por *data para o endereço i2c_addr o controlador do display;


É importante lembrar que você deve referenciar estes headers, ou a pasta onde eles estão, nas configurações do seu projeto, bem como os arquivos de biblioteca (extensão .lib).

Tendo feito isto, começaremos a codificação:

![](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/header_oled.png)

Agora, é necessário acionar o controlador do display, assim como configurá-lo.

-> Primeiro, habilitaremos a porta 1 do GPIO I2C, pois, a alimentação do display é ligada neste pino (veja datasheet).



O padrão utilizado no exemplo da Spectrum é com o preenchimento por página. Apesar disto, utilizaremos mais o preenchimento horizontal (similar ao utilizado no padrão **VGA** (Video Graphics Array).