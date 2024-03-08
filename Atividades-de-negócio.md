## Paciente
* Cadastrar:
> Entrada: Nome, senha, data de nascimento, CPF, telefone e endereço. | Saída: ID.
* Login:
> Entrada: usuário ou ID e senha.
* Logout
* Solicitar consulta médica:
> Entrada: Sintomas atuais, histórico de cirurgias e histórico de doenças na família.
* Informar período disponível:
> Entrada: Informar datas e horários disponíveis e confirmar o local.
* Realizar chamada de urgência:
> Entrada: Localização, breve descrição do ocorrido.
* Abrir aba de pagamento:
> Entrada: informações de login.
* Pagamento por boleto:
> Entrada: boleto. | Saída: dinheiro.
* Avaliar médico
> Entrada: Texto de avaliação.
* Denunciar médico
> Entrada: Texto justificando denuncia. | Saída: Denuncia enviada para administradores.



## Médico
* Cadastrar:
> Entrada: Nome, senha, CPF, data de nascimento, telefone, endereço e certificado.
* Login:
> Entrada: usuário e senha.
* Logout
* Consultar agenda:
> Entrada: informar dias e horários disponíveis.
* Confirmar possibilidade do atendimento:
> Entrada: confirmar disponibilidade para ir ao local no período marcado.
* Abrir a aba de pagamento:
> Entrada: informações de login.
* Recebimento do dinheiro:
> Entrada: dinheiro distribuído pelo Distant Help.
* Avaliar paciente:
> Entrada: texto de avaliação.
* Denunciar paciente:
> Entrada: texto justificando denuncia. | Saída: denuncia enviada para administradores.



## Distant Help
* Registra as informações:
> Entrada médico: Nome, senha, CPF, telefone, endereço, data de nascimento e certificado. | Entrada paciente: Nome, senha, CPF, telefone, endereço e data de nascimento. | Saída paciente: ID.
* Triagem e criação de ficha:
> Entrada do paciente: Sintomas atuais, histórico de cirurgias e histórico de doenças na família.
* Selecionar médicos para o paciente:
> Entrada médico: Informar dias e horários disponíveis.
* Trocar dados entre médico e paciente:
> Entrada médico: Confirmar disponibilidade para ir ao local no período marcado. | Entrada paciente: Informar datas e horários disponíveis e confirmar o local. | Saída médico: Informações do paciente. | Saída paciente: Informações do médico.
* Buscar usuário:
> Entrada médico: informações de login do médico. | Entrada paciente: informações de login do paciente.
* Realizar pagamento automático:
> Entrada: dinheiro do paciente. | Saída: dinheiro.
* Realizar pagamento por boleto:
> Saída: envia o boleto ao paciente.
* Receber dinheiro:
> Entrada: dinheiro a partir do boleto pago pelo paciente. | Saída: dinheiro.
* Enviar o dinheiro ao médico:
> Entrada: dinheiro. | Saída: dinheiro destinado ao médico.
* Adicionar avaliações nos perfis:
> Entrada: Texto de avaliação.