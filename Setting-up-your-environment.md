# General Info

This section is completely optional, however from my experience using this process to create and maintain your environment tends to be the most stress free approach.  If you have your own preferences please feel free to skip this section.  **Please note that none of these commands or processes require root/administrative privileges with the exception of installing the command line tools.**

# Anaconda
Anaconda is advertised as the easiest way to perform Python/R data science and machine learning on a single machine.  It is available for Windows, MacOS, and Linux.  I'm going to be going over setting up your environment on Linux and MacOS for now.  If you prefer working on Windows you can send a message and I will add instructions for setting up Anaconda on Windows.  My suggestion is that you stick to programming on Unix systems unless it is absolutely necessary to use another operating system.  Lastly, everything that we'll be doing here will be done using the terminal/command line so if you are unaccustomed to using the command line then this will be a good introduction.

## Installing Anaconda

### MacOS

Before getting started, there are 2 things that you will need to decide on or install before you proceed:

#### 1. Terminal/Terminal Emulator

I recommend installing [iTerm2](https://iterm2.com/) as your terminal emulator.  It has more features and better functionality than the Terminal included with the operating system.  Regardless of if you choose to use the default terminal or iTerm2, the commands that you run will be the same.  The installation process is explained on the site so I won't cover it here, but if you have any questions or issues feel free to reach out.

#### 2. Xcode Command Line Tools
Xcode Command Line Tools are tools for software developers that run on the command line, in the Terminal application.  You can read more about them [here](https://mac.install.guide/commandlinetools/index.html).  The most important thing to know about these tools are that they will stream line the installation/setup of many of the tools needed for data science, software development, and programming in general.

To install these tools, you can just open up a new Terminal and run the following command by typing it in the terminal and hitting <kbd>ENTER</kbd> on your keyboard:

`xcode-select --install`

This will trigger a prompt that tells you that you need the command line developer tools installed.  From here, just click the *Install* button and follow the prompts to install and setup the command line tools.  Once the installation is complete you will likely need to close and re-open all terminal sessions for the tools to be detected properly.

Now that you've installed and/or settled on a Terminal to use, we can now get started.

1. Open up your terminal
2. Run the following commands\*:
```
cd # Change directories to your root directory
mkdir tmp # Create a temporary directory
wget https://repo.anaconda.com/archive/Anaconda3-2021.11-MacOSX-x86_64.sh # download the Anaconda installer
chmod +x Anaconda3-2021.11-MacOSX-x86_64.sh # Make the Anaconda installer executable
./Anaconda3-2021.11-MacOSX-x86_64.sh # Begin the Anaconda installer
```
3. Accept the license terms.  *If you want to skip the scrolling, simply press the <kbd>Q</kbd> key and then type `yes` at the prompt for accepting the license terms.*
4. Press <kbd>Enter</kbd> to confirm the installation directory.  Unless you have special setup requirements, I recommend keeping the default installation directory.
5. Once the installation is complete, you will be prompted/asked if you wish for the installer to initialize Anaconda 3 by running conda init.  Unless you have special circumstance around your setup, you should type `yes`.  This concludes the installation.  
6. Close and re-open your terminal session for the installation to take effect.
7. To test whether the installation completed successfully, run `conda list`.  A list of python/conda packages with version numbers should now be showing in your terminal.

### Linux

1. Open up your terminal
2. Run the following commands\*:
```
cd # Change directories to your root directory
mkdir tmp # Create a temporary directory
wget https://repo.anaconda.com/archive/Anaconda3-2021.11-Linux-x86_64.sh # download the Anaconda installer
chmod +x Anaconda3-2021.11-Linux-x86_64.sh # Make the Anaconda installer executable
./Anaconda3-2021.11-Linux-x86_64.sh # Begin the Anaconda installer
```
3. Accept the license terms.  *If you want to skip the scrolling, simply press the <kbd>Q</kbd> key and then type `yes` at the prompt for accepting the license terms.*
4. Press <kbd>Enter</kbd> to confirm the installation directory.  Unless you have special setup requirements, I recommend keeping the default installation directory.  The installation will now begin.
5. Once the installation is complete, you will be prompted/asked if you wish for the installer to initialize Anaconda 3 by running conda init.  Unless you have special circumstance around your setup, you should type `yes`.  This concludes the installation.  
6. Close and re-open your terminal session for the installation to take effect.
7. To test whether the installation completed successfully, run `conda list`.  A list of python/conda packages with version numbers should now be showing in your terminal.

## Creating and Setting up Conda Environments

### Conda Channels
**Conda channels** are the locations where packages are stored. They serve as the base for hosting and managing packages.  Conda packages are downloaded from remote channels, which are URLs to directories containing conda packages ([read more](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-channels.html)).

#### Adding Conda Channels
To add a conda channel to your channel list, you can simply run:

`conda config --add channels new_channel`

or

`conda config --prepend channels new_channel`

or

`conda config --append channels new_channel`

**`--add` and `--prepend` are equivalent statements that add the new channel to the start of the channel list.  `--append` adds the new channel to the end of the channels list**

#### Adding the Conda-Forge Channel

The `conda-forge` channel is a very useful and popular conda channel, that is not configured by default when installing Anaconda.  Because of this, I want you to start by adding the channel using the command:

`conda config --add channels conda-forge`

### Conda Environments

A **conda environment** is a directory containing a specific collection/combination of conda packages that you have installed for a particular purpose.  Different applications and workflows may require different combinations of packages and/or package versions.  Because of this it is beneficial to different conda environments for each unique set of use cases.

#### Creating Conda Environments
