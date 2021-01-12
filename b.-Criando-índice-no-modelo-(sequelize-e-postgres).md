## Configurando o índice no modelo sequelize (com postgres)

Quando fiz a criação dos meus modelos, ainda não tinha aprendido sobre o uso de index em tabelas, por isso deixei essa configuração passar :confused:

Durante a criação do meu método de busca fiz a atualização do modelo para configurar o índice, então aproveito para compartilhar este conteúdo.

Obs.: [aqui neste texto](https://github.com/malufell/meu-caderno-de-receitas/wiki/4.-Sequelize-com-PostgreSQL) eu já compartilhei como configurei o sequelize e fiz a criação de um modelo.

**Conteúdo:**
1. [Utilização do índice em tabelas](#utilização-do-índice-em-tabelas)
2. [Configurando um arquivo de migração - addIndex](#configurando-um-arquivo-de-migração---addindex)
3. [Consultando no Postgres se o índice foi criado](#consultando-no-postgres-se-o-índice-foi-criado)
4. [Erro ao cadastrar e-mail duplicado](#erro-ao-cadastrar-e-mail-duplicado)
5. [Como desfazer a criação do index](#como-desfazer-a-criação-do-index)
6. [Concluindo](#concluindo)


---

### Utilização do índice em tabelas

O índice serve para otimizar as buscas no banco de dados. Por exemplo, ele ordena os dados em ordem alfabética, então se eu for realizar uma busca por "Malu" o sistema não precisa percorrer todos os registros da tabela, somente aqueles que começam com a letra "M".

Como pode ser lido na [documentação do postgres](https://www.postgresql.org/docs/9.1/indexes-intro.html):

*Os índices são uma forma comum de aprimorar o desempenho do banco de dados. Um índice permite que o servidor de banco de dados encontre e recupere linhas específicas muito mais rápido do que faria sem um índice. Mas os índices também adicionam sobrecarga ao sistema de banco de dados como um todo, portanto, devem ser usados com cuidado.*

*Supondo que exista a seguinte tabela:*

```SQL
CREATE TABLE test1 (
    id integer,
    content varchar
);
```

*E o aplicativo emite muitas consultas do formulário:*

```SQL
SELECT content FROM test1 WHERE id = constant;
```

Neste exemplo, *sem preparação prévia, o sistema teria que varrer toda a tabela test1 , linha por linha, para encontrar todas as entradas correspondentes. Se houver muitas linhas em "test1" e apenas algumas linhas (talvez zero ou uma) que seriam retornadas por tal consulta, este é claramente um método ineficiente. Mas se o sistema foi instruído a manter um índice na coluna id, ele pode usar um método mais eficiente para localizar linhas correspondentes. Por exemplo, pode ser necessário caminhar apenas alguns níveis de profundidade em uma árvore de pesquisa.*

:nerd_face: adorei essa analogia:

*Uma abordagem semelhante é usada na maioria dos livros de não ficção: termos e conceitos que são frequentemente consultados pelos leitores são coletados em um índice alfabético no final do livro. O leitor interessado pode escanear o índice com relativa rapidez e ir para a(s) página(s) apropriada(s), em vez de ter que ler o livro inteiro para encontrar o material de interesse. Assim como é tarefa do autor antecipar os itens que os leitores provavelmente irão consultar, é tarefa do programador de banco de dados prever quais índices serão úteis.*

<br>

Entendido o conceito, como eu não desejo criar um método ineficiente, bora pra criação do índice :sweat_smile:

---

### Configurando um arquivo de migração - addIndex

[Aqui nesse texto](https://github.com/malufell/meu-caderno-de-receitas/wiki/a.-Atualizando-um-modelo-Sequelize) eu compartilhei sobre a criação dos arquivos de migração, por isso vou partir logo para configuração.

Neste caso irei utilizar a opção `addIndex`. Na configuração irei indicar o nome do index ('index_usuarios_on_email') e configurar que essa coluna é única (não poderá haver dois registros com o mesmo e-mail).

- o arquivo ficará da seguinte forma:

```javascript
'use strict';
module.exports = {
    up: async (queryInterface, Sequelize) => {
        await queryInterface.addIndex('Usuarios', ['email'], {
            indexName: 'index_usuarios_on_email',
            unique: true
        })
    },
    down: async (queryInterface, Sequelize) => {
        await queryInterface.removeIndex('Usuarios', ['email']);
    }
}
```

Por fim, executar a migração para atualizar a tabela no banco de dados, comando: `npx sequelize-cli db:migrate`.

---

### Consultando no Postgres se o índice foi criado

No psql (console para linha de comando do postgres) irei consultar se deu tudo certo com a criação do índice, através do comando `select * from "pg_indexes" where tablename = 'Usuarios';`.

Abaixo o retorno esperado:

![image](https://user-images.githubusercontent.com/62160705/103239185-8cd32000-492b-11eb-8441-e999431d4b71.png)

<br>

Tudo certo!

---

### Erro ao cadastrar e-mail duplicado

Agora, ao tentar criar um usuário com e-mail que já está cadastrado no banco, retorna erro de validação:

```javascript
Validation error
SequelizeUniqueConstraintError: Validation error
```

Obs. 1: neste ponto do meu projeto eu ainda não havia configurado a validação de dados, por isso o erro está no seu "formato original".

Obs. 2: [aqui neste texto](https://github.com/malufell/meu-caderno-de-receitas/wiki/8.-Cadastro-de-usu%C3%A1rios-com-valida%C3%A7%C3%A3o-de-dados-no-back-end#valida%C3%A7%C3%A3o-de-dados-no-back-end---validatorjs-e-hooks) eu já fiz um relato bem completo sobre como estruturei a validação de dados da minha aplicação, incluindo o campo e-mail citado acima.

---

### Como desfazer a criação do index

A minha primeira criação do index não deu certo, eu não lembro exatamente o motivo, por isso desfiz ela e criei novamente, seguindo a configuração que compartilhei acima.

Considerando isto, fica aqui também o registro sobre como desfiz a criação do index :grin:

- Executar o comando para desfazer a migração:

```
npx sequelize-cli db:migrate:undo
```

Esse comando desfaz a última migração, conforme o que foi implementando no método "down" da migração:

```
    down: async (queryInterface, Sequelize) => {
        await queryInterface.removeIndex('Usuarios', ['email']);
    }
```

- Depois eu ajustei o arquivo de migração e executei ela novamente através do comando  `npx sequelize-cli db:migrate` ;)

---

### Concluindo

Infelizmente eu não lembro o que havia feito de errado quando tentei configurar o index pela primeira vez, mas foi em razão disso que anotei estes passos para compartilhar em um texto :)

No fim é bem simples e rápido!

![gif](https://media.giphy.com/media/9Sf9K2843MtCE/giphy.gif)

Até a próxima!

