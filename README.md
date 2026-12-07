# DTU HPC for dummies

Are you: 
* late with your Python assignment? 
* just committed to get started as soon as possible? 
* in the maze of the `hpc.dtu.dk/?page_id=4317` support guide?
* a Mac user?

Then you're in the right place. This is a dumb-safe guide to getting into the Danmarks Tekniske Universitet's HPC with the fewest steps possible.

## Where are you?

* **On campus Wi-Fi**: follow the setup below.
* **Home**: do [VPN setup](vpn.md) first, then come back here. You only need to do it once.

## The dumb-safe first setup

### 1. Make an SSH key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/dtu -C "sXXXXXX@student.dtu.dk"
ssh-add --apple-use-keychain ~/.ssh/dtu
```

You can leave the passphrase empty.

### 2. Allow your SSH key on DTU HPC

```bash
ssh-copy-id -i ~/.ssh/dtu.pub sXXXXXX@login.hpc.dtu.dk
```

Provide your DTU password when requested.

If you came from [VPN setup](vpn.md), you can now disconnect from the VPN by closing the terminal window.

### 3. Create a short SSH alias

Add this in the file `~/.ssh/config`:

```ssh
Host dtu-hpc
  HostName login.hpc.dtu.dk
  User sXXXXXX
  IdentityFile ~/.ssh/dtu
  AddKeysToAgent yes
  UseKeychain yes
```

This allows you to quickly connect with `ssh dtu-hpc`.

## Now what?

Pick how you want to work:

* [**Batch jobs**](batch-jobs.md) (recommended): long runs (e.g. training a model) that keep going even if your laptop sleeps
* [**Jupyter notebooks in VS Code**](jupyter.md): like on your own pc but using remote kernels with GPU

> Never work on the login node. The *(only)* very clear thing is that login nodes are for access, while interactive nodes are for development and testing, and long workloads should be submitted as jobs.

I hope to have saved a fellow soul from having some headache. 

## Credits 

This guide is based on the HPC maze-like support material and especially on:

* [DTU HPC, Simple Python Project Setup and Usage Guide](https://github.com/YoungChulDK/DTU-HPC-Setup) by YoungChulDK
* **Guide to High-performance Computing** by Nicklas Hansen, Aleksander Nagaj and Anna Schibelle
* **How to HPC crash course** (19 Nov 2026) by the [Turing Council](https://linktr.ee/turingcouncildtu)


## Contribution

If you have any suggestion or desire of [contributing on what's missing](todo.md), please let me know or feel free to open a PR :)