O kit eZdsp5502 conta com um display OLED de 96x16 pixels, que permite o usuário exibir imagens (Ex: informações de algum processo, mensagens de debug, etc...).
Para comunicação entre o DSP e o controlador do display (SSD1306), é utilizado o barramento I2C, sendo o endereço 0x3C pertencente ao controlador do display.

![Display OLED](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/i2c_oled.png)

### **INICIANDO UM PROJETO COM DISPLAY**



Para iniciarmos o uso do display, precisamos adicionar os seguintes headers e das seguintes informações:
# 
***
**HEADERS:**
1. ezdsp5502.h
2. ezdsp5502_i2c.h
3. ezdsp5502_gpio.h
4. csl_gpio.h

# **INFOS:**
 1. Nosso display tem 96 x 16 pixels e o controlador SSD1306 aceita até 128 x 64 pixels. O primeiro pixel da linha do display está conectado a 32a (trigésima-segunda, considerando começo em índice 0) saída do controlador, ou seja, o nosso pixel[0] será a coluna[32] no controlador. Quanto as linhas, elas começam no índice 0 e se estendem até o índice 15 (ou seja, 16 faixas de 96 pixels). Isso é importante ser informado, pois o controlador divide seus 64 pixels verticais em 8 páginas (PAGE[0] .. PAGE[7]), e no nosso caso, teremos acesso somente às páginas 0 e 1. 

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
                Int16 EZDSP5502_I2C_write( Uint16 i2c_addr, Uint16* data, Uint16 len) : Manda os "len" bytes de dados apontados por *data para o endereço i2c_addr o controlador do display;

### -------> ezdsp5502_gpio.h:
                Int16 EZDSP5502_GPIO_init( Uint32 gpSel ): Inicializa o grupo de portas GPIO;
                Int16 EZDSP5502_GPIO_setDirection( Uint32 gpSel, Uint16 gpDirection ): Determina a direção de funcionamento das portas GPIO (input, output)
                Int16 EZDSP5502_GPIO_setOutput( Uint32 gpSel, Uint16 output ): Seta o valor digital de uma dada porta configurada como OUTPUT;
                Int16 EZDSP5502_GPIO_getInput( Uint32 gpSel ): Lê o valor em uma porta configurada como INPUT;
### -------> csl_gpio.h: 
                Este header irá referenciar o header "csl_gpio5502.h", que contém as configurações/#DEFINES dos pinos de GPIO e funções de inicialização/ uso das portas de GPIO. As funções de GPIO declaradas anteriormente também referenciam este arquivo.




É importante lembrar que você deve referenciar estes headers, ou a pasta onde eles estão, nas configurações do seu projeto, bem como os arquivos de biblioteca (extensão .lib).

Tendo feito isto, começaremos a codificação:

![](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/header_display.png)

Definimos duas funções básicas para enviar os bytes de comandos/dados: 
  1. **osd9616_send(Uint16 comdat , Uint16 data) :** envia um byte de controle, informando se é comando ou dado, e mais um byte de carga (qual comando/ dado).
  2. **osd9616_multiSend(Uint16 * data , Uint16 len) :** envia 'len' bytes (incluindo o byte de controle) de uma única vez.

Agora, é necessário acionar o controlador do display, assim como configurá-lo.

-> Primeiro, habilitaremos a porta 1 do GPIO I2C, pois, a alimentação do display é ligada neste pino (veja datasheet).

```C
    EZDSP5502_GPIO_Init(GPIO_GPIO_PIN1); //Inicializa GPIO
    EZDSP5502_GPIO_setDirection(GPIO_GPIO_PIN1, GPIO_GPIO_PIN1_OUTPUT); //Habilita o pino 1 como saída;
    EZDSP5502_GPIO_setOutput(GPIO_GPIO_PIN1 ,1); //Põe o pino 1 em HIGH
```
Com a parte de alimentação acionada, configuramos os modos de endereçamento e exibição da tela.
É importante ressaltar que, para qualquer informação enviada, temos de enviar um byte que informe se a informação a ser mandada será um comando ou dado para a memória de vídeo. Para comandos utilizamos o byte "0x00"; para dados utilizamos o byte "0x40" (Ver no datasheet SSD1306 a parte de "I2C Write Bus", pág. 21);
 
A tabela dos comandos e seus respectivos códigos se encontra na página 30 do * datasheet * do SSD1306.

Em seguida, desativaremos o modo *scroll* e trocaremos a forma de endereçamento para **Modo Horizontal** (veja no datasheet do controlador):
```C
    Uint16 cmd[5];  //Array p/ armazenar bytes de comandos
    osd9616_send(0x00, 0x2E); //Desativa scroll
    
    cmd[0] = 0x0000;
    cmd[1] = 0x20;  //Alterar modo de endereçamento da imagem
    cmd[2] = 0x00 & 0x00FF;   //setar modo horizontal
    osd9616_multiSend(cmd,3);
```

#### **Modo de endereçamento horizontal** 
![](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/horizontal.png)



Informaremos em qual coluna deve começar e qual deve terminar, além das páginas inicial e final; configuração de linha inicial; ajuste de contraste, ativar modo piscante: 
```C
 //Comando para setar coluna de início e de fim;
    cmd[0] = 0x0000; //Byte de controle (estamos enviando um comando)
    cmd[1] = 0x21;  // Alterar as colunas inicial e final
    cmd[2] = 0x0020; //Começa na coluna 32
    cmd[3] = 0x7F; //Termina na coluna 127  --> 127 - 32 = 95 (índice final --> [0]..[95])
    osd9616_multiSend(cmd,4); //setar coluna de inicio do modo horizontal

    //Setar páginas inicial e final para modo horizontal;
    cmd[0] = 0x0000; //Comando
    cmd[1] = 0x22; //alterar páginas inicial e final
    cmd[2] = 0x00; //Código da pág.inicial
    cmd[3] = 0x01; //Cód. da pág.final
    osd9616_multiSend(cmd,4);

    osd9616_send(0x00,0x40); //Linha de começo na 1a execução; (setamos a linha 0 na página 0)
   
    // Set contrast control register
    cmd[0] = 0x0000;
    cmd[1] = 0x81;
    cmd[2] = 0x7F;
    osd9616_multiSend( cmd, 3 ); //Envia configuração do display(contraste)

    osd9616_send(0x00,0xA0); //  Remapeia a coluna[0] para a posição 0 ( é possível inverter essa ordem)
    osd9616_send(0x00,0xA6); // Configura display para modo normal (modo normal -> pixel acionado = 1 ; modo invertido -> pixel acionado = 0);

    //Alterar para modo piscante
    cmd[0] = 0x0000;
    cmd[1] = 0x23;
    cmd[2] = 0x30;
    osd9616_multiSend(cmd, 3);
```
Além destas configurações, precisamos definir o clock de atualização do display, tempo de carga do conversor DC-DC que alimenta o display:

```C
    // Determinar valor do multiplexador de clock (veja fórmula de cálculo do Display CLOCK (DCLK) na página 23)
    cmd[0] = 0x0000;
    cmd[1] = 0xA8; 
    cmd[2] = 0x0F; //Valor escolhido de 15 (menor valor possível == maior clock)
    osd9616_multiSend( cmd, 3 );
    
    //Altera o offset de coluna para 0 (não há offset)
    osd9616_send(0x00,0xd3); // Request display offset change and the new value (both send commands)
    osd9616_send(0x00,0x00); // -> new offset value
    
    //Altera a razão de clock para o valor máximo
    osd9616_send(0x00,0xD5); // Request display clock divide ratio/oscillator frequency change,
    osd9616_send(0x00,0xF0); // in this case, using maximum frequency allowed by the display;

    // Set pre-charge period
    cmd[0] = 0x0000;
    cmd[1] = 0xd9;
    cmd[2] = 0x22;
    osd9616_multiSend( cmd, 3 );


    // Ajusta a configuração de hardware dos pinos (neste caso, configuração padrão -> pino_0 == coluna[0] , etc...)
    cmd[0] = 0x0000;
    cmd[1] = 0xDA;
    cmd[2] = 0x02;
    osd9616_multiSend( cmd, 3 );


    osd9616_send(0x00,0xDB); // Atribui valor de referência para o nível HIGH do COM Signal
    osd9616_send(0x00,0x49); // 0.83*vref (83% do valor de referência)


    // Aciona conversor DC-DC necessário para o funcionamento do display
    cmd[0] = 0x0000;
    cmd[1] = 0x8D;   //Request for Charge-pump option
    cmd[2] = 0x14; //Enables Charge pump (DC-DC Converter)
    osd9616_multiSend( cmd, 3 );

    osd9616_send(0x00,0xAF); // Liga o painel
```

Agora que configuramos o display, podemos (**FINALMENTE**) enviar os dados e exibir imagens!!!!!! 
No trecho abaixo, temos um código que manda 192 bytes de zeros (192 = 96 * 2 paginas), que tem como finalidade "limpar a tela". Em seguida, exibimos cada um dos 192 bytes de comandos[192], sendo que estes 192 bytes formam a logo da banda Megadeth. 

```C
         Uint16 i;
	 for(i = 0; i < 192; i++){
	        osd9616_send(0x40,0x00); //Limpa a tela (lembre-se que o segment0 começa na posição 32;
	     }
	 EZDSP5502_waitusec(100000);
	 /////////////////////////////

         //Mapa de bytes do logo da banda Megadeth 
	 char comandos[192] = {0x0, 0x0, 0x0, 0x0, 0x4, 0x4, 0x4, 0xfc, 0xfc, 0xfc, 0xf4, 0xe0, 0xc0, 0xe0, 0xf4, 0xfc, 0xfc, 0xfc, 0xc, 0x1c, 0xfc, 0xf8, 0xf8, 0x58, 0x58, 0x58, 0x18, 0x98, 0x0, 0x18, 0xf8, 0xf8, 0x18, 0x18, 0x18, 0xd8, 0xd8, 0x0, 0x0, 0x0, 0xc0, 0xe8, 0xf8, 0xf8, 0xf8, 0xc0, 0x80, 0x0, 0x0, 0x8, 0xf8, 0xf8, 0x18, 0x18, 0x18, 0xb8, 0xf0, 0xf0, 0x0, 0xf8, 0xf8, 0xf8, 0xf8, 0x78, 0x58, 0x58, 0x18, 0x80, 0x30, 0x18, 0x18, 0xf8, 0xf8, 0xf8, 0x18, 0x1c, 0x1c, 0xc, 0x7c, 0xfc, 0xfc, 0x64, 0x60, 0x60, 0x60, 0x60, 0xf4, 0xfc, 0xfc, 0xc, 0x4, 0x4, 0x4, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x40, 0x60, 0x30, 0x30, 0x3f, 0x1f, 0x1f, 0x9, 0xb, 0x7, 0x3, 0x5, 0x7, 0x7, 0x7, 0x4, 0x2, 0x3, 0x3, 0x3, 0x3, 0x3, 0x3, 0x7, 0x3, 0x0, 0x3, 0x3, 0x3, 0x3, 0x3, 0x3, 0x3, 0x7, 0x6, 0x2, 0x3, 0x3, 0x3, 0x1, 0x1, 0x3, 0x3, 0x3, 0x2, 0x0, 0x2, 0x3, 0x3, 0x3, 0x3, 0x3, 0x3, 0x3, 0x1, 0x0, 0x3, 0x3, 0x3, 0x3, 0x3, 0x3, 0x7, 0x7, 0x1, 0x0, 0x0, 0x2, 0x3, 0x3, 0x3, 0x2, 0x0, 0x0, 0x0, 0x4, 0x7, 0x7, 0x4, 0x0, 0x0, 0x0, 0x8, 0x1f, 0x1f, 0x3f, 0x38, 0x30, 0x20, 0x0, 0x0, 0x0, 0x0};

	 Uint16 x;
	 for (x = 0; x < 192; x++){
	     osd9616_send(0x40,comandos[x]);
	 }
```
## **Resultado** **final**
![ ](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/Display.jpeg)


Dentro deste repositório existe o código-fonte do programa "bitmap_reader_v2.cpp" , escrito em C++ (C++ 98) e compilado com o GNU/G++ versão 5.4.0, onde o usuário pode extrair o mapa de bits de qualquer imagem no formato Bitmap (versão Windows), desde que a imagem tenha 96x16 pixels e utilize o padrão de cores RGB e sem compactação. Arquivos bitmap com padrão de cores Grayscale ainda não funcionam.
## Como utilizar o programinha para extrair imagens?
 1. Você precisa de uma imagem 96x16 RGB em Bitmap. 
 2. renomeie essa imagem para "bittest.bmp" e coloque-a na mesma pasta do programa. 
 3. execute o programa e aguarde sua finalização. 
 4. Caso não exiba mensagem de erro, feche o programa e procure o arquivo "saida.txt" no mesmo diretório do executável do programa. Se for exibida mensagem de erro, apague (caso tenha) o arquivo "saida.txt", pois muito provavelmente este arquivo estará com uma estrutura errônea. Em seguida, reexecute o programa. 
 5. Extraia os trechos de código que estão dentro do arquivo "saida.txt" e coloque-os dentro de seu código-fonte do DSP. Observe que, caso já tenha feito esse processo anteriormente, só será necessário copiar os valores do array "comandos[192] =... " para seu código (este array contém as informações dos pixels de sua imagem
 6. Caso desejar, você pode alterar o valor da cor-limite no "#define COLOR_LIMIT " antes de compilar seu binário, assim como adicionar/remover/otimizar as funcionalidades deste programa.

***
