

Legenda:
    * Formato de entidade: Entidade (atributos)
    * Identificador único: <u>**negrito e sublinhado**</u>
    * Referência: <u>sublinhado</u> e identificado posteriormente


Aluno (<u>**documento**</u>, nome, idade, telefone, email)


Curso(<u>**número**</u>, nome)


Matrícula(<u>**número**, aluno, curso</u>)
aluno referencia Aluno(documento)
curso referencia Curso(número)


DisciplinasCursadas( matrícula, disciplina)
matrícula referencia Matrícula(número)
disciplina referencia Disciplina(código)

Horário(hora, dia da semana, Semana A/B,disciplina,semestre)
disciplina referencia disciplina(código)
semestre referencia semestre(codigo)


Pré-requisito(Obrigatório, Eixo, Carga horária mínima/máxima, disciplinascursadas)
# disciplinacursadas referencia DisciplinasCursadas(código)





PedidoDeMatrícula(sessão,CHmin,CHmáx, tipo,matricula,disciplina)
# matricula referencia Matricula(numero)
# disciplina referencia disciplina(código)


Disciplina(código, nome, CH)
# cursoCodigo referencia curso(código)
# professorSiape referencia professor(siape)


Professor(documento, nome)


Currículo(implantação,disciplinascursadas)
# disciplinacursadas referencia DisciplinasCursadas(código)


Campus(nome)


Semestre(ano, semestre)