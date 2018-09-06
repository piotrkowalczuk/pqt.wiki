Repository separates the logic that retrieves the data and maps it to the entity model from the business logic that acts on the model.
Every table defined within the schema will get corresponding repository.

```go
type <entity>RepositoryBase struct {
	table   string
	columns []string
	db      *sql.DB
	dbg     bool
	log     log.Logger
}
```