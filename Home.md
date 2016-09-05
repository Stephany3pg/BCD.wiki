

Legenda:

*       Formato de entidade: Entidade (atributos)
*       Identificador único: <u>**negrito e sublinhado**</u>
*       Referência: <u>sublinhado</u> e identificado posteriormente


Aluno (<u>**documento**</u>, nome, idade, telefone, e-mail)



Curso(<u>**número**</u>, nome, <u>campus</u>)
*       campus referencia Campus(nome)


Matrícula(<u>**número**</u>, <u>aluno</u>, <u>curso</u>)
*        aluno referencia Aluno(documento)
*        curso referencia Curso(número)


DisciplinasCursadas( <u>**matrícula**</u>, <u>**disciplina**</u>)
*        matrícula referencia Matrícula(número)
*        disciplina referencia Disciplina(código)

Horário(hora, dia da semana, Semana A/B,disciplina,semestre)
*        disciplina referencia disciplina(código)
*        semestre referencia semestre(codigo)


Pré-requisito(Obrigatório, Eixo, Carga horária mínima, Carga horária máxima)


DisciplinasExigidas(disciplina, préRequisito)
*       disciplina referencia Disciplina(código)
*       préRequisito referencia Pré-requisito(obrigatório)

PedidoDeMatrícula(sessão,CHmin,CHmáx, tipo,<u>matricula</u>,<u>disciplina</u>)
*        matricula referencia Matricula(numero)
*        disciplina referencia disciplina(código)


Disciplina(<u>**código**</u>, nome, CH, <u>fase</u>)
*       fase referencia Semestre(semestre)


Professor(documento, nome, <u>campus</u>)
*       campus referencia Campus(nome)

DisciplinasMinistradas(<u>**professor**</u>, <u>**disciplina**</u>)
*        disciplina referencia Disciplina(código)
*        professor referencia Professor(documento)

Currículo(<u>**implantação**</u>,<u>curso</u>)
*        curso referencia Curso(número)


Campus(nome)


Semestre(ano,<u>**semestre**</u>)