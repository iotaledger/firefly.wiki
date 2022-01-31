Welcome to the developer guide page! 📖  

It's quite easy to configure your machine for development on the Firefly app. 

# Source Control 🌴 
## Cloning the Repository
Clone the repository through GitHub or alternatively, open the Terminal and change the current working directory to the location where you want the cloned directory; then paste the following command:
```
git clone https://github.com/iotaledger/firefly.git
```
## Branching Strategy
`TODO: Improve this section`

Branch names __must__ follow a certain structure, which is `branch-prefix/branch-name`. The `branch-prefix` corresponds to one of the conventional commit types defined above and the branch name is a concise but informative name representing your changes, e.g. `feat/your-cool-feature` and `chore/new-doc`. PR titles are based off of the branch name, so for the examples just used they __should be__ "feat: Your cool feature" and "chore: New doc".

## Committing Code
We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), so that commit messages are clean and concise. They should follow a consistent structure, being written in present-tense and using the prefixes below:
- `chore`: modifies documentation, cleaning dependencies, other housekeeping-like tasks
- `ci`: creates or changes an existing continuous integration workflow (checkout `ci.*.yml` files in [`firefly/.github/workflows/`](https://github.com/iotaledger/firefly/tree/develop/.github/workflows))
- `feat`: introduces a new feature or enhancement of an existing feature
- `fix`: fixes or patches a bug in app functionality
- `refactor`: improvements made to existing code
- `style`: adjusts component styling or UI-only changes
- `test`: changes made _only_ to unit or integration tests

An example might be: `feat: Add conversion function for IOTA to fiat currency`

The granularity of the commits are ultimately up to you, however we prefer keeping the number of commits lower if possible. The commits are squashed in the end as a change-log / summary of the PR, so do not worry too much.

# Setup 📦 
The following __must__ be installed on all platforms:

- [Node.js](https://nodejs.org/en/) 12+ (NOTE: There may be issues with Node.js 15 on Windows)
- [Yarn](https://classic.yarnpkg.com/en/docs/install)
- [Rust](https://www.rust-lang.org/tools/install)

## MacOS
- Xcode Command Line Tools

## Windows
It is highly recommended to use [Chocolatey](https://chocolatey.org/) as a package manager for Windows.
There are a few dependencies that Chocolatey handles smoothly, which otherwise are often troublesome
to install and configure. Read installation steps [here](https://chocolatey.org/install).

PowerShell in __administrator mode__ is recommended for the following steps.

- Install dependencies for [`wallet.rs`](https://github.com/iotaledger/wallet.rs):
```bash
choco install cmake llvm openssl
```

_NOTE: `llvm` can also be downloaded and installed with [snapshot builds](https://llvm.org/builds/)._

- Install and configure dependencies for Windows:
```bash
choco install python visualstudio2019-workload-vctools -y
npm config set msvs_version 2019
```

_NOTE: Alternatively, you can download [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/).
You must check boxes for "Node.js development" and "Desktop development with C++" within the Visual Studio Installer
(use the 2019 version)_.

- Add environment variable definitions in `~/.bash_profile` or `~/.bashrc`:
```bash
# wallet.rs sub-dependencies
export OPENSSL_DIR="C:\Program Files\OpenSSL-Win64"

# ensure SODIUM_LIB_DIR points to folder with .lib file (and not .dll)
export SODIUM_LIB_DIR="$HOME\.cargo\registry\src\github.com-1ecc6299db9ec823\libsodium-sys-0.2.7\msvc\x64\Release\v142"
## tell rustc to link library dynamically (use .dll - "dynamic-link library")
export SODIUM_SHARED=1

# path to clang binaries (*.dll/*.lib files)
export LIBCLANG_PATH="C:\Program Files\LLVM\bin"
```

## Linux
- [Snapcraft](https://snapcraft.io/) (`sudo snap install snapcraft --classic`)
- [Multipass](https://multipass.run/) (`sudo snap install multipass`) or [LXD](https://linuxcontainers.org/lxd/introduction/) (`snap install lxd`) are necessary for Snap compilation (to bypass this requirement and build on the host, set `SNAP_DESTRUCTIVE_MODE="true"`)
- `build-essential`
- `clang` (on some older distros, you may need to [add LLVM APT repos](https://apt.llvm.org/))
- `libsecret` (Debian/Ubuntu: `libsecret-1-dev`, Red Hat: `libsecret-devel`, Arch Linux: `libsecret`)
- `libssl` (Debian/Ubuntu: `libssl-dev`, Red Hat: `openssl-devel`, Arch Linux: `openssl`)
- `libusb` (Debian/Ubuntu: `libusb-1.0-0-dev`)
- `libudev` (Debian/Ubuntu: `libudev-dev`)
- `gnome-keyring`, `keepassxc`, or another secrets manager that implements the [freedesktop.org Secrets API](https://www.freedesktop.org/wiki/Specifications/secret-storage-spec/)

# Desktop 🖥️ 
## Build 🛠️
Install yarn dependencies:
```bash
# in the root directory
yarn

# in packages/backend/bindings/node
yarn
```

Build desktop app:
```bash
# in packages/desktop
yarn build
```

## Development
```bash
# in packages/desktop
yarn start
```

## Production 
Change `<platform>` as necessary (`win`, `mac`, and `linux`):
```bash
# in packages/desktop
yarn compile:<platform>
```

MacOS users __must__ set an environment variable in order to skip notarization:
```bash
# in packages/desktop
export MACOS_SKIP_NOTARIZATION=true && yarn compile:mac
```

If Sentry bug reporting needs to be enabled for a local production build, you must modify the `packages.json` file within `packages/desktop/`:
```
{
    ...
    "scripts": {
        ...
        "build:prod": "cross-env NODE_ENV=production SENTRY=true webpack",
        ...                                          ^^^ add this environment variable declaration
    },
    ....
}
```

## Firefly Snap
To run the Firefly snap properly on Linux, you may need to run the following commands:
```bash
# install the snap when built locally
snap install --dangerous path/to/firefly-desktop-0.0.1.snap

# connect the password-manager-service interface
snap connect firefly-wallet:password-manager-service
```

# Mobile 📱 
## Dev Mode

```bash
# in packages/mobile
yarn
yarn build
yarn dev

# Capacitor Live Reload setup
# keep development server running, then in a new terminal:
cp capacitor-sample.config.ts capacitor.config.ts 
# modify the url field "XXX.XXX.XXX.XXX" with your local IP

# update project files and open native IDE
yarn android:update
yarn ios:update
```

# Tips and Tricks 💡
## Add a Svelte Page
There are a few steps besides just creating the component file before it can work in Firefly:
- Add an `export` statement to the barrel import/export file in the directory of your new component
- Add the correct route value to the appropriate `enum` in `packages/shared/lib/typings/routes.ts`
- Add the correct HTML (`Route` nested with `<Page>` element) in `packages/desktop/App.svelte`
- Change logic as needed in `routerNext` in `packages/shared/lib/router.ts` 

## Expose an API Endpoint / Library Function
`wallet.rs` has an actor interface, which makes it easy to call functions via messages. To expose a new function one needs to add it to the `MessageType` and `ResponseType` enums in `wallet.rs/src/actor/message.rs` and to the `handle` method inside of `impl WalletMessageHandler {` in `wallet.rs/src/actor/mod.rs`. An example can be seen in this [commit](https://github.com/iotaledger/wallet.rs/commit/6de213583b2811cc4379a7698bc0812201228bd1#).

# Troubleshoot 🦺 
## Backend
Firefly uses [wallet.rs](https://github.com/iotaledger/wallet.rs) in the backend to handle functionality around value-based transfers.
See its [REAMDE](https://github.com/iotaledger/wallet.rs#dependencies) for the required dependencies.

Sometimes you'll need the latest changes or a specific commit from [`wallet.rs`](https://github.com/iotaledger/wallet.rs). For that you need to update the rev for iota-wallet in `packages/backend/Cargo.toml`. After that be sure to run `cargo check` in __both__ directories __before__ running `yarn` again:
```bash
# in packages/backend
cargo update -p iota-wallet

# in packages/backend/bindings/node/native
cargo update -p iota-wallet

# in packages/backend/bindings/node
yarn
```

If for some reason things still are not working for you and you haven't already, try removing `cargo` cache:
```bash
# install cargo-cache package
cargo install cargo-cache

# remove the build cache from cargo
cargo cache -a
```

### Debug
To debug what's going on in the backend you can add
```JS
Wallet.initLogger({
    color_enabled: true,
    outputs: [{
        name: 'wallet.log',
        level_filter: 'debug'
    }]
})
```
in `desktop/electron/preload.js` after `const Wallet = binding`. Debug logs will then be added to the `wallet.log` file.

## Desktop

There may be times when Firefly just won't seem to compile correctly or you're getting an uncommon error while using it. If you get a blank electron application, reloading the electron application (ctrl + r) might solve your issue. Another approach is updating the yarn dependencies:

```bash
# in root dir
yarn

# in packages/backend/bindings/node
yarn
```

### JavaScript heap out of memory

When developing on Firefly, it is possible that your heap runs out of memory. This has to do with the heap space nodeJS allocates (on Linux this is 2048MB). Setting the heap space to 4096MB fixes this issue. Add the following line to your `~/.bashrc` file: `export NODE_OPTIONS=--max_old_space_size=4096`.