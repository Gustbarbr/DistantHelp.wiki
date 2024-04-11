## Requisitos Funcionais:
* RF_01 = Cadastrar:
O sistema deve permitir o cadastro dos usuários, requisitando nome, CPF, endereço, informações bancárias, email e senha
* RF_02 = Requisitar informações Paciente:
Após cadastrar, deve ser requisitado informações sobre o usuário, no caso do paciente, histórico médico, se toma medicamentos, gênero, idade, peso, altura
* RF_03 = Requisitar informações Médico:
Após cadastrar, deve ser requisitado informações sobre o usuário, no caso do médico, certificados de formação acadêmica, área de atuação, datas e horários de disponibilidade para realizar consultas e chamadas de emergência
* RF_04 = Fazer log-in:
Usuários já cadastrados devem poder logar em sua conta independente do dispositivo
* RF_05 = Agendar consulta:
Pacientes cadastrados devem poder solicitar uma consulta com um médico, dando detalhes sobre o motivo
* RF_06 = Aceitar consulta:
O software seleciona o médico mais adequado para realizar a chamada podendo aceitar ou recusar a consulta, caso recuse, o software solicita outro médico
* RF_07 = Chamada de emergência:
O paciente pode fazer uma chamada de emergência direta para o SAMU, caso haja um usuário médico próximo do local da chamada, também será notificado
* RF_08 = Avaliar paciente:
Após uma consulta, o médico pode avaliar o paciente, a avaliação é salva no perfil do paciente e pode ser vista por outros médicos
* RF_09 = Avaliar médico
Após uma consulta, o paciente pode avaliar o médico, a avaliação é salva no perfil do médico e pode ser vista por outros pacientes
* RF_10 = Denunciar médico
Após uma consulta, o paciente pode denunciar o médico para os administradores, requisitando um texto de justificativa com o relato
* RF_11 = Denunciar paciente
Após uma consulta, o médico pode denunciar o paciente para os administradores, requisitando um texto de justificativa com o relato

## Requisitos Não Funcionais:
>### Requisitos Não Funcionais de Qualidade:
* RNF_01 = O sistema deverá ser intuitivo, tanto para médicos, quanto para pacientes e Stakeholders em geral;<br>
* RNF_02 = O sistema deve responder prontamente as ações do usuário, com no máximo 3 segundos de resposta;<br>
* RNF_03 = O sistema deverá pesquisar sobre a veracidade dos diplomas enviados pelos(as) médicos(as);<br>
* RNF_04 = O sistema deve operar 24 horas por dia e 7 dias por semana;<br>
* RNF_05 = O sistema deve fazer a comunicação ao SAMU e citar suas informações;<br>
* RNF_06 = O sistema deve fornecer o boleto ao cliente, caso o cliente escolha realizar o pagamento após a consulta;<br>
* RNF_07 = O sistema é feito tanto para dispositivos móveis quanto para computadores;<br>
* RNF_08 = O sistema deve, a partir dos dados fornecidos pelo paciente, selecionar o melhor profissional da saúde para aquela pessoa;<br>
* RNF_09 = O sistema deve enviar o dinheiro até o profissional selecionado para o cliente;<br>
* RNF_10 = O sistema deve fazer a requisição ao banco para o débito automático, caso o cliente escolha realizar o pagamento de forma automática;<br>

>### Requisitos Não Funcionais de Restrição de Técnica:
* RNF_11 = O sistema deverá manter a segurança de seus usuários, por meio de autenticação que consiste de usuário/ID e senha;
* RNF_12 = A linguagem de programação utilizada para fazer o sistema será Python;
* RNF_13 = O sistema terá um Banco de Dados capaz de armazenar os dados pessoais, tanto de pacientes quanto de médicos.

## Stakeholders:
* Médicos buscando fonte de renda e/ou experiência;
* Pacientes em busca atendimento na própria residência;
* Pessoas de baixa renda procurando por atendimentos a baixo custo;
* O SAMU, cujo atendimento pode ser agilizado;
* Hospitais, que se tornarão concorrência devido à disputa por pacientes e médicos;
* Técnicos de informática que serão responsáveis pela manutenção dos servidores e a segurança dos dados;
* Farmácias buscando parcerias para alavancar vendas.