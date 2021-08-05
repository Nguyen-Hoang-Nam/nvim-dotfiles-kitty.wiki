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
GO111MODULE=on go get golang.org/x/tools/gopls@latest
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
export JAR="path/to/eclipse.jdt.ls/org.eclipse.jdt.ls.product/target/repository/plugins/org.eclipse.equinox.launcher_1.6.200.v20210416-2027.jar"
export GRADLE_HOME="/opt/gradle/gradle-7.1.1"
export JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64"
export JDTLS_CONFIG="path/to/eclipse.jdt.ls/org.eclipse.jdt.ls.product/target/repository/config_linux"
export WORKSPACE="path/to/java"
```

