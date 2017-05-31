# Usuários Online

## Live View

Live View é um recurso do Kopere Dashboard que mostra os usuários on-line em tempo real, que página estão acessando, se o foco esta na página ou não, tamanho do Monitor, qual navegador esta usando e se esta acessando de um smartfone e qual modelo do mesmo. 

Tudo isso em tempo real.

[Este recurso é gratuito na hospedagem](https://www.eduardokraus.com/hospedagem-moodle).

![Imagem 1](https://github.com/eduardokraus/moodle-local-kopere_dashboard/blob/master/prints/usersonline/Captura_01.png?raw=true)

## Configurando o servidor de [Node.JS](https://nodejs.org/)
 
Se você quer acompanhar em tempo real quem são os alunos que estão on-line e em quais páginas que eles navegando você precisa configurar o servidor de [Node.JS](https://nodejs.org/). 

Para instalar o Node.js é só seguir os tutoriais do próprio de denvolvedor em [https://nodejs.org/en/download/package-manager/](https://nodejs.org/en/download/package-manager/)

Após navegue até a pasta **node**, dentro da pasta _[moodle]/local/kopere_dashboard_ e execute o instalador de depências da seguinte forma:

```
# npn install
```

Após isso é só subir o serviço do Node.Js com o seguinte comando: 

```
node_modules/forever/bin/forever start server.js 
```

