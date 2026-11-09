This guide will walk you through all the necessary installation steps to get started with the WaterTAP Academy for macOS with Apple Silicon.

> [!NOTE]  
> Intel-based Mac computers are not supported by WaterTAP or these installation instructions.

To access content for the WaterTAP Academy, you must have:

- an Integrated Development Environment (IDE) to write and run Python code - we will be using Microsoft's [VSCode](https://code.visualstudio.com/) but other IDEs are available, 
- Python and WaterTAP installed on your local machine, and 
- the graphical user interface (GUI) to run and visualize flowsheets outside of Python. 

Likewise, this installation guide will be broken down into the following parts:

- **Part 1: Installing Miniforge**
  - Download & Install Miniforge Install Script

- **Part 2: Installing VSCode**
    - Installing VSCode
    - Installing VSCode Extensions 

- **Part 3: Installing WaterTAP**
    - Creating the Conda Environment
    - Installing WaterTAP

- **Part 4: Installing the IDAES Flowsheet Processor (Graphical User Interface)**

- **Part 5: Optional Steps**
  - Creating a GitHub account

Alternatively, Binder [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/watertap-org/watertap_academy_2026/main) can be used to access WaterTAP Academy materials through a web browser without having to install anything. Binder is an online service providing a short-lived temporary sandbox environment on public cloud resources where Jupyter notebooks can be run, free of charge, without having to install any software locally.

## Part 1: Installing Miniforge

> [!NOTE]  
> If you already have an Anaconda distribution of Python installed, you can go to Part 2.

### 1. Download Miniforge Install Script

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
> If you already have VSCode installed, you can go to Part 3.

VSCode is the free Microsoft integrated development environment (IDE) we will be using for the WaterTAP Academy. For an introductory tutorial on VSCode, visit their official [Getting Started](https://code.visualstudio.com/docs/getstarted/getting-started) page.

### 1. [Download the VSCode installer](https://code.visualstudio.com/download) for macOS with Apple Silicon

### 2. Click and Drag VSCode to Applications

<img width="481" height="352" alt="click-and-drag-vscode" src="https://github.com/user-attachments/assets/ef3372a0-9bd1-4c6b-b175-3dd5fe989192" />

### 3. Open VSCode and Install Extensions

In addition to installing the VSCode application, we need to install the Python and Jupyter extensions.

On the left side of the application is the Activity Bar:

<img width="285" height="315" alt="vscode-sidebar-mac" src="https://github.com/user-attachments/assets/cf8be132-a9e8-431a-b9fa-6e2147b5ce70" />

Click the icon with four squares <img width="55" height="50" alt="Screenshot 2025-10-17 at 2 43 34 PM" src="https://github.com/user-attachments/assets/6c69ba9a-9bf5-4ff3-a16e-f3a112f1bc72" /> to open the Extension browser:

<img width="354" height="346" alt="extensions-vscode" src="https://github.com/user-attachments/assets/1f0d1ea8-3cfa-4856-974a-d9b5cffffb16" />

VSCode extensions are add-ons that allow users to customize their workflow by integrating additional capabilities. Follow the instructions [here](https://code.visualstudio.com/docs/getstarted/extensions) to find and install the Python and Jupyter extensions. To be sure you install the right extensions, paste the following Extension IDs into the search bar: `ms-python.python` and `ms-toolsai.jupyter`.

<img width="581" height="83" alt="Python Extension badge" src="https://github.com/user-attachments/assets/193979fc-90d8-44d8-8120-903d66d07313" />

<img width="574" height="85" alt="Jupyter Extension badge" src="https://github.com/user-attachments/assets/c19cbeb9-421b-4c16-9206-02e9366d83cb" />


> [!NOTE]  
> You may be prompted to install command line developer tools for the Python extension. This is optional but is not necessary for using VSCode with WaterTAP Academy materials.
>
> <img width="458" height="199" alt="instal-cl-dev-tools" src="https://github.com/user-attachments/assets/25df02c2-067d-4ccf-be8b-47011ecda0e0" />
> 

## Part 3: Installing WaterTAP

### 1. Download & Create WaterTAP Academy Directory

Download this [ZIP file](https://github.com/watertap-org/watertap_academy_2026/releases/download/1.0.0/watertap_academy.zip) (named `watertap_academy`) that contains all of the existing Academy materials. This link will be updated as new materials are released for the Academy. 

We recommend that you extract this ZIP file to a directory that is easily accessible to you. For the purposes of this walkthrough, we'll assume the watertap_academy folder is saved in your local Documents folder (e.g., `your_username/Documents/watertap_academy`). In addition to the [ZIP file](https://github.com/watertap-org/watertap_academy_2026/releases/download/1.0.0/watertap_academy.zip), weekly content will also be shared through email, so utilize either of these resources to keep your local directory up-to-date. 

Right now, this directory will only contain the Week 0 materials: 

<img width="712" height="435" alt="finder-folder-view" src="https://github.com/user-attachments/assets/c069f75e-4e58-4f28-8218-3e2f1ae54482" />

### 2. Open the `watertap_academy` folder in VSCode

Open VSCode if it isn't already open.

You can open the `watertap_academy` folder either by going to _File > Open Folder_ from the top toolbar or by navigating to the Activity Bar on the right and clicking this icon
<img width="55" height="50" alt="Screenshot 2026-11-09 at 1 43 21 PM" src="https://github.com/user-attachments/assets/026675c6-5b7f-4697-a820-837240dcad4d" />

<img width="349" height="310" alt="open-new-folder-vscode" src="https://github.com/user-attachments/assets/a040529a-ee70-4377-b165-f91a5eabfe0d" />


### 3. Open a terminal in VSCode

You can now create the Conda Python environment and install WaterTAP and related dependencies.

Open a new terminal window in VSCode by going to _Terminal > New Terminal_ from the top menu

<img width="672" height="361" alt="open-new-terminal-vscode" src="https://github.com/user-attachments/assets/73482f91-122b-4fc5-b259-544bff7f7114" />

The new terminal should open at the bottom of the VSCode screen.

### 4. Create the `watertap-academy` Conda environment

Conda environments are isolated workspaces for a Python project that has their own set of installed packages and dependencies.

At the terminal prompt, run the following command to create the Conda environment. 

```sh
conda create -n -y watertap-academy -c conda-forge python=3.12 reaktoro-pse=0.4.1 watertap=1.8 jupyterlab ipywidgets
```

This will create a Conda environment called `watertap-academy` that you will use to run all WaterTAP Academy materials.

### 5. Activate the Conda environment

Run the following command to activate the newly created `watertap-academy` environment.

```
conda activate watertap-academy
```

The name of the active environment should be shown at the bottom left before the prompt:

<img width="629" height="32" alt="conda-activate-watertap-academy" src="https://github.com/user-attachments/assets/e13bad89-d86c-488d-ba93-f94a6a7f6653" />

> [!NOTE]
> The environment will need to be activated every time you want to run WaterTAP materials

### 6. Install IDAES solvers
 
To solve WaterTAP flowsheets, a solver must be installed. WaterTAP uses the IDAES distribution of IPOPT as the default solver. 

Run the following command to install the IDAES solvers:

```
idaes get-extensions
```

You should see something similar to this once the extensions are installed:

<img width="616" height="165" alt="idaes-get-extensions-output" src="https://github.com/user-attachments/assets/3baaf459-57bc-4cdc-b662-691fbec8c432" />


### 7. Open a Jupyter notebook

At this point, everything that is needed to run WaterTAP Academy materials is installed. In this step, we open a Jupyter notebook and test the installation.

On the left side of VSCode, open the notebook named `pyomo_watertap_intro_tutorial.ipynb` located in the Week 0 materials folder:

<img width="349" height="360" alt="open-notebook-vscode" src="https://github.com/user-attachments/assets/f2976c7e-cc0b-410f-8696-adf2ec926529" />

### 8. Select Kernel for notebook

Before running the notebook, we need to tell Python what environment to use to run the notebook so it can locate the correct packages. This is the Conda environment called `watertap-academy` we created earlier.

With the notebook open in VSCode, navigate to the button labeled "Select Kernel" in the upper right:

<img width="999" height="561" alt="jupyter-notebook-vscode-select-kernel-highlight" src="https://github.com/user-attachments/assets/27b2ccbc-c1b2-440b-b46f-57d2a6caa4b2" />

Click this button, select "Python Environments", and then select the `watertap-academy` environment for the notebook kernel.

<img width="1091" height="439" alt="select-kernel-vscode-highlight" src="https://github.com/user-attachments/assets/49b6503f-6ccf-4931-940f-3a0edb216322" />

> [!NOTE]  
> You will need to select the kernel for every Jupyter notebook you open.

### 8. Run the Jupyter notebook

As a way to quickly test if the installation process above was successful, run the `pyomo_watertap_intro_tutorial` notebook. Click the "Run All" button at the top of the notebook:

<img width="1001" height="509" alt="jupyter-notebook-vscode-kernel-run-all-highlight" src="https://github.com/user-attachments/assets/87242ea3-3b28-449e-aa14-815815bfea52" />


- The notebook should take a minute to finish running
- If there are no errors, all the cells of the notebooks should be populated with various outputs
- If there are errors, error messages (typically in red color) will be shown instead

If there are no errors, the last cell will have this output:

<img width="1062" height="561" alt="jupyter-notebook-vscode-end-restart-highlight" src="https://github.com/user-attachments/assets/2195f5d7-3fa3-4e6a-9415-1d8f03074171" />

To "reset" the notebook to the initial empty state and run it again, click "⟲ Restart" at the top of the notebook.

## Part 4: Installing the WaterTAP GUI

Users can interact with WaterTAP through two interfaces. The primary method is through our code-based interface, which is built on top of Pyomo and IDAES and utilizes the full capabilities of WaterTAP, but there can be a steep learning curve. 

Alternatively, users can access our graphical user interface (GUI), which requires pre-built WaterTAP flowsheets and has less flexibility, but is much easier to use. This GUI is still in the early stages of its development and currently has the following capabilities:

1.  Simulation and/or optimization of flowsheets built in WaterTAP
2.  Sensitivity analysis for user-defined and ranges
3.  Scenario analysis to compare results across various operating conditions
4.  Basic visualization of simulation outputs.

### 1. Download the GUI Installer

The WaterTAP GUI is built using the IDAES Flowsheet Processor. Download the .dmg installer for macOS [here](https://prommis.github.io/idaes-flowsheet-processor-ui/docs/Download/watertap).

<img width="957" height="428" alt="gui-download-page-highlight" src="https://github.com/user-attachments/assets/9f827c23-5d97-44ab-aeaa-110e242ec885" />

### 1. Click and Drag the WaterTAP GUI to Applications

<img width="537" height="378" alt="click-and-drag-gui" src="https://github.com/user-attachments/assets/9a8e3200-1894-4f9d-aa68-c625ad2ed2df" />

## Part 4: Optional Steps


### 17. Create a GitHub account

You can create a GitHub account if you want to interact with issues, pull requests, and discussion boards. Visit the [GitHub Getting Started](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github#signing-up-for-a-new-personal-account) page for instructions on how to create an account.
