* O componente App é o componente inicial que utiliza os componentes Navbar e Covid para criar a página inicial.

* A classe App não possui construtor.

* O componente Navbar, ao ser chamado na linha 10, é-lhe enviada uma variável history que corresponde ao histórico da sessão. Isto permite que depois no componente Navbar seja utilizado o histórico da sessão para enviar o screenshot para a página do formulário, sem que seja preciso guardar a imagem.