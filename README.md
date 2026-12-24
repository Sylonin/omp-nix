> [!WARNING]
> This flake is deprecated and the repository is archived, so it stays on omp 19.8.12 and gets no more updates. Oh My Pi now publishes its own prebuilt flake on the [`nix-release`](https://github.com/can1357/oh-my-pi/tree/nix-release) branch, and you should use that instead:
>
> ```nix
> inputs.omp.url = "github:can1357/oh-my-pi/nix-release";
> # inputs.omp.packages.x86_64-linux.default
> ```

# omp-nix (patched)

Nix flake for [Oh My Pi](https://github.com/can1357/oh-my-pi), built from each upstream release with the patches in `patches/*.patch` applied. Only `x86_64-linux` is supported. Patches in `patches/disabled/` are kept but not applied; move one back to `patches/` to enable it again. With no patches enabled, the flake uses upstream's own `omp-linux-x64` release binary.

`.github/workflows/build.yml` runs every 2 hours and on changes to `patches/`. When the binary URL for the latest upstream release and the current patch set differs from `versions.json`, it does the following.

With patches enabled:

1. Checks out the upstream release tag and applies `patches/*.patch`.
2. Installs the matching `@oh-my-pi/pi-natives-linux-x64` addon from npm, so no Rust build is needed.
3. Builds and smoke-tests `omp-linux-x64`.
4. Publishes it as release `v<version>-p<patch hash>`.

With no patches enabled, it skips these steps and points at upstream's release binary instead.

In both cases it then updates `versions.json`, verifies `nix build`, and commits. A patch that no longer applies fails the run; fix the patch and push.

```nix
{
  inputs.omp-nix.url = "github:Sylonin/omp-nix";
  # inputs.omp-nix.packages.x86_64-linux.default
}
```
