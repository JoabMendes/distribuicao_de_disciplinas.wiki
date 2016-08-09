# Título: Verificar distribuição de disciplinas

## Análise
### Ator
* Coordenador de área, aqui simplesmente nomeado como usuário

### Pré-requisito
1. Ter uma distribuição de disciplina com estado aberta

### pós-condições
1. Apresentar as inconformidades da distribuição de disciplina
    1. Curso sem disciplina informada por semestre
    1. Disciplina sem professor
    1. Carga-horária distribuída do professor
        1. Professores de contrato de 40h (40h ou DE), verificar se esta abaixo ou acima do mínimo que é 14 horas/aula
        2. Professores de contrato de 20h, verificar se esta abaixo ou acima do mínimo que é 11 horas/aula
        3. Considerar se o professor tem cargo administrativo

### Fluxo de execução
1. O usuário solicita ao sistema verificar um distribuição de disciplina de um determinado semestre;
2. O sistema recupera as informações de distribuição de disciplina;
3. O sistema verifica os cursos estão com as disciplinas e guarda as inconformidades;
4. O sistema verifica se as disciplinas tem professores e guarda as inconformidades;
5. O sistema verifica a carga-horária dos professores e guarda as inconformidades;
6. O sistema apresenta as inconformidades ao usuário.

### Fluxos alternativos

## Projeto de software

### Diagrama de classe

### Projeto de GUI
![Projeto inicial da GUI](imagens/gui-verificar_distribuicao_disciplinas.jpg)

### Diagrama de classe UML das entidades

![Diagrama de classe UML das entidades](imagens/diagrama-classe-entidades.jpg)

### Projeto das funções do sistema
![Diagrama de sequência UML do fluxo principal](imagens/projeto-fp-verificar_distribuicao_disciplinas.jpg)

#### Função: listarInconformidades(semestre)
**Tarefa para quarta-feira 27-07**
- Equipe: Luan e Julian

- Pré condições
    - Sistema deve possuir uma distribuição atualmente aberta

- Pós condições
    - Retorna uma lista de inconformidades (lista pode ser vazia)

- Classes de valores do domínio de entrada
    - Valores válidos
        - Estado da distribuição deve ser "aberta";
        - Distribuição deve ter 1 ou mais disciplinas associadas;
        - Cada disciplina deve ter 1 ou mais professores associados;
        - Disciplina deve ter uma carga horária;
        - Distribuição deve ter um período de valor válido (igual ou maior que o atual);
    - Valores inválidos
        - Estado da distribuição for "fechada";
        - Não haver disciplinas atribuídas à distribuição;
        - Não haver pelo menos 1 professor associado a cada disciplina;
        - Disciplina não ter uma carga horária válida;
        - Distribuição ter um período de valor inválido (menor que o atual)


- Código inicial de teste


#### Função: Distribuicao.buscarPorSemestreAberto(semestre)
**Tarefa para quarta-feira 27-07**
##### Equipe: Mannuel e Nirvana
##### Pré-condições
    - Período Válido.
##### Pós-condições
    - A função retorna uma distribuição contendo o curso e as respectivas disciplinas para cada professor.
##### Classes de valores do domínio de entrada
###### Valores válidos
      - Período (Corrente e Futuro).
###### Valores inválidos
      - Período Passado (Fechado).

##### TC01 - PERÍODO VÁLIDO
###### Condições:
A distribuição possui status “aberto”;

###### Comportamento Esperado:
A função retorna uma distribuição (contendo o curso e as respectivas disciplinas para cada professor).

##### TC 02 - PERÍODO FECHADO
###### Condições:
O período possui status como “fechado”.

###### Comportamento Esperado:
A função retorna a exceção “período fechado”.

#### Função: objetoDistribuicao.listarInconformidadesDeDisciplinas()
**Tarefa para quarta-feira 27-07**

##### Equipe: Duarte e Jamillo

##### Pré-condições
- Distribuição aberta.

##### Pós-condições
- Sistema entrega uma lista das inconformidades por disciplina.

##### Classes de valores do domínio de entrada

###### Valores válidos
- Disciplinas com professor(es) associados;
- Disciplinas inseridas no curso no semestre informado;

###### Valores inválidos
- Disciplinas sem professores;
- Disciplinas ainda não distribuídas no semestre especificado.

###### Instruções
1. Criar classe filha de Distribuíção (`DistribuicaoProxy`) para habilitar a manipulação dos dados internos (protegidos) para criação do cenário;
2. Criar base de caso de teste:
3. Criar uma instância da classe `DistribuicaoProxy`;
    a. Definir um semestre para a instância;
    b. Definir um curso;
    c. Definir uma lista com 3 disciplinas válidas;
    d. Definir uma lista com 3 de professores válidos;

##### Caso de teste 1. Sucesso

###### Condições:
Todas as disciplinas estarem associadas ao curso naquela instância da distribuíção;

Todas disciplinas estarem associadas com um professor;

###### Comportamento esperado:
O método deverá retornar uma lista com nenhuma inconformidade (lista vazia).

##### Caso de teste 2. Disciplina sem ligação com distribuíção

##### Condições:
Criar uma disciplina sem associação com a instância da distribuíção;

Todas disciplinas associadas a instância de distribuíção devem ter, pelo menos, um um professor associado;

###### Comportamento esperado:
O método deverá retornar uma lista com 1 inconformidades: “A disciplina ‘X’ não está na distribuíção.”;

##### Caso de teste 3. Disciplina sem professor

###### Condições:

Todas as disciplinas estarem associadas ao curso naquela instância da distribuíção;

Criar 1 disciplina sem nenhum professor associado;

###### Comportamento esperado:

O método deverá retornar uma lista com 1 inconformidades: “A disciplina ‘X’ não possui nenhum professor associado.”;

#### Função: objetoDistribuicao.listarInconformidadesDeProfessores()
**Tarefa para quarta-feira 27-07**
##### Equipe: Adolfo (fonfon), Joabe e Pedro
##### Pré-condições
- Ter lista de professores vinculados à distribuição
##### Pós-condições
- Lista de inconformidades
##### Classes de valores do domínio de entrada
###### Considerando a lista de com professores a serem verificados
- Valores válidos
    - lista de professores > 0
- Valores inválidos
    - lista de professores vazia → throws NaoHaProfessoresNaDistribuicao
    - lista de professores nula → throws ListaDeProfessoresNula
###### Considerando a inconformidade de cada professor dentro da lista e os tipos de contratos 40h, 20h, DE
- Professores 40h e DE
    - Valores válidos
        - CH = 14ha
    - Valores inválidos
        - 14ha < CH < 14ha
- Professores 20h
    - Valores válidos
        - CH = 11ha
    - Valores inválidos
        - 11ha < CH < 11ha
##### Casos de teste
###### Classe Inconformidade
- Atributos
    - Professor professor;
    - int disparidade; // (quantidade de horas acima ou abaixo do ideal para aquele professor)
###### Caso de teste 1: Vericar se função com lista vazia retorna exception NaoHaProfessoresNaDistribuicao.
 1. Chamar função listarInconformidadesDeProfessores de incocom lista vazia.
 1. Verificar se é verdade que a função respondeu com NaoHaProfessoresNaDistribuicao.
###### Caso de teste 2: Vericar se função com lista nula retorna exception ListaDeProfessoresNula.
 1. Chamar função _listarInconformidadesDeProfessores_ de incocom lista nula.
 1.Verificar se é verdade que a função respondeu com ListaDeProfessoresNula.
###### Caso de teste 3: Verificar se cada professor retornado na função possui a inconformidades definidas.
 - Inconformidade 1 (IN1): Ser professor de 20hs e tem menos ou mais do que 11ha de carga horária.
 - Inconformidade 2 (IN2): Ser professor de 40hs e tem menos ou mais do que 14ha de carga horária.
 - Inconformidade 3 (IN3): Ser professor de DE e tem menos ou mais do que 14ha de carga horária.

 1. Verificar se IN1 é verdade para cada um dos elementos professores da lista retornada pela função listarInconformidadesDeProfessores.
 1. Verificar se IN2 é verdade para cada um dos elementos professores da lista retornada pela função listarInconformidadesDeProfessores.
 1. Verificar se IN3 é verdade para cada um dos elementos professores da lista retornada pela função listarInconformidadesDeProfessores.


#### Função: Inconformidades.criarLista(distribuicao, disciplinas, professores)
**Tarefa para quarta-feira 27-07**
- Equipe: Jefferson e Maria Júlia
Função: criar lista de inconformidades

**Assinatura:** Inconformidades.criarLista(distribuicao, disciplinas, professores)

**Pré-condições:**

* objetos distribuição, disciplinas e professores não podem ser todos nulos
* objeto distribuição precisa ser da classe Distribuição
* objeto disciplinas precisa ser uma coleção da classe Disciplina
* objeto professores precisa ser uma coleção da classe Professor

**Pós-condições:**

* Criar uma lista com as inconformidades

**Classes de valores do domínio de entrada**

**Valores válidos:**

* objeto distribuição precisa ser da classe Distribuição
* objeto disciplinas precisa ser uma coleção da classe Disciplina
* objeto professores precisa ser uma coleção da classe Professor

**Valores inválidos:**

* objetos distribuição, disciplinas e professores podem ser todos nulos

**TC01 - Criar lista de inconformidades com parâmetros nulos**

*Condições:*

Chamar a função criarLista de Inconformidades passando todos os parâmetros como nulos.

*Comportamento Esperado:*

A função retorna uma lista vazia.

**TC02 - Criar lista de inconformidades com 1 parâmetro nulo**

*Condições:*

Chamar a função criarLista de Inconformidades passando apenas um parâmetro nulo.

*Comportamento Esperado:*

A função retorna uma lista contendo as inconformidades dos parâmetros válidos que foram passados.

**TC03 - Criar lista de inconformidades com 2 parâmetros nulos**

*Condições:*

Chamar a função criarLista de Inconformidades passando 2 parâmetros nulos.

*Comportamento Esperado:*

A função retorna uma lista contendo as inconformidades do parâmetros válido.

**TC04 - Criar lista de inconformidades com todos os parâmetros**

*Condições:*

Chamar a função criarLista de Inconformidades passando todos os parâmetros válidos.

*Comportamento Esperado:*

A função retorna uma lista contendo as inconformidades dos parâmetros que foram passados.

###