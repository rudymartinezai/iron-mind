# Iron Mind

A Rust sandbox for experimenting with firewall rules on simulated packets. Run it locally to see which source addresses match your rules. The sandbox uses built-in packets and leaves the host firewall alone.

## Run the sandbox

Install stable Rust and Cargo, then run the following commands.

```sh
git clone https://github.com/rudymartinezai/iron-mind.git
cd iron-mind/sandbox
cargo test
cargo run -- --config demo.rules
```

## Read the output

The [sample configuration](sandbox/demo.rules) uses the [sandbox parser](sandbox/src/config.rs) and its line format, with one `deny PATTERN` rule per line. The mock source `192.168.1.5` matches the first rule. The other two examples pass. The comparison is a substring check, so a pattern is different from a CIDR network.

## Explore the source

- [Sample packets](sandbox/src/packet.rs) define the inputs.
- [Rule parser](sandbox/src/config.rs) includes a unit test for the line format.
- [Filter loop](sandbox/src/firewall.rs) applies the rules.
- [Production experiments](prod/) are separate from the working demo. Ledger integration and distributed policy sync are roadmap items.

## Contributing

Add a mock packet or a parser test and explain the expected decision. Run `cargo test` in `sandbox/` before submitting changes.

## License

[MIT](LICENSE)
