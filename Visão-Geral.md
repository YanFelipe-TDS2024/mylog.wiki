<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Visão Geral</h1>
<h2>O que é o MyLog?</h2>
<p>O MyLog é um framework desenvolvido em PHP para facilitar o registro e a análise de acontecimentos em aplicações. Durante a execução de um sistema, diversas situações podem ocorrer, como operações realizadas com sucesso, avisos, erros ou falhas críticas. O framework permite registrar essas situações em arquivos organizados, facilitando o acompanhamento do funcionamento da aplicação e a identificação de possíveis problemas.</p>
<p>A ferramenta foi desenvolvida com foco na simplicidade e na reutilização, oferecendo uma estrutura que pode ser integrada a diferentes projetos PHP sem exigir a implementação de um sistema de logging próprio.</p>
<h2>Objetivo</h2>
<p>O principal objetivo do MyLog é fornecer uma ferramenta centralizada para registrar informações de maneira padronizada e permitir a consulta desses registros posteriormente. Assim, desenvolvedores podem acompanhar o comportamento de suas aplicações, identificar erros e analisar acontecimentos ocorridos durante a execução do sistema.</p>
<h2>Funcionalidades</h2>
<h3>Registro de logs</h3>
<p>O framework permite registrar mensagens utilizando oito níveis de severidade, que indicam a importância ou gravidade de cada acontecimento:</p>

Nível | Descrição
-- | --
DEBUG | Informações detalhadas para depuração.
INFO | Informações gerais sobre a execução.
NOTICE | Situações importantes que merecem atenção.
WARNING | Avisos sobre possíveis problemas.
ERROR | Erros ocorridos durante a execução.
CRITICAL | Problemas graves que comprometem funcionalidades.
ALERT | Situações que exigem atenção imediata.
EMERGENCY | Situações extremamente críticas.


<h3>Relatório visual</h3>
<p>O projeto inclui o arquivo <code>relatorio.php</code>, uma página simples que exibe, no navegador, a contagem de registros por nível e os registros mais recentes, com filtro por nível e busca na mensagem.</p>
<h3>Configuração</h3>
<p>O framework permite configurar três propriedades principais:</p>
<ul>
<li><strong>Diretório:</strong> local onde os arquivos de log serão armazenados.</li>
<li><strong>Fuso horário:</strong> referência utilizada para gerar as datas e horários dos registros.</li>
<li><strong>Tamanho máximo:</strong> limite de armazenamento permitido para cada arquivo.</li>
</ul>
<h2>Tecnologias utilizadas</h2>
<p>O MyLog foi desenvolvido utilizando PHP e recursos nativos da linguagem, como manipulação de arquivos, tratamento de exceções, conversão de dados para JSON, captura de erros por meio de <em>handlers</em> e controle de acesso concorrente por meio de bloqueios de arquivos.</p></body></html><!--EndFragment-->
</body>
</html>