# Jupyter Notebooks in VS Code

Make sure you've done the [first setup](README.md#the-dumb-safe-first-setup).

## 1. Connect from VS Code

Open VS Code and make sure you have the `Remote - SSH` extension installed. Then click the extension's icon in the left bar to open its panel. 

You should see your SSH alias `dtu-hpc` there. Click the arrow button to connect. If it prompts for trust, extensions, host key confirmation, or remote setup prompts, accept them and **follow the top alerts** (easy to miss) until the remote window opens.

> Upon connection, every file or terminal you see in VS Code is on the DTU HPC login node, not your local machine.

## 2. Move off the login node

Once the bottom terminal opens on DTU HPC login node, do:

```bash
linuxsh
```

for CPU work, otherwise if you need GPU do:

```bash
a100sh
```

> Interactive sessions die when your connection drops. For runs longer than a few minutes, use [batch jobs](batch-jobs.md).

## 3. Install Conda

They recommend to install Miniforge or Miniconda in your own directory and to ony use `conda-forge` as channel:

```bash
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh -b -p ~/miniforge3
source ~/miniforge3/bin/activate
conda init bash
conda config --add channels conda-forge
conda config --remove channels defaults
```

## 4. Create Conda environment

```bash
conda create -n <env_name> python=3.10
conda activate <env_name>
conda install jupyter ipykernel
```

That makes the environment appear in the VS Code notebook kernel picker as normally you would do on your pc.

## 5. Open your project folder and go nuts

In VS Code, open a folder under your DTU home directory, for example:

```text
/zhome/31/0/XXXXXX/myproject
```

Don't worry, your home directory on HPC is private and persistent.
