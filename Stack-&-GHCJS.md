# Stack & GHCJS

To set up and use GHCJS with stack, you should place GHCJS `resolver` in your `stack.yaml` (see instructions for [old base](#ghcjs-old-base) and [`master` (a.k.a. improved base)](#ghcjs-master-aka-improved-base)).

Then you can have Stack automatically set up and boot GHCJS:

```
$ stack setup
```

Stack will use GHCJS for most commands (with exception for `ghc`, `runghc` and `ide`).

### GHCJS (old base)

As of Stack 0.1.5.0 you can use this resolver for GHCJS (old base) in your `stack.yaml`:

```yaml
resolver: ghcjs-0.1.0.20150924_ghc-7.10.2
compiler-check: match-exact
```

### GHCJS `master` (a.k.a. improved base)

With latest Stack (with [#1083](https://github.com/commercialhaskell/stack/pull/1083) merged) you can use GHCJS master (a.k.a. improved base).
Just upgrade Stack:

```
$ stack upgrade --git
```

Then add the following to your `stack.yaml`:

```yaml
resolver: ghcjs-0.2.0.20151001_ghc-7.10.2
compiler-check: match-exact
setup-info:
  ghcjs:
    source:
      ghcjs-0.2.0.20151001_ghc-7.10.2:
        url: "https://github.com/fizruk/ghcjs/releases/download/v0.2.0.20151001/ghcjs-0.2.0.20151001.tar.gz"
```