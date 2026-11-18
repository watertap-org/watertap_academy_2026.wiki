This guide will walk you through all the necessary installation steps to get started with the WaterTAP Academy on Windows and Linux operating systems.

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

Alternatively, Binder [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/watertap-org/watertap_academy_2026/main) can be used to access WaterTAP Academy tutorials through a web browser without having to install anything. Binder is an online service providing a short-lived temporary sandbox environment on public cloud resources where Jupyter notebooks can be run, free of charge, without having to install any software locally. Although changes made to Binder files cannot be saved locally, it can be a good **temporary** solution if you are having trouble getting through these installation instructions and/or running the Jupyter notebooks yourself.

## Part 1: Installing Miniforge

> [!WARNING]  
> If you already have an Anaconda distribution of Python installed (such as Miniconda or Anaconda), you should not download Miniforge as this may introduce conflicts. [Part 2](#part-2-installing-vscode).

### 1. Download Miniforge

Miniforge is a tool for managing Python packages and environments. Download Miniforge for your system from this [website](https://conda-forge.org/download/). The "latest" version is recommended.

![Miniforge Download](https://github.com/user-attachments/assets/83b467f9-c2d6-499f-97ce-1cf00e31d32e)

**For Windows Users:** Run the downloaded installer to start the guided installation process. When prompted to choose options, it is OK to use the default (i.e. already selected) value(s).

**For Linux Users:** Run the install steps outlined in the [Miniforge Readme](https://github.com/conda-forge/miniforge#unix-like-platforms-macos-linux--wsl).

> [!NOTE]  
> Take note of where Miniforge is being installed. For most users, it will default to a folder named miniforge3
> within the C:\Users\YourUsername directory. **If it defaults to C:\Users\YourUsername\AppData\Local\miniforge3,
> move the installation inside of C:\Users\YourUsername\miniforge3 to avoid potential issues with the file path length.**
  
![Miniforge Install](https://github.com/user-attachments/assets/f021af65-4cc0-429f-a8a7-b05987dbaca6)

### 2. Open Miniforge Prompt

To ensure VSCode can find this Miniforge installation, type in "Miniforge Prompt" to your computer's search feature, and open the terminal. Then type `conda init --all` and hit Enter. Now you can close out of this page.

![Miniforge](https://github.com/user-attachments/assets/2672f854-cb62-40a2-82f9-5a70e3b7040c)

> [!NOTE]  
> If you are using Anaconda or Miniconda instead of Miniforge and do not see it in the terminal list, go to the search bar on your machine, type in "Anaconda" or "Miniconda", and open the terminal prompt. Then type `conda init --all` and hit Enter. Afterwards, close and re-open VSCode to see if an Anaconda or Miniconda terminal appears.

## Part 2: Installing VSCode

VSCode is the free Microsoft integrated development environment (IDE) we will be using for the WaterTAP Academy. For an introductory tutorial on VSCode, visit their official [Getting Started](https://code.visualstudio.com/docs/getstarted/overview) page.

### 1. Download the VSCode installer

Download the installer for your operating system from the [VSCode download page](https://code.visualstudio.com/download)

### 2. Open VSCode and Install Extensions. 

In addition to installing the VSCode application, we need to install the Python and Jupyter extensions.

On the left side of the application is the Activity Bar:

<img width="280" height="328" alt="Screenshot 2025-10-17 at 2 31 13 PM" src="https://github.com/user-attachments/assets/f9f727e2-805b-47c8-893b-b69b8723a36e" />

Click the icon with four squares <img width="55" height="50" alt="Screenshot 2025-10-17 at 2 43 34 PM" src="https://github.com/user-attachments/assets/6c69ba9a-9bf5-4ff3-a16e-f3a112f1bc72" /> to open the Extension browser:

<img width="315" height="337" alt="Screenshot 2025-10-17 at 2 45 19 PM" src="https://github.com/user-attachments/assets/854b5203-eb28-4888-87ea-f0b3b8225b72" />

VSCode extensions are add-ons that allow users to customize their workflow by integrating additional capabilities. Follow the instructions [here](https://code.visualstudio.com/docs/getstarted/extensions) to find and install the Python and Jupyter extensions. To be sure you install the right extensions, paste the following Extension IDs into the search bar: `ms-python.python` and `ms-toolsai.jupyter`.

<img width="581" height="83" alt="Python Extension badge" src="https://github.com/user-attachments/assets/193979fc-90d8-44d8-8120-903d66d07313" />

<img width="574" height="85" alt="Jupyter Extension badge" src="https://github.com/user-attachments/assets/c19cbeb9-421b-4c16-9206-02e9366d83cb" />

## Part 3: Installing WaterTAP

### 1. Download & Create WaterTAP Academy Directory

Download this [ZIP file](https://github.com/watertap-org/watertap_academy_2026/releases/download/1.0.0/watertap_academy.zip) (named `watertap_academy`) that contains all of the Academy tutorials (.ipynb) and Python (.py) files. This link will be updated weekly as new materials are released for the Academy. 

We recommend that you extract this ZIP file to a directory that is easily accessible to you. For the purposes of this walkthrough, we'll assume the watertap_academy folder is saved in your local Users folder (e.g., `Users/your_username/watertap_academy`). In addition to the [ZIP file](https://github.com/watertap-org/watertap_academy_2026/releases/download/1.0.0/watertap_academy.zip), weekly content will also be shared through email, and on the [Wiki Page](https://github.com/watertap-org/watertap_academy_2026/wiki), so utilize either of these resources to keep your local directory up-to-date. 

Right now, this directory will only contain the Week 0 materials:

![WTA Download](https://github.com/user-attachments/assets/04dfd15d-a63f-42b1-a104-d78e49163769)

### 2. Open the `watertap-academy` folder in VSCode

Open VSCode if it isn't already open.

Open the `watertap_academy` folder in VSCode either by going to _File > Open Folder_ from the top toolbar or by navigating to the Activity Bar on the right and clicking this icon <img width="44" height="40" alt="Screenshot 2026-11-09 at 1 43 21 PM" src="https://github.com/user-attachments/assets/026675c6-5b7f-4697-a820-837240dcad4d" />

<img width="362" height="447" alt="image" src="https://github.com/user-attachments/assets/724ae075-fee6-468e-bdcb-60f044a3849e" />


### 3. Open a terminal in VSCode

Open a Miniforge terminal window in VSCode by clicking the dropdown arrow in the terminal and selecting "Miniforge". If the terminal is not already open, click on "Terminal" in the top banner and select "New Terminal".

<img width="617" height="542" alt="image" src="https://github.com/user-attachments/assets/708a1889-90fd-4183-a9d6-fee2b97741a9" />

The new terminal should open at the bottom of the VSCode screen.

> [!NOTE]  
> If you encounter a "the term conda is not recognized" error, go to the search bar on your machine, type in "Miniforge", and open the terminal prompt. Then type `conda init --all` and hit Enter. Afterwards, close and re-open VSCode. If this does not resolve the issue, open VSCode, press **Ctrl + Shift + P**, type **"Preferences: Open Settings (JSON)"** or **"Preferences: Open User Settings (JSON)"** into the command palette at the top of the screen, and then insert the following into the dictionary. The following code assumes Miniforge is installed under your %USERPROFILE% (C:\Users\YourUsername). If you're using Anaconda or Miniconda instead of Miniforge, simply replace all instances of Miniforge below with the respective name.

> ```json
> {
>     "terminal.integrated.profiles.windows": {
>         "Miniforge": {
>             "path": "C:\\Windows\\System32\\cmd.exe",
>             "args": ["/K", "%USERPROFILE%\\miniforge3\\Scripts\\activate.bat"]
>         }
>     },
>     "terminal.integrated.defaultProfile.windows": "Miniforge"
> }
> ```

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

![Activate Environment](https://github.com/user-attachments/assets/83a44cce-8360-442f-9517-214b12f52ca5)


> [!NOTE]
> The environment will need to be activated every time you want to run WaterTAP materials

### 6. Register the `watertap-academy` environment with Jupyter

We need to be sure that Jupyter notebooks can find the Conda environment we want to use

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

### 7. Install the IDAES solvers

To solve WaterTAP flowsheets, a solver must be installed. WaterTAP uses the IDAES distribution of IPOPT as the default solver. 

Run the following command to install the IDAES solvers:

```
idaes get-extensions --verbose
```

### 8. Open a Jupyter notebook

At this point, everything that is needed to run WaterTAP Academy materials is installed. In this step, we open a Jupyter notebook and test the installation.

Jupyter notebooks can be opened two ways: (A) directly in VSCode or (B) in a browser with JupyterLab. This section assumes you will be opening the notebooks in VSCode. If you prefer the JupyterLab approach, see [here](#2-configure-jupyterlab-as-alternative).

On the left side of VSCode, open the notebook named `pyomo_watertap_intro_tutorial.ipynb` located in the Week 0 materials folder:

![Jupyter VSCode](https://github.com/user-attachments/assets/2affbdde-585f-446c-b456-381965cf5170)

### 9. Select Kernel for notebook

Before running the notebook, we need to tell Python what environment to use to run the notebook so it can locate the correct packages. This is the Conda environment called `watertap-academy` we created earlier.

With the notebook open in VSCode, navigate to the button labeled "Select Kernel" in the upper right and select the `watertap-academy` environment:

![VSCode Kernel](https://github.com/user-attachments/assets/b55f2283-e8d4-43c4-8d31-5bdc8e25fe38)

> [!NOTE]  
> You should only have to select the kernel for a notebook the _first_ time you open the notebook.

> [!NOTE]  
> If you do not see Miniforge in the terminal list, click "Python Environments" or "Select Another Kernel" followed by "Python Environments" and then select the option `watertap-academy (Python 3.12.16)`. 

### 10. Run the Jupyter notebook

As a way to quickly test if the installation process above was successful, run the `pyomo_watertap_intro_tutorial` notebook. Click the "Run All" button at the top of the notebook:

![VSCode Run](https://github.com/user-attachments/assets/b58608ac-7738-4a68-956a-7b41c3c0f750)

The notebook should take a minute to finish running. If there are errors, error messages (typically in red color) will be shown. If there are no errors, outputs will populate below each cell. Scroll to the bottom of the notebook, and the last cell should have this output:

![VSCode Output](https://github.com/user-attachments/assets/e6c77b0f-57be-4bfb-8faa-f129f73b3462)

To "reset" the notebook to the initial empty state, select click "⟲ Restart" at the top of the notebook.

![VSCode Restart](https://github.com/user-attachments/assets/3bc505ef-93d6-4459-97af-a6435e4c355c)

_(Did this not work for you? [Try with JupyterLab](#2-configure-jupyterlab-as-alternative) instead.)_

## Part 4: Installing the WaterTAP GUI

Users can interact with WaterTAP through two interfaces. The primary method is through our code-based interface, which is built on top of [Pyomo](https://github.com/pyomo/pyomo) and [IDAES](https://github.com/IDAES/idaes-pse) and utilizes the full capabilities of WaterTAP, but there can be a steep learning curve.

Alternatively, users can access our graphical user interface (GUI), which requires pre-built WaterTAP flowsheets and has less flexibility, but is much easier to use. This GUI is still in the early stages of its development and currently has the following capabilities:

1.  Simulation and/or optimization of flowsheets built in WaterTAP
2.  Sensitivity analysis for user-defined values and ranges
3.  Scenario analysis to compare results across various operating conditions
4.  Basic visualization of simulation outputs.

### 1. Download the GUI Installer

To access the IDAES Flowsheet Processor, visit the [documentation page](https://prommis.github.io/idaes-flowsheet-processor-ui/docs/Download/watertap) for a one-click native install.

![GUI Install](https://github.com/user-attachments/assets/f9a83036-a767-4a56-a440-1bd1869ab55d)

## Part 5: Optional Steps

### 1. Create a GitHub account

You can create a GitHub account if you want to interact with issues, pull requests, and discussion boards. Visit the [GitHub Getting Started](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github#signing-up-for-a-new-personal-account) page for instructions on how to create an account.

### 2. Configure JupyterLab as Alternative

This section presents an alternative to opening notebooks using VSCode: [JupyterLab](https://jupyterlab.readthedocs.io/en/4.6.x/index.html). JupyterLab is a browser-based IDE that contains a basic set of features for viewing, editing, and running Python code and Jupyter notebooks.

### 2.1. Open a new terminal

Open a new terminal in [VSCode](#3-open-a-terminal-in-vscode).

### 2.2. Activate `watertap-academy` Conda environment

This section assumes you have [created](#4-create-the-watertap-academy-conda-environment) the `watertap-academy` Conda environment. In the terminal prompt, activate the Conda environment with

```sh
conda activate watertap-academy
```

### 2.3. Navigate to `watertap_academy` folder

JupyterLab will launch and display files from the current working directory. To be able to access all the WaterTAP Academy material from JupyterLab, navigate to the [directory on your computer](#1-download--create-watertap-academy-directory) where the material is saved.

```sh
cd /path/to/watertap_academy
```
### 2.4. Launch JupyterLab

With the environment activated, launch JupyterLab with:

```sh
jupyter lab
```

This will launch a local server and open a new tab in your browser that is JupyterLab:

<img alt="jupyter-lab-full" src="https://github.com/user-attachments/assets/e39fd073-be50-425c-9736-b11c335848ee" />

<br>

[Were you prompted for a password?](#3-jupyterlab-password)

<br>

### 2.5. Open and run notebook

On the left part of the JupyterLab display, navigate to a Jupyter notebook and open the notebook.

You can run individual cells by using `Shift+Enter`. Or, run _all_ cells in a notebook by going to _Run > Run All Cells_ from the top menu of the JupyterLab interface (⏩). 

Additional guidance for navigating the JupyterLab interface can be found [here](https://jupyterlab.readthedocs.io/en/4.6.x/user/interface.html#menu-bar). 


## 3. Create JupyterLab Password

You may have been prompted for a password when running `jupyter lab` 

<img width="825" height="395" alt="jupyter-lab-pw" src="https://github.com/user-attachments/assets/544e6221-5c96-47cb-bca5-3870e7cc505e" />

If this is the case (and you don't know the password), you can easily reset the password.

First, return to the terminal where you launched `jupyter lab` and stop the current server by doing `CTRL+C` twice (the second use is just to confirm you want to kill the server).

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
