# O SASS
O projeto utiliza-se do _SASS_ que é um pré-processador de _CSS_. Dentre as vantagens estão:

* Utilização de variáveis e funções dentro do arquivo _CSS_. 
* Opção de exportar todos os arquivos relacionados ao estilo, em **apenas um arquivo CSS** minificado.

## Como funciona

É preciso ter instalado o _SASS_ na máquina ([instruções aqui](http://sass-lang.com/)). Depois é só entrar na pasta do projeto e deixá-lo _vigiando_:

`sass --watch sass/main.scss:css/main.css --style compressed --no-cache`

No comando acima:
* apontamos o arquivo _SASS_ que importa todos os arquivos de estilo (`sass/main.scss`);
* escolhemos o arquivo final que será exportado (`css/main.css`);
* deixamos o arquivo _CSS_ exportado minificado (_compressed_);
* desabilitamos a opção de cache do _SASS_ (_no-cache_);