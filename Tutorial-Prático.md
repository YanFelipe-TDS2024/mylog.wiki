<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tutorial Prático</h1>
<h2>Meu primeiro projeto com MyLog</h2>
<p>Nesta etapa, será desenvolvido um pequeno exemplo para demonstrar como utilizar o MyLog em uma aplicação PHP. O objetivo é registrar mensagens, armazenar informações adicionais, capturar erros automaticamente e consultar os registros posteriormente.</p>
<h2>1. Preparando o arquivo</h2>
<p>Crie um arquivo chamado <code>exemplo.php</code> na raiz do projeto e adicione o seguinte código:</p>
<pre><code class="language-php">&lt;?php

require_once __DIR__ . '/MyLog.php';

// Usa o mesmo fuso horário dos registros
date_default_timezone_set('America/Sao_Paulo');

// Inicializa o framework
$log = new MyLog(__DIR__ . '/logs');

// Envia erros e exceções não tratados para o log
$log-&gt;registerHandlers();

// Registra algumas mensagens
$log-&gt;info('Aplicação iniciada');

$log-&gt;debug('Verificando configurações', [
    'ambiente' =&gt; 'desenvolvimento'
]);

$log-&gt;warning('Tentativa de acesso não autorizado', [
    'ip' =&gt; '192.168.0.10'
]);

// Usa o contexto dentro da mensagem
$log-&gt;info('Usuário {user} fez login', [
    'user' =&gt; 'maria'
]);

// Registra uma exceção
try {
    throw new RuntimeException('Erro de exemplo');
} catch (Throwable $exception) {
    $log-&gt;exception($exception);
}

// Consulta os registros
print_r($log-&gt;countByLevel());
print_r($log-&gt;latest(3));
print_r($log-&gt;filter(['level' =&gt; 'INFO']));
</code></pre>
<h2>2. Entendendo o código</h2>
<p><strong>Importação do framework</strong></p>
<pre><code class="language-php">require_once __DIR__ . '/MyLog.php';
</code></pre>
<p>Carrega a classe principal do MyLog, que também inclui as classes internas <code>Logger</code> e <code>Analyzer</code>.</p>
<p><strong>Fuso horário do script</strong></p>
<pre><code class="language-php">date_default_timezone_set('America/Sao_Paulo');
</code></pre>
<p>Define o fuso horário utilizado pelas funções de data do PHP. É importante quando o script compara datas, como em <code>date('Y-m-d')</code>, para que coincidam com as datas gravadas nos registros.</p>
<p><strong>Inicialização</strong></p>
<pre><code class="language-php">$log = new MyLog(__DIR__ . '/logs');
</code></pre>
<p>Cria uma instância do framework e define o diretório onde os arquivos serão armazenados. Caso ele ainda não exista, será criado automaticamente.</p>
<p><strong>Captura automática de erros</strong></p>
<pre><code class="language-php">$log-&gt;registerHandlers();
</code></pre>
<p>A partir dessa linha, exceções não tratadas e avisos do PHP passam a ser registrados automaticamente, sem necessidade de <code>try/catch</code> ou de chamar o logger manualmente.</p>
<p><strong>Registro de mensagens</strong></p>
<pre><code class="language-php">$log-&gt;info('Aplicação iniciada');
</code></pre>
<p>Registra uma mensagem com nível <code>INFO</code>. O framework também disponibiliza métodos como <code>debug()</code>, <code>notice()</code>, <code>warning()</code>, <code>error()</code>, <code>critical()</code>, <code>alert()</code> e <code>emergency()</code>.</p>
<p><strong>Contexto adicional</strong></p>
<pre><code class="language-php">$log-&gt;warning('Tentativa de acesso não autorizado', [
    'ip' =&gt; '192.168.0.10'
]);
</code></pre>
<p>O segundo parâmetro permite adicionar informações complementares à mensagem, organizadas em um array associativo.</p>
<p><strong>Marcadores na mensagem</strong></p>
<pre><code class="language-php">$log-&gt;info('Usuário {user} fez login', ['user' =&gt; 'maria']);
</code></pre>
<p>Os trechos entre chaves são substituídos pelos valores do contexto. A mensagem gravada será <code>Usuário maria fez login</code>. Marcadores sem um valor correspondente no contexto permanecem como foram escritos.</p>
<p><strong>Registro de exceções</strong></p>
<pre><code class="language-php">$log-&gt;exception($exception);
</code></pre>
<p>Registra uma exceção com nível <code>ERROR</code>, incluindo informações como sua mensagem, classe, arquivo, linha e rastreamento da execução.</p>
<p><strong>Consulta dos registros</strong></p>
<pre><code class="language-php">print_r($log-&gt;countByLevel());
print_r($log-&gt;latest(3));
print_r($log-&gt;filter(['level' =&gt; 'INFO']));
</code></pre>
<p>Utilizam o <code>Analyzer</code> para, respectivamente, contar os registros de cada nível, obter os 3 registros mais recentes e localizar todos os registros com o nível de severidade informado.</p>
<h2>3. Executando o projeto</h2>
<p>Abra o terminal na pasta do projeto e execute:</p>
<pre><code class="language-bash">php exemplo.php
</code></pre>
<p>O resultado exibirá a contagem por nível, os últimos registros e os registros de nível <code>INFO</code>.</p>
<p>Além disso, será criado um diretório chamado <code>logs</code>, contendo um arquivo com nome semelhante a:</p>
<pre><code class="language-text">1_2026-11-29.log
</code></pre>
<p>Dentro dele, cada mensagem é armazenada em uma linha no formato JSON, com informações como data, nível, mensagem e contexto:</p>
<pre><code class="language-json">{"timestamp":"2026-11-29T16:30:12-03:00","level":"INFO","message":"Usuário maria fez login","context":{"user":"maria"}}
</code></pre>
<h2>4. Analisando os registros com <code>filter()</code></h2>
<p>O método <code>filter()</code> recebe um array com os critérios da busca. Todos são opcionais e podem ser combinados:</p>

Critério | Descrição
-- | --
level | Retorna apenas registros do nível informado (não diferencia maiúsculas de minúsculas).
from | Data inicial (AAAA-MM-DD), incluída no resultado.
to | Data final (AAAA-MM-DD), incluída no resultado.
search | Retorna registros cuja mensagem contenha o trecho informado (não diferencia maiúsculas de minúsculas).


<h2>Conclusão</h2>
<p>Com esse exemplo, é possível observar como o MyLog pode ser integrado a uma aplicação PHP para registrar acontecimentos, capturar erros automaticamente e consultar informações posteriormente. Sua interface simplificada permite utilizar as funcionalidades sem precisar acessar diretamente as classes internas do framework.</p></body></html><!--EndFragment-->
</body>
</html>