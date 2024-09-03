## Problemas com o Sistema de Saúde de Cabo Verde 

Dificuldade para realização de fichas 
Descrição: Para realizar sua ficha no Centro de Saúde, para que possa marcar horário e ser atendido, precisa obrigatoriamente ir até lá. 

### Análise: 
* Pessoas que moram na zona rural, ou que trabalham o dia inteiro, muitas vezes não conseguem ir até o Posto de Saúde para realizar sua ficha, por causa da falta de transporte e de flexibilidade no horário. 

* Possível solução: A criação de um site onde as pessoas conseguem fazer suas fichas, marcar seus horários, saber quais médicos estão disponíveis, qual o horário de funcionamento, sem precisar sair de casa ou do trabalho. Assim, só precisam ir ao Posto de Saúde para realizar de fato sua consulta com o médico

**Levantamento de requisitos funcionais** 

| ID  | Descrição  | Entrada |  Saída | Pré-Condições |           
| ------------- | ------------- |------------- |-------------| -------------| 
| RF01  | Cadastro do usuário| Nome, CPF, Data de nascimento, telefone | Cadastro efetuado com sucesso!| Sistema deve estar online| 
| RF02| Agendamento de horário |Data, profissional, horário| Agendamento realizado com sucesso!| Médico deve estar disponível para atendimento | 
| RF03 | Login | Usuário e senha | Login no sistema | O sistema deve estar online | 
| RF04 | Login do profissional | Usuário e senha | Login no sistema | O sistema deve estar online| 


**Levantamento de requisitos não funcionais** 

| Tipo                | Descrição                                           |
|---------------------------|-----------------------------------------------------|
| Segurança                 | Todos os dados devem ser criptografados.           |
| Portabilidade             | O sistema deve ser compatível com Windows e Linux. | 
| Usabilidade               | A interface deve ser intuitiva e fácil de usar.    | 