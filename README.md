
# 🏰 The Workmaze: Censo de Cidadãos (Redis Edition)

**Estrutura Escolhida:** **HASH**
**Tema:** Gestão de População e Atributos de Anões

---

## 1. Definição da Aplicação

A aplicação consiste no **"Book of Urist"**, o sistema de registro civil da fortaleza *The Workmaze*.
Diferente de tabelas rígidas (SQL), anões são entidades caóticas. Eles ganham cicatrizes, mudam de humor, adquirem apelidos estranhos e perdem membros em acidentes de trabalho. Precisamos de uma estrutura que atue como um objeto, permitindo armazenar e manipular atributos individuais de cada anão (Campos e Valores) sob uma única chave (ID do Anão).

## 2. Justificativa da Escolha (Por que HASH?)

Escolhemos a estrutura **HASH** (Tabela de Hash) pelos seguintes motivos:

1. **Mapeamento de Objetos:** Um Hash no Redis é perfeito para representar "Objetos Planos". Cada chave (ex: `dwarf:001`) funciona como o objeto, e os campos dentro dela (ex: `nome`, `profissao`, `nivel_alcool`) são as propriedades.
2. **Eficiência de Atualização:** Em *Dwarf Fortress*, atributos mudam constantemente (ex: fome, xp de mineração). O HASH permite utilizar comandos como `HINCRBY` para alterar *apenas* o campo numérico específico sem precisar ler e reescrever o objeto inteiro (como seria necessário se salvássemos um JSON em uma String).
3. **Flexibilidade de Campos:** Alguns anões têm o campo `apelido`, outros não. Alguns têm `membro_perdido`, outros não. O HASH permite essa flexibilidade de esquema sem desperdiçar memória com campos nulos.

---

## 3. Script de Execução (CRUD Contextualizado)

Abaixo está o fluxo de comandos para gerenciar a vida (e morte) do anão **Urist McMiner**.

### I. CREATE (Nascimento/Migração)

**Comando:** `HSET`
**Contexto:** Uma nova leva de imigrantes chegou. Vamos registrar Urist McMiner no sistema.

```redis
> HSET dwarf:101 nome "Urist McMiner" profissao "Minerador" nivel_habilidade 5 nivel_alcool 0.0 humor "Estavel" barba "Longa e Trancada"
(integer) 6
# Descrição: Cria a chave 'dwarf:101' e define múltiplos campos (nome, profissao, etc.) de uma única vez. Retorna o número de campos criados.

```

---

### II. READ (Inspeção do Supervisor)

**Comando:** `HGETALL`
**Contexto:** O supervisor quer ver a ficha completa do Urist.

```redis
> HGETALL dwarf:101
1) "nome"
2) "Urist McMiner"
3) "profissao"
4) "Minerador"
...
# Descrição: Retorna TODOS os campos e seus respectivos valores armazenados na chave.

```

**Comando:** `HMGET`
**Contexto:** Verificação rápida de segurança. Só precisamos saber o nome e o nível de álcool.

```redis
> HMGET dwarf:101 nome nivel_alcool
1) "Urist McMiner"
2) "0.0"
# Descrição: Retorna os valores de campos específicos solicitados, ignorando o resto.

```

**Comando:** `HEXISTS`
**Contexto:** Verificar se o anão possui o campo "status_lendario" antes de dar uma picareta de Adamantina para ele.

```redis
> HEXISTS dwarf:101 status_lendario
(integer) 0
# Descrição: Verifica se um campo específico existe dentro do Hash. Retorna 1 (Sim) ou 0 (Não).

```

**Comando:** `HSTRLEN`
**Contexto:** O anão afirma ter a maior barba da fortaleza. Vamos medir o tamanho do texto no campo "barba".

```redis
> HSTRLEN dwarf:101 barba
(integer) 16
# Descrição: Retorna o comprimento da string armazenada no valor do campo especificado.

```

---

### III. UPDATE (A Vida na Fortaleza)

**Comando:** `HINCRBY`
**Contexto:** Urist cavou um túnel novo! Sua habilidade subiu 2 pontos.

```redis
> HINCRBY dwarf:101 nivel_habilidade 2
(integer) 7
# Descrição: Incrementa o valor numérico de um campo por um número INTEIRO específico. Se o campo não existir, ele cria.

```

**Comando:** `HINCRBYFLOAT`
**Contexto:** Hora da pausa. Urist bebeu uma caneca de Cerveja de Cogumelo. Seu nível de álcool no sangue subiu.

```redis
> HINCRBYFLOAT dwarf:101 nivel_alcool 0.45
"0.45"
# Descrição: Incrementa o valor de um campo por um número DECIMAL (ponto flutuante). Essencial para métricas precisas.

```

**Comando:** `HSETNX` (Set if Not Exists)
**Contexto:** Urist fez algo estúpido e os outros anões querem dar o apelido "Dedos-Torcidos" para ele. Só podemos dar um apelido se ele ainda *não* tiver um.

```redis
> HSETNX dwarf:101 apelido "Dedos-Torcidos"
(integer) 1
# Descrição: Define o valor de um campo APENAS se o campo ainda não existir. Retorna 1 se gravou, 0 se o campo já existia (evita sobrescrever dados antigos).

```

**Comando:** `HSET` (Sobrescrita)
**Contexto:** Urist entrou em "Strange Mood" (Humor Estranho) e começou a gritar por conchas.

```redis
> HSET dwarf:101 humor "Possuido"
(integer) 0
# Descrição: Atualiza o valor de um campo existente. Retorna 0 indicando que não foi criado um campo novo, apenas atualizado.

```

---

### IV. MANIPULAÇÃO DE CAMPOS E DELETE (Acidentes e Óbitos)

**Comando:** `HKEYS` e `HVALS`
**Contexto:** O censo quer listar quais *tipos* de dados temos sobre este anão, e depois listar apenas os *valores* para um relatório simplificado.

```redis
> HKEYS dwarf:101
1) "nome"
2) "profissao"
...
# Descrição: Retorna apenas os nomes dos campos (chaves internas) do Hash.

> HVALS dwarf:101
1) "Urist McMiner"
2) "Minerador"
...
# Descrição: Retorna apenas os valores armazenados nos campos.

```

**Comando:** `HDEL` (Delete Field)
**Contexto:** Um acidente terrível com magma! Urist infelizmente teve sua barba queimada. O atributo "barba" não existe mais.

```redis
> HDEL dwarf:101 barba
(integer) 1
# Descrição: Remove um ou mais campos específicos de dentro do Hash, mantendo o restante do objeto intacto.

```

**Comando:** `DEL` (Delete Key - CRUD Final)
**Contexto:** Tristeza na fortaleza. Urist não sobreviveu aos ferimentos e virou um fantasma. Precisamos remover o registro físico dele do censo de vivos.

```redis
> DEL dwarf:101
(integer) 1
# Descrição: Apaga a chave inteira e todos os dados associados a ela do banco de dados. (Comando global do Redis, usado aqui para completar o CRUD).

```