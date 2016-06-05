# Entities

Entity is the most important part of the generated code. It reflects structure of the table and it relationships.
Each entity gets name in format `<tableName>Entity`.


## Basics

For example, such definition of table:

```go
_ = pqt.NewTable("news").
	AddColumn(pqt.NewColumn("id", pqt.TypeSerial())).
	AddColumn(pqt.NewColumn("title", pqt.TypeText(), pqt.WithNotNull())).
	AddColumn(pqt.NewColumn("lead", pqt.TypeText())).
	AddColumn(pqt.NewColumn("content", pqt.TypeText(), pqt.WithNotNull())).
	AddColumn(pqt.NewColumn("created_at", pqt.TypeTimestampTZ(), pqt.WithNotNull()))
	AddColumn(pqt.NewColumn("updated_at", pqt.TypeTimestampTZ()))

```

will produce such entity struct:

```go
type newsEntity struct{
	id int64
	title string
	content *ntypes.String
	content string
	createdAt time.Time
	updatedAt *time.Time
}
```

As we can see code generated for column that is null-able is different.
Someone would ask, why do not use `sql.NullString` in that case.
Answer is simple, [ntypes](https://github.com/piotrkowalczuk/ntypes) package implements `driver.Valuer` and `sql.Scanner` interfaces but also supports protobuf.

## Bidirectional

Entity can be aware of relationships it belongs to.
To create extra properties that can hold related object(s) [WithBidirectional()](https://godoc.org/github.com/piotrkowalczuk/pqt#WithBidirectional) should be passed to the relationship definition e.g.:

```go
news_:= pqt.NewTable("news")
comment := pqt.NewTable("comment")

comment.AddRelationship(pqt.ManyToOne(news, pqt.WithBidirectional()))
```

Such definition will produce code similar to this:

 ```go
 type newsEntity struct{
 	comments []*commentEntity
 }

 type commentEntity struct {
 	news *newsEntity
 }
 ```

 Those poprerties are not populated automatically.
