## Ajustando os tipos de dados e limite de caracteres no modelo Sequelize

Enquanto desenvolvia o método para criação de receitas, me deparei com o erro ***"value too long for type character varying(255)"***.

Neste texto vou compartilhar como fiz para resolver o "problema" :)

Obs.: [aqui neste texto](https://github.com/malufell/meu-caderno-de-receitas/wiki/4.-Sequelize-com-PostgreSQL) eu já compartilhei como configurei o sequelize e fiz a criação de um modelo.

**Conteúdo:**

1. [Descobrindo o problema](#descobrindo-o-problema)
2. [Ajustando o modelo](#ajustando-o-modelo)
3. [Criando um arquivo de migração para atualizar a tabela no banco de dados](#criando-um-arquivo-de-migração-para-atualizar-a-tabela-no-banco-de-dados)
4. [Configurando o arquivo de migração](#configurando-o-arquivo-de-migração)
5. [Concluindo](#concluindo)

---

### Descobrindo o problema

Após uma pesquisa, descobri que criei as colunas da minha tabela com o tipo String, porém, por padrão o Sequelize considera o limite de 255 caracteres, caso a quantidade não seja especificada, conforme consta na documentação:

![image](https://user-images.githubusercontent.com/62160705/103226181-4b7e4880-490a-11eb-9664-a0b30fbc2d16.png)

Por isso, ao tentar cadastrar uma receita eu estava recebendo o erro *"value too long for type character varying(255)"*, já que a lista de ingredientes e o modo de preparo continham mais do que 255 caracteres.

Então seria necessário modificar os DataTypes para TEXT, opção que praticamente não limita a quantidade de caracteres.

[Diferença entre os tipos de dados PostgreSQL TEXT e VARCHAR](http://www.sqlines.com/postgresql/datatypes/text): *A única diferença entre TEXT e VARCHAR (n) é que você pode limitar o comprimento máximo de uma coluna VARCHAR, por exemplo, VARCHAR (255) não permite a inserção de uma string com mais de 255 caracteres. Tanto TEXT quanto VARCHAR têm o limite superior de 1 Gb, e não há diferença de desempenho entre eles ([de acordo com a documentação do PostgreSQL](https://www.postgresql.org/docs/13/datatype-character.html)).*

---

### Ajustando o modelo

Inicialmente, meu modelo Receitas estava com a seguinte configuração:

```javascript
    Receitas.init({
      nome: DataTypes.STRING,
      imagem: DataTypes.STRING,
      video: DataTypes.STRING,
      ingredientes: DataTypes.STRING,
      preparo: DataTypes.STRING,
      dicas: DataTypes.STRING
    }, {
      sequelize,
      modelName: 'Receitas',
    });
    return Receitas;
};
```

Para ajustar os tipos de dados, fiz uma revisão dos campos conforme seria a minha necessidade:

- nome: deixei como string limitada a 50 caracteres;
- imagem e video: deixei como string, pois são campos onde salvo apenas nome de arquivos;
- ingredientes, preparo e dicas: foram os campos que mudei para DataTypes.TEXT, pois são campos de texto livre que não desejo limitar;


Modelo com atualização do DataTypes das colunas:

```javascript
    Receitas.init({
      nome: DataTypes.STRING(50),
      imagem: DataTypes.STRING,
      video: DataTypes.STRING,
      ingredientes: DataTypes.TEXT,
      preparo: DataTypes.TEXT,
      dicas: DataTypes.TEXT
    }, {
      sequelize,
      modelName: 'Receitas',
    });
    return Receitas;
};
```

Com o modelo ajustado, é necessário atualizar a tabela no banco de dados, aí que entram as migrações!

---

### Criando um arquivo de migração para atualizar a tabela no banco de dados

Como informado [na documentação do sequelize](https://sequelize.org/master/manual/migrations.html), *"assim como você usa sistemas de controle de versão como o Git para gerenciar mudanças em seu código-fonte, você pode usar migrações para manter o controle das mudanças no banco de dados."*.

Quando um modelo é criado, o arquivo de migração é criado junto. Neste caso de atualização de uma tabela o modelo já existe, então o arquivo de migração deverá ser criado e há basicamente duas possibilidades para isso:

1) rodar o comando `npx sequelize-cli migration:generate --name migration-skeleton` (claro que é possível colocar qualquer nome, registrei este porque está na documentação).

Isso criará "xxx-migration-skeleton.js" na pasta de migração:

```javascript
module.exports = {
  up: (queryInterface, Sequelize) => {
    // logic for transforming into the new state
  },
  down: (queryInterface, Sequelize) => {
    // logic for reverting the changes
  }
}
``` 

2) criar um novo arquivo manualmente através de um new file e nomear o arquivo conforme padrão do sequelize (data e hora em que ele foi criado).

Foi dessa forma que eu fiz e o meu arquivo foi nomeado como "20201130120000-change-column-receitas".

---

### Configurando o arquivo de migração

Neste meu caso, irei utilizar a opção de ["changeColumn"](https://sequelize.org/master/manual/query-interface.html#changing-the-datatype-of-a-column) para atualizar a minha tabela, onde constará apenas as colunas que sofrerão modificações:


```javascript
module.exports = {
    up: (queryInterface, Sequelize) => {
        return Promise.all([
            queryInterface.changeColumn('Receitas', 'nome', {
                type: Sequelize.STRING(50),
            }),
            queryInterface.changeColumn('Receitas', 'ingredientes', {
                type: Sequelize.TEXT,
            }),
            queryInterface.changeColumn('Receitas', 'preparo', {
                type: Sequelize.TEXT,
            }),
            queryInterface.changeColumn('Receitas', 'dicas', {
                type: Sequelize.TEXT,
            }),
        ])
    },
    down: (queryInterface, Sequelize) => {
        return Promise.all([
            queryInterface.changeColumn('Receitas', 'nome', {
                type: Sequelize.STRING,
            }),
            queryInterface.changeColumn('Receitas', 'ingredientes', {
                type: Sequelize.STRING,
            }),
            queryInterface.changeColumn('Receitas', 'preparo', {
                type: Sequelize.STRING,
            }),
            queryInterface.changeColumn('Receitas', 'dicas', {
                type: Sequelize.STRING,
            }),
        ])
    }
};
```

Para cada coluna que será atualizada eu configurei a "queryInterface.changeColumn", seguida do nome do modelo, nome da coluna e o tipo da alteração (type).
Conforme comentei [aqui](https://github.com/malufell/meu-caderno-de-receitas/wiki/4.-Sequelize-com-PostgreSQL#como-rodar-uma-migra%C3%A7%C3%A3o-para-atualizar-o-banco-de-dados): 
- ao rodar a migração acontecerá o que está definido em "up": changeColumn;
- em "down" consta a definição do que acontecerá quando for necessário desfazer essa migração, isto é, voltar as colunas para os tipos configurados originalmente.
            
<br>

Por fim é necessário rodar a migração para atualizar no banco de dados, através do comando `npx sequelize-cli db:migrate`, da mesma forma como já detalhei [aqui](https://github.com/malufell/meu-caderno-de-receitas/wiki/4.-Sequelize-com-PostgreSQL#como-rodar-uma-migra%C3%A7%C3%A3o-para-atualizar-o-banco-de-dados) :stuck_out_tongue_winking_eye:

---

### Concluindo

Pronto! Agora o erro *"value too long for type character varying(255)"* não me pega mais!

![gif](https://media.giphy.com/media/l0MYF44K8NgPSYwRa/giphy.gif)

Mesmo já tendo lido a documentação do sequelize e a parte sobre os DataTypes, acabei não me dando conta deste detalhe durante a criação da minha tabela, mas após ter encontrado este erro - nunca mais esqueci de refletir sobre a necessidade de limitar os caracteres das minhas tabelas - então foi um ótimo aprendizado :joy:

Até a próxima!

