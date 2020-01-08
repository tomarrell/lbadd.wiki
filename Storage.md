The database persists data to disk using a combination of the executor, the pager, and the data file representation.

The storage structure used is a standard B+tree, located in [btree.go](https://github.com/tomarrell/lbadd/blob/master/btree.go).