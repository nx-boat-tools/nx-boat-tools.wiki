# Windows Environment Setup - Contributor

🚩  NOTE: This setup is intended only for general reference for contributors. There are many alternatives that you're welcome to use instead.

## WSL

Enable the WSL 2 feature on Windows. For detailed instructions, refer to the Microsoft documentation:

https://docs.microsoft.com/en-us/windows/wsl/install-win10

https://www.microsoft.com/en-us/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab

Open an Admin PowerShell and run the following:

```powershell
 wsl --set-version Ubuntu 2
```

Now, open Ubuntu and run the following:

```bash
sudo apt install make
```

## VS Code

https://code.visualstudio.com/Download

https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl

## Ubuntu WSL

In an Ubuntu terminal, follow the steps in the `Ubuntu Terminal Setup` page to set up the tools within WSL.

[Ubuntu Terminal Setup](./Ubuntu-Terminal)
