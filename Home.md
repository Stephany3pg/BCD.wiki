Legenda:
    - Formato de entidade: Entidade (atributos)
    - Identificador único: **negrito e sublinhado**
***

    - Referência: sublinhado e identificado posteriormente


Aluno (documento, nome, idade, telefone, email)


Curso(número, nome)


Matrícula(número, aluno, curso)
aluno referencia Aluno(documento)
curso referencia Curso(número)


DisciplinasCursadas( matrícula, disciplina)
matrícula referencia Matrícula(número)
disciplina referencia Disciplina(código)

Horário(hora, dia da semana, Semana A/B)


Pré-requisito(Obrigatório, Eixo, Carga horária mínima/máxima)


PedidoDeMatrícula(sessão,CHmin,CHmáx, tipo)


Disciplina(código, nome, CH)


Professor(documento, nome)


Currículo(implantação)


Campus(nome)


Semestre(ano, semestre)

