1. O usuário deve ser capaz de cadastrar autores (Machado de Assis, J. R. R. Tolkien, Fernando Sabino, etc.). 

2. O usuário deve ser capaz de cadastrar categorias de livros (infantil, infanto-juvenil, romance, policial, etc.).

3. O usuário deve ser capaz de cadastrar livros (Memórias Póstumas de brás Cubas, O Senhor Dos Anéis, O encontro Marcado, etc.).

4. Ao cadastrar livros as opções de inserção de Autores e Categorias deve estar disponível (dropdowns).

5. Após inserido os itens (autor, categoria, livro) devem estar disponíveis as seguintes funcionalidades:

Visualizar listagem / Editar item / Visualizar detalhes do item / Excluir item

### Template
O template usado pode ser  encontardo em: [Admin-Dashboard](http://startbootstrap.com/template-categories/admin-dashboard/)

### EntityFramework
No desenvolvimento do sistema foi usado o EntityFramework, por essa razão, não uma camada de aplicação. Já que o EntityFramework se encarrega da camada de aplicação. Alguns dos métodos usados: Add, SaveChanges, Find, Remove.

### Contexto
No contexto tem-se a classe DBLivro que é uma representação do DB.

### Domínio
No domínio temos a representação de cada uma das tabelas do Banco de Dados.

### Controle de versão
Para o controle de versão foi usado o SourceTree com o GitHub.



