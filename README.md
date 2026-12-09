# ArrayList vs. LinkedList Performance in Java

For our CS 2334 final project, we built our own array list and linked list and compared them with Java's `ArrayList` and `LinkedList`. We timed lookups, traversal, insertions, and removals using integers and strings.

## Run the benchmarks

With a JDK installed, run these commands from the project folder.

```sh
mkdir -p out
javac -d out src/*.java
java -cp out BenchmarkRunner
java -cp out StringBenchmarkRunner
```