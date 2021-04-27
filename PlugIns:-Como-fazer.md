#### Os PlugIns nada mais são do que DLLs .NET que implementam interfaces definidas nas bibliotecas do Informativus.
Basicamente, para implementar um PlugIn, é necessário:
1. Criar um projeto: Class Library:
   1. Framework mínimo: v4.7.2;
1. Criar uma classe:
   1. Decorar com um atributo;
   1. Implementar uma interface;
1. Compilar;
1. Acessar o menu do Informativus:
   1. PlugIns | Gerenciar Plugins | Carregar PlugIn;
1. Selecionar a sua DLL.

O Informativus irá copiar a sua DLL para a subpasta "PlugIns" presente no diretório de instalação.<br/>
Também é possível apenas copiar sua DLL para a pasta "PlugIns".

**Para detalhes sobre cada _EntryPoint_ disponível, acesse o menu lateral.**<br/>
Exemplos básicos de PlugIns podem ser vistos [neste link](https://github.com/wilsade/Informativus/tree/master/ExemploPlugIns).