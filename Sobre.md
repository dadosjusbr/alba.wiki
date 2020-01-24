# Alba
## Sistema de Orquestração de Execuções DadosJusBR



> Olá! Me chamo Alba. Semelhante a maestrina brasileira [Alba Bomfim](https://www.albabomfim.com/).
Maestrina é o nome que se dá para as mulheres regentes de orquestras. Elas são responsáveis por liderar e coordenar as atividades musicais do grupo de forma a garantir a sua harmonia e bom funcionamento. Semelhante a mim! Com todos esses coletores executando sempre que necessário as etapas para a libertação de dados do sistema de justiça brasileiro.

Diante da complexidade no acompanhamento das remunerações dos servidores e membros do Judiciário e Ministério Público, surgiu o DadosJusBR - uma plataforma que monitora e consolida continuamente dados do Sistema de Justiça Brasileiro. A plataforma está estruturada em scripts que realizam as atividades de:
* Coleta: Etapa responsável por encontrar, fazer o download dos arquivos e consolidar/traduzir as informações para um formato único do DadosJusBr. Cada coletor é responsável por um determinado órgão e recebe como parâmetro um mês/ano e o identificador do órgão
* Validação: Responsável por fazer validações nos dados de acordo a cada contexto;
* Empacotamento: Responsável por padronizar os dados no formato de datapackages;
* Armazenamento: Responsável por armazenar os dados extraídos, além de versionar também os artefatos baixados e gerados durante a coleta; 

A execução e manutenção dessas atividades se torna uma tarefa complexa à medida que crescem o número de coletores. Sendo assim, o objetivo desse projeto é construir uma ferramenta para escalonamento e orquestração de atividades, visando a automatização de processos do DadosJusBR. A função principal da ferramenta é gerenciar o processo de libertação contínua de dados de remuneração do sistema de justiça brasileiro, que inclui as etapas de coleta, validação, empacotamento e armazenamento de informações.
