# Título: Distrição de disciplina para professores da Diretoria Ensino (DA)

## Ator
* Coordenador de área, aqui simplesmente nomeado como usuário

## Pré-requisito
1. ter um semestre letivo válido
2. ter a lista de disicplinas para o semestre de um curso
3. ter professores em exercício para vincular

## pós-condições
1. a disciplina de um curso para um semestre ser vinculada a pelo menos 1 professor

## Fluxo de execução
1. O usuário informa o período letivo, exemplo 2016.1
2. O sistema recupera o período letivo
3. O usuário informa o curso para o período letivo
4. O sistema recupera o curso para o período letivo
5. O usuário informa a disciplina
6. O sistema recupera a disciplina do curso do período letivo
7. O usuário informa os professores
8. O sistema para cada professor calcula a carga-horária distribuída atual com a da disciplina selecionada acima
9. O sistema apresenta o professor em azul porque ele tem carga-horária menor que a máxima
10. O usuário solicita Salvas a distribuição de disciplina para os professores
11. O sistema salva a distribuição

## Fluxos alternativos

### 01. Período letivo
1.1 A medida que o usuário digita o período letivo, o sistema recupera uma lista de períodos e apresenta ao usuário

1.2 O usuário seleciona um período letivo

1.3 O sistema registra a seleção

1.4 O sistema vai para o passo 3 do fluxo de execução


### 02. Curso
3.1 A medida que o usuário digita o curso, o sistema recupera uma lista de curos do período letivo anteriormente informado e apresenta ao usuário

3.2 O usuário seleciona um curso

3.3 O sistema registra a seleção de curso

3.4 O sistema vai para o passo 5 do fluxo de execução


### 09. Carga-horária máxima
9.1.professores que ultrapassem a carga-horária máxima, o sistema apresenta em vermelho
    * Dedicação Exclusiva (DE) e 40h tem limite de 16h
    * 20h tem limite de 11h


# Projeto das funções do sistema

## Função: salvar distribuição
* assinatura Distribuir.distribuir(periodo, curso, disciplina, professores)
* pré-condições
  * objetos periodo, curso, disciplina, e professores serem válido, diferentes de nulo
  * objeto curso ter relacionamento com objeto periodo
  * objeto disciplina ter relacionamento com objeto curso
* pós-condições
  * criar uma instância que guarde as relações entre os objetos periodo, curso, disciplina, professores

## Função: calcular a carga-horária distribuída do professor
* assinatura CargaHoraria professor.calcularCHDistribuida(periodo, disciplina)
* pré-condições
  * Disciplina e período precisam ser válidos, diferente de nulo;
  * Periodo tem que estar aberto para distribuição;
  * Disciplina deve ter carga horária maior que zero.
* pós-condições
  * Retorna uma instância que guarda a carga horária distribuída do professor para aquele período com incremento da CH da disciplina
