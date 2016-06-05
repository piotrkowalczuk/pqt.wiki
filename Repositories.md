# Repositories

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

## Methods

Repository will implement methods like:

* `func (r *<entity>RepositoryBase) Count(c *<entity>Criteria) (int64, error) {}`
* `func (r *<entity>RepositoryBase) Find(c *<entity>Criteria) ([]*<entity>Entity, error) {}`
* `func (r *<entity>RepositoryBase) FindIter(c *<entity>Criteria) (*<entity>Iterator, error) {}`
* `func (r *<entity>RepositoryBase) FindOneByID(id int64) (*<entity>Entity, error) {}`
* `func (r *<entity>RepositoryBase) Insert(e *<entity>Entity) (*<entity>Entity, error) {}`
* `func (r *<entity>RepositoryBase) UpdateByID(patch *<entity>Patch) (*<entity>Entity, error) {}`
* `func (r *<entity>RepositoryBase) DeleteByID(id int64) (int64, error) {}`


