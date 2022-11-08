Essa seção explica os passos para a execução do projeto.

### Requisitos:
Para clonar o projeto, usar os comandos da página do [repositório](https://github.com/flaboss/projeto_ROE).
É recomendado o uso do Docker para a execução visto que já existe uma imagem configurada para esse projeto. Para criar um container com essa imagem é necessário executar o comando `make container` dentro do diretório raiz do projeto.

Caso não queira executar via docker, as bibliotecas podem ser instaladas via o comando `make requirements` também dentro do diretório raiz do projeto.

É necessário que o ambiente que executará o projeto tenha acesso aos serviços de internet listados [na descrição do projeto](https://github.com/flaboss/projeto_ROE) pois o código faz uso de api's para a comunicação entre esses serviços.

As variáveis de ambiente contendo dados de login e api's devem ser configuradas em um arquivo `.env` que deve ser salvo na pasta raiz do projeto. Essas são as variáveis que devem ser configuradas:

`AIRTABLE_BASE_ID="xxx"` <br>
`AIRTABLE_API_KEY="xxx"`
`PUSHBULLET_API_KEY="xxx"`
`TELEGRAM_BOT="xxx"`
`TELEGRAM_CHAT_ID="xxx"`
`DATAPANE_API_KEY="xxx"`
`BITDOTIO_USERNAME="xxx"`
`BITDOTIO_PG_STRING="xxx"`

### Execução:
A execução do projeto pode ser feita via comando `make pipeline_run`. Visto que após a execução alguns arquivos de log são criados é recomendado executar o comando:
 `! cd projeto_ROE/ && make pipeline_run && make clean`

Esse comando pode ser agendado via scheduler como crontab para execução recorrente.