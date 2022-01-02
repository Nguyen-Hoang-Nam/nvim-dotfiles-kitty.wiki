Find more in [Nvim-Lspconfig](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md)

#### Pyright

Make sure you have NodeJS

```
$ npm install -g pyright
```

#### Sumneko_lua (This fun)

Check [this](https://github.com/sumneko/lua-language-server/wiki/Build-and-Run-(Standalone)) to install and change ```symneko_root_path``` in ```lua/langs/lua.lua``` to your directory.

#### Gopls

Make sure you have Go

```bash
go get golang.org/x/tools/gopls@latest
```

#### Texlab

Make sure you have Rust

```
$ cargo install --git https://github.com/latex-lsp/texlab.git --locked
```

#### Cssls

Make sure you have Nodejs

```
$ npm i -g vscode-langservers-extracted
```

#### Svelte

Make sure you have NodeJS

```
$ npm install -g svelte-language-server
```

#### Yamlls

Make sure you have NodeJS

```
$ npm install -g yaml-language-server
```

#### Html

Make sure you have NodeJS

```
$ npm i -g vscode-langservers-extracted
```

#### Tsserver

Make sure you have NodeJS

```
$ npm install -g typescript typescript-language-server
```

#### Dockerls

Make sure you have NodeJS

```
$ npm install -g dockerfile-language-server-nodejs
```

#### Rust_analyzer

```
$ curl -L https://github.com/rust-analyzer/rust-analyzer/releases/latest/download/rust-analyzer-x86_64-unknown-linux-gnu.gz | gunzip -c - > ~/.local/bin/rust-analyzer
$ chmod +x ~/.local/bin/rust-analyzer
```

#### EFM

Make sure you have Go

```
$ go get github.com/mattn/efm-langserver
```

#### Jdtls

Make sure you have Java 11, Maven (maybe Grandle)

```
$ git clone https://github.com/eclipse/eclipse.jdt.ls.git
$ cd eclipse.jdt.ls
$ ./mvnw clean verify
```

``` bash
export GRADLE_HOME="/path/to/gradle"
export WORKSPACE="/path/to/workspace"
```

Create ```java-lsp.sh``` to run Jdtls

```bash
#!/usr/bin/env bash

JAR="$XDG_DATA_HOME/lsp/eclipse.jdt.ls/org.eclipse.jdt.ls.product/target/repository/plugins/org.eclipse.equinox.launcher_1.6.200.v20210416-2027.jar"

GRADLE_HOME=/path/to/gradle java \
    -javaagent:/home/nguyenhoangnam/.local/share/java/dependencies/lombok.jar \ # If you use lombok
    -Declipse.application=org.eclipse.jdt.ls.core.id1 \
    -Dosgi.bundles.defaultStartLevel=4 \
    -Declipse.product=org.eclipse.jdt.ls.core.product \
    -Dlog.protocol=true \
    -Dlog.level=ALL \
    -Xms1g \
    -Xmx2G \
    -jar $(echo "$JAR") \
    -configuration "/path/to/eclipse.jdt.ls/org.eclipse.jdt.ls.product/target/repository/config_linux" \ #
    -data "/path/to/workspace" \
    --add-modules=ALL-SYSTEM \
    --add-opens java.base/java.util=ALL-UNNAMED \
    --add-opens java.base/java.lang=ALL-UNNAMED
```

```bash
$ chmod +x java-lsp.sh
$ mv java-lsp.sh ~/.local/bin/
```

#### Lemminx

Make sure you have Java 11, Maven (maybe Grandle)

```
$ git clone https://github.com/eclipse/lemminx.git
$ cd lemminx
$ ./mvnw clean verify
```

Then change path of lemminx in `lua/lsp/xml.lua`

#### Phpactor

Make sure you have PHP7.3+, Composer

```bash
$ git clone git@github.com:phpactor/phpactor
$ cd phpactor
$ composer install
$ cd /usr/local/bin
$ sudo ln -s /path/to/phpactor/bin/phpactor phpactor
```
