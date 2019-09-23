# Criação/Importação de um Projeto CCS
Após instalar e configurar o Code Composer Studio deve-se definir o local de trabalho(worksapace). Todos os projetos que se estiver trabalhando estarão lincados a este ambiente. É importante destacar que deve-se evitar diretórios com caracteres especiais. Outra observação fica pelo fato de por existir vários projetos de diferentes versões do CCS logo é recomendável  a criação de um novo projeto e adicionar os arquivos e bibliotecas separadamente.

## Criando um Projeto CCS:
![criação de um projeto css](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccsProjectdef.png)
## Configuração do Projeto:
![Configuração do projeto](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/cssConfigdef.png)
 
 Note que você deverá configurar também o "Linker command file" (arquivos com a extensão .cmd), pois poderá ocorrer problemas de memória de programa na gravação do código na placa ao utilizar-se o código gerado automaticamente (isso foi detectado nas versões v8 e v9 do CCS).
Nas imagens abaixo, você poderá visualizar como é estruturado o arquivo .cmd configurado de forma correta
 
![](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/cmd.png)
![](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/cmd2.png)