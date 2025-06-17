8.4.6.3
* Suporte ao PostgreSQL;

8.4.5.7
* Otimização da consulta que lista os [campos de Chaves estrangeiras](https://github.com/wilsade/Informativus/issues/25);

8.4.5.4
* Suporte ao banco de dados: **SQLite**;
* Novo _EntryPoint_ para PlugIns:
  * [Menu de contexto](https://github.com/wilsade/Informativus/wiki/PlugIns:-Menu-para-editor-de-consultas) no Editor de consultas;
  * Correção de uso de NOLOCK em bancos Oracle na ([issue #23](https://github.com/wilsade/Informativus/issues/23)) geração de script de INSERT / UPDATE / DELETE;

8.4.4.x
* Otimização na [medição do tempo de execução de comandos SQL](https://github.com/wilsade/Informativus/issues/17) quando há parâmetros preenchidos dinamicamente;
* Ajuste na procura de texto no editor de consultas ([issue #20](https://github.com/wilsade/Informativus/issues/20));
* Aumentar o comprimento do DropDown de conexões ([issue #21](https://github.com/wilsade/Informativus/issues/21))

8.4.3.x
* Novos ícones;
* Mudar a ordem dos botões de execução de consultas;
* Parâmetro 'Cursor do topo' removido;
* Parâmetro para exibir ou não o número das linhas no editor de consultas;
* Poder definir cor de fundo para o editor e para a linha;

8.4.2.x
* Tela de busca incremental;

8.4.1.x
* Utilização de _Suite_ de componentes .NET;
* Novo _EntryPoint_ de Plugin ([ver documentação](https://github.com/wilsade/Informativus/wiki/PlugIns:-Bot%C3%A3o-no-Menu-principal));
* Mudança no Editor;
* Mudança no componente de Menu (Ribbon);
* Mudança da tela de conexão;
* Mudança no painel de tabelas;
* Mudança no armazenamento dos arquivos de configuração;
* Exibir os **segundos** de colunas **data/hora** na grid de resultado da consulta;
* Ajuste nos plugins de agrupamento ([ver issue](https://github.com/wilsade/Informativus/issues/2));
* Ajuste na leitura do arquivo TnsNames.ora ([ver issue](https://github.com/wilsade/Informativus/issues/13));
* Intellisense apapa todo o texto ao ser completado ([ver issue](https://github.com/wilsade/Informativus/issues/7));
* Alteração no PlugIn de geração de classe (ObjectItem);

8.3.1.5
* Ajuste de erro ao fechar conexão Oracle ([ver issue](https://github.com/wilsade/Informativus/issues/4)):
* Ajuste ao carregar dicionário de dados em Oracle ([ver issue](https://github.com/wilsade/Informativus/issues/3))

8.3.1.1
* Alteracao no Metadata:
  * Ajuste ao recuperar índices;
    * Usar o Include de índices;
    * Recuperar índices DESC;
  * Recuperar tabelas com schema;
  * Ajuste ao recuperar chaves estrangeiras;
* Usar dapper para o Metadata;
* Tratar schema:
  * Lista de tabelas;
  * Intellisense;
* Mudança de Framework: 4.7.2;
* Alterações internas para armazenar configurações diversas;
* Otimização da carga de Lista de tabelas; 