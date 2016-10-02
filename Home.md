#Diagrama ER- versão_2

Legenda:

1. Formato de entidade: Entidade (atributos)
2. Identificador único: <u>**negrito e sublinhado**</u>
3. Referência: <u>sublinhado</u> e identificado posteriormente
***

Câmpus(<u>**id**</u>, nome)

***

Aluno (<u>**id**</u>, documento, nome, telefone, e-mail)

***

Disciplina(<u>**id**</u>, código, nome, CH, Cmin)

***

Curso(<u>**id**</u>,número, CHmín, CHmáx, nome, <u>câmpus</u>)
*       câmpus referencia Câmpus(id)

***

Currículo(<u>**id**</u>, <u>curso</u>, implantação, <u>disciplina</u>)
*        curso referencia Curso(id)
*        disciplina referencia Disciplina(id)

***
Matrícula(<u>**id**</u>,número, <u>aluno</u>, <u>curso</u>)
*        aluno referencia Aluno(id)
*        curso referencia Curso(id)

***
DisciplinasCursadas( <u>**id**</u>, <u>matrícula</u>, <u>disciplina</u>)
*        matrícula referencia Matrícula(id)
*        disciplina referencia Disciplina(id)

***
Horário(<u>**id**</u>, hora, dia da semana, Semana A/B, anos, semestre, ano, <u>disciplina</u>)
*       disciplina referencia Disciplina(id)

***

Pré-Requisito(<u>**id**</u>, <u>disciplina</u>, <u>préRequisito</u>)
*       disciplina referencia Disciplina(id)
*       préRequisito referencia Disciplina(id)

***

PedidoDeMatrícula(<u>**id**</u>,sessão,tipo, <u>matrícula</u>, <u>disciplina</u>)
*        matrícula referencia Matrícula(id)
*        disciplina referencia disciplina(id)

***

Professor(<u>**id**</u>,documento, nome, <u>câmpus</u>)
*       câmpus referencia Câmpus(id)

***

DisciplinasMinistradas(<u>**id**</u>, <u>professor</u>, <u>disciplina</u>)
*        disciplina referencia Disciplina(id)
*        professor referencia Professor(id)

***


#Diagrama ER projeto BCD 2016-2

Legenda:

1. Formato de entidade: Entidade (atributos)
2. Identificador único: <u>**negrito e sublinhado**</u>
3. Referência: <u>sublinhado</u> e identificado posteriormente


***

Aluno (<u>**documento**</u>, nome, telefone, e-mail)

***

Curso(<u>**número**</u>,CHmín, CHmáx, nome, <u>câmpus</u>, currículo)
*       câmpus referencia Câmpus(nome)
*       currículo referencia(implantação, disciplina)

***
Matrícula(<u>**número**</u>, <u>aluno</u>, <u>curso</u>)
*        aluno referencia Aluno(documento)
*        curso referencia Curso(número)

***
DisciplinasCursadas( <u>**matrícula**</u>, <u>**disciplina**</u>)
*        matrícula referencia Matrícula(número)
*        disciplina referencia Disciplina(código)

***
Horário(<u>**hora**</u>, <u>**dia da semana**</u>, <u>**Semana A/B**</u>, <u>**anos**</u>, <u>**semestre**</u>, <u>**ano**</u>, <u>**disciplina**</u>)
*       disciplina referencia Disciplina(código)

***

Pré-Requisito(<u>**disciplina**</u>, <u>**préRequisito**</u>)
*       disciplina referencia Disciplina(código)
*       préRequisito referencia Disciplina(código)

***

PedidoDeMatrícula(<u>**sessão**</u>,<u>**tipo**</u>, <u>**matrícula**</u>, <u>**disciplina**</u>)
*        matrícula referencia Matrícula(número)
*        disciplina referencia disciplina(código)

***
Disciplina(<u>**código**</u>, nome, CH, <u>fase</u>, <u>horário</u>, <u>dia da semana</u>)
*       fase referencia Semestre(semestre)
*       horário referencia Horário(hora)
*       dia da semana referencia Horário(dia da semana)

***

Professor(<u>**documento**</u>, nome, <u>câmpus</u>)
*       câmpus referencia Câmpus(nome)

***

DisciplinasMinistradas(<u>**professor**</u>, <u>**disciplina**</u>)
*        disciplina referencia Disciplina(código)
*        professor referencia Professor(documento)

***

Currículo(<u>**disciplina**</u>, <u>**implantação**</u>)
*        disciplina referencia Disciplina(código)

***

Câmpus(<u>**nome**</u>)

***