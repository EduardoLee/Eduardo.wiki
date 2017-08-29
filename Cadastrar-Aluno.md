### NOME
Cadastro de aluno
### DESCRIÇÃO
Cadastro de alunos no sistema
### ATORES
Funcionário da Secretaria

Aluno
### PRÉ-CONDIÇÕES
1. Documentos do responsável do aluno, para os menores de idade.
* RG
* CPF
* COMPROVANTE DE RESIDÊNCIA
* ASSINATURA

2. Documentos do aluno
* RG
* CPF
* HISTÓRICO DO ENSINO FUNDAMENTAL
* COMPROVANTE DE RESIDÊNCIA
* ASSINATURA
### FLUXO PRINCIPAL
1. Funcionário seleciona opção "cadastrar aluno"

2. Confere documentos e preenche os dados

3. Salva o cadastro

4. Imprime o comprovante de matrícula e recolhe as assinaturas

5. Finaliza e volta para tela de início
### FLUXOS ALTERNATIVOS
1. Alteração de aluno

    1.1 Funcionário seleciona opção "alterar aluno"

    1.2 Altera os dados ou exclui o cadastro

    1.3 Salva as alterações
### ESTRUTURA DE DADOS
**1. Aluno**

    1.1 Nome

    1.2 RG

    1.3 CPF

    1.4 Endereço

    1.5 Telefone

    1.6 Data de nascimento

    1.7 Turma

    1.8 Data de entrada

    1.9 Histórico escolar

**2. Responsável**

    2.1 Nome

    2.2 RG

    2.3 CPF

    2.4 Endereço

    2.5 Telefone

    2.6 Alunos relacionados

    2.7 Data de nascimento
### REGRAS DE NEGÓCIO
1. Os alunos são organizados numa sequência numeral crescente, cujo números são por ordem de cadastramento.