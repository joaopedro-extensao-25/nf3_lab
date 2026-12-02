# Relatório NF3 — Loja Cerrado

**Equipe e contribuições:** João Pedro, Carlos Victor e Yury  
**Data:** 03/12/2026 | **Versão MySQL:** 8.4.13 — InnoDB | **Commit:** d2ef2f9

## Respostas

### Tópico 1 — SGBD, arquivos e arquitetura

- **Inconsistência do CSV:** os dados de Ana aparecem repetidos em várias linhas, porém sua cidade foi atualizada em apenas uma delas. Isso caracteriza uma anomalia de atualização, pois a mesma informação apresenta valores diferentes. O CSV não oferece mecanismos nativos de integridade referencial, transações, concorrência e recuperação.
- **Caminho de uma consulta:** cliente/driver → autenticação → análise sintática → otimização → execução → buffer pool/páginas → logs e arquivos. O otimizador determina o plano de execução, enquanto o buffer pool mantém páginas de dados e índices em memória, reduzindo acessos ao disco.
- **MySQL/InnoDB:** arquitetura cliente-servidor, controle de concorrência por MVCC e bloqueios de registros. Utiliza REPEATABLE READ como isolamento padrão. Indicado para sistemas comerciais, aplicações web e operações transacionais.
- **PostgreSQL:** arquitetura cliente-servidor, MVCC, WAL e manutenção de versões antigas por VACUUM. Possui recursos avançados de consultas, tipos de dados e integridade. Indicado para sistemas corporativos e consultas complexas.
- **SQLite:** banco relacional embutido na aplicação, sem necessidade de servidor dedicado. Permite múltiplas conexões, mas apenas um escritor por vez. Indicado para aplicações locais, dispositivos móveis e testes.

**Versão utilizada no laboratório:** MySQL 8.4.13, mecanismo InnoDB.

### Tópico 2 — Modelo relacional

#### Modelo lógico

- CLIENTE (PK cid, nome, cidade).
- CLIENTE_PF (PK/FK cid, cpf).
- CLIENTE_PJ (PK/FK cid, cnpj, contato).
- PEDIDO (PK pid, FK cid, status).
- PRODUTO (PK rid, demais atributos).
- ITEM (PK/FK pid, PK/FK rid, qtd, preco).
- ENDERECO_ENTREGA (PK/FK cid, PK seq, logradouro).

#### Cardinalidades e participação

- CLIENTE 1:N PEDIDO: um cliente pode possuir zero ou vários pedidos, enquanto cada pedido pertence obrigatoriamente a um cliente.
- PEDIDO N:N PRODUTO: relacionamento representado pela tabela associativa ITEM.
- CLIENTE 1:N ENDERECO_ENTREGA: um cliente pode possuir vários endereços.
- ENDERECO_ENTREGA é uma entidade fraca, pois sua identificação depende da chave do cliente.
- PEDIDO não é uma entidade fraca, pois possui identidade própria por meio de pid.
- CLIENTE_PF e CLIENTE_PJ são especializações de CLIENTE e compartilham sua identidade por meio de PK/FK.

#### Resultados dos experimentos

| Experimento | Resultado observado |
|---|---|
| FK inexistente | Erro 1452 |
| Vários pedidos para o mesmo cliente | Permitido |
| Chave composta duplicada | Erro 1062 |
| Quantidade igual a zero | Erro 3819 |
| Cliente simultaneamente PF e PJ | Permitido |
| Cliente sem subtipo | Permitido |

**Totalidade e disjunção:** uma solução consiste em adicionar o atributo tipo na tabela CLIENTE, identificando PF ou PJ. Restrições CHECK e FKs compostas podem impedir a associação com subtipos incompatíveis.

Para garantir a totalidade, o cadastro do cliente e de seu subtipo deve ocorrer dentro da mesma transação. As operações devem utilizar procedimentos controlados, impedindo alterações diretas que violem essa regra.

O SELECT FOR UPDATE pode bloquear o registro do cliente enquanto ocorre a validação, evitando conflitos entre sessões concorrentes.

**Pedido concluído com itens:** a FK garante que um item pertença a um pedido existente, mas não garante que um pedido possua itens. Portanto, é necessária uma validação transacional antes da conclusão e também durante a exclusão de itens de pedidos concluídos.

### Tópico 3 — Normalização

- **1FN:** a tabela VENDA_BRUTA apresenta listas de produtos e quantidades dentro de campos. A solução consiste em separar os itens em registros individuais na tabela EX_VENDA_ITEM. Cada campo deve possuir um valor atômico.
- **2FN:** na tabela MATRÍCULA, a chave composta é formada por matricula_aluno e codigo_curso. O nome do aluno depende somente da matrícula, enquanto o nome do curso depende somente do código do curso. Essas dependências parciais são eliminadas com a criação das tabelas EX_ALUNO, EX_CURSO e EX_MATRICULA.
- **3FN:** na tabela PEDIDO, pid determina cid e cid determina nome e cidade. Existe uma dependência transitiva. A solução consiste em separar os dados nas tabelas EX_CLIENTE e EX_PEDIDO.
- **BCNF:** considerando as dependências (aluno, disciplina) → professor e professor → disciplina, existem duas chaves candidatas: (aluno, disciplina) e (aluno, professor). A dependência professor → disciplina viola a BCNF porque professor não é superchave.

A decomposição proposta é EX_PROF_DISC e EX_ALUNO_PROF. A junção é sem perda, porém não preserva localmente todas as dependências funcionais.

Um aluno pode ser associado a dois professores que lecionam a mesma disciplina, exigindo validação adicional.

#### Anomalias

| Anomalia | Descrição |
|---|---|
| Inserção | Dependência desnecessária entre cadastros |
| Atualização | Necessidade de alterar informações repetidas |
| Exclusão | Perda involuntária de informações |

#### Projeto físico

- DECIMAL(10,2): permite representar valores monetários com precisão decimal.
- INT: facilita armazenamento, comparação e indexação de identificadores.
- NOT NULL: garante o preenchimento de atributos obrigatórios.
- Charset e collation: determinam representação, comparação e ordenação de caracteres.
- InnoDB: oferece transações, integridade referencial, bloqueios e recuperação.

### Tópico 4 — DDL, DML, filtros e ordenação

- **DDL:** CREATE, ALTER e DROP. Responsáveis pela definição e alteração da estrutura.
- **DML:** INSERT, UPDATE e DELETE. Responsáveis pela manipulação dos registros.
- **DQL:** SELECT. Responsável pelas consultas.
- **DCL:** GRANT e REVOKE. Responsáveis pelo controle de permissões.
- **TCL:** COMMIT, ROLLBACK e SAVEPOINT. Responsáveis pelo controle transacional.

**AND × OR:** o AND exige que todas as condições sejam satisfeitas. O OR exige que pelo menos uma seja verdadeira.

Resultado observado com AND:

| rid | descricao | preco | saldo |
|---:|---|---:|---:|
| 40 | Monitor | 900,00 | 5 |

Resultado observado com OR:

| rid | descricao | preco | saldo |
|---:|---|---:|---:|
| 10 | Teclado | 150,00 | 10 |
| 20 | Mouse | 80,00 | 20 |
| 30 | Cadeira | 600,00 | 0 |
| 40 | Monitor | 900,00 | 5 |
| 50 | Mesa | 450,00 | 3 |

**UPDATE seguro:** executar SELECT com a mesma condição WHERE antes da atualização permite identificar os registros envolvidos. ROW_COUNT() informa a quantidade de linhas alteradas.

**DELETE × TRUNCATE × DROP:** DELETE remove registros e aceita WHERE. TRUNCATE remove todos os registros, preservando a estrutura. DROP remove a estrutura e seus registros. TRUNCATE e DROP provocam commit implícito no MySQL.

**Filtros:** igualdade compara valores, IN compara com uma lista, BETWEEN define intervalos inclusivos, LIKE compara padrões e IS NULL verifica valores nulos.

**Paginação:** utilizar ORDER BY cidade,cid garante uma ordenação determinística para registros com cidades iguais.

### Tópico 5 — JOINs, agrupamentos e subconsultas

#### 5.1. Clientes e total de pedidos concluídos

```sql
SELECT c.cid, c.nome,
       COALESCE(SUM(i.qtd * i.preco), 0) AS total
FROM CLIENTE c
LEFT JOIN PEDIDO p
    ON c.cid = p.cid
    AND p.status = 'CONCLUIDO'
LEFT JOIN ITEM i
    ON p.pid = i.pid
GROUP BY c.cid, c.nome;
```

O LEFT JOIN preserva todos os clientes, inclusive aqueles sem pedidos concluídos. COALESCE substitui valores nulos por zero.

**Resultado esperado:**

| Cliente | Total |
|---|---:|
| Ana | 310,00 |
| Bruno | 980,00 |
| Carla | 1.130,00 |
| Diego | 0,00 |
| Eva | 0,00 |

#### 5.2. Produtos nunca vendidos em pedidos concluídos

```sql
SELECT *
FROM PRODUTO pr
WHERE NOT EXISTS (
    SELECT 1
    FROM ITEM i
    JOIN PEDIDO p ON p.pid = i.pid
    WHERE i.rid = pr.rid
    AND p.status = 'CONCLUIDO'
);
```

Produtos nunca presentes em qualquer ITEM:

```sql
SELECT *
FROM PRODUTO pr
WHERE NOT EXISTS (
    SELECT 1
    FROM ITEM i
    WHERE i.rid = pr.rid
);
```

A primeira consulta considera somente pedidos concluídos. A segunda verifica se o produto nunca esteve presente em nenhum pedido.

#### 5.3. Clientes sem pedidos

```sql
SELECT *
FROM CLIENTE c
WHERE NOT EXISTS (
    SELECT 1
    FROM PEDIDO p
    WHERE p.cid = c.cid
);
```

**Resultado esperado:** Eva.

EXISTS verifica a existência de registros, enquanto IN verifica se um valor pertence ao conjunto retornado. NOT IN pode apresentar resultados inesperados quando a subconsulta contém NULL.

#### 5.4. WHERE × HAVING

WHERE filtra registros antes do agrupamento. HAVING filtra os resultados após as agregações.

```sql
SELECT p.pid, SUM(i.qtd * i.preco) AS total
FROM PEDIDO p
JOIN ITEM i ON p.pid = i.pid
WHERE p.status = 'CONCLUIDO'
GROUP BY p.pid
HAVING SUM(i.qtd * i.preco) > 500;
```

Resultado esperado:

| Pedido | Total |
|---|---:|
| 104 | 1.130,00 |
| 103 | 980,00 |

#### 5.5. Ticket médio

```sql
SELECT ROUND(AVG(total), 2) AS ticket_medio
FROM (
    SELECT p.pid, SUM(i.qtd * i.preco) AS total
    FROM PEDIDO p
    JOIN ITEM i ON p.pid = i.pid
    WHERE p.status = 'CONCLUIDO'
    GROUP BY p.pid
) AS vendas;
```

O ticket médio deve ser calculado sobre o valor total de cada pedido, e não sobre o valor individual das linhas de ITEM.

- Total vendido: R$ 2.420,00.
- Pedidos concluídos: 3.
- Linhas de itens: 7.
- Ticket médio: R$ 806,67.

#### 5.6. Subconsulta correlacionada

```sql
SELECT c.nome
FROM CLIENTE c
WHERE EXISTS (
    SELECT 1
    FROM PEDIDO p
    WHERE p.cid = c.cid
    AND p.status = 'CONCLUIDO'
);
```

Resultado esperado: Ana, Bruno e Carla.

A consulta é correlacionada porque utiliza o identificador cid da consulta externa.

#### 5.7. Álgebra relacional

- Seleção: σ cidade='Catalao' (CLIENTE).
- Projeção: π nome (CLIENTE).
- Junção: CLIENTE ⋈ CLIENTE.cid=PEDIDO.cid PEDIDO.
- Diferença: π cid (CLIENTE) − π cid (PEDIDO).

A álgebra relacional clássica trabalha com conjuntos, enquanto SQL pode preservar registros duplicados.

**Limitação:** os resultados deste tópico são os esperados conforme a carga original. As saídas reais ainda precisam ser registradas.

### Tópico 6 — Recursos complementares e SQL na aplicação

- **Resultados observados:** a consulta por Catalao retornou Ana, Carla e Eva. A entrada de SQL Injection foi interpretada como um valor literal e não retornou registros.
- **SQL parametrizado:** a utilização de parâmetros `%s` impede que os valores informados pelo usuário sejam interpretados como comandos SQL.
- **GROUP BY × função de janela:** GROUP BY agrupa registros, reduzindo a quantidade de linhas. Funções de janela realizam cálculos preservando as linhas originais.
- **UNION × UNION ALL:** UNION elimina duplicatas, enquanto UNION ALL mantém todos os registros.
- **CTE:** permite definir resultados intermediários utilizando WITH, facilitando a organização das consultas.
- **CASE:** permite executar condições dentro de consultas.
- **COALESCE:** retorna o primeiro valor não nulo entre os argumentos.
- **SQL embutida:** neste laboratório foi utilizada SQL por meio da API do driver Python. A forma clássica utiliza EXEC SQL e pré-compiladores.

**Extensão realizada:** filtro opcional e paginação utilizando parâmetros. A ordenação utiliza uma lista de colunas permitidas, pois parâmetros de valores não substituem identificadores SQL.

**Procedimento armazenado:** fica armazenado no servidor e pode ser executado por diferentes aplicações. Permite centralizar regras e controlar permissões de execução.

DELIMITER é um comando do cliente MySQL utilizado para delimitar o corpo de procedimentos armazenados.

### Tópico 7 — Views, triggers e privilégios

- **Resultados observados:** COMMIT preservou a alteração do estoque e o registro de auditoria. ROLLBACK desfez ambas as operações.
- **View:** armazena a definição de uma consulta e permite disponibilizar informações específicas sem expor diretamente todos os dados das tabelas.
- **Trigger:** executa automaticamente uma ação associada a um evento. Neste laboratório, registra alterações de estoque utilizando OLD e NEW.
- **CHECK:** permite estabelecer restrições declarativas, como impedir quantidades negativas.
- **Validação da aplicação:** auxilia na aplicação das regras de negócio e na experiência do usuário, mas não substitui as restrições essenciais do banco.

**Auditoria transacional:** como a auditoria utiliza InnoDB, o registro criado pelo trigger pertence à mesma transação. Caso ocorra ROLLBACK, o registro também será desfeito. Para registrar tentativas desfeitas, seria necessário um mecanismo de auditoria independente da transação.

**DEFINER × INVOKER:** DEFINER utiliza os privilégios do definidor para acessar os objetos subjacentes. INVOKER utiliza os privilégios do usuário que executa a consulta.

**Autenticação × autorização:** autenticação identifica o usuário. Autorização determina suas permissões.

#### Testes de privilégios

| Operação | Resultado observado |
|---|---|
| SELECT em PRODUTO | Permitido |
| SELECT na view | Permitido |
| SELECT em CPF | Negado |
| SELECT na view após REVOKE | Negado |
| SELECT na view após GRANT | Permitido |

#### Privilégios mínimos

| Perfil | Permissões |
|---|---|
| Relatório | SELECT nas views autorizadas |
| Operação de estoque | EXECUTE nas rotinas ou permissões DML necessárias |
| Administração | DDL, gerenciamento de usuários e backup |

Recomenda-se utilizar credenciais individuais, conexões protegidas, segregação de funções, rotação de senhas e revisão periódica das permissões.

### Tópico 8 — ACID e controle de concorrência

#### 8.1. Execução das transações

Foram executados os scripts `sql/06_transacoes.sql` e `python scripts/reservar.py 10 1`.

Resultados registrados:

- Saldo do recurso rid 10 após o primeiro script: 8.
- Saldo do recurso rid 20: 20.
- Reserva de identificador 1, referente ao recurso rid 10, quantidade 1.
- Segunda reserva confirmada pelo script Python: `{'reserva': 2, 'status': 'confirmada'}`.

**Limitação:** o script Python não possui idempotência. Uma solicitação repetida pode gerar uma nova reserva. Uma solução consiste em utilizar um identificador único para cada solicitação.

#### 8.2. Propriedades ACID

| Propriedade | Aplicação |
|---|---|
| Atomicidade | Atualização do estoque e registro da reserva como uma operação única |
| Consistência | Preservação das restrições e regras de negócio |
| Isolamento | Controle das interferências entre transações simultâneas |
| Durabilidade | Preservação das alterações confirmadas conforme as garantias do mecanismo |

#### Cenário 1 — Dirty Read

O saldo inicial foi definido como 10. O terminal A alterou o saldo para 99 sem executar COMMIT. O terminal B, utilizando READ UNCOMMITTED, consultou o saldo e visualizou 99.

Após o ROLLBACK do terminal A, o terminal B consultou novamente e encontrou o valor 10.

**Resultado observado:** leitura de uma alteração que ainda não havia sido confirmada.

**Anomalia:** leitura suja.

**Correção:** utilizar READ COMMITTED ou nível superior.

**Limitação:** a comparação prática com READ COMMITTED não foi registrada.

#### Cenário 2 — Non-repeatable Read

O terminal A consultou o saldo inicial de 10 utilizando READ COMMITTED. O terminal B alterou o saldo para 15 e confirmou a transação.

A segunda consulta do terminal A retornou 15.

O experimento foi repetido utilizando REPEATABLE READ. Nesse caso, ambas as consultas retornaram 10.

**Resultado observado:** READ COMMITTED permitiu resultados diferentes dentro da mesma transação. REPEATABLE READ preservou o snapshot das consultas comuns.

**Correção:** utilizar REPEATABLE READ quando for necessário manter uma visão consistente dos registros.

#### Cenário 3 — Phantom Read

O terminal A consultou os produtos com preço superior a 500, retornando os registros 30 e 40. O terminal B inseriu o registro 99, com preço 700, e executou COMMIT.

Em READ COMMITTED, a segunda consulta retornou os registros 30, 40 e 99.

Em REPEATABLE READ, a segunda consulta continuou retornando somente os registros 30 e 40.

**Resultado observado:** ocorreu leitura fantasma em READ COMMITTED.

**Correção:** utilizar REPEATABLE READ para consultas consistentes por snapshot. Quando necessário impedir inserções concorrentes em determinados intervalos, utilizar leituras com bloqueio e índices adequados.

#### Cenário 4 — Lost Update

O saldo inicial foi definido como 10. Os terminais A e B consultaram o mesmo valor e calcularam a redução de uma unidade.

Ambos executaram uma atualização atribuindo o valor 9. A segunda atualização informou zero linhas alteradas, pois o saldo já possuía esse valor.

**Resultado observado:** saldo igual a 9, quando duas reduções independentes deveriam produzir saldo 8.

Caso ambas as operações tenham sido confirmadas, esse comportamento caracteriza uma atualização logicamente perdida, mesmo sem sobrescrever um valor diferente.

Na segunda execução, foi utilizada uma atualização atômica:

```sql
UPDATE ESTOQUE
SET saldo = saldo - 1
WHERE rid = 10 AND saldo >= 1;
```

**Resultado observado:** saldo final igual a 8.

**Correção:** realizar cálculos diretamente no UPDATE ou utilizar SELECT FOR UPDATE para bloquear o registro antes do cálculo.

#### Cenário 5 — SELECT FOR UPDATE

**Objetivo:** demonstrar o bloqueio de registros durante uma transação.

Terminal A:

```sql
START TRANSACTION;

SELECT *
FROM ESTOQUE
WHERE rid = 10
FOR UPDATE;
```

Terminal B:

```sql
START TRANSACTION;

UPDATE ESTOQUE
SET saldo = saldo - 1
WHERE rid = 10;
```

Terminal A:

```sql
COMMIT;
```

Terminal B:

```sql
COMMIT;
```

**Resultado esperado:** a atualização do terminal B permanece aguardando enquanto o terminal A mantém o bloqueio. Após o COMMIT, o bloqueio é liberado.

**Conclusão:** o SELECT FOR UPDATE permite proteger registros durante operações que dependem de leitura e atualização.

**Limitação:** resultado experimental ainda não registrado.

#### Cenário 6 — Deadlock

**Objetivo:** demonstrar uma situação de bloqueio circular entre duas transações.

Terminal A:

```sql
START TRANSACTION;

UPDATE ESTOQUE
SET saldo = saldo + 1
WHERE rid = 10;
```

Terminal B:

```sql
START TRANSACTION;

UPDATE ESTOQUE
SET saldo = saldo + 1
WHERE rid = 20;
```

Terminal A:

```sql
UPDATE ESTOQUE
SET saldo = saldo + 1
WHERE rid = 20;
```

Terminal B:

```sql
UPDATE ESTOQUE
SET saldo = saldo + 1
WHERE rid = 10;
```

**Resultado esperado:** com a detecção de deadlocks habilitada, o MySQL identifica a dependência circular e cancela uma das transações, normalmente apresentando o erro 1213.

**Correção:** acessar os registros sempre na mesma ordem, manter transações curtas e implementar novas tentativas quando ocorrer deadlock.

**Limitação:** a sessão escolhida como vítima não pode ser determinada antecipadamente. O resultado real ainda precisa ser registrado.

#### Starvation e MVCC

**Starvation:** ocorre quando uma transação permanece aguardando repetidamente por recursos, enquanto outras transações conseguem prosseguir. Pode ser reduzida por transações curtas, controle de concorrência e políticas adequadas de espera.

**MVCC:** mecanismo de controle de concorrência que permite o acesso a diferentes versões dos registros. No InnoDB, utiliza informações do undo log para reconstruir versões anteriores quando necessário, permitindo leituras consistentes sem bloquear todas as operações de escrita.

#### Resumo dos experimentos

| Experimento | Resultado | Correção |
|---|---|---|
| Dirty Read | Leitura de 99 antes do ROLLBACK | READ COMMITTED |
| Non-repeatable Read | Leitura de 10 e posteriormente 15 | REPEATABLE READ |
| Phantom Read | Surgimento do registro 99 | Snapshot consistente |
| Lost Update | Saldo 9 em vez de 8 | UPDATE atômico |
| SELECT FOR UPDATE | Espera pelo bloqueio — esperado | Controle transacional |
| Deadlock | Cancelamento de uma transação — esperado | Ordem consistente dos locks |
| Starvation | Espera prolongada — conceitual | Controle de concorrência |

### Tópico 9 — Índices, plano físico e funcionamento interno

#### 9.1. Preparação dos índices

O roteiro utiliza a tabela PEDIDO_MASSA, contendo 100.000 pedidos sintéticos, permitindo avaliar o comportamento do otimizador sem alterar os registros originais da Loja Cerrado.

```bash
bash scripts/mysql.sh < sql/07_preparar_indices.sql | tee evidencias/indices.txt
```

A utilização de uma quantidade maior de registros permite demonstrar situações nas quais índices podem reduzir o custo das consultas.

#### 9.2. EXPLAIN × EXPLAIN ANALYZE

- **EXPLAIN:** apresenta o plano de execução escolhido pelo otimizador, incluindo estimativas de registros, índices e estratégias de acesso.
- **EXPLAIN ANALYZE:** executa a consulta e apresenta informações reais, incluindo quantidade de registros retornados, tempo e número de iterações.

#### 9.3. Comparação antes e depois do índice

O índice composto utilizado possui a seguinte estrutura:

```sql
(cid, status, criado_em, id)
```

Antes da criação do índice, o banco pode realizar uma varredura completa da tabela. Após sua criação, o otimizador pode utilizar uma busca indexada, reduzindo a quantidade de registros examinados e, dependendo da consulta, a necessidade de ordenação adicional.

| Indicador | Antes do índice | Depois do índice |
|---|---|---|
| Estratégia de acesso | A verificar | A verificar |
| Linhas estimadas | A registrar | A registrar |
| Linhas reais | A registrar | A registrar |
| Tempo de execução | A registrar | A registrar |
| Ordenação adicional | A verificar | A verificar |

**Limitação:** sem a saída real do EXPLAIN ANALYZE, não é possível determinar o percentual de melhoria.

#### 9.4. Seletividade e prefixo à esquerda

A seletividade representa a capacidade de um filtro de restringir a quantidade de registros retornados.

Um índice composto por `(cid, status, criado_em, id)` favorece pesquisas que utilizam suas primeiras colunas, como:

- cid.
- cid e status.
- cid, status e criado_em.

Uma consulta utilizando exclusivamente criado_em não aproveita necessariamente o índice da mesma maneira, pois a coluna não ocupa sua primeira posição.

#### 9.5. Custo dos índices

Embora possam melhorar consultas, índices também apresentam custos:

- Aumento do espaço de armazenamento.
- Maior trabalho em operações INSERT, UPDATE e DELETE.
- Necessidade de manutenção das estruturas de indexação.
- Consumo adicional de memória.

Portanto, a criação de índices deve considerar as consultas realmente utilizadas pelo sistema.

#### 9.6. Comparação de filtros por data

Consulta utilizando intervalo:

```sql
SELECT *
FROM nf3_lab.PEDIDO_MASSA
WHERE criado_em >= '2026-06-01'
AND criado_em < '2026-07-01';
```

Consulta utilizando funções:

```sql
SELECT *
FROM nf3_lab.PEDIDO_MASSA
WHERE YEAR(criado_em) = 2026
AND MONTH(criado_em) = 6;
```

A primeira consulta tende a aproveitar melhor um índice convencional sobre criado_em, pois compara diretamente os valores armazenados.

Na segunda consulta, a aplicação de funções sobre a coluna pode dificultar a busca por intervalo utilizando esse índice.

Índice proposto:

```sql
CREATE INDEX idx_pedido_data
ON nf3_lab.PEDIDO_MASSA(criado_em);
```

A diferença de desempenho deve ser confirmada com EXPLAIN ANALYZE.

#### 9.7. Cache quente e cache frio

**Cache quente:** ocorre quando páginas necessárias à consulta já estão disponíveis em memória.

**Cache frio:** ocorre quando as páginas necessárias ainda precisam ser carregadas do armazenamento.

Abrir outra conexão MySQL não esvazia o buffer pool, pois ele pertence ao servidor e não à sessão individual.

#### 9.8. Funcionamento interno do InnoDB

- **Redo log:** registra informações necessárias para refazer alterações durante a recuperação após falhas.
- **Undo log:** permite desfazer alterações e recuperar versões anteriores dos registros, auxiliando o MVCC.
- **WAL:** estabelece que as informações de recuperação necessárias devem ser persistidas antes da gravação das páginas correspondentes.
- **Buffer pool:** região da memória utilizada para armazenar páginas de dados e índices, incluindo páginas modificadas ainda não gravadas no disco.
- **Binlog:** registra eventos utilizados para replicação e recuperação até determinado ponto no tempo. Não possui a mesma função do redo log.
- **Checkpoint:** representa o avanço da persistência das páginas, reduzindo o volume de informações que precisa ser processado durante a recuperação.
- **Shadow paging:** estratégia alternativa que mantém páginas originais e cria novas versões durante alterações. A confirmação ocorre pela atualização controlada das referências às páginas. Não é o mecanismo transacional padrão do InnoDB.

#### 9.9. Sequência de gravação

1. A transação modifica páginas em memória.
2. As informações necessárias à recuperação são registradas.
3. O COMMIT segue a política de sincronização dos logs.
4. As páginas modificadas podem ser gravadas posteriormente no armazenamento.
5. O checkpoint acompanha o avanço da persistência.
6. Em caso de falha, os mecanismos de recuperação auxiliam na restauração da consistência.

Uma reinicialização normal do contêiner não representa necessariamente uma falha inesperada. Portanto, não comprova isoladamente o funcionamento da recuperação após queda de energia.

### Tópico 10 — Backup, recuperação e continuidade

#### 10.1. Backup e restauração

O backup lógico gera um arquivo SQL contendo a estrutura e os registros da base loja_cerrado. A restauração é realizada em um novo esquema, preservando a origem.

```bash
mkdir -p evidencias
bash scripts/backup.sh
ARQUIVO=$(cat backups/ultimo.txt)
bash scripts/restaurar.sh "$ARQUIVO" | tee evidencias/restauracao.txt
```

O nome da base restaurada deve ser obtido na saída do script. Para as consultas seguintes, substituir BASE_RESTAURADA pelo nome exibido.

| Indicador | Origem (carga original) | Cópia esperada |
|---|---:|---:|
| CLIENTE | 5 | 5 |
| PEDIDO | 5 | 5 |
| PRODUTO | 5 | 5 |
| ITEM | 9 | 9 |
| CLIENTE_PF | 4 | 4 |
| CLIENTE_PJ | 1 | 1 |
| ENDERECO_ENTREGA | 3 | 3 |
| Soma geral dos itens | 4.220,00 | 4.220,00 |
| Faturamento concluído | 2.420,00 | 2.420,00 |

A soma geral inclui todos os estados dos pedidos, enquanto o faturamento concluído inclui apenas pedidos com status CONCLUIDO.

#### 10.2. Conferência dos dados restaurados

```sql
SELECT 'origem' AS base, COUNT(*) AS clientes
FROM loja_cerrado.CLIENTE
UNION ALL
SELECT 'copia', COUNT(*) FROM BASE_RESTAURADA.CLIENTE;

SELECT 'origem' AS base, COUNT(*) AS itens,
       SUM(qtd * preco) AS total
FROM loja_cerrado.ITEM
UNION ALL
SELECT 'copia', COUNT(*), SUM(qtd * preco)
FROM BASE_RESTAURADA.ITEM;
```

Para comparar os registros de todas as tabelas, utilizar consultas ordenadas pelas respectivas chaves primárias e comparar a saída textual. Executar sem alterações concorrentes na origem.

```bash
COPIA=BASE_RESTAURADA  # substituir pelo nome real
while read -r tabela chave; do
  bash scripts/mysql.sh -N -B -e \
    "SELECT * FROM loja_cerrado.$tabela ORDER BY $chave" \
    > "evidencias/origem_$tabela.txt"
  bash scripts/mysql.sh -N -B -e \
    "SELECT * FROM $COPIA.$tabela ORDER BY $chave" \
    > "evidencias/copia_$tabela.txt"
  diff -u "evidencias/origem_$tabela.txt" \
          "evidencias/copia_$tabela.txt" || true
done <<'TABELAS'
CLIENTE cid
PEDIDO pid
PRODUTO rid
ITEM pid,rid
CLIENTE_PF cid
CLIENTE_PJ cid
ENDERECO_ENTREGA cid,seq
TABELAS
```

Também conferir SHOW CREATE TABLE em ambas as bases, incluindo tipos, constraints e índices. Um checksum do arquivo, como `sha256sum "$ARQUIVO"`, verifica se o arquivo permaneceu íntegro quando comparado a um hash previamente registrado; não comprova sozinho a equivalência semântica da restauração.

**Resultado esperado:** contagens, totais e registros iguais entre origem e cópia no mesmo ponto temporal. **Resultado observado:** a registrar após execução.

#### 10.3. Teste de recuperação de um estado anterior

**Etapa 1:** realizar um novo backup antes da alteração e guardar o caminho do arquivo em ARQUIVO.

**Etapa 2:** confirmar que o identificador 9999 ainda não existe. Inserir um pedido de teste na origem e confirmar a transação.

```sql
USE loja_cerrado;
SELECT * FROM PEDIDO WHERE pid = 9999;
START TRANSACTION;
INSERT INTO PEDIDO(pid,cid,status)
VALUES (9999,1,'PENDENTE');
COMMIT;
```

**Etapa 3:** restaurar o backup anterior em uma nova base, sem gerar outro backup.

```bash
bash scripts/restaurar.sh "$ARQUIVO" \
  | tee evidencias/restauracao_teste.txt
```

**Etapa 4:** comparar as bases utilizando o nome da nova restauração.

```sql
SELECT * FROM loja_cerrado.PEDIDO WHERE pid = 9999;
SELECT * FROM BASE_RESTAURADA.PEDIDO WHERE pid = 9999;
```

**Resultado esperado:** a origem contém o pedido 9999 e a cópia não. A restauração representa o estado no momento do backup, e não as alterações posteriores.

**Etapa 5:** remover somente o pedido de teste criado nesta prática, desde que não possua itens ou outras dependências.

```sql
START TRANSACTION;
DELETE FROM loja_cerrado.PEDIDO
WHERE pid = 9999 AND cid = 1 AND status = 'PENDENTE';
SELECT ROW_COUNT();
-- Se exatamente uma linha de teste foi removida:
COMMIT;
-- Caso contrário, usar ROLLBACK em vez de COMMIT.
```

**Limitação:** executar somente se o ID estiver livre antes do INSERT e se a criação for confirmada com sucesso. Não excluir um pedido preexistente. As saídas reais ainda precisam ser registradas.

#### 10.4. RPO e RTO

| Indicador | Meta proposta | Significado |
|---|---|---|
| RPO (Recovery Point Objective) | 1 hora | Perda máxima tolerada de alterações desde o último ponto recuperável |
| RTO (Recovery Time Objective) | 30 minutos | Prazo máximo desejado para restabelecer o serviço |

Para atingir o RPO proposto, realizar backups pelo menos a cada hora durante as práticas, ou utilizar uma estratégia com binlogs protegidos. O RTO inclui detecção da falha, disponibilização do ambiente, restauração, conferência dos dados e retorno da aplicação. O tempo de execução do SQL é apenas parte desse processo. As metas são propostas didáticas e ainda não foram validadas por medições.

#### 10.5. Segurança e retenção dos backups

- Manter cópias externas e isoladas do Codespace, preferencialmente seguindo a estratégia 3-2-1 (três cópias, dois meios de armazenamento e uma cópia externa).
- Criptografar os arquivos e proteger as chaves de criptografia separadamente.
- Restringir permissões, registrar acessos e evitar publicar backups ou credenciais no GitHub.
- Proposta de retenção: cópias horárias por 48 horas, diárias por 7 dias e semanais por 4 semanas, com testes periódicos de restauração.

A pasta backups/ no mesmo Codespace não protege contra a perda ou exclusão de todo o ambiente.

#### 10.6. Recuperação point-in-time (PITR)

A recuperação até um ponto específico exige um backup base consistente e a sequência completa dos binary logs gerados depois dele. É necessário registrar a posição do binlog ou o conjunto GTID correspondente ao backup, manter os logs em armazenamento protegido e garantir retenção suficiente.

```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW BINARY LOG STATUS;
SHOW BINARY LOGS;
SHOW VARIABLES LIKE 'gtid_mode';
```

Após restaurar a base em ambiente isolado, utilizar mysqlbinlog para reaplicar os eventos a partir da posição correta e interromper antes da transação indesejada. Validar o resultado antes de devolver o serviço à aplicação. A posição ou o GTID precisa ser compatível com a estratégia de restauração, e os eventos não devem ser reaplicados duas vezes.

O mysqldump oferece a opção --source-data=2 para registrar coordenadas do binlog e --single-transaction para obter um snapshot de tabelas InnoDB. Evitar DDL concorrente durante o dump. O script original do laboratório não configura sozinho a recuperação PITR.

#### 10.7. Ampliação do backup para nf3_lab

Para preservar os experimentos, incluir ESTOQUE, reservas, contas, auditoria, tabelas EX_, tabelas de massa e demais objetos de nf3_lab. Um backup conjunto das bases transacionais pode preservar um ponto consistente, desde que observadas as condições apropriadas do mysqldump.

A view V_VENDAS_CONCLUIDAS referencia loja_cerrado. Ao restaurar em esquemas diferentes, é necessário revisar suas referências e o DEFINER, para evitar que a cópia consulte a origem involuntariamente.

Devem ser inventariados: tabelas e FKs entre esquemas, views, triggers, procedures, funções, eventos (se existentes), contas, roles, privilégios, definidores e configurações relevantes do servidor. Utilizar as opções de exportação de rotinas e eventos quando aplicáveis; os triggers normalmente são incluídos no dump. Exportar e revisar as contas e GRANTs separadamente, sem expor credenciais.

**Conclusão:** backup não substitui o teste de restauração. A estratégia só pode ser considerada validada depois da conferência dos dados, objetos, permissões e funcionamento da aplicação.

### Tópico 11 — Projeto físico e administração integrada

#### 11.1. Consolidação do esquema lógico e da integridade

O esquema lógico da loja está descrito nos Tópicos 2 e 3. CLIENTE e PEDIDO possuem identidade própria. ITEM representa a associação N:N entre PEDIDO e PRODUTO. ENDERECO_ENTREGA depende da identificação do cliente e os subtipos PF/PJ compartilham a chave do supertipo.

As PKs impedem duplicidade de identificação; FKs garantem referências existentes; CHECKs restringem domínios. Permanecem regras adicionais: totalidade e disjunção da especialização, obrigatoriedade de itens para pedidos concluídos e coordenação de alterações de estoque e reservas.

#### 11.2. Decisões de projeto físico

| Recurso | Decisão proposta |
|---|---|
| Valores monetários | DECIMAL(10,2), evitando aproximações binárias em preços |
| Identificadores | INT, dimensionado conforme volume previsto |
| Atributos obrigatórios | NOT NULL e CHECK quando necessário |
| Texto | utf8mb4; collation definida segundo regras de comparação, por exemplo utf8mb4_0900_ai_ci |
| Armazenamento | InnoDB, com transações, FKs e recuperação |
| Índices | PKs, índices de FKs e índices compostos orientados às consultas frequentes |

Conferir charset, collation e índices existentes com SHOW CREATE TABLE e SHOW INDEX antes de realizar alterações.

#### 11.3. Consultas frequentes e índices

| Consulta | Índice candidato / justificativa |
|---|---|
| Pedidos de um cliente por status | PEDIDO(cid,status), verificar índice existente |
| Itens de determinado pedido | PK de ITEM(pid,rid), que já começa por pid |
| Pedidos que contêm um produto | Índice de ITEM(rid), verificar o índice da FK |
| Clientes por cidade | CLIENTE(cidade,cid), para filtro e desempate |
| Pedidos sintéticos por cliente, status e data | PEDIDO_MASSA(cid,status,criado_em,id) |
| Pedidos sintéticos apenas por período | PEDIDO_MASSA(criado_em) |

O esquema original é pequeno, podendo favorecer varreduras completas. Os índices são propostas, não resultados de desempenho já medidos. Os planos e tempos reais antes/depois devem ser registrados em evidencias/indices.txt, conforme Tópico 9.

#### 11.4. Interfaces e permissões

| Perfil | Interface e acesso |
|---|---|
| Relatório | Driver SQL ou view; SELECT somente nos objetos autorizados |
| Operação de estoque | Driver Python com parâmetros; EXECUTE em rotinas ou DML estritamente necessário |
| Operação de pedidos | EXECUTE nas rotinas controladas de alteração de itens e conclusão |
| Administração | Conta nominal com permissões específicas para DDL, usuários, backup e diagnóstico |

As aplicações devem utilizar credenciais separadas, consultas parametrizadas e tratamento de exceções. As rotinas que garantem regras de negócio não devem ser contornadas por permissões de escrita direta.

#### 11.5. Estratégia de concorrência e recuperação

A atualização do estoque deve ocorrer em uma única transação com a reserva, utilizando UPDATE condicional e conferência de ROW_COUNT(). Em caso de falha, realizar ROLLBACK. Solicitações repetidas devem possuir identificadores únicos para idempotência. Adotar ordem consistente de bloqueio, transações curtas e novas tentativas limitadas para deadlocks.

A recuperação deve seguir o plano do Tópico 10, com backups externos, conferência de integridade, validação das cópias restauradas e registro de RPO/RTO observados.

#### 11.6. Desafio integrador — finalização transacional de pedidos

A procedure abaixo conclui um pedido PENDENTE somente se existir pelo menos um item. Um pedido já concluído, cancelado ou em outro estado não é alterado. O domínio de status original é preservado.

```sql
USE loja_cerrado;
DROP PROCEDURE IF EXISTS EX_finalizar_pedido;
DELIMITER $$
CREATE PROCEDURE EX_finalizar_pedido(IN p_pid INT)
BEGIN
    DECLARE v_status VARCHAR(30);
    DECLARE v_rid INT;
    DECLARE v_encontrado BOOLEAN DEFAULT TRUE;
    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET v_encontrado = FALSE;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    SELECT status INTO v_status
    FROM PEDIDO WHERE pid = p_pid FOR UPDATE;

    IF NOT v_encontrado THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Pedido inexistente';
    END IF;
    IF v_status IS NULL OR v_status <> 'PENDENTE' THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Pedido nao pendente';
    END IF;

    SET v_encontrado = TRUE;
    SELECT rid INTO v_rid FROM ITEM
    WHERE pid = p_pid ORDER BY rid LIMIT 1 FOR UPDATE;

    IF NOT v_encontrado THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Pedido sem itens';
    END IF;

    UPDATE PEDIDO SET status = 'CONCLUIDO'
    WHERE pid = p_pid;
    COMMIT;
END$$
DELIMITER ;
```

A procedure deve ser chamada isoladamente, sem outra transação ativa na conexão. Seu próprio START TRANSACTION, COMMIT e ROLLBACK controlam a operação. A escolha de aceitar apenas PENDENTE é uma regra proposta; verificar os demais estados permitidos antes de ampliar a transição.

**Ordem de bloqueios:** primeiro PEDIDO pela PK, depois ITEM pela chave composta. O registro do pedido fica bloqueado até o fim da transação. A leitura do item com FOR UPDATE consulta o estado atual, não um snapshot antigo.

**Proteção contra remoção concorrente:** todas as rotinas de inclusão, exclusão ou movimentação de itens devem bloquear primeiro o pedido correspondente. Após uma exclusão, se o pedido estiver CONCLUIDO, a rotina deve verificar se ainda existe outro item; caso contrário, deve desfazer a exclusão. Alternativamente, pode-se proibir qualquer edição de itens de pedidos concluídos. Ao mover itens entre pedidos, bloquear ambos os pedidos em ordem crescente de pid. Restringir DML direto nas tabelas e controlar exclusões em cascata ou outras rotinas que possam violar a regra.

**Teste proposto:** criar um pedido PENDENTE sem itens e chamar EX_finalizar_pedido; deve retornar erro 45000 (SQLSTATE) e manter o status. Acrescentar um item válido e chamar novamente; deve confirmar a alteração. Em duas sessões, testar conclusão e exclusão concorrentes conforme o protocolo de bloqueio. Remover os registros de teste somente ao final, de forma controlada.

**Limitação:** código proposto, ainda não executado no repositório. Registrar os resultados reais e eventuais adaptações ao esquema da turma.

### Tópico 12 — Bancos distribuídos e modelos não convencionais

#### 12.1. Particionamento horizontal e réplica assíncrona

```bash
python labs/distribuido.py
```

O script divide os clientes utilizando cid % 2. A partição 0 recebe IDs pares e a partição 1 recebe IDs ímpares. Cada partição possui um primário e uma réplica local simulada.

| Cliente | Cálculo | Partição |
|---|---|---|
| cid = 1 | 1 % 2 = 1 | 1 |
| cid = 2 | 2 % 2 = 0 | 0 |

Na carga inicial, os IDs 1, 3 e 5 pertencem à partição 1, e 2 e 4 à partição 0, considerando a sequência original de identificadores.

**Particionamento × replicação:** particionamento divide registros em subconjuntos diferentes. Replicação mantém cópias do mesmo subconjunto, permitindo distribuir leituras ou auxiliar na disponibilidade, conforme a arquitetura utilizada.

**Total global:** consultar os totais de vendas concluídas em cada partição primária e somá-los. Não somar primário e réplica, pois os dados seriam duplicados. Se todos os pedidos e itens forem distribuídos exatamente uma vez, o total global esperado na carga original é 2.420,00. Consultas globais consistentes exigem coordenação de snapshots ou outro critério de corte temporal.

**Co-localização:** armazenar clientes, pedidos e itens na mesma partição, utilizando cid como chave de distribuição. O ITEM pode ser roteado pelo cliente do pedido. PRODUTO pode ser replicado como catálogo de leitura, com uma origem autorizada para atualizações, ou mantido em um serviço próprio. A replicação do catálogo exige controle de versões e propagação de alterações.

**Partição indisponível:** simular a indisponibilidade ignorando deliberadamente uma das partições durante a agregação. Se a partição 1 estiver indisponível, retornar apenas o subtotal da partição 0, com a indicação `resultado_parcial = true` e `particoes_ausentes = [1]`. Não apresentar o subtotal como total global. Os valores por partição devem ser obtidos na execução real.

**Réplica assíncrona:** uma gravação pode estar confirmada no primário e ainda não aparecer na réplica. A leitura imediatamente após a escrita pode retornar o valor antigo. Para garantir leitura após escrita, encaminhar a consulta ao primário ou aguardar a réplica atingir a posição da alteração confirmada.

**Transações distribuídas:** uma transação local em cada partição não garante atomicidade global. O 2PC utiliza fases de preparação e decisão para coordenar participantes, mas adiciona comunicação e pode manter recursos bloqueados durante falhas. Compensações (sagas) desfazem efeitos de operações anteriores por novas operações de negócio; não equivalem à atomicidade instantânea do 2PC e exigem idempotência e tratamento de falhas.

**Particionamento interno × sharding:** particionar uma tabela dentro de um único servidor organiza seus dados fisicamente, mas não cria automaticamente um banco distribuído. Sharding divide dados entre servidores/nós distintos.

**Limitação:** o experimento utiliza arquivos locais. Não comprova desempenho de rede, consenso, failover ou transações distribuídas. Registrar valores do primário e réplica antes e depois da propagação manual.

#### 12.2. Banco orientado a objetos — ZODB

```bash
python labs/objetos.py
python labs/objetos.py
```

ZODB persiste objetos Python, sua identidade e referências. O exemplo cria um cliente PJ e dois pedidos que apontam para o mesmo objeto. A segunda execução deve reabrir o armazenamento existente, sem recriar os objetos desnecessariamente.

**Extensão proposta:** no script, depois de obter o cliente PJ existente, acrescentar o atributo email, confirmar a transação e imprimir o identificador persistente. Na execução seguinte, ler o atributo antes de qualquer nova atribuição.

```python
# Adaptar ao nome da variavel de cliente do script.
import transaction

# Primeira execucao: apos carregar o cliente persistente.
cliente.email = 'teste@exemplo.invalid'
transaction.commit()
print(cliente.email, cliente._p_oid)
```

```python
# Segunda execucao: carregar o mesmo objeto da base.
# Nao atribuir o valor novamente antes da leitura.
print(cliente.email, cliente._p_oid)
```

**Resultado esperado:** o email continua disponível depois de fechar e reabrir o armazenamento e o identificador persistente permanece associado ao mesmo objeto dentro da base. Para testar rollback, modificar o email, executar transaction.abort() e conferir que o valor anterior foi preservado.

**Identidade × igualdade:** dois objetos podem possuir atributos iguais, porém identidades diferentes. Dentro de uma conexão ZODB, dois pedidos que referenciam o mesmo cliente podem ser comparados com `pedido1.cliente is pedido2.cliente`. Entre execuções, a identidade persistente é verificada pelo OID, e não pelo endereço de memória de Python.

**Referências e herança:** referências permitem navegar entre objetos sem reconstruir manualmente junções. Herança permite classes especializadas, como ClientePF e ClientePJ derivadas de Cliente. As classes devem permanecer em módulos importáveis, como labs/objetos_modelo.py, para permitir a leitura posterior.

Utilizar classes Python, um ORM ou serializar JSON em um banco relacional não transforma esse banco em orientado a objetos. O FileStorage local deve ser aberto por um processo por vez neste laboratório. Os IDs 901/902 são independentes dos pedidos MySQL.

**Limitação:** o código é uma adaptação proposta; os nomes exatos das variáveis e a saída real devem ser conferidos no script da turma.

#### 12.3. Documentos JSON e relações de grafo

```bash
bash scripts/mysql.sh < sql/09_json_grafos.sql
```

**Modelo documental:** um documento de produto pode armazenar atributos variáveis, como memória de um computador ou tamanho de um monitor, sem exigir uma coluna específica para cada atributo.

```sql
USE nf3_lab;
CREATE TABLE EX_CATALOGO_JSON (
    rid INT PRIMARY KEY,
    descricao VARCHAR(100) NOT NULL,
    atributos JSON NOT NULL
) ENGINE=InnoDB;

INSERT INTO EX_CATALOGO_JSON VALUES
(1,'Notebook',JSON_OBJECT('ram_gb',16,'ssd_gb',512)),
(2,'Monitor',JSON_OBJECT('polegadas',24,'hz',75));

SELECT rid, descricao,
       JSON_EXTRACT(atributos,'$.ram_gb') AS ram
FROM EX_CATALOGO_JSON;
```

Documentos favorecem a evolução de atributos e a leitura de agregados. Entretanto, é necessário validar os campos, controlar duplicação e decidir quais informações embutir ou referenciar. Dados compartilhados e com integridade referencial forte podem ser mantidos em tabelas relacionais.

**Modelo de grafo:** produtos são vértices e recomendações são arestas direcionadas. A tabela abaixo representa as relações com FKs, e a CTE recursiva encontra produtos alcançáveis a partir do produto 1.

```sql
CREATE TABLE EX_RECOMENDACAO (
    origem INT,
    destino INT,
    PRIMARY KEY (origem,destino),
    FOREIGN KEY (origem) REFERENCES EX_CATALOGO_JSON(rid),
    FOREIGN KEY (destino) REFERENCES EX_CATALOGO_JSON(rid)
) ENGINE=InnoDB;

INSERT INTO EX_RECOMENDACAO VALUES (1,2),(2,1);

WITH RECURSIVE alcancaveis(rid) AS (
    SELECT rid FROM EX_CATALOGO_JSON WHERE rid = 1
    UNION DISTINCT
    SELECT r.destino FROM EX_RECOMENDACAO r
    JOIN alcancaveis a ON r.origem = a.rid
)
SELECT rid FROM alcancaveis WHERE rid <> 1;
```

A utilização de UNION DISTINCT sobre o identificador do vértice elimina revisitas e encerra a travessia mesmo com ciclos. Se a consulta incluir profundidade ou caminho, a deduplicação apenas da linha completa pode não impedir revisitas; nesse caso, manter controle explícito dos vértices visitados.

**Comparação:** o modelo relacional prioriza chaves, restrições e junções; documentos priorizam agregados com estrutura variável; grafos priorizam navegação por relacionamentos. O MySQL permite representar documentos JSON e grafos com tabelas e CTEs, mas não se torna por isso um SGBD documental ou de grafos nativo.

**Limitação:** exemplos de DDL e consultas propostos para nf3_lab. Se repetir a prática, conferir as tabelas EX_ existentes e não remover objetos de outras atividades.

#### 12.4. Chave-valor com Redis

```bash
docker compose --profile modelos up -d redis
docker compose exec -T redis redis-cli SET produto:10:saldo 10
docker compose exec -T redis redis-cli GET produto:10:saldo
docker compose exec -T redis redis-cli DECRBY produto:10:saldo 2
docker compose exec -T redis redis-cli SET sessao:ficticia ativo EX 60
docker compose exec -T redis redis-cli TTL sessao:ficticia
```

| Operação | Resultado esperado |
|---|---|
| SET saldo 10 | OK |
| GET saldo | 10 |
| DECRBY saldo 2 | 8 |
| SET sessão EX 60 | OK; expiração em 60 segundos |
| TTL sessão | Segundos restantes; -2 após expirar |

Redis utiliza chaves associadas a valores ou estruturas de dados. Permite acesso rápido por chave, operações atômicas individuais e controle de expiração. DECRBY é atômico, mas não garante sozinho que o saldo permaneça não negativo.

**Persistência:** AOF registra operações de escrita para reconstrução posterior. RDB gera snapshots periódicos. A política de sincronização do AOF (appendfsync) influencia a durabilidade e o risco de perda em uma falha. Mesmo com AOF habilitado, manter backups externos e testar a recuperação.

```bash
docker compose exec -T redis redis-cli CONFIG GET appendonly
docker compose exec -T redis redis-cli CONFIG GET appendfsync
```

O valor de estoque do Redis é independente do MySQL. A prática não atualiza ESTOQUE. Em uma aplicação real, definir o MySQL como fonte autorizada do estoque e utilizar Redis como cache, com invalidação ou atualização após COMMIT, aceitando ou tratando o atraso de propagação. Não expor a porta do Redis publicamente.

**Limitação:** resultados apresentados são esperados. Registrar a saída real, o TTL medido e a política de persistência observada.

#### 12.5. Comparação dos modelos de persistência

| Modelo | Estrutura principal | Característica / uso |
|---|---|---|
| Relacional | Tabelas, chaves e constraints | Integridade e consultas com junções; MySQL |
| Orientado a objetos | Objetos, identidade e referências | Persistência de hierarquias e relações entre objetos; ZODB |
| Documental | Documentos com atributos variáveis | Catálogos e agregados com estrutura flexível |
| Chave-valor | Chave associada a valor | Cache, sessões e acesso direto; Redis |
| Grafo | Vértices, arestas e propriedades | Recomendações, caminhos e redes de relacionamento |
| Distribuído | Dados e serviços em múltiplos nós | Particionamento, replicação e coordenação entre nós |

Distribuído é uma característica de arquitetura e não uma alternativa mutuamente exclusiva aos demais modelos. Um banco relacional ou documental pode ser distribuído. NoSQL também não significa ausência obrigatória de transações ou de esquema; as garantias dependem do mecanismo utilizado.

### Tópico 13 — Registro dos experimentos

O arquivo docs/relatorio.md deve reunir os comandos, resultados, interpretações e decisões do laboratório. As saídas textuais devem ser mantidas na pasta evidencias/, evitando armazenar senhas, tokens e dados sensíveis.

| Etapa | Evidência / situação |
|---|---|
| Ambiente e versão | MySQL 8.4.13, InnoDB, commit d2ef2f9 (informados pela equipe) |
| Modelagem e normalização | Esquema, dependências e decomposições; conferir DDL executado |
| DDL/DML e filtros | Resultados de AND e OR registrados |
| Consultas SQL | Resultados esperados no Tópico 5; saídas reais pendentes |
| Python, views e permissões | Resultados informados nos Tópicos 6 e 7 |
| Transações e concorrência | Cenários registrados no Tópico 8; testes de bloqueio e deadlock pendentes |
| Índices e motor | evidencias/indices.txt e evidencias/motor.txt; medições pendentes |
| Backup e restauração | evidencias/restauracao.txt e comparações por chave; pendentes |
| Projeto integrado | Procedure de finalização proposta; execução pendente |
| Modelos não convencionais | Saídas de distribuído, ZODB, JSON/grafos e Redis; pendentes |

Exemplos para guardar evidências em arquivo:

```bash
mkdir -p evidencias
bash scripts/mysql.sh < sql/01_inspecao.sql \
  > evidencias/inspecao.txt
bash scripts/mysql.sh < sql/03_consultas.sql \
  > evidencias/consultas.txt
bash scripts/mysql.sh < sql/08_motor.sql \
  > evidencias/motor.txt
python -m pip freeze > evidencias/dependencias.txt
```

Registrar a sequência intercalada das sessões A/B manualmente, incluindo o nível de isolamento, estado inicial, valores observados, comandos de COMMIT/ROLLBACK, erros e limitações. Não repetir scripts modificadores de estado sem verificar a carga atual. A pasta evidencias/ é ignorada pelo Git por padrão; revisar seu conteúdo antes de compartilhar os registros necessários. Não publicar .env ou backups com informações sensíveis.

### Tópico 14 — Encerramento e solução de problemas

#### 14.1. Encerramento e retomada

Antes de encerrar, finalizar as transações abertas com COMMIT ou ROLLBACK conforme o objetivo de cada teste, salvar o relatório e preservar os backups necessários fora do Codespace.

```bash
# Parar os servicos preservando os volumes:
docker compose --profile modelos down

# Retomar o banco MySQL:
docker compose up -d --wait db

# Se necessario, retomar tambem o Redis:
docker compose --profile modelos up -d redis
```

No terminal do computador pessoal, utilizar `gh codespace stop` e selecionar o ambiente correto. Não excluir o Codespace antes de guardar os resultados necessários. A parada preserva o volume, mas não substitui o backup externo.

#### 14.2. Reset destrutivo

```bash
docker compose --profile modelos down -v
```

O comando remove os volumes gerenciados pelo projeto, descartando as bases MySQL/Redis armazenadas neles. Na próxima inicialização, os scripts de carga serão executados novamente quando o volume MySQL estiver vazio. O arquivo original de dados também contém DROP DATABASE. Portanto, utilizar o reset somente quando houver intenção explícita de descartar os experimentos, após guardar os resultados necessários.

#### 14.3. Solução de problemas

| Problema | Verificação e solução |
|---|---|
| MySQL não conecta | docker compose ps e docker compose logs --tail=80 db; conferir serviço e porta |
| Porta 3307 ocupada | Ajustar mapeamento do Compose e DB_PORT no .env em conjunto |
| Alterações em dados/*.sql não aplicadas | Scripts de inicialização rodam apenas no volume vazio; aplicar migração controlada |
| ImportError no Python | Ativar .venv e instalar requirements.txt |
| Access denied | Carregar .env e conferir usuário, senha, host e GRANTs |
| Erros de FK ou CHECK | Conferir valores e regras de integridade; corrigir dados em vez de desativar constraints |
| Sessão bloqueada | Investigar transações e locks; liberar a transação responsável corretamente |
| Table already exists | Conferir tabelas EX_ e definir estratégia de repetição sem afetar a base original |
| Erro intencional interrompe script | Executar uma instrução por vez no cliente interativo |

Comandos auxiliares para diagnóstico:

```bash
docker compose ps
docker compose logs --tail=80 db
source .venv/bin/activate
python -m pip install -r requirements.txt
set -a
source .env
set +a
```

```sql
SHOW PROCESSLIST;
SELECT * FROM performance_schema.data_lock_waits;
SHOW ENGINE INNODB STATUS;
```

Os diagnósticos dependem dos privilégios da conta utilizada. Os comandos acima são orientações de investigação; não representam falhas efetivamente ocorridas durante o laboratório.

### Conclusão

O laboratório Loja Cerrado aborda modelagem lógica e física, normalização, integridade referencial, consultas SQL, segurança, transações, concorrência, índices e recuperação. Os resultados fornecidos demonstram a importância das restrições, dos níveis de isolamento e das operações atômicas.

As propostas complementares de backup, finalização transacional, distribuição, objetos, documentos, grafos e chave-valor ampliam a análise das arquiteturas de persistência e continuidade. A validação integral do laboratório depende da execução dos testes pendentes e do registro das saídas reais, especialmente restauração, planos de execução e modelos alternativos.

**Observação:** foram preservados os resultados experimentais fornecidos pela equipe. Os testes sem evidências disponíveis foram identificados como resultados esperados ou pendentes, sem inventar medições ou afirmar que foram executados.

### Referências

- [MySQL 8.4 — Documentação oficial](https://dev.mysql.com/doc/refman/8.4/en/)
- [MySQL — Níveis de isolamento](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [MySQL — Índices compostos](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)
- [MySQL — EXPLAIN ANALYZE](https://dev.mysql.com/doc/refman/8.4/en/explain.html)
- [PostgreSQL — Documentação oficial](https://www.postgresql.org/docs/)
- [SQLite — Isolamento e concorrência](https://www.sqlite.org/isolation.html)

- [MySQL 8.4 — mysqldump e opções de backup](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html)
- [MySQL 8.4 — Bloqueios InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html)
- [ZODB — Tutorial e transações](https://zodb.org/en/stable/tutorial.html)
- [Redis — Persistência](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Redis — TTL](https://redis.io/docs/latest/commands/TTL/)

