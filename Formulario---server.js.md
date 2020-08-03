O servidor utiliza vários módulos de forma a garantir uma melhor resposta aos problemas.
* express
* cors
* dotenv
* path
* cookie-parser

Como se trata de um servidor de um formulário que permite o envio de um email com anexos, o limite dos dados enviados foi necessário de ser alterado. O limite foi definido nos 50Mb, a partir das linhas de código abaixo, indicadas nas linhas 11 e 12 do ficheiro correspondente.

`app.use(express.json({limit: "50mb"}));`
`app.use(express.urlencoded({limit: "50mb", extended: true, parameterLimit:50000}));`