# RecipeApp

Site de receitas feito em Python com Flask e MySQL. Foi o trabalho interdisciplinar das disciplinas de Banco de Dados, Back-End e Modelagem de Software.

## Funcionalidades

- Cadastro, login e recuperação de senha por e-mail
- Cadastrar, editar e excluir receitas com foto
- Baixar uma receita em PDF
- Favoritar, comentar e dar nota às receitas
- Editar o perfil e excluir a conta

## Tecnologias

- Python e Flask
- MySQL, com o banco modelado até a 4ª forma normal
- bcrypt para guardar as senhas dos usuários
- ReportLab para gerar os PDFs

## Como rodar

1. Instale o Python e o MySQL.
2. Crie o banco de dados rodando o script `controllers/Bancodebados.txt` no MySQL (pelo MySQL Workbench, por exemplo).
3. Entre na pasta `controllers` e instale as dependências:

   ```
   cd controllers
   pip install -r requirements.txt
   ```

4. Copie o arquivo `.env.example` para `.env` e preencha a senha do MySQL e a `SECRET_KEY`. O `.env` fica só no seu computador e não vai para o GitHub.
5. Inicie o site:

   ```
   python app.py
   ```

6. Abra `http://127.0.0.1:5000` no navegador.

O envio de e-mail para recuperar a senha é opcional. Sem ele configurado, o link de recuperação aparece no terminal.

## Estrutura

- `controllers/app.py`: rotas do site
- `controllers/controllers/`: lógica de cada parte (login, receitas, perfil, comentários, notas, favoritos)
- `controllers/models/`: acesso às tabelas do banco
- `controllers/views/templates/`: páginas HTML
- `controllers/static/`: CSS, JavaScript e imagens enviadas

---

### Outros projetos

- [Projeto Jornada](https://github.com/JPilati/Projeto-Jornada): app em Flutter para controle de documentos, colaboradores e frota · [Site](https://jpilati.github.io/Projeto-Jornada/)
- [Arquitetura de Software](https://github.com/JPilati/Avaliacao-Arquitetura-de-Software): projeto em equipe com a arquitetura de uma editora digital
- [Front-End](https://github.com/JPilati/Front-End): aulas e exercícios de HTML, CSS e JavaScript · [Site](https://jpilati.github.io/Front-End/)
- [Calculadora](https://github.com/JPilati/Calculadora): calculadora simples em HTML, CSS e JavaScript · [Site](https://jpilati.github.io/Calculadora/)

[Ver todos os projetos no meu perfil](https://github.com/JPilati)
