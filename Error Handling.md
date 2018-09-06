
## Constraints

Each constraint within the schema will be represented by constant within go codebase.
It allows to checks error more easily:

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