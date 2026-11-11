This guide will walk you through all the necessary installation steps to get started with the WaterTAP Academy for macOS with Apple Silicon.

> [!IMPORTANT]  
> Intel-based Mac computers are not supported by WaterTAP or these installation instructions.

To access content for the WaterTAP Academy, you must have:

- an Integrated Development Environment (IDE) to write and run Python code - we will be using Microsoft's [VSCode](https://code.visualstudio.com/) but other IDEs are available, 
- Python and WaterTAP installed on your local machine, and 
- the graphical user interface (GUI) to run and visualize flowsheets outside of Python. 

Likewise, this installation guide will be broken down into the following parts:

- **[Part 1: Installing Miniforge](#part-1-installing-miniforge)**

- **[Part 2: Installing VSCode](#part-2-installing-vscode)** 

- **[Part 3: Installing WaterTAP](#part-3-installing-watertap)**

- **[Part 4: Installing the WaterTAP GUI](#part-4-installing-the-watertap-gui)**

- **[Part 5: Optional Steps](#part-5-optional-steps)**

Alternatively, Binder [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/watertap-org/watertap_academy_2026/main) can be used to access WaterTAP Academy materials through a web browser without having to install anything. Binder is an online service providing a short-lived temporary sandbox environment on public cloud resources where Jupyter notebooks can be run, free of charge, without having to install any software locally.

## Part 1: Installing Miniforge

> [!NOTE]  
> If you already have an Anaconda distribution of Python installed, you can go to [Part 2](#part-2-installing-vscode).

### 1. Download Miniforge

Miniforge is a tool for managing Python packages and environments. Download the Miniforge install script for macOS arm64 (Apple Silicon) from this [website](https://conda-forge.org/download/). The "latest" version is recommended.

<img width="947" height="617" alt="miniforge-install-pg-highlight" src="https://github.com/user-attachments/assets/f4154acb-ffa2-4b52-84d1-b5f594379936" />


### 2. Run Miniforge Install Script

To install Miniforge, you will need to run the install script downloaded in Step 1. By default, the file is saved to your Downloads folder. Open a Terminal and run the installer with `bash` followed by the path to the file downloaded in Step 1, e.g.:

```sh
bash path/to/Downloads/Miniforge3-Darwin-arm64.sh
```

After running this command, Miniforge will start to install. As part of this installation process, you will need accept the license agreement. Continue to scroll (or hit enter) until you are prompted to accept the license agreement by entering "yes".

After accepting the license agreement, you will be asked if you want to authorize automatic conda shell initialization. We recommend that you enter "yes":
  
<img width="721" height="219" alt="auto-init-conda" src="https://github.com/user-attachments/assets/f4939c6b-1b37-4676-adac-afe96cbf77f1" />

Finally, you will need to restart Terminal for these changes to take effect:

<img width="728" height="350" alt="install-miniforge-end" src="https://github.com/user-attachments/assets/087b7bf3-5282-4f69-89dc-9851395127cc" />


## Part 2: Installing VSCode

> [!NOTE]  
> If you already have VSCode installed, you can go to [Part 3](#part-3-installing-watertap).

VSCode is the free Microsoft integrated development environment (IDE) we will be using for the WaterTAP Academy. For an introductory tutorial on VSCode, visit their official [Getting Started](https://code.visualstudio.com/docs/getstarted/getting-started) page.

### 1. Download the VSCode installer

Download the installer for macOS with Apple Silicon from the [VSCode download page](https://code.visualstudio.com/download).

### 2. Click and Drag VSCode to Applications

<img width="481" height="352" alt="click-and-drag-vscode" src="https://github.com/user-attachments/assets/ef3372a0-9bd1-4c6b-b175-3dd5fe989192" />

### 3. Open VSCode and Install Extensions

In addition to installing the VSCode application, we need to install the Python and Jupyter extensions.

On the left side of the application is the Activity Bar:

<img alt="vscode-sidebar-mac" src="https://github.com/user-attachments/assets/cf8be132-a9e8-431a-b9fa-6e2147b5ce70" />

Click the icon with four squares <img width="55" height="50" alt="Screenshot 2025-10-17 at 2 43 34 PM" src="https://github.com/user-attachments/assets/6c69ba9a-9bf5-4ff3-a16e-f3a112f1bc72" /> to open the Extension browser:

<img alt="extensions-vscode" src="https://github.com/user-attachments/assets/1f0d1ea8-3cfa-4856-974a-d9b5cffffb16" />

VSCode extensions are add-ons that allow users to customize their workflow by integrating additional capabilities. Follow the instructions [here](https://code.visualstudio.com/docs/getstarted/extensions) to find and install the Python and Jupyter extensions. To be sure you install the right extensions, paste the following Extension IDs into the search bar: `ms-python.python` and `ms-toolsai.jupyter`.

<img width="581" height="83" alt="Python Extension badge" src="https://github.com/user-attachments/assets/193979fc-90d8-44d8-8120-903d66d07313" />

<img width="574" height="85" alt="Jupyter Extension badge" src="https://github.com/user-attachments/assets/c19cbeb9-421b-4c16-9206-02e9366d83cb" />

<br>

> [!NOTE]  
> You may be prompted to install command line developer tools for the Python extension. This is optional but is not necessary for using VSCode with WaterTAP Academy materials.
>
> <img alt="instal-cl-dev-tools" src="https://github.com/user-attachments/assets/25df02c2-067d-4ccf-be8b-47011ecda0e0" />
> 

<br>

## Part 3: Installing WaterTAP

### 1. Download & Create WaterTAP Academy Directory

Download this [ZIP file](https://github.com/watertap-org/watertap_academy_2026/releases/download/1.0.0/watertap_academy.zip) (named `watertap_academy`) that contains all of the existing Academy materials. This link will be updated as new materials are released for the Academy. 

We recommend that you extract this ZIP file to a directory that is easily accessible to you. For the purposes of this walkthrough, we'll assume the watertap_academy folder is saved in your local Documents folder (e.g., `your_username/Documents/watertap_academy`). In addition to the [ZIP file](https://github.com/watertap-org/watertap_academy_2026/releases/download/1.0.0/watertap_academy.zip), weekly content will also be shared through email, so utilize either of these resources to keep your local directory up-to-date. 

Right now, this directory will only contain the Week 0 materials: 

<img width="712" height="435" alt="finder-folder-view" src="https://github.com/user-attachments/assets/c069f75e-4e58-4f28-8218-3e2f1ae54482" />

### 2. Open the `watertap_academy` folder in VSCode

Open VSCode if it isn't already open.

Open the `watertap_academy` folder in VSCode either by going to _File > Open Folder_ from the top toolbar or by navigating to the Activity Bar on the right and clicking this icon
<img width="44" height="40" alt="Screenshot 2026-11-09 at 1 43 21 PM" src="https://github.com/user-attachments/assets/026675c6-5b7f-4697-a820-837240dcad4d" />

<img width="349" height="310" alt="open-new-folder-vscode" src="https://github.com/user-attachments/assets/a040529a-ee70-4377-b165-f91a5eabfe0d" />


### 3. Open a terminal in VSCode

Open a new terminal window in VSCode by going to _Terminal > New Terminal_ from the top menu

<img alt="open-new-terminal-vscode" src="https://github.com/user-attachments/assets/73482f91-122b-4fc5-b259-544bff7f7114" />

The new terminal should open at the bottom of the VSCode screen.

### 4. Create the `watertap-academy` Conda environment

You can now create the Conda Python environment to install WaterTAP and related dependencies. Conda environments are isolated workspaces for Python projects that have their own set of installed packages and dependencies.

At the terminal prompt, run the following command to create the Conda environment. 

```sh
conda create -y -n watertap-academy -c conda-forge python=3.12 reaktoro-pse=0.4.1 watertap=1.8 jupyterlab ipywidgets
```

This will create a Conda environment called `watertap-academy` that you will use to run all WaterTAP Academy materials.

### 5. Activate the Conda environment

Run the following command to activate the newly created `watertap-academy` environment.

```
conda activate watertap-academy
```

After executing this command, the name of the active environment should be shown at the bottom left before the prompt `(watertap-academy)`:

<img width="629" height="32" alt="conda-activate-watertap-academy-highlight" src="https://github.com/user-attachments/assets/efc829a8-f218-49e8-94ce-177d334c7bba" />

<br>
<br>

> [!NOTE]
> The environment will need to be activated every time you want to run WaterTAP materials

<br> 

### 6. Install IDAES solvers
 
To solve WaterTAP flowsheets, a solver must be installed. WaterTAP uses the IDAES distribution of IPOPT as the default solver. 

Run the following command to install the IDAES solvers:

```
idaes get-extensions --verbose
```

### 7. Open a Jupyter notebook

At this point, everything that is needed to run WaterTAP Academy materials is installed. In this step, we open a Jupyter notebook and test the installation.

Jupyter notebooks can be opened two ways: (A) directly in VSCode or (B) in a browser with Jupyter Lab. This section assumes you will be opening the notebooks in VSCode. If you prefer the Jupyter Lab approach, see [here](#jupyter-lab-as-alternative).

On the left side of VSCode, open the notebook named `pyomo_watertap_intro_tutorial.ipynb` located in the Week 0 materials folder:

<img alt="open-notebook-vscode" src="https://github.com/user-attachments/assets/f2976c7e-cc0b-410f-8696-adf2ec926529" />

### 8. Select Kernel for notebook

Before running the notebook, we need to tell Python what environment to use to run the notebook so it can locate the correct packages. This is the Conda environment called `watertap-academy` we created earlier.

With the notebook open in VSCode, navigate to the button labeled "Select Kernel" in the upper right:

<img alt="jupyter-notebook-vscode-select-kernel-highlight" src="https://github.com/user-attachments/assets/27b2ccbc-c1b2-440b-b46f-57d2a6caa4b2" />

Click this button, select "Python Environments", and then select the `watertap-academy` environment for the notebook kernel.

<img alt="select-kernel-vscode-highlight" src="https://github.com/user-attachments/assets/49b6503f-6ccf-4931-940f-3a0edb216322" />

<br>
<br>

> [!NOTE]  
> You should only have to select the kernel for a notebook the _first_ time you open the notebook. 

<br>

### 9. Run the Jupyter notebook

As a way to quickly test if the installation process above was successful, run the `pyomo_watertap_intro_tutorial` notebook. Click the "Run All" button at the top of the notebook:

The notebook should take a minute to finish running. If there are errors, error messages (typically in red color) will be shown. If there are no errors, outputs will populate below each cell. Scroll to the bottom of the notebook, and the last cell should have this output:

<img alt="jupyter-notebook-vscode-kernel-run-all-highlight" src="https://github.com/user-attachments/assets/87242ea3-3b28-449e-aa14-815815bfea52" />

To "reset" the notebook to the initial empty state, click "⟲ Restart" at the top of the notebook.

<img alt="jupyter-notebook-vscode-end-restart-highlight" src="https://github.com/user-attachments/assets/2195f5d7-3fa3-4e6a-9415-1d8f03074171" />

## Part 4: Installing the WaterTAP GUI

Users can interact with WaterTAP through two interfaces. The primary method is through our code-based interface, which is built on top of [Pyomo](https://github.com/pyomo/pyomo) and [IDAES](https://github.com/IDAES/idaes-pse) and utilizes the full capabilities of WaterTAP, but there can be a steep learning curve. 

Alternatively, users can access our graphical user interface (GUI), which requires pre-built WaterTAP flowsheets and has less flexibility, but is much easier to use. This GUI is still in the early stages of its development and currently has the following capabilities:

1.  Simulation and/or optimization of flowsheets built in WaterTAP
2.  Sensitivity analysis for user-defined and ranges
3.  Scenario analysis to compare results across various operating conditions
4.  Basic visualization of simulation outputs.

### 1. Download the GUI Installer

The WaterTAP GUI is built using the IDAES Flowsheet Processor. Download the .dmg installer for macOS [here](https://prommis.github.io/idaes-flowsheet-processor-ui/docs/Download/watertap).

<img alt="gui-download-page-highlight" src="https://github.com/user-attachments/assets/9f827c23-5d97-44ab-aeaa-110e242ec885" />

### 2. Click and Drag the WaterTAP GUI to Applications

<img width="537" height="378" alt="click-and-drag-gui" src="https://github.com/user-attachments/assets/9a8e3200-1894-4f9d-aa68-c625ad2ed2df" />


## Part 5: Optional Steps

### 1. Create a GitHub account

You can create a GitHub account if you want to interact with issues, pull requests, and discussion boards. Visit the [GitHub Getting Started](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github#signing-up-for-a-new-personal-account) page for instructions on how to create an account.

## JupyterLab as Alternative

This section presents an alternative to opening notebooks using VSCode: [JupyterLab](https://jupyterlab.readthedocs.io/en/4.6.x/index.html). JupyterLab is a browser-based IDE that contains a basic set of features for viewing, editing, and running Python code and Jupyter notebooks.

### 1. Open a new terminal

Open a new terminal, either with the macOS Terminal app or in [VSCode](#open-a-terminal-in-vscode).

### 2. Activate `watertap-academy` Conda environment

This section assumes you have [created](#4-create-the-watertap-academy-conda-environment) the `watertap-academy` Conda environment. In the terminal prompt, activate the Conda environment with

```sh
conda activate watertap-academy
```

### 3. Register `watertap-academy` environment with Jupyter

We need to be sure that JupyterLab can find the Conda environment we want to use

```sh
python -m ipykernel install --user --name watertap-academy
```

You can verify that this was done correctly with:

```sh
jupyter kernelspec list
```

Which should show the default `python3` kernel and the `watertap-academy` kernel

```sh
Available kernels:
  python3             /path/to/anaconda3/envs/watertap-academy/share/jupyter/kernels/python3
  watertap-academy    /path/to/Library/Jupyter/kernels/watertap-academy
```

### 3. Navigate to `watertap_academy` folder

Jupyter Lab will launch and display files from the current working directory. To be able to access all the WaterTAP Academy material from Jupyter Lab, navigate to the [directory on your computer](#1-download--create-watertap-academy-directory) where the material is saved.

```sh
cd /path/to/watertap_academy
```
### 4. Launch Jupyter Lab

With the environment activated, launch JupyterLab with

```sh
jupyter lab
```

This command will produce output in the terminal that looks something like this:

<img alt="launch-jupyter-lab" src="https://github.com/user-attachments/assets/c11ddbc8-1f0a-4ccd-ac7c-4b04b184ec78" />

This will open a new tab in your browser that is JupyterLab

<img alt="jupyter-lab-full" src="https://github.com/user-attachments/assets/e39fd073-be50-425c-9736-b11c335848ee" />

<br>

[Were you prompted for a password?](#jupyterlab-password)

<br>

### 5. Open and run notebook

On the left part of the JupyterLab display, navigate to a Jupyter notebook and open the notebook.

You can run individual cells by using `⌘+Enter`. Or, run _all_ cells in a notebook by going to _Run > Run All Cells_ from the top menu of the JupyterLab interface. 

Additional guidance for navigating the JupyterLab interface can be found [here](https://jupyterlab.readthedocs.io/en/4.6.x/user/interface.html#menu-bar). 


### JupyterLab Password

You may have been prompted for a password when running `jupyter lab` 

<img width="825" height="395" alt="jupyter-lab-pw" src="https://github.com/user-attachments/assets/544e6221-5c96-47cb-bca5-3870e7cc505e" />

If this is the case (and you don't know the password), you can easily reset the password.

First, return to the terminal where you launched `jupyter lab` and stop the current server by doing `Control+C` twice (the second use is just to confirm you want to kill the server).

Then, use this command

```sh
jupyter server password
```

This will prompt you to enter a password and then confirm the password. The output will look something like this:

```sh
(watertap-academy) username$ jupyter server password
Enter password: 
Verify password: 
```

_You do not have to enter a password._ If you hit enter twice (i.e., enter nothing and then confirm that you entered nothing), you will not be prompted for a password again. Otherwise, enter the password of your choice (there are no requirements) keeping in mind you will have to enter this password every time you launch JupyterLab.
