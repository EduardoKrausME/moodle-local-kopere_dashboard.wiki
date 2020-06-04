Primeiro, no seu WordPress, vá em _WooCommerce_ >> _Configurações_ depois na aba _Avançado_ e na sub-aba _API_REST_.

Clique em **Adicionar chave** e ao carregar o formulário, em _Descrição_ coloque **MooCommerce**, em _Usuário_ selecione um administrador, e em _Permissões_ selecione **Ler**:

![Imagem 1](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura-V3-01.png)

> Como o MooCommerce só lerá seu Wordpress, não tem como ele alterar nada ou mudar layout ou funcionalidades. Então não existe nenhuma possibilidade de "antes estava funcionando"...

Cliquem em **Gerar uma Chave de API** e será criado uma chave a você.

![Imagem 4](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura-V3-02.png)

## Configuração do Webhooks

Por último, vá em _WooCommerce_ >> _Configurações_ vá na aba _API_ e na sub-aba _Webhooks_:

Clique em **Adicionar Webhook** e a seguinte tela aparecerá:

![Imagem 7](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura-V3-03.png)

Preencha da seguinte forma:

* _Nome_ adicione um nome à este Webhook;
* _Status_ tem que estar **Ativo**;
* _Tópico_ tem que estar **Pedido Atualizado**;
* _URL de  entrega_ coloque a URL que esta nas [Configuração do Webhooks](#configura%C3%A7%C3%B5es-do-moocommerce).

> Lembre-se que se _Status_, _Tópico_ e _URL de  entrega_ não estiver correto, o MooCommerce não vai funcionar.

## Configurando o MooCommerce

Após vá ao _MooCommerce_, clique em Configurações na lateral ![Setting](https://raw.githubusercontent.com/EduardoKrausME/moodle-local-kopere_dashboard/master/pix/prints/setting-icon.png) e coloque os dados do WooCommerce neste formulário:

![Imagem 5](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/moocommerce/Captura-V3-04.png)

Assim que for preenchendo os dados, o _MooCommerce_ valida os dados e já deixa o status logo abaixo. Assim em tempo real você sabe se esta seguindo os paços corretamente.