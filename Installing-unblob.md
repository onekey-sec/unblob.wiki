## Using Docker

Unblob can be used right away from a `docker` container: `ghcr.io/onekey-sec/unblob:latest`

The `--pull always` option is recommended, because the project is currently under heavy development, so we expect frequent changes.


```shell
docker run \
  --rm \
  --pull always \
  -v /path/to/out/dir/on/host:/data/output \
  -v /path/to/files/on/host:/data/input \
ghcr.io/onekey-sec/unblob:latest /data/input/path/to/file
```

Help on usage:
```shell
docker run --rm --pull always ghcr.io/onekey-sec/unblob:latest --help
```

## Using Nix

Unblob can be built and run using [Nix](https://nixos.org). The Nix
derivation installs all 3rd party dependencies:

1. [Install and configure Nix](https://nixos.org/download.html)

    a. Optional: enable the experimental features so that you don't
       need to pass `--extra-experimental-features "nix-command
       flakes"` to `nix` command invocations:

     ```console
     $ cat > ~/.config/nix/nix.conf <<EOF
     experimental-features = nix-command flakes
     EOF
     ```

    b. Optional: use pre-built binaries from GitHub using [cachix](https://app.cachix.org/cache/unblob):

     ```console
     nix-env -iA cachix -f https://cachix.org/api/v1/install
     cachix use unblob
     ```

2. Install unblob

    ```console
    $ nix profile install github:onekey-sec/unblob
    $ unblob --show-external-dependencies
    The following executables found installed, which are needed by unblob:
        7z                          ✓
        jefferson                   ✓
        lz4                         ✓
        lziprecover                 ✓
        lzop                        ✓
        simg2img                    ✓
        tar                         ✓
        ubireader_extract_files     ✓
        ubireader_extract_images    ✓
        unar                        ✓
        unromfs                     ✓
        unsquashfs                  ✓
        yaffshiv                    ✓
    ```
