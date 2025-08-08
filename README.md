# Aprendizado (Explicações da Fiap, livros e conteúdos a parte)
### Repo para colocar as matérias e seus conteúdos!
- Mastering Relational and Non-Relational Database


## Foco em aprender cada detalhe de POO e melhorar minha gestão de projetos pessoais e academicos 
- Para isso, leituras e anotações em suas respectivas branches!

---

# Funções no Oracle

## Introdução

As **funções** no Oracle são blocos de código PL/SQL que podem ser utilizados para encapsular uma lógica de processamento de dados e retornar um valor. Elas podem ser usadas dentro de instruções SQL, facilitando o cálculo ou manipulação de dados diretamente no banco de dados.

## Estrutura Básica de uma Função

A estrutura básica de uma função no Oracle é:

```sql
CREATE OR REPLACE FUNCTION nome_da_funcao (
    parametro1 tipo,
    parametro2 tipo
) 
RETURN tipo_de_retorno IS
    -- Declaração de variáveis locais
BEGIN
    -- Lógica da função
    RETURN valor;
EXCEPTION
    WHEN EXCECAO1 THEN
        RETURN valor_padrao;
END nome_da_funcao;
/
```
### Explicando cada parte:

- CREATE OR REPLACE FUNCTION: Cria a função ou substitui uma função existente.
- Parametros: Parâmetros de entrada podem ser definidos com tipos específicos ou usar tipos já existentes em outras tabelas (como você vê no exemplo p_id EMPR.cd_empr%TYPE).
- RETURN: Indica o tipo de dado que será retornado pela função (por exemplo, NUMBER ou VARCHAR).
- BEGIN...END: A parte onde a lógica da função é escrita, e onde você faz o cálculo ou manipulação de dados.
- EXCEPTION: Se algum erro ocorrer, você pode tratá-lo aqui.
  
---

## Exemplo Prático: Função pega_sal:
No exemplo do seu professor, temos a função pega_sal, que recebe um ID de um empregado e retorna o salário correspondente.
```sql
CREATE OR REPLACE FUNCTION pega_sal (
  p_id EMPR.cd_empr%TYPE
) RETURN NUMBER IS
  v_sal EMPR.vl_sal%TYPE := 0;
BEGIN
  SELECT vl_sal INTO v_sal
  FROM EMPR
  WHERE cd_empr = p_id;
  
  RETURN v_sal;
EXCEPTION
  WHEN NO_DATA_FOUND THEN
    RETURN NULL;
END pega_sal;
/
```
### Explicação:

p_id EMPR.cd_empr%TYPE: Um parâmetro que recebe o tipo do código do empregado da tabela EMPR.

A função faz uma consulta (SELECT vl_sal INTO v_sal) para pegar o salário do empregado identificado por p_id.

Se o p_id não for encontrado, a exceção NO_DATA_FOUND é tratada, retornando NULL.

### Testando a Função
Usando DBMS_OUTPUT para exibir o valor retornado:
```sql
SET SERVEROUTPUT ON
EXECUTE dbms_output.put_line(pega_sal(100));
```
Usando variáveis em PL/SQL:
```sql
VARIABLE b_vl_sal NUMBER
EXECUTE :b_vl_sal := pega_sal(100);
PRINT b_vl_sal;
```
Usando em um bloco anônimo PL/SQL:
```sql
DECLARE
  sal EMPR.vl_sal%TYPE;
BEGIN
  sal := pega_sal(100);
  DBMS_OUTPUT.PUT_LINE('O salário é: ' || sal);
END;
/
```
Consulta com Função:
A função também pode ser utilizada diretamente em uma consulta SQL:
```sql
SELECT cd_empr, pega_sal(cd_empr) AS salario
FROM EMPR;
```
## Função taxa: Cálculo de Imposto
Já essa função taxa recebe um valor e retorna 8% desse valor.
```sql
CREATE OR REPLACE FUNCTION taxa (
  p_value IN NUMBER
) RETURN NUMBER IS
BEGIN
  RETURN (p_value * 0.08);
END taxa;
/
```
Exemplo de uso:
```sql
SELECT cd_empr, nm_empr, vl_sal, taxa(vl_sal) AS imposto
FROM EMPR
WHERE cd_dept = 10;
```
- Aqui, a função taxa é chamada para calcular o imposto sobre o salário de cada empregado do departamento 10.

---
## Funções com Parâmetros Default
Você pode definir valores padrões para os parâmetros de entrada de uma função, como mostrado no exemplo abaixo:
```sql
CREATE OR REPLACE FUNCTION f (
  p_parameter_1 IN NUMBER DEFAULT 1,
  p_parameter_5 IN NUMBER DEFAULT 5
) RETURN NUMBER IS
  v_var NUMBER;
BEGIN
  v_var := p_parameter_1 + (p_parameter_5 * 2);
  RETURN v_var;
END f;
/
```
- Neste caso, se o parâmetro p_parameter_1 não for fornecido, ele assume o valor padrão de 1, e p_parameter_5 assume 5.
Exemplo de uso:
```sql
SELECT f(p_parameter_5 => 10) AS resultado FROM DUAL;
```

---

## Considerações Importantes sobre Funções
Funções no Oracle podem ser usadas diretamente em consultas SQL, o que as torna muito poderosas para cálculos dinâmicos.

- Funções podem ser usadas em SELECT, INSERT, UPDATE e DELETE.

- Funções não podem modificar o banco de dados (exceção feita a funções PROCEDURE ou TRIGGERS), ou seja, elas não podem fazer DML (inserir, atualizar, ou excluir dados) no banco diretamente.

- Funções não podem ser usadas para modificações de schema (alterar tabelas, etc.). Para essas operações, você deve usar procedures.

## Diferença entre Funções e Procedures
A diferença principal entre funções e procedures é:

- Funções: Retornam um valor e podem ser usadas em instruções SQL.

- Procedures: Não retornam um valor diretamente, são mais voltadas para tarefas que não envolvem um retorno (ex: inserir registros, atualizar dados).

## Performance
Embora funções sejam muito úteis, elas podem afetar a performance se não forem bem implementadas, especialmente quando chamadas repetidamente em grandes volumes de dados. Isso porque cada chamada de função pode envolver uma execução de SQL adicional ou lógica complexa dentro do banco de dados.
