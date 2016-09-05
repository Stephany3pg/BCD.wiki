#Diagrama ER projeto BCD 2016-2

Legenda:

1. Formato de entidade: Entidade (atributos)
2. Identificador único: <u>**negrito e sublinhado**</u>
3. Referência: <u>sublinhado</u> e identificado posteriormente


***

Aluno (<u>**documento**</u>, nome, idade, telefone, e-mail)

***

Curso(<u>**número**</u>, nome, <u>câmpus</u>)
*       câmpus referencia Câmpus(nome)

***
Matrícula(<u>**número**</u>, <u>aluno</u>, <u>curso</u>)
*        aluno referencia Aluno(documento)
*        curso referencia Curso(número)

***
DisciplinasCursadas( <u>**matrícula**</u>, <u>**disciplina**</u>)
*        matrícula referencia Matrícula(número)
*        disciplina referencia Disciplina(código)

***
Horário(<u>**hora**</u>, <u>**dia da semana**</u>, Semana A/B, <u>anos</u>, <u>semestre</u>)
*       semestre referencia Semestre(semestre)
*       anos referencia Semestre(ano)

***
Pré-requisito(<u>**obrigatório**</u>, Eixo, CH mín)

***

DisciplinasExigidas(<u>**disciplina**</u>, <u>**préRequisito**</u>)
*       disciplina referencia Disciplina(código)
*       préRequisito referencia Pré-requisito(obrigatório)

***

PedidoDeMatrícula(<u>**sessão**</u>, CHmin, CHmáx, tipo, <u>matrícula</u>, <u>disciplina</u>)
*        matrícula referencia Matrícula(número)
*        disciplina referencia disciplina(código)

***
Disciplina(<u>**código**</u>, nome, CH, <u>fase</u>, <u>horário</u>, <u>dia da semana</u>)
*       fase referencia Semestre(semestre)
*       horário referencia Horário(hora)
*       dia da semana referencia Horário(dia da semana)

***

Professor(<u>**documento**</u>, nome, <u>campus</u>)
*       câmpus referencia Câmpus(nome)

***

DisciplinasMinistradas(<u>**professor**</u>, <u>**disciplina**</u>)
*        disciplina referencia Disciplina(código)
*        professor referencia Professor(documento)

***

Currículo(<u>**número**</u>, implantação, <u>curso</u>)
*        curso referencia Curso(número)

***

Campus(<u>**nome**</u>)

***

Semestre(<u>**ano**</u>, <u>**semestre**</u>)

***