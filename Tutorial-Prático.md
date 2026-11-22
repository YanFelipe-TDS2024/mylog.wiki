<html>
<body>
<!--StartFragment--><h1><span>Tutorial Prático</span></h1><h2><span>Meu primeiro projeto com MyLog</span></h2><p><span>Nesta etapa, será desenvolvido um pequeno exemplo para demonstrar como utilizar o MyLog em uma aplicação PHP. O objetivo é registrar mensagens, armazenar informações adicionais e consultar os registros posteriormente.</span></p><h2><span>1. Preparando o arquivo</span></h2><p><span>Crie um arquivo chamado </span><code><span>exemplo.php</span></code><span> na raiz do projeto e adicione o seguinte código:</span></p><pre><code><span>&lt;?php

require_once __DIR__ . '/MyLog.php';

// Inicializa o framework
$log = new MyLog(__DIR__ . '/logs');

// Registra algumas mensagens
$log-&gt;info('Aplicação iniciada');

$log-&gt;debug('Verificando configurações', [
    'ambiente' =&gt; 'desenvolvimento'
]);

$log-&gt;warning('Tentativa de acesso não autorizado', [
    'ip' =&gt; '192.168.0.10'
]);

// Registra uma exceção
try {
    throw new RuntimeException('Erro de exemplo');
} catch (Throwable $exception) {
    $log-&gt;exception($exception);
}

// Consulta os registros do nível INFO
$registros = $log-&gt;filterByLevel('INFO');

print_r($registros);</span></code></pre><h2><span>2. Entendendo o código</span></h2><p><strong><span>Importação do framework</span></strong></p><pre><code><span>require_once __DIR__ . '/MyLog.php';</span></code></pre><p><span>Carrega a classe principal do MyLog, que também inclui as classes internas </span><code><span>Logger</span></code><span> e </span><code><span>Analyzer</span></code><span>.</span></p><p><strong><span>Inicialização</span></strong></p><pre><code><span>$log = new MyLog(__DIR__ . '/logs');</span></code></pre><p><span>Cria uma instância do framework e define o diretório onde os arquivos serão armazenados. Caso ele ainda não exista, será criado automaticamente.</span></p><p><strong><span>Registro de mensagens</span></strong></p><pre><code><span>$log-&gt;info('Aplicação iniciada');</span></code></pre><p><span>Registra uma mensagem com nível </span><code><span>INFO</span></code><span>. O framework também disponibiliza métodos como </span><code><span>debug()</span></code><span>, </span><code><span>notice()</span></code><span>, </span><code><span>warning()</span></code><span>, </span><code><span>error()</span></code><span>, </span><code><span>critical()</span></code><span>, </span><code><span>alert()</span></code><span> e </span><code><span>emergency()</span></code><span>.</span></p><p><strong><span>Contexto adicional</span></strong></p><pre><code><span>$log-&gt;warning('Tentativa de acesso não autorizado', [
    'ip' =&gt; '192.168.0.10'
]);</span></code></pre><p><span>O segundo parâmetro permite adicionar informações complementares à mensagem, organizadas em um array associativo.</span></p><p><strong><span>Registro de exceções</span></strong></p><pre><code><span>$log-&gt;exception($exception);</span></code></pre><p><span>Registra uma exceção com nível </span><code><span>ERROR</span></code><span>, incluindo informações como sua mensagem, classe, arquivo, linha e rastreamento da execução.</span></p><p><strong><span>Consulta dos registros</span></strong></p><pre><code><span>$registros = $log-&gt;filterByLevel('INFO');</span></code></pre><p><span>Utiliza o </span><code><span>Analyzer</span></code><span> para localizar todos os registros que possuem o nível de severidade informado.</span></p><h2><span>3. Executando o projeto</span></h2><p><span>Abra o terminal na pasta do projeto e execute:</span></p><pre><code><span>php exemplo.php</span></code></pre><p><span>O resultado exibirá os registros encontrados pelo filtro </span><code><span>INFO</span></code><span>.</span></p><p><span>Além disso, será criado um diretório chamado </span><code><span>logs</span></code><span>, contendo um arquivo com nome semelhante a:</span></p><pre><code><span>1_2026-11-22.log</span></code></pre><p><span>Dentro dele, as mensagens serão armazenadas em formato JSON, com informações como data, nível, mensagem e contexto.</span></p><h2><span>4. Testando a análise por data</span></h2><p><span>Também é possível consultar registros dentro de um intervalo de datas:</span></p><pre><code><span>$registros = $log-&gt;filterByDate(
    '2026-11-01',
    '2026-11-30'
);

print_r($registros);</span></code></pre><p><span>Esse método retorna os registros cuja data esteja dentro do intervalo informado, incluindo as datas inicial e final.</span></p><h2><span>5. Erros comuns</span></h2>
Problema | Possível solução
-- | --
PHP não reconhecido | Verifique a instalação e as variáveis de ambiente.
Arquivo não encontrado | Confira os caminhos utilizados no require_once.
Diretório sem permissão | Conceda permissão de escrita ao diretório escolhido.
Fuso horário inválido | Utilize um identificador válido, como America/Sao_Paulo.
Nível de log inválido | Utilize um dos oito níveis disponíveis no framework.
Tamanho máximo inválido | Informe um valor inteiro maior que zero.

<h2><span>Conclusão</span></h2><p><span>Com esse exemplo, é possível observar como o MyLog pode ser integrado a uma aplicação PHP para registrar acontecimentos e consultar informações posteriormente. Sua interface simplificada permite utilizar as funcionalidades sem precisar acessar diretamente as classes internas do framework.</span></p><!--EndFragment-->
</body>
</html>