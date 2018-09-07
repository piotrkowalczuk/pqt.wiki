## Schema definition 
__pqt__ allows to programmatically define the database schema. That includes:

- Schemas
- Tables
- Columns
- Constraints
- Relationships
- Functions
	
## Code generation

### SQL
TODO

### Golang

From a developer perspective, __pqt__ is primarily a toolkit generator, not an ORM. 
It means it is focusing on bringing low-level building blocks. 
Generated DAL (Data Access Layer) is only a (desired) side effect, a proof that those components fit together well.

A developer gets full access to the internals. Building your own, type-safe logic takes minutes. As a result, transition in and out is easy.
No fear that you will be stuck with an ORM that doesn't meet your requirements anymore.

#### Building Blocks

- `Composer` - A builder-like object that keeps buffer and arguments but also tracks positional parameters.
- `ErrorConstraint` - Helper function that if possible, it extracts constraint from [pq.Error](https://godoc.org/github.com/lib/pq#Error). 
It make easy to build switch statements using generated constraints.
- `<table-name>Entity` - A struct that reflects single row within the database.
    - `Prop` - Returns pointer to property by given name if exists, otherwise false.
    - `Props` - Returns slice of pointers to properties that match given names (all if a not even single name is given).
- `Scan<Entity>Rows` - A helper function that scans `*sql.Rows` into `[]*<table-name>Entity`.
- `<table-name>Iterator` - Interface returned by `FindIter` method. It is implemented by `<table-name>Rows` (that embeds `sql.Rows`).
- `constants`:
    - complete names
    - column names
    - constraints - The library generates exact names of each constraint and corresponding constant. It makes handling query errors using `ErrorConstraint` helper function easy.
- `<table-name>Criteria` - An object that can be passed to the `Find` method, it allows creating complex queries.
    - `<table-name>Or` - Utility function that joins `Criteria` using logical `OR` operator.
    - `<table-name>And` - Utility function that joins `Criteria` using logical `AND` operator.
- `<table-name>Patch` - A structure used by `UpdateOneBy<primary-key>` method to modify existing entity.

#### Data Access Layer

- `<table-name>RepositoryBase` - Data access layer that exposes API to manipulate entities:
    - `Count` - Returns number of entities for given entity type.
    - `Find` - Returns collection of entities that match given expression.
    - `FindIter` - Works like `Find` but returns an `iterator`.
    - `Insert` - Saves given entity in the database.
    - `FindOneBy<primary-key>` - Retrieves a single object. It performs a lookup by primary key.
    - `FindOneBy<unique-key>` - Retrieves a single object. It performs a lookup by unique key.
    - `UpdateOneBy<primary-key>` - Modifies a single object. It performs a lookup by primary key.
    - `UpdateOneBy<unique-key>` - Modifies a single object. It performs a lookup by unique key.
    - `DeleteOneBy<primary-key>` - Deletes single entity, it performs a lookup by primary key.
    - `Tx` - Instantiates `<table-name>RepositoryBaseTx` using given `*sql.Tx`.
    - `BeginTx` - Works like `Tx`. It starts a new transaction under the hood.
    - `RunInTransaction` - Executes user-defined function until transaction will succeed or it will exceed the number of possible attempts.
- `<table-name>RepositoryBaseTx` - A short-lived object that works in a similar way to __base__ version. 
It executes all methods during a single transaction. 
Additionally, it implements:
    - `Commit` - Commits underlying transaction, repository instance is useless after transaction is done.
    - `Rollback` - Rollbacks underlying transaction, same like with `Commit` repository instance is useless after transaction is done.
    
#### Data Structures

- __Nullable__
    - `NullByteaArray` - Wrapper around [pq.ByteaArray](https://godoc.org/github.com/lib/pq#ByteaArray) that follow `sql` package convention.
    - `NullInt64Array` - Wrapper around [pq.Int64Array](https://godoc.org/github.com/lib/pq#Int64Array) that follow `sql` package convention.
    - `NullFloat64Array` - Wrapper around [pq.Float64Array](https://godoc.org/github.com/lib/pq#Float64Array) that follow `sql` package convention.
    - `NullStringArray` - Wrapper around [pq.StringArray](https://godoc.org/github.com/lib/pq#StringArray) that follow `sql` package convention.
    - `NullBoolArray` - Wrapper around [pq.BoolArray](https://godoc.org/github.com/lib/pq#BoolArray) that follow `sql` package convention.
- __JSON__
    - `JSONArrayInt64` - Wrapper for []int64, it generates JSONB compatible array (`[]` instead of `{}`)
    - `JSONArrayFloat64` - Wrapper for []float64, it generates JSONB compatible array (`[]` instead of `{}`)
    - `JSONArrayString` - Wrapper for []string, it generates JSONB compatible array (`[]` instead of `{}`)
