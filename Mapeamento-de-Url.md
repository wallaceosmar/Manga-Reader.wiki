Para adicionar uma mapeamento de url deve se editar o arquivo _config.php_.
Atualmente o mapeamento da url e feito pela classe _Routing_.

# Mapeamento
Para adicionar um mapeamento que sera utilizado deve se utilizar o método _get_, _post_ ou _add_ se desejar adicionar ambos os métodos _get_ e _post_

## GET
Ao utilizar o método get ele apenas ira mapear a url se o método de acesso a url for get.

* O primeiro parâmetro deve ser a url a ser mapeada mas também é aceito utilizar <nome_parametro> para representar um paramento que poderá ser utilizado pela função.
* O segundo parâmetro deve ser um array contento alguma informação sobre o _controller_ a ser utilizado se o _controller_ não for especificado no primeiro parâmetro como entrada de valor, por padrão o action sempre sera index se não for informado, e _plataform_ é nulo por ser utilizado para separa diferentes tipos de aplicação.

`Routing::get('/example', ['controller' => 'example', 'action' => 'index' ]);`

## POST
Igual ao get mas ele é utilizado apenas para passar valores entre o cliente para o servidor.

* O primeiro parâmetro deve ser a url a ser mapeada mas também é aceito utilizar <nome_parametro> para representar um paramento que poderá ser utilizado pela função.
* O segundo parâmetro deve ser um array contento alguma informação sobre o _controller_ a ser utilizado se o _controller_ não for especificado no primeiro parâmetro como entrada de valor, por padrão o action sempre sera index se não for informado, e _plataform_ é nulo por ser utilizado para separa diferentes tipos de aplicação.

`Routing::post('/example', ['controller' => 'example', 'action' => 'index' ]);`

## ADD
* O primeiro parâmetro deve ser um array informando se quais os métodos de acesso do servidor.
* O segundo parâmetro deve ser a url a ser mapeada mas também é aceito utilizar <nome_parametro> para representar um paramento que poderá ser utilizado pela função.
* O terceiro parâmetro deve ser um array contento alguma informação sobre o _controller_ a ser utilizado se o _controller_ não for especificado no primeiro parâmetro como entrada de valor, por padrão o action sempre sera index se não for informado, e _plataform_ é nulo por ser utilizado para separa diferentes tipos de aplicação.

`Routing::add(['get','post'],'/example', ['controller' => 'example', 'action' => 'index' ]);`