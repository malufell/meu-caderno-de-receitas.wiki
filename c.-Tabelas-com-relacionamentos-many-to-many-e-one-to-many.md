## Como criar relacionamentos entre tabelas - Sequelize (many-to-many e one-to-many)

Até o momento, tenho 3 tabelas no meu projeto: Usuários, Receitas e Categorias. Ao incluir um registro na tabela "Receitas", devo informar o ID de um usuário cadastrado na tabela "Usuários" e também selecionar as categorias da receita, conforme as opções da tabela "Categorias". Aí que entram as associações entre as tabelas, conforme abaixo:

- a tabela "Usuários" tem um relacionamento de "um-para-muitos" (One-To-Many - :point_up: :hand:) com a tabela "Receitas"
  - isso significa que um usuário pode ter muitas receitas e uma receita pode ter somente um usuário!

<br>

- a tabela "Categorias" tem um relacionamento de "muitos-para-muitos" (Many-To-Many :hand: :hand:) com a tabela "Receitas"
  - portanto, uma categoria pode ter muitas receitas e uma receita pode ter muitas categorias!
 


Neste texto irei registrar como fiz essa configuração!
  
Obs.: [aqui nesse texto](https://github.com/malufell/meu-caderno-de-receitas/wiki/4.-Sequelize-com-PostgreSQL) eu já compartilhei como configurei o sequelize com postgres e como funciona a criação dos modelos.


**Conteúdo:**
1. [Esquema visual e tabela de junção](#esquema-visual-e-tabela-de-junção)
2. [Definindo as associações nos modelos](#definindo-as-associações-nos-modelos)
    1. [Configurando a tabela Usuários](#configurando-a-tabela-usuários)
    2. [Configurando a tabela Categorias](#configurando-a-tabela-categorias)
    3. [Configurando a tabela Receitas](#configurando-a-tabela-receitas)
4. [Atualizando as tabelas no banco de dados](#atualizando-as-tabelas-no-banco-de-dados)  
5. [Conteúdo adicional: como gerar o esquema visual de tabelas no PostgreSQL](#conteúdo-adicional-como-gerar-o-esquema-visual-de-tabelas-no-postgresql)
6. [Concluindo](#concluindo)

---
### Esquema visual e tabela de junção

O relacionamento many-to-many das tabelas "Receitas" e "Categorias" deu origem a tabela de junção chamada "ReceitasCategorias", como pode ser observado na [documentação do Sequelize](https://sequelize.org/master/manual/assocs.html#implementation-3).

Essa tabela de junção contém os IDs das receitas e os IDs das categorias e ela é criada automaticamente pelo sequelize depois que as associações foram configuradas. Por isso, o meu diagrama ficou da seguinte forma:

![BD receitas](https://user-images.githubusercontent.com/62160705/103305137-20b6f180-49e9-11eb-8797-7f54f765fe7a.jpg)

<br> 

Este é o resultado final, vou compartilhar como cheguei até aí :smile:

<br> 

Um exemplo do conteúdo da tabela de junção:

![image](https://user-images.githubusercontent.com/62160705/103310158-ba849b80-49f5-11eb-9638-2da2710efc70.png)

- a receita de ID 102 possui 3 categorias vinculadas: 1, 2 e 5;
- a categoria de ID 1 possui 3 receitas vinculadas: 102, 89 e 104;

Ao cadastrar uma nova receita com categorias, automaticamente a tabela de junção "ReceitasCategorias" é atualizada também! 

Em um próximo texto irei compartilhar como criar e buscar um registro com tabelas associadas.

---

### Definindo as associações nos modelos

Relembrando:
- "Usuários" tem um relacionamento One-To-Many com "Receitas"
- "Categorias" tem um relacionamento Many-To-Many com "Receitas"

No modelo há um local específico para configuração das associações - `static associate(models)` - conforme exemplo:

```javascript
'use strict';
const {
  Model
} = require('sequelize');
module.exports = (sequelize, DataTypes) => {
  class Usuarios extends Model {
  
  static associate(models) {
      // define association here
    }
  };
  Usuarios.init({
  ...
  return Usuarios;
};
```

Seguindo as orientações da [documentação](https://sequelize.org/master/manual/assocs.html), compartilho como ficaram as minhas configurações.

### Configurando a tabela Usuários:

- *Para criar um relacionamento Um-para-Muitos, as associações `hasMany` e `belongsTo` são usadas juntas.*
  - `hasMany` estará no modelo de "Usuários" (`belongsTo` estará na tabela "Receitas")
  - a associação acontecerá através da coluna "usuario_id"

- na pasta "models", arquivo "usuários" (ocultei informações que não são o foco aqui):

```javascript
'use strict';
const { Model } = require('sequelize');

module.exports = (sequelize, DataTypes) => {
  class Usuarios extends Model {

    //associação
    static associate(models) {
      Usuarios.hasMany(models.Receitas, {
        foreignKey: 'usuario_id'
      });
    }
    
  //config das colunas
  } Usuarios.init({
    ...
  });
  //hook
  Usuarios.beforeSave('validaSenha', (usuario) => {
    ...
  })
  return Usuarios;
};
```

### Configurando a tabela Categorias:

- *Para criar um relacionamento muitos para muitos, duas `belongsToMany` são usadas juntas.* Mas há mais detalhes:
  - `through`: string que contém o nome da tabela de junção, aqui será "ReceitasCategorias"
  - `as`: é um alias que especifica um nome para a chave estrangeira
  
- na pasta "models", arquivo "categorias":

```javascript
'use strict';
const { Model } = require('sequelize');
module.exports = (sequelize, DataTypes) => {
  class Categorias extends Model {

    static associate(models) {
      Categorias.belongsToMany(models.Receitas, {
        through: 'ReceitasCategorias',
        as: 'receitas',
        foreignKey: 'categoriaId'
      });
    }
  };
  //config das colunas
  Categorias.init({
    ...
  });
  return Categorias;
};
``` 

Obs.: em `foreignKey` inicialmente informei um nome como "categoria_id" e recebi um erro, não lembro exatamente qual era a mensagem, mas informava que não havia 'categoriaId' definida. O mesmo aconteceu na tabela receitas onde eu havia informado "receitas_id". Por isso eu ajustei os dois nomes para "categoriaId" e "receitaId", depois disso tudo funcionou :sweat_smile:


### Configurando a tabela Receitas:

A tabela "Receitas" será associada a Usuários e Categorias:
- "Receitas" `belongsTo` "Usuários":
  - com a mesma `foreignKey` informada no modelo de "Usuários" (`usuario_id`)
- "Receitas" `belongsToMany` "Categorias":
  - `through` deve ser o mesmo informado na tabela "Categorias": 'ReceitasCategorias'
   - com o alias "categorias" - este será o nome da coluna em que as categorias irão aparecer quando eu exibir um registro da tabela "Receitas"

- na pasta "models", arquivo "receitas":

```javascript
'use strict';
const {
  Model
} = require('sequelize');
module.exports = (sequelize, DataTypes) => {
  class Receitas extends Model {

    static associate(models) {
    
    //associação com a tabela Usuarios:
      Receitas.belongsTo(models.Usuarios, {
        foreignKey: 'usuario_id'
      });

    //associação com a tabela Categorias:
      Receitas.belongsToMany(models.Categorias, {
        through: 'ReceitasCategorias',
        as: 'categorias',
        foreignKey: 'receitaId'
      });
    };
    //config das colunas
    Receitas.init({
      ...
    });
    return Receitas;
};
``` 

- Obs. 1: criar um modelo "ReceitasCategorias" é uma opção, como citado na documentação do Sequelize, porém até o momento não senti a necessidade de manipular informações diretamente neste modelo, por isso ele não foi criado.

- Obs. 2: até chegar neste ponto, eu estava seguindo a documentação do Sequelize, mas depois fiquei meio perdida sobre como finalizar a configuração. Fiz algumas pesquisas e encontrei este tutorial que me ajudou muito:
  - Vídeo: https://www.youtube.com/watch?v=p83qrlaCRw4
  - Repositório: https://github.com/HigoRibeiro/youtube_many2many

---

### Atualizando as tabelas no banco de dados

Será criado um arquivo de migração para "ReceitasCategorias", com a seguinte configuração:

```javascript
module.exports = {
    up: async (queryInterface, DataTypes) => {
      await queryInterface.createTable('ReceitasCategorias', {
        id: {
          allowNull: false,
          autoIncrement: true,
          primaryKey: true,
          type: DataTypes.INTEGER,
        },
        receitaId: {
          type: DataTypes.INTEGER,
          references: { model: 'Receitas', key: 'id' },
          onDelete: 'CASCADE',
          allowNull: false,
        },
        categoriaId: {
          type: DataTypes.INTEGER,
          references: { model: 'Categorias', key: 'id' },
          onDelete: 'CASCADE',
          allowNull: false,
        },
        createdAt: {
          allowNull: false,
          type: DataTypes.DATE,
        },
        updatedAt: {
          allowNull: false,
          type: DataTypes.DATE,
        },
      });
    },
  
    down: async (queryInterface) => {
        await queryInterface.dropTable('ReceitasCategorias');
    },
  };
```

E no arquivo de migração da tabela Receitas, há os dois campos que possuem associação com as outras tabelas (categorias_id e usuario_id):

```javascript
'use strict';
module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('Receitas', {
      id: {
        allowNull: false,
        autoIncrement: true,
        primaryKey: true,
        type: Sequelize.INTEGER
      },
      nome: {
        type: Sequelize.STRING
      },
      imagem: {
        type: Sequelize.STRING
      },
      video: {
        type: Sequelize.STRING
      },
      ingredientes: {
        type: Sequelize.STRING
      },
      preparo: {
        type: Sequelize.STRING
      },
      dicas: {
        type: Sequelize.STRING
      },
      categorias_id: {
        allowNull: false,
        type: Sequelize.INTEGER,
        references: { model: 'Categorias', key: 'id'}
      },
      usuario_id: {
        allowNull: false,
        type: Sequelize.INTEGER,
        references: { model: 'Usuarios', key: 'id'}
      },
      createdAt: {
        allowNull: false,
        type: Sequelize.DATE
      },
      updatedAt: {
        allowNull: false,
        type: Sequelize.DATE
      }
    });
  },
  down: async (queryInterface, Sequelize) => {
    await queryInterface.dropTable('Receitas');
  }
};
```

E por fim, rodar a migração com o comando `npx sequelize-cli db:migrate`.

E pronto! As associações estão criadas, como é possível visualizar no diagrama que compartilhei no primeiro tópico :blush:

---

### Conteúdo adicional: como gerar o esquema visual de tabelas no PostgreSQL

Quando aprendi a usar alguns recursos do MySQL, lembro que era possível gerar de forma bem fácil o esquema visual das tabelas no banco. Agora ao procurar a mesma funcionalidade no PGAdmin que uso com o Postgres, descobri que não seria assim tãão simples :sweat_smile:

Por isso instalei o [DBVisualizer](https://www.dbvis.com/postgresql/), versão 11.0.6 e através dele consegui visualizar o diagrama.

- Assim ficou a configuração para acesso ao meu banco de dados, onde "receitas" é o nome do banco e em "Authentication" inseri os meus dados de acesso que estão configurados no Postgres:

![image](https://user-images.githubusercontent.com/62160705/103304110-82c22780-49e6-11eb-8703-e8200b34c297.png)

- Para visualizar o diagrama, na aba "databases":
  - clicar no nome do banco (aqui "receitas")
  - ir em "public"
  - em "table" clicar com o botão direito e selecionar "open in new tab" 
  - duas abas irão abrir, "tables" e "references", ir em "references"
  - no lado direito há o display de opções, onde é possível selecionar uma tabela, ou todas e demais configurações. Eu fleguei a opção "Referenced Only" para visualizar as minhas tabelas com associações
  - em "layout" é possível customizar a forma de visualização
  - e pronto :heart_eyes:
  
![image](https://user-images.githubusercontent.com/62160705/103304392-46db9200-49e7-11eb-8ecd-db70f02b63e6.png)

---

### Concluindo

Achei o relacionamento "um para muitos" bem simples de ser configurado.  

Onde senti mais dificuldade foi no relacionamento "muitos para muitos", principalmente depois na hora de estruturar os métodos de busca e criação, porque as informações que constam na documentação do Sequelize acabaram não sendo tão claras para mim.  

Mas no fim eu encontrei o tutorial que compartilhei acima e tudo se resolveu (viva o livre compartilhamento de informações \o/)!

![gif](https://media.giphy.com/media/LpA6tutCjfVTHpMqDP/giphy.gif)

Em um próximo texto irei compartilhar como fiz no meu projeto os métodos de criação e busca de receitas, mostrando como funciona a atualização dessas tabelas.

*PS 1: aqui está o texto com o método create:* [*Create em tabela many to many, com upload de imagem e inclusão de vídeo do youtube*](https://github.com/malufell/meu-caderno-de-receitas/wiki/d.-Create-em-tabela-many-to-many,-com-upload-de-imagem-e-inclus%C3%A3o-de-v%C3%ADdeo-do-youtube)

Até a próxima!



