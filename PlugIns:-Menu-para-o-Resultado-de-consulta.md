#### Fornecer menu de contexto para o resultado de consulta
Segue abaixo os passos necessários para implementar este PlugIn:

* Crie um projeto Class Library, Framework 4.7.2;
* Adicione referência à DLL;
  * WSP.Lib.dll;
* Crie uma classe qualquer:
  * public;
  * construtor sem parâmetros;
  * Decore com o atributo: WSP.Lib.PlugInIdentifier;
  * Implemente a interface: WSP.Lib.IWSPDataSourceQueryResult;

Clique [aqui](https://github.com/wilsade/Informativus/blob/master/ExemploPlugIns/ResultadoQueryExample.cs) para ver um exemplo desta implementação.