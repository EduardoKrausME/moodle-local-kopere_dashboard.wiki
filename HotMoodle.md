## Configuração inicial

No topo da página, localize o Icone de configuração ![Setting Icon](https://github.com/EduardoKrausME/moodle-local-kopere_dashboard/blob/master/pix/prints/setting-icon.png?raw=true) e abrirá o popup de configuração.!

![Popup de Configuração](https://github.com/eduardokraus/moodle-local-kopere_dashboard/blob/master/pix/prints/hotmoodle/Captura_01.png?raw=true)

### URL de Callback:

A URL de Callback é a URL que você deve criar uma nova integração em [app-vlc.hotmart.com/tools/webhook](https://app-vlc.hotmart.com/tools/webhook) conforme imagem abaixo:

![Hotmart](https://github.com/eduardokraus/moodle-local-kopere_dashboard/blob/master/pix/prints/hotmoodle/Captura_02-1.png)

Clique em + e após isso coloque conforme a imagem:

![Hotmart](https://github.com/eduardokraus/moodle-local-kopere_dashboard/blob/master/pix/prints/hotmoodle/Captura_03-2.png)

### Token do Hotmart:

Este é o Token único gerado pelo Hotmart é um identificador para o Kopere saber que os dados estão realmente vindo do Hotmart e não de um ataque externo. Este Token deve ser copiado do Hotmart e adicionado no Moodle. 

Para consegui-lo, vá em [app-vlc.hotmart.com/tools/webhook](https://app-vlc.hotmart.com/tools/webhook), aba **Documentation** e copie e poste na aba configuração do HotMoodle.

![Hotmart](https://github.com/eduardokraus/moodle-local-kopere_dashboard/blob/master/pix/prints/hotmoodle/Captura_04.png)

### Ação de vencimento da Inscrição:

Neste campo é apenas informado o padrão que o Moodle usar quando o período da matricula expirar.