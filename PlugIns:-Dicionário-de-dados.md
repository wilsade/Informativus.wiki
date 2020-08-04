#### Fornecer o dicionário de dados da tabela e seus campos
Segue abaixo os passos necessários para implementar este PlugIn:

* Crie um projeto Class Library, Framework 4.7.2;
* Adicione referência às DLLs;
  * WSP.Lib.dll;
  * Informativus.Comuns.dll;
* Crie uma classe qualquer:
  * public;
  * construtor sem parâmetros;
  * Decore com o atributo: WSP.Lib.PlugInIdentifier;
  * Implemente a interface: Informativus.Comuns.PlugIns.IInformativusDicionario;

**IMPORTANTE**: Apenas 1 (um) PlugIn de dicionário de dados é registrado.

Clique [aqui](https://github.com/wilsade/Informativus/blob/master/ExemploPlugIns/DicionarioDadosExample.cs) para ver um exemplo desta implementação.