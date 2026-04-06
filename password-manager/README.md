# Password manager

This contains a simple implementation of a password manager. The goal is to show some Rust features:
- enforce typesafety
- show Rust enums
- use cryptography library

The password manager does not encrypt password metadata.

## Libraries
**clap**: create and manage CLI arguments
**argon2**: hash the master password
**chachapoly1305**: encrypt passwords

## Usage

To get help:

```sh
> cargo run -- -h

A secure password manager demonstrating Rust typestates

Usage: password-manager <COMMAND>

Commands:
  init    Create a new password storage
  add     Add a new password
  delete  Delete a password
  list    List all passwords
  count   Count passwords
  help    Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version
```

For help on single commands:

```sh
cargo run -- add --help


> cargo run -- add --help
Add a new password

Usage: password-manager add [OPTIONS] --key <KEY>

Options:
  -f, --file <FILE>  The file path for the store [default: password.db]
  -k, --key <KEY>    Key to be inserted
  -h, --help         Print help
```


## Useful exercise
Store password metadata: usernames, emails, url and other information encrypted.

**Hint**: leverage a standard format such as JSON
