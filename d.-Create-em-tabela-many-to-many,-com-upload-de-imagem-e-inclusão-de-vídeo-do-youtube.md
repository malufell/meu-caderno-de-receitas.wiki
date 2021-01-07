## Métodos build e create em tabela many-to-many, com upload de imagens e inclusão de vídeo do youtube através de URL

O método para criação de registros em tabelas com associação many-to-many possui alguns detalhes a mais do que seria implementado em uma tabela sem relacionamentos.

Além disso, a criação de um registro na tabela "Receitas" foi uma etapa do meu projeto em que aprendi muitas coisas legais, como upload de imagem e cadastro de vídeo do youtube através da URL informada pelo usuário (por isso que o título desse texto ficou gigante :joy:).


[Neste meu último texto](https://github.com/malufell/meu-caderno-de-receitas/wiki/c.-Tabelas-com-relacionamentos-many-to-many-e-one-to-many) eu já compartilhei como configurei os relacionamentos entre as tabelas (many-to-many e one-to-many), por isso vou seguir deste ponto em diante :blush:

**Bora pro conteúdo novo:**

1. [View - formulário para cadastro de Receitas](#view---formulário-para-cadastro-de-receitas)
   1. [Inclusão de vídeo do youtube via URL do usuário](#inclusão-de-vídeo-do-youtube-via-url-do-usuário-clapper)
   2. [Seleção de categorias](#seleção-de-categorias-white_check_mark-white_check_mark)
2. [Controller - método build para exibição do formulário e rota GET](#controller---método-build-para-exibição-do-formulário-e-rota-get)
3. [Controller - método create na tabela com relacionamento many-to-many e rota POST](#controller---método-create-na-tabela-com-relacionamento-many-to-many-e-rota-post)
4. [Upload de imagens com o Multer e preview antes do upload](#upload-de-imagens-com-o-multer-e-preview-antes-do-upload)
5. [Concluindo](#concluindo)

--- 

### View - formulário para cadastro de Receitas

Essa é a versão atual do meu formulário para cadastro de receitas, implementado com o [EJS](https://github.com/malufell/meu-caderno-de-receitas/wiki/5.-EJS-e-Sequelize-juntos,-no-padr%C3%A3o-MVC!#configurando-a-view-ejs-para-receber-os-dados-do-modelo) e estilizado quase totalmente com as classes do bootstrap:

![image](https://user-images.githubusercontent.com/62160705/103567002-c2cf5180-4ea1-11eb-8cfd-3451446a3e18.png)

<br>

- na pasta "views", arquivo `receitas-cadastro.ejs` tenho o código completo do meu formulário, incluindo as funções em javascript para o upload de imagens e URL do vídeo:

```ejs
<!doctype html>
<html lang="pt-br">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cadastro de Receita</title>
    <link rel='stylesheet' href='/styles/main.css' />
    <link rel='stylesheet' href='/styles/receita.css' />
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.5.3/dist/css/bootstrap.min.css"
        integrity="sha384-TX8t27EcRE3e/ihU7zmQxVncDAy5uIKz4rEkgIXeMed4M0jlfIDPvg6uqKI2xXr2" crossorigin="anonymous">
</head>

<body>
    <%- include('../views/partials/nav-user.ejs') %>
        <main>
            <div class="container">
                <div class="container-fluid">
                    <div class="row-1">

                        <div class="p-2">
                            <h4 class="mb-0 text-center">Cadastrar Receita</h4>
                        </div>

                        <!-- config POST com envio para URL desejada. encType é para funcionamento do Multer -->
                        <form action='/receitas-cadastro' method='post' encType="multipart/form-data">

                            <!-- input escondido que serve para enviar ao backend o ID do video do youtube -->
                            <input type="hidden" name="idVideo" id="idVideo">

                            <!-- campo Nome da receita -->
                            <div class="form-group mt-4">
                                <label>Nome da receita</label>
                                <input type="text" name="nome" class="form-control" maxlength="55" required>
                            </div>

                            <!-- upload de imagem -->
                            <div class="form-group mt-4">
                                <label>Selecionar imagem</label>
                                <div>
                                    <div>
                                        <img class="preview-img w-50 mb-1">
                                    </div>
                                    <input class="file-chooser" type="file" name="file" accept="image/*" capture />
                                </div>
                            </div>

                            <!-- video do youtube -->
                            <div class="form-group mt-4">
                                <label for="url-youtube">Incluir link do youtube com vídeo da receita</label>
                                <div class="input-group">
                                    <input id="url-youtube" type="url" name="video"
                                        class="url-video-youtube form-control"
                                        placeholder="Exemplo: https://www.youtube.com/watch?v=91VC1OnjZi8">
                                    <div class="input-group-append">
                                        <button class="btn btn-sm btn-outline-secondary" type="button"
                                            onclick="return montaEmbed();">Incluir!</button>
                                    </div>
                                </div>
                                <div id="preview-video" hidden>
                                    <iframe class="mt-3 pr-5" width="400" height="300" id="video" frameborder="0"
                                        allowfullscreen></iframe>
                                </div>
                            </div>

                            <!-- seleção de categorias -->
                            <div class="form-group mt-4">
                                <label>Selecionar Categorias</label>

                                <div class="categorias mt-2 mb-2">
                                    <div class="form-check-inline">
                                        <% categorias.forEach(function(categoria) { %>
                                            <label class="form-check-label categoria mr-4">
                                                <input type="checkbox" name="categorias" class="form-check-input"
                                                    value="<%= categoria.id %>">
                                                <%= categoria.categoria %>
                                            </label>
                                        <% }) %>
                                    </div>
                                </div>
                            </div>

                            <!-- campo Lista de Ingredientes -->
                            <div class="form-group mt-4">
                                <label>Lista de Ingredientes</label>
                                <textarea class="form-control" name="ingredientes" rows="5"
                                    placeholder="Exemplo: 1 colher de sopa de fermento"></textarea>
                            </div>

                            <!-- campo Modo de Preparo -->
                            <div class="form-group mt-4">
                                <label>Modo de Preparo</label>
                                <textarea class="form-control" name="preparo" rows="5"
                                    placeholder="Exemplo: Bater no liquidificador os ingredientes líquidos por 3 minutos"></textarea>
                            </div>

                            <!-- campo para inclusão de dicas -->
                            <div class="form-group mt-4">
                                <label>O pulo do gato ;)</label>
                                <textarea class="form-control" name="dicas" rows="2"
                                    placeholder="Exemplo: Sempre utilizar no mínimo dois ovos, pois com somente um não da o ponto."></textarea>
                                <small class="text-muted mb-4">
                                    Aquela dica que faz toda a diferença!
                                </small>
                            </div>

                            <!-- botão submit -->
                            <div class="form-group col p-0 m-0 mt-4">
                                <button type="submit" class="btn btn-dark btn-block">Cadastrar receita</button>
                            </div>
                        </form>

                    </div>
                </div>
            </div>
        </main>
        <%- include('../views/partials/footer.ejs') %>

        <script>

            //imagem da receita
            const $ = document.querySelector.bind(document);
            const previewImg = $('.preview-img');
            const fileChooser = $('.file-chooser');
            fileChooser.onchange = e => {
                const fileToUpload = e.target.files.item(0);
                const reader = new FileReader();
                reader.onload = e => previewImg.src = e.target.result;
                reader.readAsDataURL(fileToUpload);
            };

            //video da receita - url youtube
            function montaEmbed(event) {
                let url = document.querySelector('.url-video-youtube').value;
                let ID = '';
                //pega o ID do video do youtube  
                url = url.replace(/(>|<)/gi, '').split(/(vi\/|v=|\/v\/|youtu\.be\/|\/embed\/)/);
                if (url[2] !== undefined) {
                    ID = url[2].split(/[^0-9a-z_\-]/i);
                    ID = ID[0];
                } else {
                    ID = url;
                }

                //monta link embed 
                const urlEmbed = "https://www.youtube.com/embed/" + ID;

                //inclui link no source do iframe  
                document.getElementById('video').src = urlEmbed;

                //inclui o ID pra salvar no bd
                document.getElementById('idVideo').value = ID;

                //exibe a div com o vídeo
                document.getElementById("preview-video").hidden = false;

                return urlEmbed;
            }
        </script>
</body>
</html>
```

<br>

:sweat_smile: Agora vou por partes:

- nome, lista de ingredientes, modo de preparo e dicas (pulo do gato): são informações simples digitadas pelo usuário e salvas na tabela, não vou entrar em detalhes;
- upload de imagem: feito através do Multer - um middleware do node - comento sobre ele no [último tópico desse texto](#upload-de-imagens-com-o-multer-e-preview-antes-do-upload)!
- inclusão de vídeo do youtube: feita através de uma função com expressão regular que transforma a URL no padrão embed;
- seleção de categorias: as categorias listadas estão em uma tabela separada ("Categorias") e são renderizadas na página, assim, ao criar uma nova categoria, a informação no formulário estará sempre atualizada.

<br>

### Inclusão de vídeo do youtube via URL do usuário :clapper:

A possibilidade de cadastrar vídeo é uma parte importante da minha aplicação, já que hoje em dia quase todas as pessoas encontram receitas no youtube. O desafio aqui foi o seguinte: 

A forma "padrão" de exibir um vídeo na página HTML é através do elemento [iframe](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/iframe), que recebe como `src` um link contendo o `embed`.

No youtube, a forma de obter um link do vídeo para incorporar na página seria ir em "Compartilhar" > "Incorporar", onde abrirá as opções abaixo. A URL da página na parte superior não é igual ao link que consta na opção incorporar: 

![image](https://user-images.githubusercontent.com/62160705/103574138-2d868a00-4eae-11eb-8205-fcbe3ae43af0.png)

:collision: Então este era o meu problema: eu não queria que o usuário precisasse ir em "compartilhar" > "incorporar" > copiar link iframe e etc... Para as pessoas mais leigas isso pode ser um tanto complicado! Eu gostaria que o usuário pudesse apenas copiar a URL do youtube e colar no meu formulário. 

:bulb: Depois de muita pesquisa, eu consolidei algumas dicas/informações encontradas para criar uma solução que atendesse o que eu gostaria (viva o livre compartilhamento de informações \o/), estas foram as principais:

1. Como obter o ID do vídeo com javascript: utilizei como base o código [deste repositório](https://gist.github.com/takien/4077195) que eu encontrei através de uma dúvida no stackoverflow. <br>
2. Como incluir o link no source do iframe: me inspirei no código [encontrado aqui](https://pt.stackoverflow.com/questions/28064/inserir-v%C3%ADdeo-ou-html-ou-js-externo-em-uma-div). <br>
3. Como utilizar o hidden para mostrar o iframe somente após o clique em "incluir", [entendi aqui](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/hidden).

<br>

O importante é observar que a URL do youtube contém a informação necessária para montar o link embed, que é o ID do vídeo (neste exemplo é "wt3xOjPoWPE"):
- URL do youtube: https://www.youtube.com/watch?v=wt3xOjPoWPE
- link embed: https://www.youtube.com/embed/wt3xOjPoWPE

Obs.: podem existir variações sobre a estrutura da URL do youtube. Eu pesquisei em diversas fontes e existem diferentes exemplos de código para cobrir essas possibilidades (considerando que eu sou iniciante em programação e ainda não cheguei no nível de montar um código melhor dos que já existem :sweat_smile:). Por fim, este que utilizei atendeu aos testes que fiz.

<br> 

:bulb: **Como ficou essa solução no meu projeto:**

Abaixo separei os trechos da view mostrada acima, que correspondem somente ao vídeo.
- para salvar no banco de dados somente o ID do video do youtube, envio essa informação para o backend através deste primeiro input com name "idVideo";
- o usuário cola a URL completa no input de name "video" e 
- clica no botão "incluir", que irá chamar a função "montaEmbed"

```EJS
<!-- input escondido que serve para enviar ao backend o ID do video do youtube -->
<input type="hidden" name="idVideo" id="idVideo">
                            
<!-- video do youtube -->
<div class="form-group mt-4">
    <label for="url-youtube">Incluir link do youtube com vídeo da receita</label>
    <div class="input-group">
    
        <!-- input onde o usuário cola a URL do youtube -->
        <input id="url-youtube" type="url" name="video"
            class="url-video-youtube form-control"
            placeholder="Exemplo: https://www.youtube.com/watch?v=91VC1OnjZi8">
            
        <!-- botão "incluir", que irá chamar a função que tratará a URL -->    
        <div class="input-group-append">
            <button class="btn btn-sm btn-outline-secondary" type="button"
                onclick="return montaEmbed();">Incluir!</button>
        </div>
    </div>
    
    <!-- div com o iframe, ela fica escondida (hidden) até que o usuário clique em "incluir" -->
    <div id="preview-video" hidden>
        <iframe class="mt-3 pr-5" width="400" height="300" id="video" frameborder="0"
            allowfullscreen></iframe>
    </div>
</div>
```

- A função montaEmbed faz uma série de coisas:
  - separa o ID do vídeo da URL que foi colada no input
  - monta o link embed, que é ""https://www.youtube.com/embed/" + o ID que foi separado na etapa anterior
  - inclui este link no source do iframe
  - muda o hidden do iframe para "false", para que agora ele seja exibido na tela (se este input não iniciar com hidden ficará um espaço em branco, do tamanho do video, na tela)
  - inclui o ID do video no input "video" para que este seja enviado ao backend (essa é a informação que será salva na tabela)

```javascript
//video da receita - url youtube
function montaEmbed(event) {

    let url = document.querySelector('.url-video-youtube').value;
    let ID = '';
    //pega o ID do video do youtube  
    url = url.replace(/(>|<)/gi,'').split(/(vi\/|v=|\/v\/|youtu\.be\/|\/embed\/)/);
    if(url[2] !== undefined) {
        ID = url[2].split(/[^0-9a-z_\-]/i);
        ID = ID[0];
    } else {
        ID = url;
    }
    //monta link embed 
    const urlEmbed = "https://www.youtube.com/embed/" + ID;

    //inclui link no source do iframe  
    document.getElementById('video-youtube').src = urlEmbed;

    //exibe a div com o vídeo
    document.getElementById('preview-video').hidden = false;

    //inclui o ID no hidden pra salvar no bd
    document.getElementById('video').value = ID;

    return urlEmbed;
}
```
Obs.: sei que há muitas responsabilidades por aqui, mas no momento estou realmente focada em implementar as soluções necessárias, minha próxima etapa será aprimorá-las.

<br>

Este é o resultado (eu gostei muito! :heart_eyes:):

![inclusao-video](https://user-images.githubusercontent.com/62160705/103682994-5f5c2700-4f68-11eb-8a24-14719aa4fb4a.gif)


O ID do vídeo será enviado para o backend e salvo no banco de dados, conforme mostrarei no código do Controller correspondente ao método `create`. O método que exibe a receita cadastrada recupera essa informação para exibição do vídeo (assunto para outro texto) :smile:

<br>

### Seleção de categorias :white_check_mark: :white_check_mark:

No [controller](https://github.com/malufell/meu-caderno-de-receitas/wiki/5.-EJS-e-Sequelize-juntos,-no-padr%C3%A3o-MVC!#vamos-come%C3%A7ar-com-o-padr%C3%A3o-mvc) é realizada a busca de todas as categorias da tabela "Categorias" e essa informação é repassada para view através da variável chamada "categorias".

As categorias são listada na view com apoio do `forEach`, então para cada categoria existente eu gero um input do tipo "checkbox", atribuindo o ID da categoria ao `value` e exibindo na tela o nome da categoria (infelizmente ao invés de "nome" eu criei o campo da tabela com "categoria", por isso ficou essa coisa estranha `<%= categoria.categoria %>` :no_good: kk)

```EJS
<!-- seleção de categoras -->
<div class="form-group mt-4">
    <label>Selecionar Categorias</label>

    <div class="categorias mt-2 mb-2">
        <div class="form-check-inline">
            <% categorias.forEach(function(categoria) { %>
                <label class="form-check-label categoria mr-4">
                    <input type="checkbox" name="categorias" class="form-check-input" value="<%= categoria.id %>">
                    <%= categoria.categoria %>
                </label>
            <% }) %>
        </div>
    </div>
</div>
```

Assim, sempre que houver a criação de uma nova categoria, a informação estará atualizada no meu formulário de cadastro.

Obs.: [aqui nesse texto](https://github.com/malufell/meu-caderno-de-receitas/wiki/3.-Primeiros-passos-com-EJS#meus-primeiros-passos-utilizando-o-ejs) eu compartilhei informações sobre a exibição de variáveis na view com EJS.

--- 

### Controller - método build para exibição do formulário e rota GET

Para exibir o formulário de cadastro configurado na view, é necessário criar um método no Controller que faça a criação de um objeto "receita" vazio, porque este formulário é usado na criação e também na edição de receitas. Sem passar a variável "receita" para view, não conseguirei utilizar o mesmo formulário para editar a receita futuramente (em outro texto vou compartilhar como fiz isso).

Este objeto vazio não deve ficar salvo no banco de dados, portanto, utilizei o método [build](https://sequelize.org/master/manual/model-instances.html) do sequelize, conforme consta na documentação: *este método não se comunica com o banco de dados de forma alguma (nem mesmo é assíncrono)! Isso ocorre porque o método build cria apenas um objeto que representa dados que podem ser mapeados para um banco de dados.*

Outro detalhe é que incluí um método para buscar todas os registros da tabela "Categorias", essa informação também é enviada para view e utilizada para listar todas elas em um check box (conforme comentei no [tópico anterior](#seleção-de-categorias-white_check_mark-white_check_mark)).

Assim ficou a configuração:

**Método:**

- Na pasta "Controller", arquivo `receitas-controller.js`:

```javascript
static async exibeFormularioReceita(req, resp) {
  try {
        const categorias = await database.Categorias.findAll();
        const receita = database.Receitas.build({
            nome: "",
            imagem: "",
            video: "",
            ingredientes: "",
            preparo: "",
            dicas: ""
        });

        return resp.render('receitas-cadastro', {
            receita: receita,
            categorias: categorias,
            usuario: req.user.id,
        });

    } catch (error) {
        return resp.render('error', { error, message: error.message });
    }
};
```    

**Rota:**

Essa é a rota GET que chama o método acima criado!
- Na pasta "routes", arquivo `receitas.js`:

```javascript
const express = require('express');
const router = express.Router();
const Receitas = require('../controllers/receitas-controller');

//cria objeto receitas vazio
router.get('/receitas-cadastro', Receitas.exibeFormularioReceita);
```

---

### Controller - método create na tabela com relacionamento many-to-many e rota POST

Hora de criar o método que irá receber os dados do usuário e criar um registro no banco de dados!

Obs.: compartilhei informações sobre o método create em uma tabela sem associação no texto ["Cadastro de usuários com validação de dados no back end"](https://github.com/malufell/meu-caderno-de-receitas/wiki/8.-Cadastro-de-usu%C3%A1rios-com-valida%C3%A7%C3%A3o-de-dados-no-back-end#configurando-o-m%C3%A9todo-de-cria%C3%A7%C3%A3o-de-usu%C3%A1rios).

Neste exemplo de agora, a tabela "Receitas" possui um relacionamento many-to-many com a tabela "Categorias". Ao criar o registro de uma receita, a tabela de junção "ReceitasCategorias" também deverá ser atualizada. Por isso irei focar nestes detalhes novos.

- Na pasta "Controller", arquivo `receitas-controller.js`, este é o código completo do método `create`:

```javascript
const database = require('../models');

static async cadastraReceita(req, resp) {
      const categorias = req.body.categorias;

      try {
          const receita = await database.Receitas.create({
              nome: req.body.nome,
              imagem: (req.file ? req.file.filename : null),
              video: req.body.video,
              ingredientes: req.body.ingredientes,
              preparo: req.body.preparo,
              dicas: req.body.dicas,
              usuario_id: req.user.id,
              categorias: req.body.categorias
          });

          if (categorias && categorias.length > 0) {
              receita.setCategorias(categorias);
          }
          
          return resp.redirect('/receitas/' + receita.id);

      } catch (error) {
          return resp.render('error', { error, message: error.message });
      };
  };
```    

Obs.: o campo "imagem" tem uma particularidade - `(req.file ? req.file.filename : null)` - essa condição verifica se há `req.file`, se sim, significa que houve upload de imagem com o multer (próximo tópico), então o nome do arquivo será salvo na tabela Receitas, depois eu capturo esse nome para exibir a imagem no método de busca :sunglasses:

Como consta na [documentação do sequelize](https://sequelize.org/master/manual/assocs.html#special-methods-mixins-added-to-instances), *quando uma associação é definida entre dois modelos, as instâncias desses modelos ganham métodos especiais para interagir com suas contrapartes associadas. ...os nomes que o Sequelize dá a estes métodos especiais são formados por um prefixo (por exemplo get, add, set) concatenado com o nome do modelo (com a primeira letra maiúscula).*

- as categorias selecionadas na view (`req.body.categorias`) serão salvas na constante "categorias";
- no trecho abaixo, a condição verifica se há alguma categoria, em caso positivo implementa o "método especial":

```
if (categorias && categorias.length > 0) {
    receita.setCategorias(categorias);
}
```

Mas a realidade é que ao ler a documentação, eu não entendi totalmente de que forma isso deveria ser implementado. Então novamente o código compartilhado [aqui nesse repositório](https://github.com/HigoRibeiro/youtube_many2many) me ajudou muito! :raised_hands:

Dessa forma, ao criar uma receita, a tabela de junção também será atualizada :white_check_mark:

**Rota:**

- Essa é a rota POST que chama o método acima criado! 

```javascript
const express = require('express');
const router = express.Router();
const Receitas = require('../controllers/receitas-controller');

//cadastra uma nova receita
router.post('/receitas-cadastro', upload.single('file'), Receitas.cadastraReceita);
```
Obs.: o trecho `upload.single('file')` corresponde ao Multer (upload de imagens), conforme detalho já no próximo tópico :wink:

---

### Upload de imagens com o Multer e preview antes do upload

Utilizei o [Multer](https://www.npmjs.com/package/multer), um middleware do node, para implementar essa funcionalidade no meu projeto.

Eu não fazia ideia de como funcionava um upload de imagens, aprendi praticando conforme o tutorial que o Flávio [compartilhou aqui](http://cangaceirojavascript.com.br/express-realizando-upload-multer/), que eu indico muito para quem também precisa aprender essa funcionalidade. [Aqui neste outro tutorial](http://cangaceirojavascript.com.br/preview-imagens-upload/) ele mostra como configurar o preview da imagem antes do upload, o que é um recurso fundamental para o usuário ter certeza de que selecionou a imagem correta!

Depois de praticar os dois tutoriais em um projeto separado, fiz a implementação no meu projeto e ficou da seguinte forma:

Abaixo separei os trechos que estão na minha view e se referem ao upload de imagem.

- formulário:
```EJS
<!-- encType é para funcionamento do Multer -->
<form action='/receitas-cadastro' method='post' encType="multipart/form-data">  
  ...

<!-- upload de imagem -->
  <div class="form-group mt-4">
      <label>Selecionar imagem</label>
      <div>
          <div>
              <img class="preview-img w-50 mb-1">
          </div>
          <input class="file-chooser" type="file" name="file" accept="image/*" capture />
      </div>
  </div>
...  
```

- configuração do multer, parte 1 (está logo abaixo do formulário):
  - essa etapa é responsável pelo preview da imagem antes do upload!

```javascript
//imagem da receita
const $ = document.querySelector.bind(document);
const previewImg = $('.preview-img');
const fileChooser = $('.file-chooser');
fileChooser.onchange = e => {
    const fileToUpload = e.target.files.item(0);
    const reader = new FileReader();
    reader.onload = e => previewImg.src = e.target.result;
    reader.readAsDataURL(fileToUpload);
};
```

- configuração do multer, parte 2 (coloquei esse trecho no meu arquivo de rotas para facilitar a implementação, futuramente vou ajeitar):

```javascript
const express = require('express');
const router = express.Router();
const multer = require('multer');
const path = require('path');
const Receitas = require('../controllers/receitas-controller');

const storage = multer.diskStorage({
    destination: function (req, file, cb) {
        cb(null, 'app/public/uploads/')
    },
    filename: function (req, file, cb) {
        cb(null, `${file.fieldname}-${Date.now()}${path.extname(file.originalname)}`);
    }
});

const upload = multer({ storage });

//cadastra uma nova receita
router.post('/receitas-cadastro', upload.single('file'), Receitas.cadastraReceita);
```

Onde:
- o multer deve ser importado no arquivo (require);
- a const `storage` é onde está definido qual o destino dos arquivos recebidos via upload (aqui é a pasta "app/public/uploads/") e também qual será o padrão para salvar o nome dos arquivos (eu defini que será "file" + data e hora (em [milissegundos](https://www.epochconverter.com/)) + extensão do arquivo, por exemplo: "file-1609162235439.jpg");
- a const `upload` configura a instância do multer para utilizar o que foi definido em `storage`;
- na rota POST, mesmo endpoint que eu incluí no meu formulário (`'/receitas-cadastro'`), há o middleware do multer como parâmetro: `upload.single('file')` (aqui quero permitir somente uma imagem por receita);

Este é o resultado final do upload de imagens com preview:

![upload-imagem](https://user-images.githubusercontent.com/62160705/103682229-5a4aa800-4f67-11eb-950d-51fa61efa96e.gif)

<br>

Obs.: após o cadastro, é feito o redirecionamento para a página que exibe a receita que foi cadastrada (assunto para outro texto).

---

### Concluindo

Bom, feito tudo isso, a criação de receitas na minha aplicação está praticamente pronta :heart_eyes:

Inicialmente eu iria falar apenas sobre o método create, porém achei que seria mais interessante mostrar a solução completa (acho que com textos menores e mais fragmentados às vezes a compreensão do todo se torna mais difícil)!

Creio que consegui registrar os pontos mais relevantes que aprendi durante a estruturação do meu cadastro de Receitas! Relacionado a este assunto, ainda irei compartilhar o método de edição e busca de receitas, pois eles também possuem algumas particularidades interessantes.

![gif](https://media.giphy.com/media/d3g1lkA1srw1c3Di/giphy.gif)

Até a próxima!









