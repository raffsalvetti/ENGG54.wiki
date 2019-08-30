Baixe no site da Texas Instruments a última versão do Code Composer Studio para Linux (v9 quando esse manual foi escrito). [Link para a página de downloads](http://software-dl.ti.com/ccs/esd/documents/ccs_downloads.html)  
Só existe a versão para sistemas operacionais de 64bits.  
É necessário instalar as seguintes dependências: libusb e gconf2  
Para Ubuntu 18.04 isso pode ser feito através do comando:  
`apt install -y libusb-1.0-0 gconf2`  
O arquivo baixado é um compactado do tipo tar.gz, na ocasião em que foi feito este manual o pacote se chamava  **CCS9.1.0.00010_linux-x64.tar.gz** e pode ser descompactado com o comando:  
`tar -xf CCS9.1.0.00010_linux-x64.tar.gz`  
que gera um diretório chamado **CCS9.1.0.00010_linux-x64**.  
Para iniciar o instalador use o comando  
`CCS9.1.0.00010_linux-x64/ccs_setup_linux64_9.1.0.00010.bin`  
se desejar instalar numa pasta de sistema como `/opt/ti/ccs`, use o comando  
`sudo CCS9.1.0.00010_linux-x64/ccs_setup_linux64_9.1.0.00010.bin`  
  
O processo de instalação é intuitivo e pode ser acompanhado com as seguintes imagens.  
As marcas vermelhas indicam interação.  
***
![Passo 1](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccs_inst1.jpg)  
### Aceite os termos de uso e clique em next.
***
![Passo 2](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccs_inst2.jpg)  
### Selecione um local para instalar o CCS. Na imagem é mostrado um caminho no diretório de um usuário porem também pode ser instalado num diretório de sistema como `/opt/ti/ccs910`
***
![Passo 3](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccs_inst3.jpg) 
### Seleção da família do produto. Selecione C55X.
***
![Passo 4](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccs_inst4.jpg)  
### Aviso de que alguns kits não são suportados pelo Ubuntu.
***
![Passo 5](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccs_inst5.jpg)  
### Seleção de depurador.
***
![Passo 6](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccs_inst6.jpg) 
### Aguarde a conclusão do processo e execute o css usando o comando `/home/usuario/ti/ccs910/ccs/eclipse/eclipse` ou `[caminho que você escolheu]/css/eclipse/eclipse` 
***
![Passo 7](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccs_inst7.jpg)  
### Acessar App Center para instalar o compilador.
***
![Passo 8](https://github.com/raffsalvetti/ENGG54/blob/master/manual/imagens/ccs_inst8.jpg)  
### Seleção e instalação do compilador para o Kit.
***
Após a instalação você pode querer adicionar o CSS à sua lista de aplicativos (menu de aplicativos do sistema).  
Para isso, crie um arquivo chamado ccs9.desktop em /home/$USER/.local/share/applications com o seguinte conteúdo:  
<pre><code>
    [Desktop Entry]  
    Type=Application  
    Version=0.9.4  
    Name=Code Composer Studio 9.1.0 (CCS)  
    Comment=Code Composer Studio 9.1.0  
    Icon=/opt/ti/ccs910/ccs/doc/ccs.png  
    Exec=/opt/ti/ccs910/ccs/eclipse/ccstudio  
    Terminal=false
</code></pre>