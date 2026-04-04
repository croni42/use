---
title: USE Installation Guide
author: Unknown
description: Installation and startup instructions for USE
---

# USE Installation Guide

## 1. Requirements

USE is implemented in **Java™**. Therefore, it should run on any platform on which a Java runtime system (e.g. OpenJDK) is available.
So far, this has been tested mainly on **Windows** platforms, but it should also work on **Linux**. If you're trying to install USE on any other platform, you’re on your own—although this should not be too difficult.
The distribution of USE comes with full sources.
If you want to compile USE yourself, you will need:

- **Java Development Kit (JDK)** version **15** or later ([OpenJDK](https://openjdk.org))
- **Apache Maven** 3.8 or later

Earlier versions of the JDK and Maven may work but have not been tested.


## 2. Compilation

The distribution of USE comes with compiled sources.
If you don't want or need to recompile them, you can skip this step!

To compile USE yourself, run one of the following commands:

```bash
mvn compile
```

or

```bash
mvn verify
```

- `mvn compile` just compiles the project.
- `mvn verify` compiles and runs all tests.

Interaction with USE is done via a **command-line interface (CLI)**.
For improved usability, it is recommended to have the **GNU Readline** library installed.

USE provides an interface to this library, which enables:
- Bash or Emacs-like command editing
- Input history file with recent commands

Because the Readline library is **platform-dependent**, you might need to adjust build files in your environment to compile this interface.
If the Readline library is not available, don’t worry — USE will fall back to a simple input mechanism automatically.


## 3. Basic Installation

No additional libraries are required. You should only make sure
that the "java" program is in your program search path. Just make sure the `java` program is in your **PATH** environment variable.


## 4. Running USE

The easiest way to start USE is to use the provided shell script found in the generated resources of the use-gui:

- **Unix/Linux/macOS:** `target/classes/bin/use`
- **Windows:** `target/classes/bin/use.bat` or `./target/classes/bin/use.bat`

To use the wrapper script, add the **bin directory** to your `PATH` environment variable.
Run the following command to view available options:

```bash
use -h
```

This will display a list of all command-line options.
You may also want to review the configuration file: etc/use.properties
Adjust any settings necessary for your environment.
For a quick start, check the **README** file in the distribution, which provides a short guided tour.

---