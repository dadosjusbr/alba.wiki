Esperamos como resultado do projeto uma sistema formado pelos seguintes módulos:

### Interface WEB

Aplicação a ser embutida no portal do DadosJusBR. Ela deverá apresentar as informações referente aos coletores disponíveis e resultados de suas execuções. Essa interface será alimentada pela API.

### API

Módulo que a partir de uma consulta retorna informações relacionadas aos coletores disponíveis e os resultados de suas execuções.

### CLI - Interface de linha de comando

Módulo que interage com o servidor e permite:
- Adicionar e atualizar os metadados dos coletores;
- Consultar informações sobre os coletores;
- Iniciar o processo coleta;
- Consultar informações sobre os status e os resultados da coleta;
- Gerenciar configurações sobre a coleta automática a partir de uma periodicidade informada.

### Servidor

Módulo que gerencia os processos de coleta, validação, empacotamento, armazenamento e notificação, além de realizar a persistência e consulta no banco de dados. Também é responsável por aplicar a heurística de escalonamento e priorização de execuções, e ao receber informações sobre um novo coletor deverá executá-lo de forma histórica, a partir das configurações indicadas.

### Banco de dados
Responsável por armazenar informações como metadados dos coletores, status de execução e resultados do processo de libertação de dados.
