## 🚀 Getting Started

### 📖 Prerequisites

- Go 1.23.4 or later. If you don't already have go installed, you can do this as described [here](https://go.dev/doc/install)

### 📂 Installation

1. Clone the repository:

    ```sh
    git clone https://github.com/NXT-Crypto/nxtchain.git
    cd nxtchain
    ```

2. Install required go dependencies:

    ```sh
    go mod tidy
    ```

### 🔨 Building the Project

To build the project, simply run the provided buildscript `build.sh`:

```sh
# Mark build.sh as executable if needed
chmod +x ./build.sh

# Run the script
./build.sh
```

The buildscript will then build the NXTChain for multiple operating systems. You will find your built binaries in the `./build` folder. The structure is `./build/COMPONENT/OS/nxtchain_COMPONENT_OS_ARCH` (with a .exe ending for Windows binaries). As an example, the path for a miner for Linux amd64 would be `./build/miner/linux/nxtchain_miner_linux_amd64`.

![image](https://github.com/user-attachments/assets/bbc9468e-d828-4de8-a120-3da74a109536)

If automatic builds without user inputs are required, you can add arguments after `./build.sh` as shown here:

```sh
# Build the miner
./build.sh miner

# Build the node
./build.sh node

# Build the wallets
./build.sh wallet

# Build everything
./build.sh all
```

If you are using Windows to build the NXTChain project, use a tool such as [Git Bash](https://git-scm.com/downloads/win) or [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) to run the buildscript. A batch file for Windows is **NOT** provided.

If you don't want to build the NXTChain yourself, you will always find built binaries from the latest commit on the [releases page](https://github.com/NXT-Crypto/nxtchain/releases/tag/latest). These files are automatically being build on GitHub, you can track the building process on the [actions page](https://github.com/NXT-Crypto/nxtchain/actions).