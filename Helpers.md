# Helpers

## Arrays

Golang postgres driver do not support arrays natively, pqt comes with help:
- [pqt.ArrayInt64](https://godoc.org/github.com/piotrkowalczuk/pqt#ArrayInt64) - wrapper for []int64
- [pqt.ArrayFloat64](https://godoc.org/github.com/piotrkowalczuk/pqt#ArrayFloat64) - wrapper for []float64
- [pqt.ArrayString](https://godoc.org/github.com/piotrkowalczuk/pqt#ArrayString) - wrapper for []string

## Constraints

Each constraint within the schema will be represented by constant within go codebase.
It allows to checks error more easily:

```go
if err != nil {
	switch pqt.ErrorConstraint(err) {
		case table<Entity>Constraint<SomeForeignKey>:
			log.Fatal("entity with such id does not exists")
		default:
			//...
	}
}
```