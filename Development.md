# Development

```bash
make quality
make test-coverage
make wiki
```

`make quality` runs `go vet` and `go test ./...`. `assign_test.go` locks the totals used in the wiki. Those totals are the same ones in the Rust crate and the PHP package.

`--push` publishes `wiki/pages` to the GitHub wiki. Turn the wiki on and create one page in the browser before the first push.

Back to [Home](Home).
