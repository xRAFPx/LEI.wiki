email.js contém as funções necessárias à autenticação do utilizador num sistema email e enviar o email com o formato correto para ser interpretado pela plataaforma de gestão. O  modulo utilizado para a utilização dos serviços email é o 'nodemailer', que é o modulo especifico para o nodejs enviar emails. É composto por:
* uma variavel smtpTransport, que irá conter as credenciais e a ligação ao serviço mail.
* uma variavel htmlContent que consiste no formato do email que irá conter as variaveis dos pedidos.
* a função de enviar, que irá enviar o email criada anteriormente.