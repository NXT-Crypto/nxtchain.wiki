# 🛠️ Troubleshooting

### What should I do if I encounter an error while running the wallet?

1. Check the error message for details.
2. Ensure that you have installed all dependencies.
3. Verify that your configuration settings are correct.
4. If the issue persists, create an issue on the GitHub repository with the error details.

### How do I report a bug?

To report a bug, create an issue on the GitHub repository with the following information:
- A clear and descriptive title
- A detailed description of the bug
- Steps to reproduce the bug
- Expected behavior
- Actual behavior
- Any relevant screenshots or logs

### How do I suggest a new feature?

To suggest a new feature, create an issue on the GitHub repository with the following information:
- A clear and descriptive title
- A detailed description of the feature
- Any relevant use cases or examples

## Known problems or potential issues

### Permission denied while running the node

If you are getting a `permission denied` error while running the node, it will most likely be a problem with your configuration. Please make sure that you have the required permissions. Since the default webserver port is set to `80`, your operating system may block this port if you are not `root`. You can easily fix this problem by either changing the port or running the node as superuser:
```sh
╭─[~/dev/NXTCrypto/nxtchain/node]
╰─[:)] % go run node.go

   _  ___  _______________ _____   _____  __
  / |/ / |/_/_  __/ ___/ // / _ | /  _/ |/ /
 /    />  <  / / / /__/ _  / __ |_/ //    / 
/_/|_/_/|_| /_/  \___/_//_/_/ |_/___/_/|_/  
V 0.0.0 - (c) 2025 NXTCHAIN. All rights reserved.
-> NODE APPLICATION 
2025/02/21 22:28:26 [ERROR] Error starting web server: permission denied. If you are using port 80 or 443, try running as root or change the port.

╭─[~/dev/NXTCrypto/nxtchain/node]
╰─[:(] % sudo go run node.go

   _  ___  _______________ _____   _____  __
  / |/ / |/_/_  __/ ___/ // / _ | /  _/ |/ /
 /    />  <  / / / /__/ _  / __ |_/ //    / 
/_/|_/_/|_| /_/  \___/_//_/_/ |_/___/_/|_/  
V 0.0.0 - (c) 2025 NXTCHAIN. All rights reserved.
-> NODE APPLICATION 
2025/02/21 22:28:29 [INFO] Web server successfully started on port 80
```
As already mentioned above, another possibility would be to change the port to something else than `80` or `443`.