**O Artur faz login na aplicação**
Sendo que o Artur, quer entrar na sua conta da Help2Everyone, faz o login da plataforma

**Cenário 1: Login com sucesso**
- Dado que estou na plataforma da Help2Everyone,   
E clico no botão de login (canto superior direito),   
E escolho conta de voluntário,   
- Quanto introduzo os meus dados de entrada (email e password)
- Então sou direcionado para a minha conta pessoal da Help2Everyone, o botão de login passa a funcionar como botão de logout

**Cenário 2: Login com erros**
- Dado que estou na fase final de login
- Quando introduzo os meus dados de entrada
- Então a página é atualizada com uma mensagem de erro

**********************************************************
**O Artur faz uma candidatura a uma ação de voluntariado**
Sendo o Artur, um utilizador da Help2Eveyone, 
Quero candidatar-me a uma ação de voluntariado publicada na plataforma 

**Cenário1: Candidatura com sucesso**
- Dado que estou na página da Help2Everyone, na secção de Eventos, com o login efetuado,   
E clico no evento específico que me chamou à atenção,   
E entro na página do evento,  
- Quando clico no botão “aderir”, 
- Então a página atualiza e apresenta o texto “Candidatura enviada com sucesso” 

**Cenário2: Candidatura com erros**
- Dado que estou na página de um evento no qual eu pretendo participar, com o login efetuado, 
- Quando clico no botão “aderir”. 
- Então a página atualiza com uma mensagem de erro. 
