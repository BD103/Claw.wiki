There are a lot of moving parts that make Claw work. Here is a brief description of each one.

# [`claw_driver`](https://github.com/BD103/Claw/tree/main/crates/claw_driver)

This crate is responsible for tying all of the other crates together. It contains the CLI binary that you can run to compile a `claw` file.

# [`claw_parse`](https://github.com/BD103/Claw/tree/main/crates/claw_parse)

This crate is in charge of the initial lexing and parsing of a Claw program. It uses a library called [Chumsky](https://lib.rs/crates/chumsky), which is a parser combinator. It handles both the lexing and parsing at the same time (by basically skipping the lexing part).

# [`claw_ir`](https://github.com/BD103/Claw/tree/ir3/crates/claw_ir)

This crate contains the intermediate representation of Claw. Basically, it is an in-between format that makes it easier to convert AST to schema. This is also where the type system, item identification, optimization, and additional checks happen.

# [`claw_schema`](https://github.com/BD103/Claw/tree/main/crates/claw_schema)

This crate contains the definitions for the `project.json` file that is included in all SB3 archives. All structs within it are `Serialize`able with [Serde](https://serde.rs/).

# [`claw_stdlib`](https://github.com/BD103/Claw/tree/main/crates/claw_stdlib)

This crate contains shared definitions between crates. Its main purpose is to store an enum of all blocks that come with the Scratch editor. It also contains type definitions.

# [`claw_verify`](https://github.com/BD103/Claw/tree/main/crates/claw_verify)

This crate is both a library and binary. It uses the JSON schema from [scratch-parser](https://github.com/LLK/scratch-parser) to verify that the outputted JSON Schema is correct. This is mainly used in early development to ensure that [`claw_schema`] works as intended and is up to standard.
