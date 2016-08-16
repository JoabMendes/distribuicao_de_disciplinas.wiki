# Função: Distribuicao.buscarPorSemestreAberto(Periodo periodo)

Equipe: Mannuel e Nirvana (Descrição do teste)

## Descrição da função:

`Distribuicao.buscarPorSemestreAberto()` recebe um período como parâmetro, esse período é validado:

- Se o seu estado é "aberto", uma distribuição é retornada para aquele período.
- Se o seu estado é "fechado", retorna um execção "Periodo informado é inválido".


## Pré-condições

- Período Válido.

## Pós-condições

``` 
- A função retorna uma distribuição contendo o curso e as respectivas disciplinas para cada professor.
```

## Classes de valores do domínio de entrada

### Valores válidos

  - Período (Corrente e Futuro).

### Valores inválidos

  - Período Passado (Fechado).

## TC01 - PERÍODO VÁLIDO

### Condições:

A distribuição possui status “aberto”;

### Comportamento Esperado:

```
A função retorna uma distribuição (contendo o curso e as respectivas disciplinas para cada professor).
```

### TC 02 - PERÍODO FECHADO

## Condições:

O período possui status como “fechado”.

## Comportamento Esperado:

A função retorna a exceção “período fechado”.