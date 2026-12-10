# Compiling & Running C++ Code
```{index} compiling
```

Whereas Python is mostly fairly simple to get working with straight away, especially when working in interactive mode in a terminal interpreter session or a Jupyter notebook, C & C++ have a few extra hurdles before you can get the computer to run your code. Your program must be compiled (and sometimes linked to other external standard or third party libraries) to produce a separate executable file containing native machine instructions for your system, before that file can be run to finally solve your problem. In this section we present a number of ways of approaching this.

```{important}
In the **Advanced Programming** module in 2026-27, we will be using the following IDE and compiler combination on the Windows laptop provided to you by the College:

- **Visual Studio** (the full IDE, not to be confused with Visual Studio Code)
- the Microsoft C/C++ compiler, **MSVC**, which comes with Visual Studio

Please follow the {ref}`Windows instructions <windows-visual-studio>` below to set this up. The instructions for {ref}`your own Mac or Linux machine <own-machine>` are provided for future reference, or for those of you who want to work on a different computer.
```

## Web based solutions
```{index} compiling:web-based
```

If you just want to try out a snippet of code quickly, there are a variety of platforms which will allow you to run small one file C & C++ programs directly from your browser. A (non-exhaustive) list of examples includes:
- [Ideone](https://ideone.com/)
- [OnlineGDB](https://www.onlinegdb.com/online_c++_compiler)

![](images/ideone.png)

On each of these platforms you can cut & paste code from the examples in this primer, and then run the code to generate output, usually with a single click of the mouse on the button labelled `Run`. If your program reads input from the keyboard, OnlineGDB lets you type it in while the program runs, just as you would on your own computer. On Ideone, you need to type the input into the `stdin` box before clicking `Run`.

## Compiling natively
A more long-term solution, and what you will be using during the Advanced Programming module, is to use a local compiler on your computer.

(windows-visual-studio)=
### Windows (recommended): Visual Studio and MSVC
```{index} compiling:windows native
```

Visual Studio is Microsoft's Integrated Development Environment (IDE). It combines an editor, the MSVC compiler and a debugger in a single application. Despite the similar name, it is a different program to Visual Studio Code.

```{important}
Note that this is the default option we will be using during Advanced Programming in January 2027.
```

#### Installing Visual Studio

Your laptop probably already has VS Code installed, but you will need to install Visual Studio separately:

1. Download the free **Visual Studio Community** edition from [the Visual Studio website](https://visualstudio.microsoft.com/vs/community/) and run the installer.
2. When the installer asks which *workloads* to install, tick **Desktop development with C++**. This is the part that installs the MSVC compiler and the Windows libraries it needs.
3. Click `Install` and wait for it to finish. This is a large download, so allow some time.

If Visual Studio is already installed but you can't create C++ projects, open the **Visual Studio Installer** from the Start menu, click `Modify` and add the **Desktop development with C++** workload.

#### Creating and running a program

Visual Studio organises code into *projects*. Each project builds one program, and each program has exactly one `main` function (more on what a `main` function is later). To build your first program:

1. Open Visual Studio and choose `Create a new project`.
2. Pick the C++ **Console App** template (you can type "console" into the search box to find it), then click `Next`.
3. Give the project a name (for example `hello`), choose where to save it, and click `Create`.
4. Visual Studio creates a source file called `hello.cpp` containing a short "Hello World!" program. You can replace its contents with code from this primer.
5. Run the program with `Debug > Start Without Debugging` (`Ctrl+F5`), or the green outlined arrow on the toolbar. Visual Studio compiles your code, then opens a console window that shows its output. You can also type input into this window.

`Debug > Start Debugging` (`F5`), or the filled green `Local Windows Debugger` arrow on the toolbar, also runs your program, but inside the debugger. This lets you pause your program and step through it line by line, which you will learn more about during the course.

If you change your source code, Visual Studio recompiles it automatically the next time you run it. If your code doesn't compile, a message box tells you there were build errors; click `No` so that it doesn't run an older version of your program. To see the errors, click the red circle with a cross in it at the bottom of the editor, or choose `View > Error List`.

```{tip}
Since each project can only contain one `main` function, you will need a new project for each separate program in this primer. To keep these together, you can add extra projects to the same *solution* by right-clicking on the solution in the `Solution Explorer`, then choosing `Add > New Project`. To choose which project runs, right-click it and select `Set as Startup Project`.
```

#### Choosing the C++ standard

C++ is updated every few years, with new versions of the language named after the year they were agreed (C++11, C++14, C++17, C++20, C++23 and so on). New Console App projects in Visual Studio should already be set to C++20, which is fine for everything in this primer. To check or change the standard a project uses:

1. Right-click your project in the `Solution Explorer` and choose `Properties`.
2. At the top of the window, set `Configuration` to `All Configurations`.
3. Under `Configuration Properties > General`, look at `C++ Language Standard`. Choose, for example, `ISO C++20 Standard (/std:c++20)` from the list, then click `OK`.

Be aware that the `Default` option in this list is the older C++14, which is also what you get when compiling from the command line (see below). To use C++20 there, add the same option to the command, e.g. `cl /EHsc /std:c++20 hello.cpp`.

#### Compiling from the command line (optional)

You can also use MSVC without creating a project, which can be quicker for a single file. Open **Developer PowerShell for VS** from the Start menu (an ordinary PowerShell window won't be able to find the compiler), change to the folder containing your source file, and run

```
cl /EHsc hello.cpp
.\hello.exe
```

Here `cl` is the MSVC compiler, and `/EHsc` turns on the standard C++ error handling which `iostream` expects. The first line compiles `hello.cpp` into an executable called `hello.exe`, and the second line runs it. As with any compiler, if you change the source code you must compile it again before running it.

(own-machine)=
### Your own Mac or Linux machine: VS Code and `gcc`

If you choose to work on your own Mac or Linux machine instead of the College laptop, we suggest using the free [VS Code](https://code.visualstudio.com/) editor, together with the GNU `gcc` compiler (version 16). Most of the C++ you will write is the same whichever compiler you use, but the Visual Studio project instructions in the module won't apply directly, so you will need to compile your code from the terminal.

After installing VS Code, open the `Extensions` view (the icon made of four squares on the left hand side) and install the **C/C++** extension published by Microsoft. This adds syntax highlighting, code completion and debugging support for C & C++. Then install a compiler following the instructions for your system below.

#### Apple Macs: `gcc` via Homebrew
```{index} compiling:mac
```

The open source third-party Mac package manager [Homebrew](https://brew.sh/) provides preconfigured versions of a number of unix-like packages, including versions of the GNU C/C++ compilers.

Many Mac users will already have Homebrew installed, but for those that don't, the application itself can be downloaded using the script & instructions from the Homebrew homepage. Additional (and alternative) instructions can be found [here](https://docs.brew.sh/Installation). Once this installation is complete, running the command:

```
brew install gcc
```

will install a recent version of `gcc` (version 16 as of December 2026) as well as placing it in your standard path. Once installed (and having opened a new terminal), you can confirm that things work by running the following command in a terminal

```
gcc-16 --version
```

You should see a response something like

```
gcc-16 (Homebrew GCC 16.2.0) 16.2.0
Copyright (C) 2026 Free Software Foundation, Inc.
This is free software; see the source for copying conditions. There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

To compile a C++ file called `hello.cpp` into an executable called `hello`, then run it, use a command like

```
g++-16 -o hello hello.cpp
./hello
```

Here `g++-16` is the name of your new GNU C++ compiler (specifically, version number 16), the `-o` option specifies the name of the output file (the default is `a.out`) and we must list the `.cpp` source file to compile into it. The second line then runs our new executable file which we have just compiled.

Remember, we only need to compile once, and then we can run the executable as many times as we like. If we make any changes to the source code, we must recompile before we can run the new version and see the results.

#### Apple Macs: Xcode and `clang`

An alternative is to install the [Xcode command line tools](https://mac.install.guide/commandlinetools/4.html) by following the instructions on the linked page (if you haven't already). This gives you access to the Apple version of the clang compiler.

You can confirm that things work by running the following command in a terminal

```
cc --version
```

You should see a response something like

```
Apple clang version 21.0.0 (clang-2100.4.1.1)
Target: arm64-apple-darwin27.2.0
Thread model: posix
InstalledDir: /Library/Developer/CommandLineTools/usr/bin
```
although the precise values may be a little different.

To compile a C++ file called `hello.cpp` into an executable called `hello`, then run it, use a command like

```
c++ -o hello hello.cpp
./hello
```

Here `c++` is the name of your C++ compiler, the `-o` option specifies the name of the output file (the default is `a.out`) and we must list the `.cpp` source file to compile into it. The second line then runs our new executable.

#### Linux: `gcc`
```{index} compiling:linux
```

Linux users are likely to find C compilers are either installed by default on most desktop distributions, or readily installable via the system package manager. Given the wide range of distributions in use, we can't hope to cover all of them, but for some of the more popular ones:

- On Ubuntu/Debian (including WSL), use `sudo apt install build-essential`
- On Arch Linux, use `sudo pacman -S gcc`
- On Fedora, use `sudo dnf install gcc-c++`

Once installed, you can confirm that things work by running the following command in a terminal:

```
gcc --version
```

You should see a response something like

```
gcc (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0
Copyright (C) 2023 Free Software Foundation, Inc.
This is free software; see the source for copying conditions. There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

To compile a C++ file called `hello.cpp` into an executable called `hello`, then run it, use a command like

```
g++ -o hello hello.cpp
./hello
```

Here `g++` is the name of your new GNU C++ compiler, the `-o` option specifies the name of the output file (the default is `a.out`) and we must list the `.cpp` source file to compile into it. The second line then runs our new executable.

## Summary

You should now have a way to compile and run C/C++ programs. For the rest of this primer, and for the Advanced Programming module, we recommend using Visual Studio on your College laptop. A web based compiler is fine for trying out short snippets of code.

In the next section we will start using our compiler to actually build some C++ code, as well as identifying more similarities and differences between C/C++ and Python.
