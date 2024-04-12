## Requisitos Funcionais:
* RF_01 = O sistema deve permitir o cadastro dos usuários, requisitando informações pessoais necessárias;
* RF_02 = O sistema deverá pesquisar sobre a veracidade dos diplomas enviados pelos(as) médicos(as);<br>
* RF_03 = Usuários já cadastrados devem poder logar em sua conta independente do dispositivo;
* RF_04 = Pacientes cadastrados devem poder solicitar uma consulta com um médico, dando detalhes sobre o motivo;
* RF_05 = O sistema deve selecionar o profissional de saúde mais apropriado para o paciente;
* RF_06 = O paciente pode fazer uma chamada de emergência direta para o SAMU;
* RF_07 = O sistema deve permitir que  o paciente avalie o médico e vice-versa;
* RF_08 = O sistema deve permitir que o médico faça uma denúncia em relação ao paciente e vice-versa;
* RF_09 = O sistema deve fornecer o boleto ao cliente, caso o cliente escolha realizar o pagamento após a consulta;<br>
* RF_10 = O sistema deve enviar o dinheiro até o profissional selecionado para o cliente;<br>
* RF_11 = O sistema deve fazer a requisição ao banco para o débito automático, caso o cliente escolha realizar o pagamento de forma automática.<br>

## Requisitos Não Funcionais:
>### Requisitos Não Funcionais de Qualidade:
* RNF_01 = O sistema deverá ser intuitivo, tanto para médicos, quanto para pacientes e Stakeholders em geral;<br>
* RNF_02 = O sistema deverá manter a segurança de seus usuários, por meio de autenticação que consiste de usuário/ID e senha;
* RNF_03 = O sistema deve responder prontamente as ações do usuário, com no máximo 3 segundos de resposta;<br>
* RNF_04 = O sistema deve operar 24 horas por dia e 7 dias por semana;<br>
* RNF_05 = O sistema deve ter uma relação interna com o SAMU;<br>
* RNF_06 = O sistema é feito tanto para dispositivos móveis quanto para computadores;<br>

>### Requisitos Não Funcionais de Restrição de Técnica:
* RNF_07 = A segurança será afeita a partir de uma API denominada Watson;
* RNF_08 = A linguagem de programação utilizada para fazer o sistema será Python;
* RNF_09 = O sistema utilizará o Banco de Dados MongoDB capaz de armazenar os dados pessoais, tanto de pacientes quanto de médicos.

## Stakeholders:
* Médicos buscando fonte de renda e/ou experiência;
* Pacientes em busca atendimento na própria residência;
* Pessoas de baixa renda procurando por atendimentos a baixo custo;
* O SAMU, cujo atendimento pode ser agilizado;
* Hospitais, que se tornarão concorrência devido à disputa por pacientes e médicos;
* Técnicos de informática que serão responsáveis pela manutenção dos servidores e a segurança dos dados;
* Farmácias buscando parcerias para alavancar vendas.