### How to back up mongodb database
[this!](http://chaika.hatenablog.com/entry/2014/03/11/000000)

### You may change db scheme
if you remove indexs
`db.collection.dropIndex({name: 1})`
You need this when you set unique indexs