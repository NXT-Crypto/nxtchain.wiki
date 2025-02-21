# ❓ Frequently Asked Questions (FAQ)

Welcome to the NxtChain FAQ page! Here you'll find answers to some of the most common questions about NxtChain.

## 📝 General Questions

### What is NXTChain?

NXTChain is a blockchain written in Go. It includes features such as block creation, transaction handling, and peer-to-peer synchronization.

### What are the main features of NxtChain?

- Block creation
- Transaction handling
- Peer-to-peer synchronization
- Wallet management
- Mining capabilities

## 🛠️ Installation

### How do I install NXTChain?

Simply head to the [releases tab](https://github.com/NXT-Crypto/nxtchain/releases) and download the latest version for your operating system. There are three base components, depending on your needs.

## 🚀 Usage

### How do I start the NXTChain wallet?

If you downloaded a binary from the [releases tab](https://github.com/NXT-Crypto/nxtchain/releases), simply treat the file as a normal executable. This means either double click it or run it in a terminal.

If you are running the code from source, run the following command:
```sh
go run wallet/wallet.go
```

### How do I send a transaction using the wallet?

1. Start the wallet application.
2. Select the "Send" option from the wallet menu.
3. Follow the prompts to choose a wallet, enter the recipient's address, the amount to send, and the fee percentage.
4. Confirm the transaction.

### How do I receive cryptocurrency?

1. Start the wallet application.
2. Select the "Receive" option from the wallet menu.
3. Share your wallet address with the sender.

## 👨‍💻 Development

### How do I set up the development environment?

To set up the development environment, please refer to [this page](https://github.com/NXT-Crypto/nxtchain/wiki/01-Getting-Started#-getting-started) on our wiki.

### How do I run tests?

To run tests, use the following command:
```sh
go test -v ./...
```

We hope this FAQ helps you get started with NxtChain! If you have any other questions, feel free to reach out to us on GitHub.