<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Currículo Dev | Paola Albulquerque Claudiansia</title>

    <style>
        /* CONFIGURAÇÕES GERAIS */

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #0f172a;
            color: #e2e8f0;
            line-height: 1.6;
        }

        .container {
            width: 85%;
            max-width: 1100px;
            margin: auto;
        }

        /* CABEÇALHO */

        header {
            background: #111c32;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
            border-bottom: 1px solid #263653;
        }

        header h1 {
            color: #38bdf8;
            font-size: 25px;
        }

        nav {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }

        nav a {
            color: #e2e8f0;
            text-decoration: none;
            font-size: 14px;
        }

        nav a:hover {
            color: #38bdf8;
        }

        /* APRESENTAÇÃO */

        .inicio {
            padding: 75px 0;
            text-align: center;
        }

        .foto-perfil {
            width: 165px;
            height: 165px;
            border-radius: 50%;
            border: 4px solid #38bdf8;
            object-fit: cover;
            margin-bottom: 20px;
            background: #1e293b;
        }

        .inicio h2 {
            font-size: 36px;
            color: #38bdf8;
        }

        .inicio h3 {
            font-size: 22px;
            margin: 10px 0;
        }

        .inicio p {
            color: #94a3b8;
            max-width: 650px;
            margin: 15px auto;
        }

        .botao {
            display: inline-block;
            background: #0284c7;
            color: white;
            padding: 12px 25px;
            border-radius: 8px;
            text-decoration: none;
            margin-top: 15px;
        }

        .botao:hover {
            background: #0369a1;
        }

        /* SEÇÕES */

        section {
            padding: 40px 0;
            border-bottom: 1px solid #263653;
        }

        section h2 {
            color: #38bdf8;
            font-size: 26px;
            margin-bottom: 20px;
        }

        .card {
            background: #1e293b;
            padding: 22px;
            border-radius: 10px;
            margin-bottom: 15px;
            border: 1px solid #334155;
        }

        .card h3 {
            color: #7dd3fc;
            margin-bottom: 8px;
        }

        .card p {
            color: #cbd5e1;
            margin-bottom: 5px;
        }

        /* LISTAS DE HABILIDADES */

        .lista {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        }

        .item {
            background: #1e293b;
            padding: 10px 18px;
            border-radius: 7px;
            border: 1px solid #334155;
            color: #7dd3fc;
        }

        .contato a {
            color: #38bdf8;
            text-decoration: none;
        }

        /* RODAPÉ */

        footer {
            background: #111c32;
            padding: 25px;
            text-align: center;
            color: #94a3b8;
        }

        /* RESPONSIVIDADE */

        @media (max-width: 700px) {
            header {
                flex-direction: column;
            }

            nav {
                justify-content: center;
            }

            .container {
                width: 90%;
            }

            .inicio h2 {
                font-size: 28px;
            }
        }
    </style>
</head>

<body>

    <!-- CABEÇALHO -->

    <header>
        <h1>&lt;Currículo Dev /&gt;</h1>

        <nav>
            <a href="#sobre">Sobre</a>
            <a href="#contato">Contato</a>
            <a href="#formacao">Formação</a>
            <a href="#experiencia">Experiência</a>
            <a href="#habilidades">Habilidades</a>
            <a href="#projetos">Projetos</a>
        </nav>
    </header>

    <main class="container">

        <!-- APRESENTAÇÃO -->

        <div class="inicio" id="sobre">

            <img
                src="foto.jpg"
                alt="Foto de Paola Albulquerque Claudiansia"
                class="foto-perfil"
            >

            <h2>Paola Albulquerque Claudiansia</h2>

            <h3>Desenvolvedora em formação</h3>

            <p>
                Sou estudante de Análise e Desenvolvimento de Sistemas,
                interessada em tecnologia, programação e desenvolvimento
                de soluções digitais. Busco aprimorar meus conhecimentos,
                desenvolver minhas habilidades e adquirir experiência
                na área de tecnologia.
            </p>

            <a href="#contato" class="botao">
                Entre em contato
            </a>

        </div>

        <!-- INFORMAÇÕES PESSOAIS -->

        <section id="contato">
            <h2>01. Informações Pessoais</h2>

            <div class="card contato">
                <p><strong>Nome:</strong> Paola Albulquerque Claudiansia</p>
                <p><strong>Idade:</strong> [Sua idade]</p>
                <p><strong>Cidade:</strong> [Sua cidade/Estado]</p>
                <p><strong>Telefone:</strong> [Seu telefone]</p>
                <p><strong>E-mail:</strong> [Seu e-mail]</p>
                <p><strong>LinkedIn:</strong> <a href="#">Meu LinkedIn</a></p>
                <p><strong>GitHub:</strong> <a href="#">Meu GitHub</a></p>
                <p><strong>Portfólio:</strong> [Link do portfólio]</p>
                <p><strong>Site pessoal:</strong> [Seu site]</p>
            </div>
        </section>

        <!-- FORMAÇÃO ACADÊMICA -->

        <section id="formacao">
            <h2>02. Formação Acadêmica</h2>

            <div class="card">
                <h3>Análise e Desenvolvimento de Sistemas</h3>
                <p><strong>Instituição:</strong> [Nome da instituição]</p>
                <p><strong>Ano de início:</strong> [Ano]</p>
                <p><strong>Conclusão:</strong> [Ano previsto]</p>
                <p><strong>Situação:</strong> Cursando</p>
                <p><strong>Disciplinas:</strong> Programação, Banco de Dados,
                    Desenvolvimento Web e Engenharia de Software.</p>
                <p><strong>Trabalhos acadêmicos:</strong> [Seus projetos]</p>
                <p><strong>TCC:</strong> [Tema, se houver]</p>
            </div>
        </section>

        <!-- EXPERIÊNCIA PROFISSIONAL -->

        <section id="experiencia">
            <h2>03. Experiência Profissional</h2>

            <div class="card">
                <h3>[Nome da empresa]</h3>
                <p><strong>Cargo:</strong> [Cargo ocupado]</p>
                <p><strong>Período:</strong> [Período]</p>
                <p><strong>Tecnologias:</strong> HTML, CSS e JavaScript.</p>
                <p><strong>Atividades:</strong> Desenvolvimento de projetos,
                    organização de tarefas e resolução de problemas.</p>
                <p><strong>Projetos:</strong> [Projetos desenvolvidos]</p>
                <p><strong>Resultados:</strong> [Resultados alcançados]</p>
                <p><strong>Metodologia:</strong> Scrum ou Kanban.</p>
            </div>
        </section>

        <!-- HARD SKILLS -->

        <section id="habilidades">
            <h2>04. Competências Técnicas (Hard Skills)</h2>

            <div class="card">
                <h3>Front-end</h3>
                <div class="lista">
                    <span class="item">HTML5</span>
                    <span class="item">CSS3</span>
                    <span class="item">JavaScript</span>
                    <span class="item">TypeScript</span>
                    <span class="item">React</span>
                    <span class="item">Responsividade</span>
                </div>
            </div>

            <div class="card">
                <h3>Back-end</h3>
                <div class="lista">
                    <span class="item">Java</span>
                    <span class="item">C#</span>
                    <span class="item">Python</span>
                    <span class="item">Node.js</span>
                    <span class="item">C++</span>
                    <span class="item">C</span>
                    <span class="item">Kotlin</span>
                </div>
            </div>

            <div class="card">
                <h3>Banco de Dados</h3>
                <div class="lista">
                    <span class="item">MySQL</span>
                </div>
            </div>

            <div class="card">
                <h3>Mobile</h3>
                <div class="lista">
                    <span class="item">Flutter</span>
                    <span class="item">React Native</span>
                    <span class="item">Kotlin</span>
                    <span class="item">Swift</span>
                </div>
            </div>
        </section>

        <!-- VERSIONAMENTO -->

        <section>
            <h2>05. Versionamento</h2>

            <div class="lista">
                <span class="item">Git</span>
                <span class="item">GitHub</span>
            </div>
        </section>

        <!-- METODOLOGIAS ÁGEIS -->

        <section>
            <h2>06. Metodologias Ágeis</h2>

            <div class="lista">
                <span class="item">Scrum</span>
                <span class="item">Kanban</span>
                <span class="item">Daily Meeting</span>
                <span class="item">Sprint Planning</span>
                <span class="item">Sprint Review</span>
                <span class="item">Sprint Retrospective</span>
                <span class="item">Product Backlog</span>
                <span class="item">Sprint Backlog</span>
            </div>
        </section>

        <!-- PRODUCT BACKLOG -->

        <section>
            <h2>07. Product Backlog</h2>

            <div class="lista">
                <span class="item">Levantamento de requisitos</span>
                <span class="item">User Stories</span>
                <span class="item">Critérios de aceitação</span>
                <span class="item">Priorização</span>
                <span class="item">Refinamento</span>
                <span class="item">Estimativas</span>
                <span class="item">Planning Poker</span>
                <span class="item">Gestão de tarefas</span>
                <span class="item">Organização das demandas</span>
            </div>
        </section>

        <!-- UI/UX -->

        <section>
            <h2>08. UI/UX Design</h2>

            <div class="lista">
                <span class="item">Figma</span>
                <span class="item">Wireframes</span>
                <span class="item">Protótipos</span>
                <span class="item">Experiência do usuário</span>
                <span class="item">Interface do usuário</span>
                <span class="item">Responsividade</span>
            </div>
        </section>

        <!-- TESTES -->

        <section>
            <h2>09. Testes</h2>

            <div class="lista">
                <span class="item">Testes unitários</span>
                <span class="item">Testes de integração</span>
                <span class="item">Testes automatizados</span>
                <span class="item">Selenium</span>
                <span class="item">Cypress</span>
                <span class="item">JUnit</span>
                <span class="item">Jest</span>
                <span class="item">Postman</span>
                <span class="item">Testes de API</span>
            </div>
        </section>

        <!-- APIs -->

        <section>
            <h2>10. APIs</h2>

            <div class="lista">
                <span class="item">JSON</span>
            </div>
        </section>

        <!-- FERRAMENTAS -->

        <section>
            <h2>11. Ferramentas</h2>

            <div class="lista">
                <span class="item">Visual Studio Code</span>
                <span class="item">Visual Studio</span>
                <span class="item">Jupyter</span>
            </div>
        </section>

        <!-- PROJETOS -->

        <section id="projetos">
            <h2>12. Projetos</h2>

            <div class="card">
                <h3>Projeto 1 - [Nome do projeto]</h3>
                <p>[Descrição do projeto e suas funcionalidades.]</p>
                <p><strong>Tecnologias:</strong> HTML, CSS e JavaScript.</p>
                <a href="#" class="botao">Ver projeto</a>
            </div>

            <div class="card">
                <h3>Projeto 2 - [Nome do projeto]</h3>
                <p>[Descrição do projeto e suas funcionalidades.]</p>
                <p><strong>Tecnologias:</strong> [Tecnologias utilizadas]</p>
                <a href="#" class="botao">Ver projeto</a>
            </div>
        </section>

        <!-- CERTIFICAÇÕES -->

        <section>
            <h2>13. Certificações</h2>

            <div class="lista">
                <span class="item">Scrum</span>
                <span class="item">AWS</span>
                <span class="item">Azure</span>
                <span class="item">Google Cloud</span>
                <span class="item">Oracle</span>
                <span class="item">Cisco</span>
                <span class="item">Microsoft</span>
                <span class="item">Linux</span>
                <span class="item">Java</span>
                <span class="item">Python</span>
            </div>
        </section>

        <!-- IDIOMAS -->

        <section>
            <h2>14. Idiomas</h2>

            <div class="card">
                <p><strong>Inglês:</strong> [Nível]</p>
                <p><strong>Espanhol:</strong> [Nível]</p>
                <p><strong>Francês:</strong> [Nível]</p>
                <p><strong>Alemão:</strong> [Nível]</p>
            </div>
        </section>

        <!-- SOFT SKILLS -->

        <section>
            <h2>15. Soft Skills</h2>

            <div class="lista">
                <span class="item">Comunicação</span>
                <span class="item">Trabalho em equipe</span>
                <span class="item">Liderança</span>
                <span class="item">Organização</span>
                <span class="item">Resolução de problemas</span>
                <span class="item">Pensamento crítico</span>
                <span class="item">Adaptabilidade</span>
                <span class="item">Proatividade</span>
                <span class="item">Criatividade</span>
                <span class="item">Gestão do tempo</span>
            </div>
        </section>

        <!-- CURSOS COMPLEMENTARES -->

        <section>
            <h2>16. Cursos Complementares</h2>

            <div class="lista">
                <span class="item">Programação</span>
                <span class="item">Banco de Dados</span>
                <span class="item">Cloud</span>
                <span class="item">Segurança</span>
                <span class="item">Inteligência Artificial</span>
                <span class="item">Desenvolvimento Web</span>
                <span class="item">Mobile</span>
                <span class="item">UX/UI</span>
                <span class="item">DevOps</span>
            </div>
        </section>

        <!-- PORTFÓLIO -->

        <section>
            <h2>17. Portfólio</h2>

            <div class="card contato">
                <p><strong>GitHub:</strong> <a href="#">Meu GitHub</a></p>
                <p><strong>Site pessoal:</strong> <a href="#">Meu site</a></p>
                <p><strong>Projetos publicados:</strong> [Seus projetos]</p>
                <p><strong>Aplicativos:</strong> [Seus aplicativos]</p>
                <p><strong>Sistemas Web:</strong> [Seus sistemas]</p>
                <p><strong>Demonstrações:</strong> [Links]</p>
                <p><strong>Documentações:</strong> [Documentos]</p>
                <p><strong>Casos de sucesso:</strong> [Resultados]</p>
            </div>
        </section>

    </main>

    <!-- RODAPÉ -->

    <footer>
        <p>
            © <span id="ano"></span> - Paola Albulquerque Claudiansia
        </p>

        <p>Desenvolvido com HTML5, CSS3 e JavaScript.</p>
    </footer>

    <!-- JAVASCRIPT -->

    <script>
        // Atualiza o ano automaticamente

        document.getElementById("ano").textContent =
            new Date().getFullYear();

        // Interação com o menu

        document.querySelectorAll("nav a").forEach(link => {
            link.addEventListener("click", function() {
                console.log("Seção acessada: " + this.textContent);
            });
        });
    </script>

</body>
</html>
