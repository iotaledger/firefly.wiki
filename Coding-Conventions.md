# Linting & Formatting ✏️ 📐 

We use [Prettier](https://prettier.io/) and [ESLint](https://eslint.org/) to handle the TS/JS code and [rustfmt](https://github.com/rust-lang/rustfmt#rustfmt----) for Rust. With the exception of a few files and directories, all of the code within the Firefly repository is run through a linting process to ensure cleanliness and consistency in terms of format, style, syntax, and more. This process happens both locally in a pre-commit Git hook (via [Husky](https://github.com/typicode/husky#husky)) as well as in a continuous integration workflow (see [`ci.lint.yml`](https://github.com/iotaledger/firefly/blob/develop/.github/workflows/ci.lint.yml)).

_NOTE: As we are working on the upcoming mobile platforms, we will be adding linting support for Swift (iOS) and Java (Android)._

## TS/JS

All of the formatting and linting commands can be run from the root directory.

With formatting there are two options to either overwrite files with fixes or just simply check them for correctness:
```bash
# 1 - fix and overwrite files
yarn format

# 2 - check files 
yarn format-check
```

For linting there are three options to either check the files, check the files in debug mode, or fix and overwrite the files:
```bash
# 1 - check files
yarn lint

# 2 - check files in debug mode
yarn lint-debug

# 3 - fix and overwrite files
yarn lint-fix
```

_NOTE: Svelte component files (`*.svelte`) are checked in addition to regular `*.ts` source code files._ 

## Rust

The following commands are to be run from the `packages/backend` folder as this is where the Rust bindings for [wallet.rs](https://github.com/iotaledger/wallet.rs) live.

We use `rustfmt` configured with the nightly toolchain to allow some features. To install:
```bash
# install the nightly toolchain
rustup component add rustfmt --toolchain nightly
```

Then run a formatting check:
```bash
# check format in current working directory
cargo +nightly fmt -- --check
```

# Testing 📚 💯

We use [Jest](https://jestjs.io/) for testing mainly business logic* of Firefly, which is mostly TS/JS source code files in the `packages/shared/lib` directory. It is important that any files or functions added here __should have__ corresponding unit or integration tests especially considering that they could potentially handle billions of dollars 😮

\* _Test coverage is low at this point, but we look to increase that soon with an emphasis on more important functionalities (i.e. transactions, migrating, etc.). Additionally we are looking at adding tests for some important Svelte components._

## Running a Test

As only business logic is being tested at the moment, running tests can be done quite simply:
```bash
# run tests for source code in packages/shared/lib
yarn test:shared
```

To run all tests (still only source code in `packages/shared/lib` at the moment 🤫):
```bash
# run tests for all source code
yarn test
```

## Writing a Test

All of the tests live in the `packages/shared/lib/tests` directory and usually have a corresponding `*.ts` file in the parent `packages/shared/lib` directory. It is worth noting that if the filename is `the-file.ts` then its test __should be__ named `the-file.test.ts`.

Most of the test files will have a structure like this:
```typescript
import { theFunctionToTest } from '../the-file.ts'

/**
 * Using a consistent testing structure like this one will increase output 
 * readability and help you to fix things should they start breaking on you. 
 */

describe('File: the-file.ts', () => {
    describe('Function: theFunctionToTest', () => {
        it('should do something', () => {
            const result = theFunctionToTest(...)
            expect(result).toEqual('The correct value')
        })
    })
})
```

An example of a happy output:
```bash
PASS  lib/tests/the-file.test.ts
  File: the-file.ts
    Function: theFunctionToTest
      ✓ should do something (1 ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        3.609 s
Ran all test suites.
```