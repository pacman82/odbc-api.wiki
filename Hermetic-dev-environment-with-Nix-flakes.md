On Linux and OS-X one can install the Nix package manager:

- The [unofficial installer](https://zero-to-nix.com/start/install)
- Or the [official installer](https://nixos.org/download.html)

The unofficial installer has better capability to roll back the installation and enables nix flakes by default. The official installer requires [extra steps](https://nixos.wiki/wiki/Flakes) to enable flakes.

Here is an example of a `flake.nix` that sets up a dev environment for `odbc-api` for use with the ODBC Driver 17 for SQL Server. The example also uses [oxalica/rust-overlay](https://github.com/oxalica/rust-overlay) to install the latest nightly rust toolchain. This is useful if you want a more hermetic dev environment, but not necessary.

```nix
{
  description = "Setup a devShell for odbc-api";

  inputs = {
    flake-utils.url = "github:numtide/flake-utils";
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    rust-overlay.url = "github:oxalica/rust-overlay";
  };

  outputs = { self, nixpkgs, rust-overlay, flake-utils, ... }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        overlays = [ (import rust-overlay) ];
        pkgs = import nixpkgs {
          inherit system overlays;
          config.allowUnfree = true;
        };
      in
      with pkgs;
      {
        devShell = mkShell {

          buildInputs = [
            unixODBC
            rust-bin.nightly.latest.default
            rust-analyzer
          ];

          shellHook = ''
            export LD_LIBRARY_PATH="${unixODBC}/lib:${openssl_1_1.out}/lib";

            # see https://www.systutorials.com/docs/linux/man/7-unixODBC/
            # Overloads path to unixODBC configuration files. By default equals to '/etc'.
            export ODBCSYSINI=$(realpath ./)

            echo "[ODBC Driver 17 for SQL Server]" > ./odbcinst.ini
            echo "Description = ODBC Driver 17 for SQL Server" >> ./odbcinst.ini
            echo "Driver = ${unixODBCDrivers.msodbcsql17}/lib/libmsodbcsql-17.7.so.1.1" >> ./odbcinst.ini
          '';
        };
      });
}
```

Add this as `flake.nix` to the root of your rust project, stage it in `git`, and run `nix develop` to enter the devShell.

For example:

```shell
$ cargo new odbc-tester
$ cd odbc-tester
$ cargo add odbc-api
$ touch flake.nix # And paste the above flake.nix into it
$ echo "odbcinst.ini" >> .gitignore
$ git add -A
$ nix develop
```

Nix flakes depend on `git` and are not aware of files not staged or committed,
this is why `git add -A` is needed to stage the `flake.nix` file. Otherwise,
`nix develop` will fail.

When you first perform `nix develop` it will create a `flake.lock` file. This
file is used to pin the versions of the inputs into the flake. Also, if all your
changes haven't been committed it will emit warnings about the `Git tree .. is
dirty` which is nothing to worry about.

The `flake.nix` above will require some modifications to work with other ODBC drivers. For example, replacing `ODBC Driver 17 for SQL Server` with one of `PostgreSQL`, `MariaDB`, or `SQLite`. And `unixODBCDrivers.msodbcsql17` with one of the [other drivers](https://search.nixos.org/options?channel=unstable&show=environment.unixODBCDrivers&from=0&size=50&sort=relevance&type=packages&query=unixODBCDrivers) such as `mariadb`, `psql` or `sqlite`.

The hard coded driver path will need to be changed as well for other drivers. One can figure out the path by a combination of looking at the [nixpkgs source](https://github.com/NixOS/nixpkgs/blob/456d8190ad756a30d69064381b5149bceabc14a6/pkgs/development/libraries/unixODBCDrivers/default.nix#L62) and / or evaluating the package:

```shell
$ nix-build '<nixpkgs>' -A unixODBCDrivers.mariadb
$ cd ./result
$ ls
```

The `openssl` version may need to change as well or may not be needed at all for other drivers. I have not tested the above `flake.nix` with other drivers or on OS-X. At a minimum in OS-X, the `LD_LIBRARY_PATH` will need to change to `DYLD_FALLBACK_LIBRARY_PATH`.

# Editor support

Great! But now rust-analyzer won't work in your favorite editor.

A good way to solve this is with [direnv](https://direnv.net/). Install that tool globally and then add the following to your project:

```shell
$ echo "use flake ." > .envrc
$ echo ".direnv/" >> .gitignore
```

Now add add [editor-integration](https://github.com/direnv/direnv/wiki#editor-integration).

Also check out:

- https://github.com/nix-community/lorri
- https://github.com/nix-community/nix-direnv
