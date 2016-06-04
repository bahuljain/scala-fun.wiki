- build tool for scala applications

- dependency management handled by **Apache Ivy**, therefore all Java projects
created for Maven are also available with SBT.

- those that aren't on Ivy/Maven can be simply placed in the project's `lib`
folder, and SBT will automatically find them.

- use `sbtmkdirs` script or `Giter8` to create new project.

- `sbt compile` to compile the project. `~ compile` to auto-recompile when
source code changed.

- `sbt run` to run the project.

- `sbt package` to package your project as a JAR file.

- `jar tvf target/scala-x/basic_x-1.0.jar` to list contents of JAR.

- `scala tvf target/scala-x/basic_x-1.0.jar` to execute `main` using scala
interpreter.

- `doc` generates API documentation from Scala source code using `scaladoc`.

- `package-doc` creates JAR with docs.

- `update` updates external dependencies

- Basic build settings go in `build.sbt` in the base directory of the project.

- sbt version can be forced by entering the line `sbt.version=0.13.11` in the `file base/project/build.properties`.

### Source Code Directory Structure

```
src/
  main/
    resources/
       <files to include in main jar here>
    scala/
       <main Scala sources>
    java/
       <main Java sources>
  test/
    resources/
       <files to include in test jar here>
    scala/
       <test Scala sources>
    java/
       <test Java sources>
```

### Build Products

- Generated files (compiled classes, packaged jars, managed files, caches, and documentation) will be written to the `target` directory by default.
- `target/` should be added to the `.gitignore` file.

