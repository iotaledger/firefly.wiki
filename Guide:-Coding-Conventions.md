:information_source: This wiki page details the coding conventions that the Firefly team adheres to. It is a continuous work-in-progress.

## ✏️ General
### Formatting
#### Acronyms
When a variable name contains an acronym, the first letter __must__ be uppercase and the rest lowercase. This convention creates more readable names particularly in the circumstances where another word follows the acronym.

E.g.
```typescript 
// bad
interface UTXOInput {
   // ... 
}

// good
interface UtxoInput {
    // ...
}
```

#### Brackets
We adhere to the [_one true brace style_](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_(OTBS)) (OTBS) for brackets. Simply, it is referring to a coding style where the opening brace for a code block follows its corresponding statement or declaration __on the same line__.

E.g.
```typescript
// bad
if (get(is_stronghold_locked))
{
    // ...
}
else
{
    // ...
}
       
function getStrongholdStatus()
{
    // ...
}

// good
if (get(is_stronghold_locked)) {
                             ^
} else {
       ^
}
       
function getStrongholdStatus() {
                               ^ 
}
```

The only circumstances where curly brackets can be omitted are when...
- __an anonymous callback or lambda function is being defined__, e.g.
    ```typescript
    account.messages.filter((message) => !message.unconfirmed)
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
    }
    ```

#### Commas
Unless the file in question is of JSON format, we __should__ use [trailing commas](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Trailing_commas) wherever possible in the code. In short trailing commas follow the last item in a larger array, despite not having a following item. The reason for this is to make code more editable when we need to move, add, or remove data from said array.

E.g.
```typescript 
// bad
const anArray = [
    "string1",
    "string2",
    "string3"
]

// good
const anArray = [
    "string1",
    "string2",
    "string3",
             ^
]
```

:warning: JSON __does NOT__ support trailing commas; __only__ ES5+ code.

#### Semicolons
We are choosing to __NOT__ use semicolons anywhere in the code.

#### Spacing
Spacings are another consideration to make when writing clean code. 

They are used in the following places:
- __After a comment__, e.g.
    ``` typescript
    //Some useful comment
    
    // Some useful comment...
      ^
    ```
- __Before and after parentheses for `if` statements__, e.g.
    ```typescript 
    // bad
    if(get(is_stronghold_locked)){
        // ...
    }

    // good
    if (get(is_stronghold_locked)) {
      ^                         ^
    }
    ```
- __Before and after parentheses for `for` loops__, e.g.
    ```typescript 
    // bad
    for(int i = 0; i < messages.length; i++){
        // ...
    }

    // good
    for (int i = 0; i < messages.length; i++) {
       ^                                     ^
    }
    ```
- __Before and after parentheses for `switch` statements__, e.g.
    ```typescript 
    // bad
    switch(ledgerDeviceStatus){
        // ...
    }
          
    // good
    switch (ledgerDeviceStatus) {
          ^                    ^ 
    }
    ```
- __Inside import statements__, e.g.
    ```typescript 
    // bad
    import {is_stronghold_locked,getStrongholdStatus} from '@common/stronghold'

    // good
    import { is_stronghold_locked, getStrongholdStatus } from '@common/stronghold'
            ^                   ^                   ^
    ```
- __Inside object definitions__, e.g.
    ```typescript
    // bad
    const myObject = {num: 1, str: 'one'}
    
    // good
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
    ```typescript
    // bad
    function isBetween(a1: number, a2: number, a3: number): boolean {
                       ^-          ^-          ^- 
        return a2 <= a1 && a1 <= a3;
    }

    // good 
    function isBetween(value: number, left: number, right: number): boolean {
                       ^----          ^---          ^----
        return left <= value && value <= right;
    }
    ```
- __They must be pronounceable__, e.g.
    ```typescript
    // bad
    export type NetworkSts = {
        mps?: number
        health?: number
        healthTxt?: NetworkStsHealthTxt
        curMilestone?: number
        nodePlugins?: NodePlugin[]
    }
    
    // good
    export type NetworkStatus = {
        messagesPerSecond?: number
        health?: number
        healthText?: NetworkStatusHealthText
        currentMilestone?: number
        nodePlugins?: NodePlugin[]
    }
    ```
- __They must NOT be mental mappings__, e.g.
    ```typescript 
    // bad
    const ns = getNetworkStatus()
    const nht = getTextForNetworkHealth(ns)
    
    // good
    const networkStatus = getNetworkStatus()
    const networkHealthText = getTextForNetworkHealth(networkStatus)
    ```
- __They must NOT add unneeded context__, e.g.
    ```typescript
    // bad
    type Profile {
        profileName: string
        profileType: ProfileType
        profileStorageDirectory: string
    }
    
    // good
    type Profile {
        name: string
        type: ProfileType
        storageDirectory: string
    }
    ```

#### Booleans
- All objects, functions, stores, i.e. code components of `boolean` type must be prefixed with being verbs (e.g. "is", "are", "has", "will", "can", "should", "must")
    ```typescript
    // bad
    const enabled = false
    
    // good
    const isEnabled = false
    ```
    
    :information_source: This also pertains to any functions that are of `boolean` type; `isStrongholdLocked()` is more self-documenting than `strongholdLocked()`. 

- All booleans must use _positive_ names
    ```typescript
    // bad
    const isNotEnabled = false
    
    // good
    const isEnabled = false
    ```

#### Constants
- All constants __must__ be in `SCREAMING_SNAKE_CASE`
    ```typescript 
    // bad
    const maxNumIotas = 2_779_530_283_277_761

    // good
    const MAX_NUM_IOTAS = 2_779_530_283_277_761
    ```

#### Enumerations
- All enum _and_ enum variant names __must__ be in `PascalCase`
    ```typescript 
    // bad
    enum profileType {
        stronghold,
        ledger,
    }
    
    // good
    enum ProfileType {
         ^      ^
        Stronghold,
        ^ 
        Ledger,
        ^
    }
    ```
- All enum names __must__ be singular
    ```typescript 
    // bad
    enum ProfileTypes {
        Stronghold,
        Ledger,
    }
    
    // good
    enum ProfileType {
                    ^
        Stronghold,
        Ledger,
    }
    ```

#### Functions
- All function names __must__ be in `camelCase`
    ```typescript
    // bad
    function Some_Function() {
        // ...
    }

    // good
    function someFunction() {
             ^
    }
    ```

#### Interfaces
- All interface names __must__ be in `PascalCase`
    ```typescript
    // bad
    interface strongholdApi {
        // ...
    }

    // good
    interface StrongholdApi {
              ^
    }
    ```

#### Stores
- All store names __must__ be in `snake_case`
    ```typescript
    const is_stronghold_locked = writable<boolean>(true)
    ```

#### Types
- All type names __must__ be in `PascalCase`
    ```typescript
    // good 
    type profile {
        // ...
    }

    // good 
    type Profile {
         ^
    }
    ```

### Comments
> Every time you express yourself in code, you should pat yourself on the back. Everytime you write a comment, you should grimace and feel the failure of your ability of expression.

In general it is preferable to avoid writing comments, especially if there is a way to __cleanly express the logic with the code itself__.

We adhere to the following rules about comments:
- __Do NOT write comments that are noisy or state the obvious__, e.g.
    ```typescript
    // get and check store for if Stronghold is locked
    if (get(is_stronghold_locked)) {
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
- __Do NOT write embedded comments__, e.g.
    - __Bad__:
        ```typescript 
        function someFunction() { // this function does nothing
            // ...
        }
        ```
    - __Good__:
        ```typescript
        // this function does nothing
        function someFunction() {
            // ...
        }
        ```
- __They should be preceded by a blank _without_ a following a blank line__, e.g.
    - __Bad__:
        ```typescript 
        const anArray = ["a string"]
        // a comment about this other array

        const anotherArray = ["another string"]
        ```
    - __Good__:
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

E.g.
```typescript 
// bad
import { is_stronghold_locked } from '../../../lib/stronghold/stores'

// good
import { is_stronghold_locked } from '@common/stronghold/stores'
```

## 🎨 Svelte UI Components
### Organization
TODO: Write about how to organize a Svelte UI component (`script` -> `markup` -> `style`)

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
  * TypeScript `common` modules (e.g. `import { is_stronghold_locked } from '@common/stronghold/stores'`)

__Bad__:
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

__Good__:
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

### Styling
There is a [bug](https://github.com/sveltejs/prettier-plugin-svelte/issues/70) in Prettier's Svelte Plugin that replaces nested style and script tags with base58 encoded strings of vanilla JS. Use nested strings in case nested style/script tags are required.

__Bad__:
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

__Good__:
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
_WIP_