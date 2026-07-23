<!DOCTYPE html>
<html lang="pt-br"> 
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
    <title>Aula 05</title>

    <h1> Revisão das últimas aulas </h1>
    <h2> Usando as principais tags </h2>
    <p>Esta página apresenta os principais elementos utilizados na criação de uma página web.</p>

</head>
<body>
    
    <hr> <!--Cria uma linha horizontal-->   
        <!--================================================================================-->
        <nav> <!--Cria um menu de navegação-->
            <a href="#Texto">Texto</a>
            <a href="#Lista">Lista</a>
            <a href="#Imagens">Imagens</a>
            <a href="#Tabelas">Tabelas</a>
            <a href="#Formularios">Formulários</a>
        </nav>

    <hr>

    <main> <!--Cria o conteúdo principal da página.-->
        <section id="texto">
            <h2>Elementos de Texto</h2>
            <p>A tag <strong>&lt;strong&gt;</strong> deixa o texto em negrito.</p>
            <p>A tag <em>&lt;em&gt;</em> deixa o texto em itálico.</p>
            <p>A tag <u>&lt;u&gt;</u> deixa o texto sublinhado.</p>
            <p>A tag <del>&lt;del&gt;</del> deixa o texto em riscado.</p>
            <p>A tag <mark>&lt;mark&gt;</mark> destaca o texto como um marcador neon.</p>
            <p>A tag <small>&lt;small&gt;</small> deixa o texto em menor tamanho.</p>
            <p>A tag <ins>&lt;ins&gt;</ins> representa um texto inserido.</p>
            <p>A tag <span>&lt;span&gt;</span> é utilizada para destacar palavras em um texto.</p><br>
            
            <p>A tag &lt;section&gt; é utilizada para criar seções na página.</p>
            <p>A tag &lt;div&gt; é utilizada para criar divisões na página.</p><BR>
        
            <article>
                <h3>Artigo</h3>
                <p>A tag &lt;article&gt; é utilizada para criar artigos na página.</p>
                <p>Este é um exemplo de artigo, que pode conter informações detalhadas sobre um determinado assunto.</p> 
                <P> A tag &lt;article&gt; é útil para organizar o conteúdo de forma semântica, permitindo que os leitores e mecanismos de busca compreendam melhor a estrutura da página.</p>
            </article>
        
            <aside>
                <h3>Barra Lateral</h3>
                <p>A tag &lt;aside&gt; é utilizada para criar uma barra lateral na página.</p>
                <p>Este é um exemplo de barra lateral, que pode conter informações adicionais ou complementares ao conteúdo principal.</p>
                <p>A tag &lt;aside&gt; é útil para destacar informações relevantes, como links relacionados, anúncios ou widgets, sem interferir no fluxo principal do conteúdo.</p>
            </aside>
        
        </section>

        <br><hr><br>

        <section id="Lista">
            <h2>Elementos de Lista</h2>
            <p><strong> 1. Lista Não Ordenada </strong> (&lt;ul&gt;) <br>
                Usada quando a ordem dos itens não importa (ex: lista de compras). 
                Os itens são exibidos com marcadores (bolinhas) por padrão.</p>
                <small> 
                    <ul>
                        <li>HTML</li>
                        <li>CSS</li>
                        <li>JavaScript</li>
                    </ul>
                </small>
            <br>
            <p><strong> 2. Lista Ordenada </strong> (&lt;ol&gt;) <br>
                Usada quando a ordem dos itens importa (ex: lista de tarefas).</p>
                <small> 
                    <ol>
                        <li>Pedreiro</li>
                        <li>Arquiteto</li>
                        <li>Engenheiro</li>
                    </ol>
                </small>

            <br>
            <p><strong> 3. Lista de Definição </strong> (&lt;dl&gt;) <br>
                Usada para apresentar um glossário, onde você tem um termo e, logo abaixo, a sua descrição.</p>
                <small>
                    <mark> &lt;dl&gt; </mark>: Cria a lista de descrição. <br>
                    <mark> &lt;dt&gt; </mark>: Define o termo.<br>
                    <mark> &lt;dd&gt; </mark>: Descreve o termo.
                 
                    <dl>
                        <dt>HTML</dt>
                        <dd>Linguagem de marcação utilizada para estruturar páginas web.</dd>
                        <dt>CSS</dt>
                        <dd>Linguagem de estilo utilizada para estilizar páginas web.</dd>
                        <dt>JavaScript</dt>
                        <dd>Linguagem de programação utilizada para adicionar interatividade às páginas web.</dd>
                    </dl>
                </small>
            <br>
            <p><strong> 4. Listas Aninhadas </strong> (&lt;ul&gt;&lt;ol&gt;&lt;/ul&gt;) <br>
                Você pode colocar uma lista dentro da outra para criar subcategorias.</p>
                <ul>
                    <li>Frutas
                        <ul>
                        <li>Maçã</li>
                        <li>Banana</li>
                        </ul>
                    </li>
                    <li>Legumes</li>
                </ul>
        </section>

        <hr>


        <section id="Imagens">
            <h2>Elementos de Imagens</h2>
            <p>O código básico para inserir uma imagem é a tag: <br>
                &lt;img src="url-da-imagem" alt="descrição da imagem"&gt;

            <p>Exemplo: <br> 
            <img src="https://st.depositphotos.com/2046901/5080/i/950/depositphotos_50806677-stock-photo-sun-drawing.jpg" width="160" height="110" alt="Imagem de exemplo"><br>
            <mark>&lt;img src="https://exemplo.com" alt="Descrição da imagem para acessibilidade"&gt;</mark><br>
            <p><strong>src:</strong> Caminho ou link (URL) da imagem, seja um link da internet ou um arquivo local (ex: pasta/foto.jpg).<br>
            <strong>alt:</strong> Texto alternativo, caso a imagem não carregue.</p>
            
            <p> Você pode alterar o tamanho da imagem, como neste exemplo:<br>
            <mark>&lt;img src="imagem.jpg" alt="Exemplo" width="300" height="200"&gt;</mark></p>
        </section>

        <hr>


        <section id="Tabelas">
            <h2>Tabelas</h2>

        <p>As tabelas HTML são estruturadas a partir da tag principal <strong>&lt;table&gt;</strong>, divididas em linhas (<strong>&lt;tr&gt;</strong>), e preenchidas com células de cabeçalho (<strong>&lt;th&gt;</strong>) ou de dados (<strong>&lt;td&gt;</strong>). <br>
            Para melhor organização semântica e semiótica, a tabela também pode conter tags como <strong>&lt;thead&gt;</strong>, <strong>&lt;tbody&gt;</strong> e <strong>&lt;caption&gt;</strong>.

            <table border="1"> <!--Cria uma tabela com borda-->
                <caption>Exemplo de Tabela</caption> <!--Adiciona um título à tabela-->

            <!--Cabeçalho da tabela-->
                <thead><!--Agrupa o cabeçalho da tabela-->
                    <tr><!--Cria uma linha na tabela-->
                        <th>Nome</th><!--Cria uma célula de cabeçalho-->
                        <th>Curso</th>
                        <th>Cidade</th>
                    </tr>
                </thead>
            <!--Corpo da tabela-->
                <tbody>
                    <tr>
                        <td>João</td> <!--Cria uma célula de dado-->
                        <td>HTML</td>
                        <td>São Paulo</td>
                    </tr>
                    <tr>
                        <td>Maria</td>
                        <td>CSS</td>
                        <td>Rio de Janeiro</td>
                    </tr>
                    <tr>
                        <td>Carlos</td>
                        <td>JavaScript</td>
                        <td>Belo Horizonte</td>
                    </tr>   
                </tbody>
            <!--Rodapé da tabela-->
                <tfoot>
                    <tr>
                        <td colspan="3">Fim da Tabela</td> <!--Mescla 3 células em uma-->
                    </tr>
                </tfoot>
            </table>

                    
            <p> As tags são divididas de acordo com suas funções: </p>

            <p><strong>Tags Estruturais</strong></p>
            <p>
                <strong>&lt;table&gt;:</strong> Define o início e o fim da estrutura da tabela.<br>
                <strong>&lt;tr&gt; (Table Row):</strong> Cria uma linha horizontal na tabela.<br>
                <strong>&lt;th&gt; (Table Header):</strong> Cria uma célula de cabeçalho. Geralmente fica em negrito e centralizada.<br>
                <strong>&lt;td&gt; (Table Data):</strong> Cria uma célula de dado padrão onde o conteúdo é inserido.
            </p>

             <p><strong>Tags Semânticas (Opcionais, mas recomendadas)</strong></p>
                <strong>&lt;caption&gt;:</strong> Adiciona uma legenda ou título descritivo para a tabela.<br>
                <strong>&lt;thead&gt;:</strong> Agrupa o cabeçalho da tabela.<br>
                <strong>&lt;tbody&gt;:</strong> Agrupa o corpo principal dos dados da tabela.<br>
                <strong>&lt;tfoot&gt;:</strong> Agrupa o rodapé da tabela, útil para somas ou resumos.
            </p>    
        </section>

        <hr>

        <section id="Formulários">
            <h2>Elementos de Formulários</h2>

            <p>Tags de formulário HTML são os blocos de construção usados para coletar informações dos usuários em sites.<br> 
            A tag principal é </strong>&lt;form&gt;</strong>, que funciona como um pacote para envolver todos os campos. Ela possui atributos essenciais como action (que define para onde os dados vão) e method (como GET ou POST).</p>
                
            <p>Para dominar a criação de formulários, vamos dividir as tags e seus usos nas categorias abaixo:</p>

            <strong>Rótulos e Agrupadores:</strong><br>
                <p> 
                    <strong>&lt;label&gt;:</strong> Cria o texto que explica o que o usuário deve digitar em um campo. Ele melhora a acessibilidade quando o atributo for é conectado ao id do campo de entrada.<br>
                    <strong>&lt;fieldset&gt;:</strong> Uma caixa ou linha que agrupa campos parecidos no formulário.<br>
                    <strong>&lt;legend&gt;:</strong> Dá um título ou nome para o agrupamento </strong>&lt;fieldset&gt;</strong>.
                </p>
                <br>
            <strong>Entradas de Dados (Inputs)</strong>
            <p> A tag <strong>&lt;input&gt;</strong> é a mais usada e muda de acordo com o atributo type: </p>
            <p> <strong>&lt;input type="text"&gt;:</strong> Para textos curtos como nomes ou endereços.<br>
                <strong>&lt;input type="number"&gt;:</strong> Para números, como idade ou quantidade.<br>
                <strong>&lt;input type="password"&gt;:</strong> Esconde os caracteres digitados por segurança.<br>
                <strong>&lt;input type="email"&gt;:</strong> Espera um formato de e-mail válido.<br>
                <strong>&lt;input type="radio"&gt;:</strong> Botão redondo para escolher apenas uma opção de uma lista.<br>
                <strong>&lt;input type="checkbox"&gt;:</strong> Caixinha para escolher várias opções de uma vez.<br>
                <strong>&lt;input type="file"&gt;:</strong> Permite que o usuário envie um arquivo do computador. </p>

            <strong>Seleções e Textos Longos</strong>
                <p>
                    <strong>&lt;textarea&gt;:</strong> Uma caixa maior de várias linhas, ideal para mensagens ou comentários.<br>
                    <strong>&lt;select&gt;</strong> e <strong>&lt;option&gt;</strong>: Cria uma lista suspensa (menu dropdown) onde o usuário escolhe uma opção da lista.
                </p>


            <form>
                <Label>Nome: </Label><br>
                <input type="text" name="nome" placeholder="Digite seu nome"><br>
                <br>
                <Label>Idade: </Label><br>
                <input type="number" name="idade" placeholder="Digite sua idade"><br>
                <br>
                <Label>Email: </Label><br>
                <input type="email" name="email" placeholder="Digite seu email"><br>
                <br>
                <Label>Senha: </Label><br>
                <input type="password" name="senha" placeholder="Digite sua senha"><br>
                <br>
                <Label>Data de Nascimento: </Label><br>
                <input type="date" name="data_nascimento"><br>
                <br>
                <Label>Cor Favorita: </Label><br>
                <input type="color" name="cor"><br>
                <br>
                <Label>Enviar Arquivo: </Label><br>
                <input type="fille"><br>
                <br>
                <label>Volune: </label><br>
                <input type="range"><br>
                <br>
                <label>Pesquisa: </label><br>
                <input type="search"><br>
                <br>
                <label>Site: </label><br>
                <input type="url"><br>
                <br>
                <label>Telefone: </label><br>
                <input type="tel"><br>
                <br>
                <Label>Você é o que?: </Label><br>
                <input type="radio" name="opcao" value="opcao1"> Homi <br>
                <input type="radio" name="opcao" value="opcao2"> Muié <br>
                <input type="radio" name="opcao" value="opcao3"> Batman <br>
                <br>
                <label>Interesses: </label><br>
                <input type="checkbox"> HTML <br><!--Cria uma caixa de seleção-->
                <input type="checkbox" name="interesse2" value="interesse2"> CSS <br>
                <input type="checkbox" name="interesse3" value="interesse3"> JavaScript <br>
                <br>
                <strong>Botões</strong><br>
                <button type="submit">Enviar</button>
                <button type="reset">Limpar</button>
            </form>
            
        </section>

    </main>
</body>

<br><br><br>

<foot> <!--Rodapé da página-->
    <p>&copy; 2026 - Curso de desenvolvimento web - SENAI</P>
        © 2026 - Todos os direitos reservados. <!-- Alt+0+1+6+9 = "©" -->
</foot>

</html>
