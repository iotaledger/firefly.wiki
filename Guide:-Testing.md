Welcome to the testing guide!

We use [Jest](https://jestjs.io/) for testing mainly business logic* of Firefly, which is mostly TS/JS source code files in the `packages/shared/lib` directory. It is important that any files or functions added here __should have__ corresponding unit or integration tests.

\* _Test coverage is low at this point, but we look to increase that soon with an emphasis on more important functionalities (i.e. transactions, migrating, etc.). Additionally we are looking at adding tests for some important Svelte components._

## Writing tests 📝 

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

## Running tests 💯

As only business logic is being tested at the moment, running tests can be done quite simply:
```bash
# run tests for source code in packages/shared/lib
yarn test:shared
```

To run all tests (still only source code in `packages/shared/lib` at the moment):
```bash
# run tests for all source code
yarn test
```