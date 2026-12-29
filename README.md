# id_vvcs


## Use

```sh
vvcs            # hello, world
vvcs ada        # hello, ada
vvcs --version
```

With Nix: `nix run github:Industrial/id_vvcs`. With cargo: `cargo install id_vvcs`.

## Development

```sh
devenv shell -- check       # fmt, clippy -D warnings, tests, cargo package
devenv shell -- check-nix   # alejandra, nix flake check
devenv shell -- coverage    # cargo llvm-cov, then id_vcov check against coverage.toml
devenv test                 # check and check-nix: the CI gate
```

## License

MIT
