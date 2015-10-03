# Stack & GHCJS

To set up and use GHCJS with stack, you should place GHCJS `resolver` in your `stack.yaml` (see instructions for [old base](#ghcjs-old-base) and [`master` (a.k.a. improved base)](#ghcjs-master-aka-improved-base)).  Stack will then use GHCJS for most commands, with exception for `ghc`, `runghc` and `ide`.  Support for `ghc` and `runghc` will likely be added before the next release - see [#1054](https://github.com/commercialhaskell/stack/issues/1054).

In order for `stack setup` to work, you need to use a newer version than `0.1.5.0`.  Currently, that's the most recent version, so you'll need to use the most recent development version:

```
$ stack upgrade --git
```

Or use some other version of stack after [#1083](https://github.com/commercialhaskell/stack/pull/1083) was merged.

Then, you can have Stack automatically set up and boot GHCJS:

```
$ stack setup
```

(this will take a long time)

### GHCJS (old base)

You can use this resolver for GHCJS (old base) in your `stack.yaml`:

```yaml
resolver: ghcjs-0.1.0.20150924_ghc-7.10.2
compiler-check: match-exact
```

### GHCJS `master` (a.k.a. improved base)

To use the master branch, a.k.a improved base, add the following to your `stack.yaml`:

```yaml
resolver: ghcjs-0.2.0.20151001_ghc-7.10.2
compiler-check: match-exact
setup-info:
  ghcjs:
    source:
      ghcjs-0.2.0.20151001_ghc-7.10.2:
        url: "https://github.com/fizruk/ghcjs/releases/download/v0.2.0.20151001/ghcjs-0.2.0.20151001.tar.gz"
```

### Custom installed GHCJS (development branch)

In order to use a GHCJS installed on your path, just add the following to your `stack.yaml`:

```yaml
resolver: ghcjs-0.2.0_ghc-7.10.2
```

(Or, `ghcjs-0.1.0_ghc-7.10.2` if you are working with an older version)