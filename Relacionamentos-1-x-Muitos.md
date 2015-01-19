### Categoria

Cada categoria pode estar em vários livros.
        
`public virtual ICollection<Livro> Livros { get; set; }  `

### Livro

Trecho de código abaixo é colocado na tabela que possui a chave estrangeira.

Cada livro possui uma categoria. 
Cada categoria pode estar relacionada a vários livros.

`public int CategoriaId { get; set; }`

`public virtual Categoria Categoria { get; set; }` 