:information_source: See the corresponding [page](https://hackmd.io/@cheerful-nicole/SyJOBn-l9/%2FrAfSrQsRR2-473uJyJo55g) in our HackMD book!

## 📏 General Rules

### Formatting

#### Brackets

We adhere to the [_one true brace style_](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_(OTBS)) (OTBS) for brackets. OTBS means that the opening brace for a code block follows its corresponding statement or declaration __on the same line__.

__Bad__

```typescript
if (get(isStrongholdLocked))
{
    // ...
}
else
{
    // ...
}
       
function getStrongholdStatus(): StrongholdStatus
{
    // ...
}
```

__Good__

```typescript
if (get(isStrongholdLocked)) {
                             ^
} else {
       ^
}
       
function getStrongholdStatus(): StrongholdStatus {
                               ^ 
}
```

The only circumstances where curly brackets __may__ be omitted are when...
- __an anonymous callback or lambda function is being defined__, e.g.

    __Bad__ (excessive)
    ```typescript
    account.messages.filter((message) => {
        return !message.confirmed
    })
    ```

    __Good__ (concise)
    ```typescript
    accounts.messages.filter((message) => !message.confirmed)
                                          ^--
    ```
- __handling a (simple) `case` inside of a `switch` statement__, e.g.
    ```typescript
    switch (ledgerDeviceStatus) {
        case Disconnected:
            // do something simple
            break
        case AppOpen: {
                      ^
            // do something complex
            break
        }
        ^
        default:
            // handle default case
            break
    }
    ```

#### Commas
Unless the file in question is of JSON format, we __should__ use [trailing commas](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Trailing_commas) wherever possible in the code. In short trailing commas follow the last item in a larger array, despite not having a following item. The reason for this is to make code more editable when we need to move, add, or remove data from said array.

__Bad__

```typescript 
const anArray = [
    "string1",
    "string2",
    "string3"
]
```

__Good__

```typescript
const anArray = [
    "string1",
    "string2",
    "string3",
             ^
]
```

:warning: JSON __does NOT__ support trailing commas; __only__ ES5+ code.

#### Quotes
We use __single quotes__ throughout the codebase, e.g.

__Bad__

```typescript 
enum ProfileType {
    Stronghold = "stronghold",
    Ledger = "ledger",
}
```

__Good__

```typescript 
enum ProfileType {
    Stronghold = 'stronghold',
    Ledger = 'ledger',
}
```

We use __double quotes__ only in the following places:
- JSON metadata (__NOT__ supported)
- Rust source code (__NOT__ syntactical)
- HTML elements attributes (purely stylistic as single quotes _are_ supported here)

#### Semicolons

We are choosing to __NOT__ use semicolons anywhere in the code (unless it is SCSS/CSS code as it is hard-requirement of the syntax).

#### Spacing

Spacings are another consideration to make when writing clean code. 

They are used in the following places:
- __After a comment__, e.g.

    __Bad__

    ``` typescript
    //Some useful comment
    ```
    
    __Good__

    ```typescript
    // Some useful comment...
      ^
    ```

- __Before and after parentheses for `if` statements__, e.g.

    __Bad__

    ```typescript 
    if(get(isStrongholdLocked)){
        // ...
    }
    ```

    __Good__

    ```typescript 
    if (get(isStrongholdLocked)) {
      ^                         ^
    }
    ```

- __Before and after parentheses for `for` loops__, e.g.

    __Bad__

    ```typescript 
    for(int i = 0; i < messages.length; i++){
        // ...
    }
    ```

    __Good__

    ```typescript
    for (int i = 0; i < messages.length; i++) {
       ^                                     ^
    }
    ```

- __Before and after parentheses for `switch` statements__, e.g.
    
    __Bad__

    ```typescript 
    switch(ledgerDeviceStatus){
        // ...
    }
    ```
          
    __Good__
    ```typescript 
    switch (ledgerDeviceStatus) {
          ^                    ^ 
    }
    ```
- __Inside import statements__, e.g.

    __Bad__

    ```typescript 
    import {isStrongholdLocked,getStrongholdStatus} from '@common/stronghold'
    ```

    __Good__

    ```typescript
    import { isStrongholdLocked, getStrongholdStatus } from '@common/stronghold'
            ^                   ^                   ^
    ```

- __Inside object definitions__, e.g.
    
    __Bad__

    ```typescript
    const myObject = {num: 1, str: 'one'}
    ```

    __Good__
    ```typescript
    const myObject = { num: 1, str: 'one' }
                      ^                  ^ 
    
    const myObject = { ...anotherObject, field: 'data' }
                      ^                               ^ 
    ```

:warning: __Do NOT__ use tabs for indentation; use spaces instead.

### Naming

Naming is perhaps one of the most important skills for writing clean code. Upon first read, a name __should__ indicate to developers the following things:
- __Why the code exists?__
- __What is the purpose of the code?__
- __How is the code used?__

#### General

- __They must be meaningful__, e.g.

    __Bad__

    ```typescript
    function isBetween(a1: number, a2: number, a3: number): boolean {
                       ^-          ^-          ^- 
        return a2 <= a1 && a1 <= a3
    }
    ```

    __Good__

    ```typescript
    function isNumberBetween(value: number, lowerBound: number, upperBound: number): boolean {
               ^-----        ^----          ^---------          ^---------
        return lowerBounds <= value && value <= upperBound
    }
    ```

- __They must be pronounceable__, e.g.

    __Bad__

    ```typescript
    export type NetworkSts = {
        mps?: number
        health?: number
        healthTxt?: NetworkStsHealthTxt
        curMilestone?: number
        nodePlugins?: NodePlugin[]
    }
    ```
    
    __Good__

    ```typescript
    export type NetworkStatus = {
        messagesPerSecond?: number
        health?: number
        healthText?: NetworkStatusHealthText
        currentMilestone?: number
        nodePlugins?: NodePlugin[]
    }
    ```
- __They must NOT be mental mappings__, e.g.

    __Bad__

    ```typescript 
    const ns = getNetworkStatus()
    const nht = getTextForNetworkHealth(ns)
    ```

    __Good__

    ```typescript
    const networkStatus = getNetworkStatus()
    const networkHealthText = getTextForNetworkHealth(networkStatus)
    ```

- __They must NOT add unneeded context__, e.g.
    
    __Bad__

    ```typescript
    type Profile {
        profileName: string
        profileType: ProfileType
        profileStorageDirectory: string
    }
    ```

    __Good__

    ```typescript
    type Profile {
        name: string
        type: ProfileType
        storageDirectory: string
    }
    ```

#### Acronyms

When a variable name contains an acronym, the first letter __must__ be uppercase and the rest lowercase. This convention creates more readable names particularly in the circumstances where another word follows the acronym.

__Bad__

```typescript 
type UTXOInput {
   // ... 
}
```

__Good__

```typescript
type UtxoInput {
    // ...
}
```

#### Booleans

- All objects, functions, stores, i.e. code components of `boolean` type must be prefixed with being verbs (e.g. "is", "are", "has", "will", "can", "should", "must")

    __Bad__

    ```typescript
    const enabled = false
    ```

    __Good__
    ```typescript
    const isEnabled = false
    ```
    
    :information_source: This also pertains to any functions that are of `boolean` type; `isStrongholdLocked()` is more self-documenting than `strongholdLocked()`. 

- All booleans must use _positive_ names

    __Bad__

    ```typescript
    const isNotEnabled = false
    ```

    __Good__

    ```typescript
    const isEnabled = false
    ```

#### Constants

- All constants __must__ be in `SCREAMING_SNAKE_CASE`

    __Bad__

    ```typescript 
    const maxNumIotas = 2_779_530_283_277_761
    ```

    __Good__

    ```typescript
    const MAX_NUM_IOTAS = 2_779_530_283_277_761
    ```

#### Enumerations

- All enum _and_ enum variant names __must__ be in `PascalCase`

    __Bad__

    ```typescript 
    enum profileType {
        stronghold,
        ledger,
    }
    ```


    __Good__
    ```typescript
    enum ProfileType {
         ^      ^
        Stronghold,
        ^ 
        Ledger,
        ^
    }
    ```

- All enum names __must__ be singular

    __Bad__
    ```typescript 
    enum ProfileTypes {
        Stronghold,
        Ledger,
    }
    ```

    __Good__

    ```typescript
    enum ProfileType {
                    ^
        Stronghold,
        Ledger,
    }
    ```

#### Errors

_WIP_

#### Functions

- All function names __must__ be in `camelCase`

    __Bad__

    ```typescript
    function Some_Function(): void {
        // ...
    }
    ```

    __Good__

    ```typescript
    function someFunction(): void {
             ^
    }
    ```

#### Interfaces

- All interface names __must__ be in `PascalCase` preceded with an `I`

    __Bad__

    ```typescript
    interface strongholdApi {
        // ...
    }
    ```

    __Bad__

    ```typescript
    interface StrongholdApi {
        // ...
    }
    ```

    __Good__
    
    ```typescript
    interface IStrongholdApi {
              ^
    }
    ```

#### Types

- All type names __must__ be in `PascalCase`

    __Bad__

    ```typescript
    type profile {
        // ...
    }
    ```

    __Good__

    ```typescript
    type Profile {
         ^
    }
    ```

### Internationalization

_Internationalization_ refers to designing a product in such a way that it can easily be localized (i.e. _localization_) into a target language. We currently use the [`svelte-i18n`](https://github.com/kaisermann/svelte-i18n) library to handle this functionality. 

:warning: Localization __should__ be used only when dealing with user-facing text; if the user is not intended to see a message or error, then it __does NOT__ need to be localized. 

#### Usage

It is quite easy to use `svelte-i18n` once it has been configured and initialized. We simply import the `localize(...)` function, which allows us to create any localization as long as there is an entry for it in a corresponding `{language}.json` file. 

If the provided path for the locale data __does NOT__ exist, the text will default to English. In the case that the English also __does NOT__ exist, an `undefined` value will be returned.

#### ICU Format

As is the norm for internationalization functionality, we adhere to the widely used [ICU](https://unicode-org.github.io/icu/userguide/icu/i18n.html) (International Components for Unicode) message format for creating better adapted localizations. With it, we can...

- create translations with no dynamic data, e.g.
    ```typescript
    // in en.json
    {
        "general": {
            "ateApple": "I ate an apple."
        }
    }

    // in code
    const text = localize('general.anApple') // "I ate an apple."
    ```

- create translations with simple dynamic data, e.g.
    ```typescript
    // in en.json
    {
        "general": {
            "ateDinnerWith": "I ate dinner with {person}."
        }
    }

    // in code
    const text = localize('general.ateDinnerWith', { values: { person: 'Wallet Jesus' }}) // "I ate dinner with Wallet Jesus."
    ```
- create translations with dynamic amounts, e.g.

    ```typescript
    // in en.json
    {
        "general": {
            "ateAppleCount": "I ate {numApples, plural, one {# apple} other {# apples}}."
        }
    }

    // in code
    const text = localize('general.ateAppleCount', { values: { numApples: 100 }}) // "I ate 100 apples."
    ```

- create translations with multiple conditions, e.g.

    ```typescript
    // in en.json
    {
        "general": {
            "friendOnline": "Hello, your friend {friend} is online. {gender, select, male {He} female {She} other {They}} have a new NFT profile pic!"
        }
    }

    // in code
    const text = localize(
        'general.friendsOnline',
        { values:  { friend: 'The Destroyer', gender: 'other' }}
    ) // "Hello, your friend The Destroyer is online. They have a new NFT profile pic!"
    ```

Although these four usages cover our needs well, there are a few more available functionalities specifically surrounding numbers, dates, and times (see [here](https://support.crowdin.com/icu-message-syntax/)).

:warning: Punctuation __may or may NOT__ be used in a locale entry; if relevant, see similar texts to determine if you should use punctuation (e.g. setting description text __does NOT__ use punctuation).

### Comments

#### TSDoc

We are using [TSDoc](https://tsdoc.org/) for annotating our shared TypeScript library as to generate easy-to-read library specifications.

:warning: TSDoc comments __should__ be used any time code is exported from a module. Internally used code that's contained within the module __should NOT__ have a TSDoc comment.

All TSDoc comments __must__ be concise yet descriptive. It can be challenging to write properly useful information that's not just redundant, repeating what's visible by looking at the code; we want to either provide contextual or insightful information. Additionally, any functions must include extra information for annotating the method name (`@method`), parameter types (`@params`), and return type (`@returns`). 

__Bad__

```typescript
/**
 * Get official nodes.
 */
export const getOfficialNodes = (type: NetworkType): Node[]
```

__Good__

```typescript
/**
 * Retrieves a list of the official IOTA nodes for a given network.
 *
 * @method getOfficialNodes
 *
 * @param {NetworkType} type
 *
 * @returns {Node[]}
 */
export const getOfficialNodes = (type: NetworkType): Node[]
```

#### Regular

> Every time you express yourself in code, you should pat yourself on the back. Every time you write a comment, you should grimace and feel the failure of your ability of expression.

In general it is preferable to avoid writing comments, especially if there is a way to __cleanly express the logic with the code itself__ (aka [_self-documenting code_](https://en.wikipedia.org/wiki/Self-documenting_code)).

We adhere to the following rules about comments:

- __Do NOT write comments that are noisy or state the obvious__, e.g.

    ```typescript
    // get and check store for if Stronghold is locked
    if (get(isStrongholdLocked)) {
        // ...
    }

    /** The app settings. */
    type AppSettings {
        language: string
        isInDarkMode: boolean
        areDeepLinksEnabled: boolean
    }
    ```

- __Do NOT write `TODO` comments__, e.g.
    ```typescript
    // TODO: Abstract this code and move to wallet.ts
    ```
    
    :information_source: If you find yourself writing `TODO` comments, instead [create a new task](https://github.com/iotaledger/firefly/issues/new?assignees=&labels=&template=create-task.yml&title=%5BTask%5D%3A+) on GitHub or add to your existing task's requirements list.

- __Do NOT write embedded comments__, e.g.
    __Bad__
    ```typescript 
    function someFunction(): void { // this function does nothing
        // ...
    }
    ```

    __Good__
    ```typescript
    // this function does nothing
    function someFunction(): void {
       // ...
    }
    ```

- __They should be preceded by a blank _without_ a following a blank line__, e.g.
    - __Bad__
        ```typescript 
        const anArray = ["a string"]
        // a comment about this other array

        const anotherArray = ["another string"]
        ```
    - __Good__
        ```typescript 
        const anArray = ["a string"]

        // a comment about this other array
        const anotherArray = ["another string"]
        ```

### Path Aliases

Path aliases are useful for avoiding long relative import paths and improving the readability of our import statements. They are used throughout the application (i.e. Svelte UI components and library files).

We use the following aliases:

- `@core`
    - __Contents__: code components used in core functionality of the app, e.g. routing, internationalization (i18n), notifications
    - __Location__: `packages/shared/lib/core/`
- `@common`
    - __Contents__: code components used commonly throughout the application, e.g. functionality for sending transactions, stores for a profile
    - __Location__: `packages/shared/lib/common/`
- `@components`
    - __Contents__: re-usable Svelte UI components used inside of the route components, e.g. buttons, text, popups
    - __Location__: `packages/shared/components/`

__Bad__

```typescript 
import { isStrongholdLocked } from '../../../lib/stronghold/stores'
```

__Good__

```typescript 
import { isStrongholdLocked } from '@common/stronghold/stores'
```

## 🎨 Svelte UI Components

### Organization

The organization of a Svelte component **must** start with the script, followed by the markup and the style.

__Bad__

```typescript
<script></script>

<style></style>

<Component></Component>
```

__Good__

```typescript
<script></script>

<Component></Component>

<style></style>
```

### Imports

With clean and easy to read import statements you can quickly see the dependencies of the current code. Make sure you apply following good practices for import statements:
* There are __no__ unused imports
* Each import group __must__ be separated by a blank line
* An import group's import statements __must__ be sorted alphabetically according to their path alias
* An import statement's individual imports __must__ be sorted alphabetically according to their variable name
* All import groups __must__ adhere to this order:
  * Svelte library modules (e.g. `import { get } from 'svelte/store'`)
  * Third-party imports (e.g. `import { Converter } from '@iota/client'`)
  * Svelte UI components (e.g. `import { Button, Text } from '@components'`)
  * TypeScript `core` modules (e.g. `import { setRoute } from @core/router`)
  * TypeScript `common` modules (e.g. `import { isStrongholdLocked } from '@common/stronghold/stores'`)

:information_source: To help enforce this import strategy, we should look at something like [`eslint-plugin-import`](https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/order.md).

__Bad__

``` typescript
import { onMount } from 'svelte'
import { get } from 'svelte/store'
import { Button, Spinner, Text } from '@components'
import { Locale } from '@core/i18n'
import { Node, NodeInfo } from '@common/client'
import { closePopup } from '@core/popup'
import { asyncGetNodeInfo, wallet } from '@common/wallet'
import { showAppNotification } from '@core/notifications'
import { setClipboard } from '@common/utils'
import { cleanNodeAuth } from '@common/network'
import { Converter } from '@iota/client'
```

__Good__

```typescript 
import { onMount } from 'svelte'
import { get } from 'svelte/store'

import { Converter } from '@iota/client'

import { Button, Spinner, Text } from '@components'

import { Locale } from '@core/i18n'
import { showAppNotification } from '@core/notifications'
import { closePopup } from '@core/popup'

import { Node, NodeInfo } from '@common/client'
import { cleanNodeAuth } from '@common/network'
import { setClipboard } from '@common/utils'
import { asyncGetNodeInfo, wallet } from '@common/wallet'
```

:warning: It is unclear at the moment how or if this will be automatically enforced. 

### Reactivity

At the heart of Svelte is a powerful system of reactivity for keeping the DOM in sync with the application state — for example, in response to an event. This section describes our approach to  throughout the codebase. Reactive stores (a language feature) assign a store value (app state) to a local variable, and thanks to Svelte reactivity all the markup and reactive dependencies are updated in **Svelte Components**. 

It's not enforced, since regular typescript handles store variables differently. However, the following approach is preferred in Svelte components. Feel free to test the code on the [Svelte Playground](https://svelte.dev/tutorial/auto-subscriptions)!

__Preferred__

```typescript
<script>
    import { writable } from 'svelte/store'

    const count = writable(0)
    
    $: double = $count * 2

    function increment(): void {
        $count += 1
    }
</script>

<h1>
    The count is {$count}
    The double is {double}
</h1>
<button on:click={increment}>
    Click to update count!
</button>
```

The same code can be written without using Svelte language features. The following code does the same, albeit being a bit more verbose. This is how store interactions are written in pure typescript. It is accepted, but for **Svelte components** preference is given to the style described above.

__Alternative__

```typescript
<script>
    import { onDestroy } from 'svelte'
    import { get, writable } from 'svelte/store'

    const count = writable(0)
    let double = 0

    function increment(): void {
        count.update(n => n + 1)
    }
	
    const unsubscribe = count.subscribe(() => {
	double = get(count) * 2
    })
		
    onDestroy(() => {
	unsubscribe()
    })
</script>

<h1>
    The count is {$count}
    The double is {double}
</h1>
<button on:click={increment}>
    Click to update count!
</button>
```

__WIP__:
 - document subscribe
 - explain usage `get()` in reactive assignments

 
### Styling

#### Tailwind

_WIP_

#### `style` Tag

_WIP_

#### Prettier

There is a [bug](https://github.com/sveltejs/prettier-plugin-svelte/issues/70) in Prettier's Svelte Plugin that replaces nested style and script tags with base58 encoded strings of vanilla JS. Use nested strings in case nested style/script tags are required.

__Bad__

```svelte
<iframe
  srcdoc={`
    <head>
      <style type="text/css">
        body {
          margin: 0px;
        }
      </style>
    </head>
 `}
/>
```

__Good__

```svelte
<iframe
  srcdoc={`
    <head>
      <${'style'} type="text/css">
        body {
          margin: 0px;
        }
      </style>
    </head>
 `}
/>
```

## 📚 TypeScript Library Modules

[Modules](https://www.typescriptlang.org/docs/handbook/modules.html) are composable collections of code components related to a specific concept, entity, functionality, and so on. Code components live in source code files scattered throughout a module.

### Organization

Modules house various types of code components, namely:
- `apis` - bridged and exposed relevant `wallet.rs`- _or_ platform-related API functions
- `constants` - global, never-changing values
- `interfaces` - module API declarations
- `stores` - Svelte store objects
- `tests` - module unit tests
- `typings` - holds both type and enum definitions 
- various smaller business-logic files 

__For smaller modules, each of the above code components will likely be single files__, e.g.

```
- stronghold/
    - api.ts
    - bridge.ts
    - constants.ts
    - index.ts
    - store.ts
    - stronghold.ts
    - test.ts
    - typings.ts
```

__For larger modules, it is better to further separate them into more files__, e.g.

```
- network/
    - api/
        - client.api.ts
        - node.api.ts
    - bridge/
        - client.bridge.ts
        - node.bridge.ts
    - stores/
        - client.store.ts
        - node.store.ts
    - tests/
        - client.test.ts
        - network.test.ts
        - node.test.ts
    - typings/
        - client.type.ts
        - node.type.ts
        - network.enums.ts
    constants.ts
    index.ts
```

:information_source: This organizational information is likely to be moved to a different wiki page once more architectural documentation is published.

### Structure

#### Barrels

A [barrel](https://basarat.gitbook.io/typescript/main-1/barrel) is an intermediary module that rolls up exports from other files and re-exports them. They are the `index.(ts|js)` files that live within modules.

__The functions must be barrel-exported exported within the `index.ts` file__, e.g.

```typescript 
// from lib/common/participation
export * as api from './api'
export * as constants from './constants'
export * as stores from './stores'
export * as types from './types'

export * from './participation'
export * from './staking'
```

__Then they can be used within a UI component or another library file__, e.g.

```typescript 
import {
    getParticipationEvents,
    getParticipationOverview,
    isAccountPartiallyStaked,
    isAccountStaked,
} from '@common/participation'
```

#### Constants

Constants are never-changing values that can be used throughout the entire application (i.e. Svelte UI components and other library files).

For a variable to be a constant, __it must be evaluated at compile-time rather than runtime__. E.g.

__Bad__

```typescript 
function getMaxNumIotas(): number {
    return someDynamicCalculation()
}

const MAX_NUM_IOTAS = getMaxNumIotas()
```


__Good__

```typescript
const MAX_NUM_IOTAS = 2_779_530_283_277_761
```

#### Enumerations

Enumerations are objects that define one or more variants of a certain type. 

:warning: Enums __must__ be stored within the `typings/` directory of a module.

__Define an enumeration__, e.g.

```typescript 
enum ProfileType {
    Stronghold,
    Ledger,
}
```

__Handle different enum cases__, e.g.

```typescript 
const profileType = get(active_profile)?.type
switch(profileType) {
    case ProfileType.Stronghold:
        // do one thing for Stronghold profiles
        break
    case ProfileType.Ledger:
        // do another thing for Ledger profiles
        break
    default:
        // handle default case last
        break
}
```

#### Errors

Errors are objects extending the `Error` type that are correspond to domain-specific operations (e.g. attemping to unlock Stronghold with an invalid password, trying to query node information when the network is down).

_WIP_

#### Functions

Functions are callable objects that perform some type of operation; they are the building blocks of our application. As such, we have different ways that we use them.

There are some general considerations we should all keep in mind when writing functions:
- __They should be small and contained__. When functions have lots of code that is doing many different things, it is hard to navigate and reason about, ultimately making it hard to debug problems or add new features. It is most likely best that the function be refactored into multiple smaller functions within a larger one.
- __They should contain little-to-no [side-effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science))__. These also make code difficult to debug, extend or test, simply because you cannot be sure that a function did __only__ what it said it was going to do. We should apply a more functional-style of programming, the idea being mainly that functions simply (and _deterministically_) return outputs as a result of some input (i.e. [_pure functions_](https://en.wikipedia.org/wiki/Pure_function)).

##### Regular Functions

These are the most common type of function that we write. They are used in Svelte components, library files, and other places in our applcation.

They have the following rules:
- All regular functions __must__ be declared with the `function` keyword
- All regular function signatures __must__ be explicitly typed

E.g.

```typescript
export function generateRandomInteger(lowerBound: number, upperBound: number): number {
    return Math.floor(Math.random() * (upperBound - lowerBound) + lowerBound)
}
```

##### Anonymous Functions

These are small, unnamed functions that we typically use as callbacks, lambdas, etc.

They have the following rules:
- All anonymous functions __should__ be in the ES6 arrow-style syntax; __do NOT__ use the  `function` keyword*
- Any anonymous function __may__ be explicitly typed (usually if type is a non-primitive)

\* The exception to this is when you pass a regular function to a higher-order function.

__Bad__

```typescript
let pollInterval = setInterval(async function {
    await pollNetworkStatusInternal()
}, DEFAULT_NETWORK_STATUS_POLL_INTERVAL)
```

__Good__

```typescript
let pollInterval = setInterval(async () => pollNetworkStatusInternal(), DEFAULT_NETWORK_STATUS_POLL_INTERVAL)
```

##### Wrapper Functions

These are the functions that internally access the `api` object, which contains the API methods for `wallet.rs`.

They have the following rules:
- All wrapper functions __must__ be declared with the `function` keyword
- All wrapper functions __must__ be explicitly typed
- All wrapper functions __must__ return a `Promise`-based type
- All wrapper functions __must__ allow for optional callbacks (e.g. `onSuccess`, `onError`)

E.g.

```typescript
async function getNodeInfo(
    accountId: string,
    url?: string,
    auth?: NodeAuth
): Promise<NodeInfo> {
    // validate args
    
    return new Promise<NodeInfo>((resolve, reject) => {
        api.getNodeInfo(accountId, url, auth, {
            onSuccess(response: Event<NodeInfo>) {
                resolve(response.payload)
            },
            onError(err: ErrorEventPayload) {
                reject(err)
            }
        })
    })
}
```

ℹ Responses are validated in the `onMessage` callback via the `Validator` class.

#### Interfaces

Interfaces are objects that declare a collection of related functions. 

For example, we can define an `IStrongholdApi` type that declares the API we will use to interact with Stronghold.

```typescript
interface IStrongholdApi {
    lock(): Promise<void>
        
    setPassword(password: string): Promise<void>
    changePassword(oldPassword: string, newPassword: string): Promise<void>
        
    backupTo(path: string, password: string): Promise<void>
    restoreFrom(path: string, password: string): Promise<void>
}
```

:x: Interfaces __should NOT__ be used to define a data type; instead use the `type` keyword.

#### Tests

Tests are files containing one or more unit tests for functions in its corresponding source code file. The tests within a module form a test suite. It is worth noting that if the filename is `the-file.ts` then its test __should be__ named `the-file.test.ts`.

See the [Testing](https://github.com/iotaledger/firefly/wiki/Guide:-Testing) wiki page for more on how to run tests.

##### Writing

Most of the test files __should__ have a structure like this:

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

##### Mocking

Mocks are files that imitate objects or functionality for the sake of testing something. There may be different requirements per whatever it is that is being mocked or will be using the mock, so they may not necessarily all look the same.

To use a mock, simply import it at the beginning of a test file. E.g.

```typescript
import './mocks/i18n'
import './mocks/matchMedia'

describe('File: ...', () => {
	// ...
})
```

#### Types

Types are definitions of how some piece of data should be shaped, what is inside of it, e.g.

```typescript
type Node {
    url: string  
    auth?: NodeAuth  
    network?: Network  
    isPrimary?: boolean  
    isDisabled?: boolean
}
```

It is good practice to explicitly define types for data even if it is simply a `number` or `string`, particularly if it is something within our domain. The largest benefit is that if the type were to change at a later point it would be much easier to implement as it only be wherever the type definition is.

:warning: Types __must__ be stored within the `typings/` directory of a module.
