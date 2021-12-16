# Installing Your Keeneyed-4 Environment
While the Keeneyed-4 drivers can be used like packages in a normal program, they're specifically designed to be used with a specific local directory structure. For this reason, in order to properly use the software, __you'll need to install your environment__.  

However, it's possible to construct your environment using an installer provided in the `.tar` or `.zip` compressed files. The installation process is simple:  

1. __Download__ a `.tar` or `.zip` compressed file of the most recent release of the software. You can find the releases at the [GitHub releases page](https://github.com/cs-AI-dev/Keeneyed-4/releases); alternatively, you can find the `install.py` file in tha `Keeneyed-4/master/` directory on the GitHub page.
2. __Get from the extracted files__ the install file. If you properly downloaded the project from GitHub, there should be a file called `install.py` under the `master` directory inside the folder that was extracted.
3. __Run the installer program.__ If you moved the installer to another directory (for example `C:/Users/Kedev/install.py`), then you should open your command prompt (on Windows, using Windows Key + R and then entering "cmd") and type `python <directory to installer>/install.py`. This will start the loading of the installer.  
> Be warned, this might take a second, as it needs to open web requests to GitHub.  
4. __Agree to the software's EULA.__ Since this software is both powerful and proprietary, there is an end-user license agreement (EULA) which will govern your rights to its usage. The EULA _is_ legally binding, so of course, you have to read it and agree to it.
5. __Enter your environment's directory.__ For example, if you want your environment to be installed to your username's Documents folder, you'd enter `C:/Users/<your username>/Documents`.
6. __Wait__ for your environment to install. Depending on your internet connection, this may take some time - faster internet connections mean faster download of data.  

Congratulations! You've completed the installation of the Keeneyed-4 system. If you enter the command given to you by your installer upon completion (a command that runs the `acc.py` file located in your environment), you'll be given a CLI that you can use to run your projects.  
The basic CLI usage and getting your projects into the environment will be explained in this page as well.  

# Basic CLI Usage
The CLI doesn't have a name (yet), but it incorporates several basic commands that will allow you to execute Python while including usages described in the driver files and allowing you to manage your AGIs and simulations.  

The basic descriptions of commands are as follows -  

## `test`
The `test` command is one that you can use to ensure that Python code in your environment runs properly without having to execute 100% of it. __As of 4.1.0.2 only works on drivers, update coming.__
### `test dv <driver>`
Runs a test on a driver, whose name is described in the `driver` parameter. The names of drivers are as follows:  
1. `cacheGeneration`, for generating KE4-specific memory caches for any reason,
2. `master`, which imports all other drivers and produces the AGI class,
3. `neuralNetworking`, which deals with all things artificial neural network-related,
4. `preformattingRedprints`, which allows for AGIs to be instantiated with preset configurations,
5. `simulationEngine`, which deals with most of the physics functionality of the KE4 system, and
6. `languageProcessing`, which, for some preformats, can be used to create semantic language data.  
### `test pj <project file name>`
Not currently supported.

## `execute <project file>`
The `execute` command runs code stored in a project's `master.py` file in the environment's `projects` directory. Absolute paths don't work, so you can't target any file in the system, but it executes whatever code inputted using KE4 drivers installed, so no need to import a million different files to get your code to run properly. Also allows for advanced breakpoints (coming soon), which give variable data.  
> Aliases for `execute` include `exec` and `e`.  

## `backup <directory>`
The `backup` command backs up the entirety of the projects folder in the environment to the selected directory. Will update existing backups if the same directory is selected twice. Called internally when the environment is updated.  
> Aliases for `backup` include `bu`.

## `version`
The `version` command is simple: it displays version information about the environment. Unless you've updated the environment recently, the output should always be the same.  
> Aliases for `version` include `v`.

## `pullbackup <backup directory>`
The `pull` command retrieves an old KE4 environment backup (likely generated with `backup`). The entire backup is copied, and if it was corrupted, so will be the pulled data.  
> Aliases for `pullbackup` include `pullbu`, `pull`, and `pbu`.  

## `loadproject <project directory>`
Loads the specified project into the environment. If the environment is improperly constructed, this function might fail. After loading, you should be able to use the `execute`, `backup`, and `test` commands on your project.  
> Aliases for `load` include `loadproj`, `load`, and `l`.

## `update`
The simplest command. Reloads the files installed when you first got the environment, getting updates off of GitHub.  
> Aliases for `update` include `u`.  

## `createproject <dir> <name>`
Creates a new project ready to go at `dir`. `name` is required and states what the project should be named in the data files.  
> Aliases for `createproject` include `createproj`, `create`, and `c`.

# Your First Project
Aside from allowing you to use the Keeneyed-4 software, the environment is designed to allow you to give descriptions and names to your projects beyond just the functional file names. These data are stored in `.ke4.dat` files inside your project folder.  

Any Keeneyed-4 project has one data file that must be included: the `project-info.ke4.dat` file, which describes key information about the project. The project info file can be located in the root directory of the project. However, you can include as many data files as you want 

Beyond the datafiles, a project must also include a `master.py` file in the root directory. These master files are the files that are executed when you open the Keeneyed-4 CLI and use the `execute` command on your project. Usually you'd want to import all your other files in these, and then execute a main routine.  

Here's an example project that contains one program stored in the `master.py` file, which manipulates data stored in the project's `data/data_n.csv` CSV files.  

    projects
    ├─ data
       ├─ data_1.csv
       ├─ data_2.csv
       ├─ data_3.csv
    ├─ master.py
    ├─ project-info.ke4.dat

However, beyond having the `master.py` and `project-info.ke4.dat` files in a directory, any folder can count as a project. Commands will come which will allow you to set up a basic project using the CLI automatically.  