For inner development loop, you can use the following command:

```bash
cargo watch -x check -x test -x run
```

For code coverage:

```bash
cargo llvm-cov
```

For linting:

```bash
cargo clippy
# or the below to fail the linter check if clippy emits any warnings (ideal for pipelines)
cargo clippy -- -D warnings
```

For formatting:

```bash
cargo fmt
# In our CI pipeline we will add a formatting step
cargo fmt -- --check
```

For Security Vulnerabilities audit:

```bash
cargo audit
```
