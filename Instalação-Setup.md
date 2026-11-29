# Instalação e Setup

## Requisitos necessários

O MyLog foi desenvolvido utilizando PHP e recursos nativos da linguagem. Por isso, sua instalação não exige gerenciadores de dependências ou bibliotecas externas.

Para utilizar o framework, é necessário possuir:

- **PHP 7.4 ou superior:** versão mínima compatível com os recursos utilizados no código.
- **Editor de código:** recomenda-se o Visual Studio Code ou outro editor de preferência.
- **Terminal:** para executar os comandos e os scripts PHP.
- **Servidor PHP:** pode ser utilizado o servidor interno do próprio PHP ou outro ambiente de desenvolvimento, como XAMPP. Ele é necessário apenas para visualizar a página de relatório pelo navegador.

Não é necessário instalar Node.js, Composer ou qualquer pacote adicional.

## Passo a passo da instalação

### Passo 1 – Verificar o PHP

Abra o terminal e execute:

```bash
php -v
```

Esse comando verifica se o PHP está instalado e apresenta sua versão. Caso o comando não seja reconhecido, será necessário instalar o PHP ou configurar seu caminho nas variáveis de ambiente do sistema.

### Passo 2 – Obter o projeto

Baixe ou clone o repositório do MyLog para o computador.

Caso utilize Git, execute:

```bash
git clone URL_DO_REPOSITORIO
```

Substitua `URL_DO_REPOSITORIO` pelo endereço do repositório do projeto.

### Passo 3 – Verificar a estrutura dos arquivos

O projeto deve manter a seguinte organização:

```text
MyLog/
│
├── MyLog.php
├── teste.php
├── relatorio.php
│
├── App/
│   └── Utils/
│       ├── Logger.php
│       └── Analyzer.php
│
└── logs/
```

A classe principal `MyLog` utiliza os arquivos `Logger.php` e `Analyzer.php`, responsáveis pelas operações internas do framework. Os arquivos `teste.php` e `relatorio.php` são exemplos de uso e não fazem parte do núcleo do framework. A pasta `logs/` é onde os registros serão gravados.

### Passo 4 – Preparar o diretório de armazenamento

Escolha um diretório para armazenar os arquivos de log. Ele pode ser criado automaticamente pelo próprio framework, desde que o usuário possua permissão para criar diretórios no local escolhido.

Por exemplo, será utilizado um diretório chamado `logs` na raiz do projeto.

### Passo 5 – Testar a instalação

Crie um arquivo chamado `exemplo.php` na raiz do projeto e adicione:

```php
<?php

require_once __DIR__ . '/MyLog.php';

$log = new MyLog(__DIR__ . '/logs');

$log->info('MyLog instalado com sucesso!');

echo 'Framework funcionando!';
```

Execute o arquivo pelo terminal:

```bash
php exemplo.php
```

Se tudo estiver configurado corretamente, será exibida a mensagem:

```text
Framework funcionando!
```

Além disso, será criado o diretório `logs`, contendo o arquivo de registro correspondente ao dia da execução.

> O projeto já traz um arquivo `teste.php` com uma demonstração completa dos recursos. Ele é explicado no [[Tutorial Prático](https://claude.ai/chat/Tutorial-Pr%C3%A1tico)](Tutorial-Prático).

### Passo 6 – Abrir o relatório (opcional)

Para visualizar os logs pelo navegador, inicie o servidor interno do PHP na raiz do projeto:

```bash
php -S localhost:8000
```

Em seguida, acesse `http://localhost:8000/relatorio.php`. Se utilizar o XAMPP, basta colocar a pasta do projeto dentro de `htdocs` e acessar o endereço correspondente.

## Configurações iniciais

O MyLog permite personalizar seu funcionamento durante a criação do objeto:

```php
$log = new MyLog(
    __DIR__ . '/logs',
    'America/Sao_Paulo',
    10485760
);
```

Os parâmetros representam:

- **Diretório:** local onde os arquivos serão armazenados.
- **Fuso horário:** referência utilizada para registrar datas e horários.
- **Tamanho máximo:** limite de cada arquivo, informado em bytes. O valor padrão é 10 MB.

Caso não sejam informados os dois últimos parâmetros, o framework utiliza seus valores padrão.

> Ao comparar datas em seus scripts (por exemplo, usando `date('Y-m-d')` em um filtro), defina o mesmo fuso horário no PHP com `date_default_timezone_set('America/Sao_Paulo');`. Assim, a data usada na consulta coincide com a data gravada nos registros.

## Conclusão

Após essas etapas, o MyLog estará pronto para ser utilizado em aplicações PHP. Como não depende de bibliotecas externas, sua instalação é simples e pode ser realizada diretamente com os arquivos do projeto.