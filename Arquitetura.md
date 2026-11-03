
# Arquitetura

## Como o MyLog funciona por dentro?

O MyLog utiliza uma arquitetura baseada na separação de responsabilidades.

Isso significa que cada classe possui uma função específica dentro do framework. Essa organização facilita a manutenção do código, permite reutilizar funcionalidades e torna o projeto mais simples de compreender.

A classe `MyLog` funciona como o ponto de entrada da ferramenta. A partir dela, o usuário pode registrar informações ou consultar os registros existentes.

Internamente, o framework utiliza duas classes principais: `Logger` e `Analyzer`.

## Organização da arquitetura

O framework pode ser dividido em três componentes principais:

### MyLog

É a classe principal do framework.

Ela funciona como uma interface entre o desenvolvedor e as funcionalidades da ferramenta. É responsável por receber as solicitações de registro e análise, além de centralizar as configurações do framework.

### Logger

É responsável pelo registro das mensagens.

Recebe as informações encaminhadas pela classe `MyLog` e realiza o armazenamento dos registros em arquivos.

### Analyzer

É responsável pela análise dos registros armazenados.

Permite consultar os arquivos de log e realizar filtros de acordo com os critérios definidos pelo usuário.

## Esquema de funcionamento

O funcionamento geral do framework pode ser representado pelo seguinte esquema:

```mermaid
flowchart TD
    A[Aplicação PHP] --> B[MyLog]

    B --> C[Logger]
    B --> D[Analyzer]

    C --> E[Arquivos de Log JSON]
    E --> D

    D --> F[Registros Filtrados]
```

A aplicação utiliza a classe `MyLog` para acessar o framework.

Quando uma mensagem precisa ser registrada, a solicitação é encaminhada ao `Logger`, que realiza o armazenamento em arquivos.

Quando o desenvolvedor deseja consultar informações, a classe `MyLog` utiliza o `Analyzer`, que lê os registros existentes e retorna os resultados da análise.

## Conceitos principais

### Separação de responsabilidades

Cada classe possui uma responsabilidade específica.

A classe `MyLog` centraliza o acesso ao framework, enquanto `Logger` e `Analyzer` realizam tarefas distintas.

Essa divisão evita que todas as funcionalidades fiquem concentradas em uma única classe.

### Reutilização de código

O framework pode ser utilizado em diferentes aplicações PHP.

Em vez de desenvolver um sistema de registro de logs para cada projeto, o desenvolvedor pode reutilizar o MyLog e suas funcionalidades.

### Organização e análise de dados

Os registros são armazenados em um formato estruturado, permitindo que sejam consultados posteriormente.

A separação entre registro e análise facilita a organização dos dados e permite que as informações sejam utilizadas para acompanhar o comportamento das aplicações.

## Conclusão

O MyLog apresenta uma estrutura simples, organizada e reutilizável.

Sua arquitetura permite separar o registro de informações da análise dos dados, oferecendo uma solução que pode ser integrada a diferentes aplicações PHP.