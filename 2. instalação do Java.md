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