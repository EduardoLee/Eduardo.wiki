### DESCRIÇÃO
Transferir um aluno para outra turma
### ATORES
Funcionário da secretaria
### PRÉ-CONDIÇÕES
* [Cadastrar Aluno](https://github.com/EduardoLee/Eduardo/wiki/Cadastrar-Aluno)
* [Cadastrar Turma](https://github.com/EduardoLee/Eduardo/wiki/Cadastrar-Turma)
### FLUXO PRINCIPAL
1. Funcionário seleciona opção "transferir aluno"
2. Sistema mostra as turmas do ano correspondente ao do aluno
3. Funcionário seleciona a turma desejada
4. Sistema consulta o limite de alunos
5. Concluir transferência

### FLUXOS ALTERNATIVOS
1. Limite de alunos por turma atingido
    1.1 Sistema consulta a quatidade de alunos na turma desejada
    1.2 Emite um aviso "Turma cheia"
    1.3 Sistema volta para o ínicio
### ESTRUTURA DE DADOS
(Estrutura)

1.{Campo 1}

2.{Campo 2}

3.{Campo 3}

### REGRAS DE NEGÓCIO
(RN1){Regra de negócio 1}