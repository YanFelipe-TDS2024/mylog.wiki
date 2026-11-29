# Arquitetura

## Como o MyLog funciona por dentro?

O MyLog utiliza o padrão arquitetural **Facade (Fachada)**, que consiste em oferecer um ponto de acesso centralizado para um conjunto de funcionalidades internas. Nesse framework, a classe `MyLog` desempenha esse papel, permitindo que o desenvolvedor utilize os recursos de registro e análise sem precisar interagir diretamente com todas as classes responsáveis por essas operações.

Para entender melhor, podemos comparar o MyLog com uma central de atendimento de uma empresa. O cliente realiza uma solicitação em um único lugar, e a central encaminha o pedido ao setor responsável. Da mesma forma, a aplicação utiliza a classe `MyLog`, que encaminha cada solicitação para a classe adequada: `Logger`, responsável pelo registro, ou `Analyzer`, responsável pela análise.

## Organização da arquitetura

O framework possui três classes principais:

### MyLog — Fachada

É a classe principal e o ponto de entrada do framework. Valida e centraliza as configurações, disponibiliza os métodos de registro (`log()`, `exception()` e um método para cada nível) e de análise (`filter()`, `countByLevel()` e `latest()`) e encaminha as solicitações para as classes responsáveis por cada operação. Também é nela que fica o método `registerHandlers()`, que direciona erros e exceções não tratados para o registro.

### Logger — Registro

É responsável por transformar as informações recebidas em registros estruturados no formato JSON e armazená-los em arquivos. Antes de gravar, substitui os marcadores `{chave}` da mensagem pelos valores do contexto. Também controla o tamanho dos arquivos e realiza sua rotação quando necessário.

### Analyzer — Análise

É responsável por consultar os arquivos de log armazenados no diretório configurado. Realiza a leitura dos registros, ordena-os cronologicamente e disponibiliza métodos para filtrá-los por nível de severidade, período e trecho da mensagem, contá-los por nível e obter os mais recentes.

## Esquema de funcionamento

O funcionamento geral do framework pode ser representado pelo seguinte esquema:

```mermaid
flowchart TD
    A[Aplicação PHP] --> B[MyLog - Facade]
    H[Erros e exceções não tratados] -->|registerHandlers| B
    R[relatorio.php] --> B

    B -->|Solicitação de registro| C[Logger]
    B -->|Solicitação de análise| D[Analyzer]

    C -->|Grava os registros| E[(Arquivos de Log JSON)]
    D -->|Lê os registros| E

    D --> F[Resultados da análise]
```

A aplicação utiliza a classe `MyLog` como ponto de acesso ao framework. Quando deseja registrar uma mensagem, a solicitação é encaminhada ao `Logger`, que realiza a gravação nos arquivos. Quando deseja consultar informações, a solicitação é encaminhada ao `Analyzer`, que acessa diretamente os arquivos armazenados, realiza a leitura e retorna os resultados. Erros e exceções não tratados, quando `registerHandlers()` está ativo, seguem o mesmo caminho de um registro comum.

Dessa maneira, as duas classes trabalham de forma independente, utilizando os mesmos arquivos como meio de armazenamento e consulta.

## Conceitos principais do funcionamento

### 1. Centralização com o padrão Facade

O padrão Facade é o principal conceito arquitetural do MyLog. Em vez de exigir que a aplicação conheça e utilize diretamente as classes `Logger` e `Analyzer`, a classe `MyLog` oferece uma interface simplificada para acessar suas funcionalidades.

Isso torna a utilização do framework mais prática, pois o desenvolvedor precisa conhecer principalmente uma única classe para realizar as operações disponíveis.

### 2. Armazenamento estruturado em JSON

Cada mensagem registrada é transformada em um objeto JSON contendo informações padronizadas: data e horário, nível de severidade, mensagem e contexto adicional. Cada objeto ocupa uma linha do arquivo (formato conhecido como *JSON Lines*).

Esse formato permite armazenar diferentes tipos de informações de maneira organizada, facilitando a leitura e a análise posterior dos registros. Como cada registro é independente, uma linha corrompida não impede a leitura das demais.

### 3. Rotação e controle de arquivos

O framework possui um mecanismo para controlar o tamanho dos arquivos de log. Quando um novo registro ultrapassa o limite configurado, o arquivo atual é renomeado e recebe um novo índice numérico, enquanto a gravação continua em um novo arquivo. O índice `1` identifica sempre o arquivo atual do dia.

Além disso, o `Logger` utiliza bloqueios de arquivos durante a escrita, reduzindo o risco de conflitos quando diferentes operações tentam registrar informações simultaneamente.

### 4. Contexto e interpolação

Além da mensagem, cada registro pode carregar um contexto, que é um array associativo com informações complementares. Marcadores no formato `{chave}` presentes na mensagem são substituídos pelos valores correspondentes do contexto, o que permite escrever mensagens legíveis sem concatenar textos manualmente.

### 5. Captura automática de erros

Por meio do método `registerHandlers()`, o framework utiliza os mecanismos nativos do PHP para interceptar exceções não tratadas e erros não fatais, como avisos e notices. Esses eventos são registrados automaticamente, respeitando as configurações de exibição de erros do PHP (erros suprimidos com `@` são ignorados). Erros fatais, como falhas de sintaxe, não podem ser interceptados por esse mecanismo.

### 6. Análise por critérios combináveis

O método `filter()` recebe um array de critérios (`level`, `from`, `to` e `search`). Cada registro só é retornado se atender a todos os critérios informados, o que permite consultas como "erros de hoje que contenham determinada palavra". Os registros são lidos de todos os arquivos e ordenados pela data antes da filtragem.

## Conclusão

A arquitetura do MyLog combina o padrão Facade com a divisão das funcionalidades de registro e análise em classes específicas. Essa organização permite centralizar o acesso ao framework, manter os arquivos estruturados e facilitar a consulta das informações armazenadas.

Com isso, o MyLog oferece uma solução simples e reutilizável para o monitoramento de aplicações PHP.