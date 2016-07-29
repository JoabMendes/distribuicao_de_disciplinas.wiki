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
O período possui status “aberto”;
O período ter uma referência em distribuição.

###### Comportamento Esperado:
A função retorna uma distribuição contendo o curso e as respectivas disciplinas para cada professor.

##### TC 02 - PERÍODO FECHADO
###### Condições:
O período possui status como “fechado”.

###### Comportamento Esperado:
A função retorna a exceção “período fechado”.

##### TC 03 - PERÍODO VÁLIDO SEM RELAÇÃO COM DISTRIBUIÇÃO
###### Condições:
O período possui status como “aberto”;
O período não possui referência com Distribuição.

###### Comportamento Esperado:
A função retorna a exceção “período com Distribuição ausente”.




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

##### 1. Sucesso

###### Condições:
Todas as disciplinas estarem associadas ao curso naquela instância da distribuíção;
Todas disciplinas estarem associadas com um professor;

###### Comportamento esperado:
O método deverá retornar uma lista com nenhuma inconformidade (lista vazia).

##### 2. Disciplina sem ligação com distribuíção

##### Condições:
Criar uma disciplina sem associação com a instância da distribuíção;
Todas disciplinas associadas a instância de distribuíção devem ter, pelo menos, um um professor associado;

###### Comportamento esperado:
O método deverá retornar uma lista com 1 inconformidades: “A disciplina ‘X’ não está na distribuíção.”;

##### 3. Disciplina sem professor

###### Condições:

Todas as disciplinas estarem associadas ao curso naquela instância da distribuíção;
Criar 1 disciplina sem nenhum professor associado;

###### Comportamento esperado:

O método deverá retornar uma lista com 1 inconformidades: “A disciplina ‘X’ não possui nenhum professor associado.”;

#### Função: objetoDistribuicao.listarInconformidadesDeProfessores()
**Tarefa para quarta-feira 27-07**
- Equipe: Adolfo (fonfon), Joabe e Pedro

- Pré e pós condições

- Classes de valores do domínio de entrada
    - Valores válidos
    - Valores inválidos

- Código inicial de teste


#### Função: Inconformidades.criarLista(distribuicao, disciplinas, professores)
**Tarefa para quarta-feira 27-07**
- Equipe: Jefferson e Maria Júlia

- Pré e pós condições

- Classes de valores do domínio de entrada
    - Valores válidos
    - Valores inválidos

- Código inicial de teste


###
