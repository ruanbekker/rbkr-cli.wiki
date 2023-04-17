## Install Go

Install Go:

```bash
wget https://go.dev/dl/go1.20.3.linux-amd64.tar.gz 
tar -C /usr/local -xzf go1.20.3.linux-amd64.tar.gz
```

## Environment Setup

Setup Environment:

```bash
export GOPATH=$HOME/go
export GOROOT=$HOME/.go
export GOBIN=$GOPATH/bin
```

You can persist this in `~/.bashrc`.

## Project Setup

First initialise the module:

```bash
go mod init github.com/ruanbekker/rbkr-cli
```

Install [Cobra](https://github.com/spf13/cobra):

```bash
go install github.com/spf13/cobra-cli@latest
```

Create your application boilerplate:

```bash
cobra-cli init .
```

Add a subcommand:

```bash
cobra-cli add net
```

Run the app:

```bash
go run main.go
```

## Add Tools

Install taskfile:

```bash
brew install go-task/tap/go-task
```

List tasks:

```bash
task --list
```