In general __pqt__ do not produce any custom errors. 
Errors that any method function returns comes from its dependencies. 
List of dependencies will differ based on what was chosen to be generated.
The most important ones are:
 
- [database/sql.Variables](https://golang.org/pkg/database/sql/#pkg-variables)
- [database/sql/driver.Variables](https://golang.org/pkg/database/sql/driver/#pkg-variables)
- [github.com/lib/pq.Variables](https://godoc.org/github.com/lib/pq#pkg-variables)
- [github.com/lib/pq.Errors](https://godoc.org/github.com/lib/pq#hdr-Errors)

## Constraints


Each constraint within the schema will be represented by a constant in go codebase.
If the returned error is of type [pq.Errors]([github.com/lib/pq.Errors](https://godoc.org/github.com/lib/pq#hdr-Errors) and it carries  `Constraint` value. It is possible to handle it, as in the example below.

```go
if err != nil {
	switch pqt.ErrorConstraint(err) {
		case Table<Entity>Constraint<SomeForeignKey>:
			log.Fatal("entity with such id does not exists")
		default:
			//...
	}
}
```