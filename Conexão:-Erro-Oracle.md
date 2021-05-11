Caso não seja possível estabelecer conexão com a base Oracle, certifique-se de que:

1. A instância está ativa;
1. Você possui o [Client Oracle](https://www.oracle.com/br/database/technologies/instant-client/downloads.html) (x64 ou x86) compatível com seu S.O. (Sistema operacional);
    * Com o Client x64, **NÃO É NECESSÁRIO** executar o _Corflags_;
    * Caso o Client x64 não tenha um instalador:
        * Baixe o arquivo .zip;
        * Extraia para uma pasta qualquer;
        * Coloque esta pasta no _**Path**_ da máquina;
    * Se você possui o Client x86 instalado, é necessário executar o _Corflags_. Siga as orientações abaixo;

Se você já verificou os dois primeiros passos e, mesmo assim, é apresentada tela de erro abaixo...<br/>
![Erro Corflags](https://i.imgur.com/2T7aEQ4.png)

... talvez seja necessário executar o comando Corflags.
Para isso, siga os seguinte passos:

1. Certifique-se de que o Informativus **está fechado**;
1. Identifique onde está o executável **Corflags** em seu computador;
1. Copie o Corflags.exe para a pasta de instalação do Informativus; 
1. Abra o prompt de comando **como ADM**;
1. Execute a seguinte instrução:
   * `CorFlags.exe Informativus.exe /32BIT+`
   * Se o comando foi executado corretamente, a seguinte tela será apresentada:
![Corflags sucesso 01](https://i.imgur.com/E3WW0bc.png)
   * Se o comando apresentar a mensagem:
      * `corflags : error CF001 : Could not open file for writing`
      * Certifique-se de que os passos 1 e 4 foram seguidos corretamente;       
1. Abra o Informativus e tente fazer a conexão novamente;

Se o erro persistir, favor verificar se já existe [Issue](https://github.com/wilsade/Informativus/issues) sobre este assunto.
Caso ainda tenha problemas, favor abrir uma Issue para que possamos analisar.
