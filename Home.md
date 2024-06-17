:homes: [Voltar para o SUMÁRIO](Home)
--- --- ---

--- --- ---
# História 02 - Manter medicamento
**Introdução**
Atualmente não existe uma forma muito eficaz para manter o cadastro de medicamentos o que causa uma má padronização destes cadastros o que prejudica o controle dos medicamentos.
<pre>FUNCIONALIDADE</pre>
><b>DADO</b> eu como técnico<br>
><b>QUANDO</b> acessar o Módulo de Medicamentos  opção “Cadastro”<br>
><b>ENTAO</b> desejo cadastrar medicamento.<br>

## Protótipo lista de medicamentos
![image](https://github.com/KleysonLuis07/KleysonTeste/assets/173061977/c93925af-ca31-4eaa-9c01-37ed349f4644)


## Regras Lista de medicamentos
- Exibir colunas contendo os registros dos medicamentos: ID, Princípio ativo, Nome comercial do medicamento, Concentração, Unidade, Apresentação, Administração, Controlado, AÇÕES;
- Permitir Filtrar por algum dos registros com auto complemento;
- Permitir limpas o campo de filtro;
- Exibir ações para editar os cadastros ou excluir um cadastro;
- Exibir paginação de 50 em 50 registros.
- Exibir botão "Cadastrar medicamento"
## Protótipo cadastro de medicamentos

![image](https://github.com/KleysonLuis07/KleysonTeste/assets/173061977/98be8684-d4bd-4dce-8564-7045441a5a03)

## Regras Cadastro de medicamentos

- Exibir popup para cadastro
- Exibir campos para preenchimento do usuário:
	- Princípio ativo: caixa de seleção. Exibir lista mantida na HU01 manter os princípios ativos
	- Exibir hint informando que deve ser de acordo com  a denominação comum brasileira
	- Nome medicamento: até 100 caracteres
	- Concentração: numérico até 3 dígitos
	- Unidade: caixa de seleção (MG/ML, MG)
	- Apresentação: caixa de seleção (Ampola, Comprimido, Bisnaga)
	- Administração:  caixa de seleção (Via oral, Intravenosa, Dermatológica)
	- Controlado: caixa de seleção (Sim, Não)
- Todos campos obrigatório
- Exibir botão "OK" para finalizar o cadastro
- Verificar se existem possíveis nomes similares do medicamento cadastrado e emitir mensagem "Medicamento com nome similar já cadastrado"

## Cenários

>**Cenário 1: Acessar módulo**
>>DADO que seja um perfil com permissões para acessar o módulo de cadastro<br/>
QUANDO acessar o menu "Medicamento"<br/>
E clicar na opção Cadastrar medicamento
ENTÃO apresentar opção Cadastrar medicamento<br/>

>**Cenário 2: Acessar módulo**
>>DADO que seja um perfil sem permissões para acessar o módulo de cadastro<br/>
QUANDO acessar o menu "Medicamento"<br/>
ENTÃO não apresentar opção Cadastrar medicamento, apenas consular os atuais<br/>

>**Cenário 3: Cadastrar medicamento**
>>DADO que seja um perfil com permissões para acessar o módulo de cadastro<br/>
QUANDO opção Cadastrar medicamento<br/>
ENTÃO apresentar poup com campos para preenchimento do cadastro<br/>

>**Cenário 4: Cadastrar medicamento sem erro**
>>DADO que seja um perfil com permissões para acessar o módulo de cadastro<br/>
QUANDO preencher os campos de forma correta<br/>
ENTÃO apresentar mensagem de sucesso ao finalizar o cadastro<br/>

>**Cenário 5: Cadastrar medicamento com erro**
>>DADO que seja um perfil com permissões para acessar o módulo de cadastro<br/>
QUANDO preencher os campos de forma incorreta ou deixar de preencher algum<br/>
ENTÃO apresentar mensagem de erro ou de campo obrigatório<br/>

```  
