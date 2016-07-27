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
- Equipe: Mannuel e Nirvana

- Pré e pós condições

- Classes de valores do domínio de entrada
    - Valores válidos
    - Valores inválidos

- Código inicial de teste


#### Função: objetoDistribuicao.listarInconformidadesDeDisciplinas()
**Tarefa para quarta-feira 27-07**
- Equipe: Duarte e Jamilo

- Pré e pós condições

- Classes de valores do domínio de entrada
    - Valores válidos
    - Valores inválidos

- Código inicial de teste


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
