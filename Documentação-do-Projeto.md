- Instalar o Python  
Não usamos código, abrimos o VScode e apenas instalamos a extensão.

- Criar diretório  
mkdir TrabalhoBancoDeDados
cd TrabalhoBancoDeDados

- Ciar uma venv  
cd TrabalhoBancoDeDados
python3 -m venv venv

- Ativar o ambiente virtual  
source venv/bin/activate

- Instalar biblioteca neo4j  
pip install neo4j

- Iniciar a instância do Neo4j  
Iniciamos manualmente.

- Escolher IDE  
Escolhemos o VScode.

- Instalar extensão para Python  
Instalamos manualmente.

- Abrir pasta do projeto  
Abrimos manualmente.

- Instalar extensão para Neo4j no Python  
pip install Neo4j  

- Testar código do último slide do Neo4j no VScode em Python  
Funcionando e com a seguinte saída:  
Maria  
Paulo  
Pedro  
Carla  
Ana  
Tobias  

- Métodos da classe drive usados na biblioteca do Neo4j em Python  

Conteúdo gerado com assistência de GitHub Copilot (IA) — 2025-12-01.  

**Criação**: `GraphDatabase.driver(...)` : cria uma instância de `Driver` conectada ao servidor.
- Exemplo:
```
from neo4j import GraphDatabase

driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "senha"))
```

**Abrir sessão**: `driver.session(...)` : abre uma `Session` para executar queries (use `with` para gerenciar automaticamente o fechamento).
- Exemplo (leitura simples):
```
with driver.session(database="neo4j") as session:
    result = session.run("MATCH (p:Pessoa) RETURN p.nome AS nome")
    for record in result:
        print(record["nome"])
```

**Verificar conectividade**: `driver.verify_connectivity()` : faz um cheque rápido de conexão/handshake com o servidor (útil no startup).
- Exemplo:
```
driver.verify_connectivity()
```

**Fechar driver**: `driver.close()` : fecha o driver, liberando conexões/recursos.
- Exemplo:
```
driver.close()
```

Observação: fechar o `Driver` é necessário quando sua aplicação termina; se você usar `with driver.session(...)` não fecha o driver, apenas a sessão — chame `driver.close()` no final do ciclo de vida do app.

Extras (padrões de uso comuns — métodos da `Session` que você usará a partir do `Driver.session()`):
- `session.execute_read(fn, *args, **kwargs)` / `session.execute_write(fn, *args, **kwargs)` : executam uma função em um transaction-managed retry handler (bom padrão para transações com retry automático).
  - Exemplo de `execute_write`:
  ```
  def create_person(tx, name):
      tx.run("CREATE (p:Pessoa {nome: $name})", name=name)

  with driver.session(database="neo4j") as session:
      session.execute_write(create_person, "Ana")
  ```
- `session.begin_transaction()` : inicia manualmente uma `Transaction` quando você precisa de controle explícito (commit/rollback).
  - Exemplo rápido:
  ```
  with driver.session(database="neo4j") as session:
      tx = session.begin_transaction()
      tx.run("CREATE (p:Pessoa {nome: $name})", name="Luiz")
      tx.commit()
  ```

Notas importantes
- A maioria das operações SQL/Cypher é feita via `Session` ou `Transaction`. O `Driver` fornece o ponto de entrada (criando/gerenciando conexões), enquanto `Session`/`Transaction` executam queries e controles de transação.
- Existem variantes assíncronas (async) no driver moderno (`GraphDatabase.async_driver(...)` e métodos `verify_connectivity_async`, `close_async`, `async with driver.session() as session: ...`), caso use async/await.
