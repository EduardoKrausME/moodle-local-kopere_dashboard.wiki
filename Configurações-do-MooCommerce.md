Primeiro, no seu WordPress, vá em _WooCommerce_ >> _Configurações_ depois na aba _API_ e na sub-aba _Configurações_:

![Imagem 1](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura_01.png)

Ative o **Ativar a API REST** e salve.

Após, vá em _WooCommerce_ >> _Configurações_ vá na aba _API_ e na sub-aba _Chaves/apps_:

![Imagem 2](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura_02.png)

Clique em **Adicionar chave** e ao carregar o formulário, em _Descrição_ coloque **MooCommerce**, em _Usuário_ selecione um administrador, e em _Permissões_ selecione **Ler**:

> Como o MooCommerce só lerá seu Wordpress, não tem como ele alterar nada ou mudar layout ou funcionalidades.

![Imagem 3](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura_03.png)

Cliquem em **Gerar uma Chave de API** e será criado uma chave a você.

![Imagem 4](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura_04.png)

## Configurando o MooCommerce

Após vá ao _MooCommerce_, clique em Configurações no topo ![Setting](https://raw.githubusercontent.com/EduardoKrausME/moodle-local-kopere_dashboard/master/pix/prints/setting-icon.png) e coloque os dados do WooCommerce neste formulário:

![Imagem 5](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura_05.png)

Assim que for preenchendo os dados, o _MooCommerce_ valida os dados e já deixa o status logo abaixo. Assim em tempo real você sabe se esta seguindo os paços corretamente.

## Configuração do Webhooks

Por último, vá em _WooCommerce_ >> _Configurações_ vá na aba _API_ e na sub-aba _ Webhooks_:

![Imagem 6](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura_06.png)

Clique em **Adicionar Webhook** e a seguinte tela aparecerá:

![Imagem 7](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura_07.png)

Preencha da seguinte forma:

* _Nome_ adicione um nome à este Webhook;
* _Status_ tem que estar **Ativo**;
* _Tópico_ tem que estar **Pedido Atualizado**;
* _URL de  entrega_ coloque a URL que esta nas [Configuração do Webhooks](#configura%C3%A7%C3%B5es-do-moocommerce).

> Lembre-se que se _Status_, _Tópico_ e _URL de  entrega_ não estiver correto, o MooCommerce não vai funcionar.