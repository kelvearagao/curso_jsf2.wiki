## Intalação do JDK 7
Para instalar o JDK 7 é utilizar o repositório ppa criado pelo pessoal do Web Upd8. Abra um terminal com o atalho CTRL+ALT+T e execute os seguites comandos.
Adicione o repositório do Web Upd8.

    sudo add-apt-repository ppa:webupd8team/java

Atualize a lista de pacotes disponíveis.

    sudo apt-get update

Finalmente, instale o pacote do JDK 7.

    sudo apt-get install oracle-java7-installer

Para verificar se a instalação funcionou, verifique a versão do JDK com o seguinte comando.

    java -version

Você também pode verificar a versão do compilador.

    javac -version


## Instalação do servidor tomcat
Baixar tomcate a partir da url:

    archive.apache.org/dist/tomcat/tomcat-7/v7.0.26/bin/apache-tomcat-7.0.26.zip

Ir na pasta bin e digitar o comando:

    chmod +x *.sh

Dessa maneira, esses arquivos poderão ser executados.
Para iniciar o servidor digite o comando:

    ./startup.sh

Acessar a url:

    http://localhost:8080/