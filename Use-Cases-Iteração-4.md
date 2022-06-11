**O Artur faz um anúncio de voluntariado**
Sendo o Artur, o responsável pelas ações de voluntariado da empresa BioLiving e está registado na Help2Everyone, 
Quero fazer um anúncio de voluntariado 

**Cenário 1: Anúncio de ação de voluntariado**
- Dado que fiz login na Help2Everyone com uma conta do tipo empresa,   
E entro na minha conta pessoal   
- Quando seleciono o botão de criar evento, E termino o preenchimento dos campos necessários 
- Então a página atualiza com uma mensagem de sucesso e o evento criado fica acessível na página de “Eventos” 

********************************************************************
**O Artur pesquisa uma ação de voluntariado por tema**
Sendo o Artur, um estudante de Biologia e visitante do site Help2Everyone, 
Quero pesquisar uma ação de voluntariado na área de Conservação Ambiental 

**Cenário 1: Pesquisa com sucesso** 
- Dado que estou na página Help2Everyone, na seção de Eventos,   
E escolho no Cabeçalho de pesquisa a opção de filtrar por tema,   
E escolho “Ambiente”    
- Quando seleciono o botão de iniciar pesquisa 
- Então a página de resultados inclui “Limpeza de Praia”, “Limpeza do Rio”, “Reflorestação de Pinhal” 

**Cenário 2: Pesquisa sem resultados** 
- Dado que estou na página Help2Everyone, na secção de Eventos,   
E Escolho no Cabeçalho de pesquisa a opção de filtrar por Distrito E escolho “Braga”,   
- Quando seleciono o botão de iniciar pesquisa 
- Então a página de resultado apresenta a menção “Não há resultados para a tua pesquisa”

*******************************************************************************
**O Artur faz registo na aplicação**
Sendo que o Artur, quer participar em ações de voluntariado, 
Quero me registar na plataforma da Help2Everyone de modo a poder candidatar-me às várias ações geridas pela plataforma. 

**Cenário 1: Registo com sucesso**
- Dado que estou na página de registo da Help2Everyone 
- Quando termino o preenchimento dos campos necessários 
- Então a página atualiza com uma mensagem de sucesso e faz o login automático 

**Cenário 2: Registo sem sucesso**
- Dado que estou na página de registo da Help2Everyone 
- Quando termino o preenchimento dos campos necessários 
- Então a página atualiza com uma mensagem de erro e os campos mal preenchidos ficam sinalizados a vermelho 

 
