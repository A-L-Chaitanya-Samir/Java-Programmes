# Java Programmes

A collection of Java examples and self-test exercises based on *Java: A Beginner's Guide, Seventh Edition* by Herbert Schildt.

The repository contains **309 Java source files** organized into `module-1` through `module-10`. The modules follow the progression of the book, from Java fundamentals to file input/output. Most examples are standalone programs and use the default package; Module 8 also contains examples organized into named packages.

## Modules

| Folder | Main topics |
|---|---|
| `module-1` | Java fundamentals and introductory programs |
| `module-2` | Data types, variables, operators, and type conversion |
| `module-3` | Program control statements, loops, and branching |
| `module-4` | Classes, objects, constructors, and methods |
| `module-5` | Arrays, strings, and related programming examples |
| `module-6` | Methods and classes, including overloading, recursion, and nested classes |
| `module-7` | Inheritance and runtime method dispatch |
| `module-8` | Packages, interfaces, and related examples |
| `module-9` | Exception handling |
| `module-10` | Input/output and file handling |

## Requirements

- Java Development Kit (JDK), including `javac` and `java`.
- The project was checked using **JDK 21**.

Maven and Docker are not required for this folder-based project.

## Compile a module

Compile each module separately. This avoids conflicts between examples that reuse class names in different modules.

### Linux / macOS

For example, to compile Module 1:

```sh
mkdir -p out/module-1
javac -d out/module-1 module-1/*.java
```

To compile another module, replace `module-1` in both paths with the required module folder.

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force out/module-1
javac -d out/module-1 (Get-ChildItem module-1 -Filter *.java).FullName
```

Replace `module-1` with the module you want to compile.

### Module 8 package examples

Module 8 includes source files in subdirectories. Compile all its Java files together so the package structure is included:

```sh
mkdir -p out/module-8
find module-8 -name "*.java" -print0 | xargs -0 javac -d out/module-8
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force out/module-8
$files = Get-ChildItem module-8 -Recurse -Filter *.java | ForEach-Object { $_.FullName }
javac -d out/module-8 $files
```

## Run an example

After compiling a module, run a class using its class name. For example:

```sh
java -cp out/module-1 GalToLitTable
```

For a class that accepts command-line arguments:

```sh
java -cp out/module-5 CLDemo one two three
```

For classes declared in a named package, use the fully qualified class name. The compiled output directory must be on the classpath.

## Compilation status

All **309 Java files** were compiled module by module with JDK 21, including the nested package directories in Module 8. All ten modules compiled successfully.

See [`COMPILATION_REPORT.txt`](COMPILATION_REPORT.txt) for the validation details and notes about examples that intentionally demonstrate errors or are still incomplete.

## Notes

- `ArrayErr.java` is an intentional runtime-error demonstration; running it as written throws an `ArrayIndexOutOfBoundsException`.
- `BreakErr.java` and `StaticError.java` contain commented-out examples of code that would not compile if uncommented.
- Several Module 10 file-I/O classes are currently empty class skeletons. They compile, but their demonstrations are not implemented yet.
- The examples are intended to be studied and run individually. Compile one module at a time rather than compiling every `.java` file in a single command, because class names may be reused across modules.
