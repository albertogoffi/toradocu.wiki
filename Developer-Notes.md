## Building Toradocu

To compile Toradocu, run the command: `./gradlew shadowJar`
This will create the file `build/libs/toradocu-1.0-all.jar`.
Notice that building Toradocu requires Java JDK 1.8+.


### Faster build times

It takes a long time to compile Toradocu with the command `./gradlew
shadowJar`, largely because of the time to create the massive final
.jar file.  Once you have made the shadowJar file, if you edit the
Toradocu source code, it is much faster to run `./gradlew jar` to
create file `build/libs/toradocu-1.0.jar`.

Using this method, you need to slightly change the way that you run Toradocu:
```java -cp toradocu-1.0.jar:toradocu-1.0-all.jar org.toradocu.Toradocu ARGS```

You should use this technique if:
 * you have already made the shadowJar in the past,
 * you have changed Toradocu's source code, and
 * you have not changed Toradocu's external dependencies.
Whenever you change Toradocu's external dependencies, you need to remake the shadowJar.


## Precision/recall test suite

### Running tests
To run a single precision/recall test:
```./gradlew test --tests org.toradocu.<test suite name>```
For example, ```./gradlew test --tests org.toradocu.PrecisionRecallGuava19```.

To run all the precision/recall tests and print precision and recall values to
standard output, use the command:
```./gradlew test --tests org.toradocu.PrecisionRecallTestSuite```. Note that this test suite is excluded in ```build.gradle```, so the exclusion rule must be removed before the above command can be executed.

The precision/recall test suites are always run during `./gradlew build`. This is
primarily to find regression errors during continuous integration.

### Adding new tests

#### Creating expected output files
The precision/recall test suite works by comparing the actual and expected output from Toradocu's condition translator. The condition translator output is formatted as JSON and can be obtained using the ```--condition-translator-output``` option. For example,

```java -jar toradocu-1.0-all.jar --class-dir bin --source-dir src --target-class example.Foo --condition-translator-output actual.json```

will create the file ```actual.json``` containing the actual output from the condition translator. This file can be altered to form the expected output file.

To make this easier, when the ```--condition-translator-output``` option is used, Toradocu will also print (to standard output) the line numbers of all lines that may have to be modified within the actual output file in order to form the expected output file.

#### Setting up resources
Before creating the test case, move test resources into the appropriate directories:

Place the JAR or a directory containing binaries of the class to test in ```src/test/resources/bin/```.

Place the source files of the class to test in ```src/test/resources/src/```.

Place expected output files in an appropriately named directory within ```src/test/resources/```, e.g. ```src/test/resources/Guava-19/```. Each expected output file in this directory must be named according to this format: ```<qualified class name>_expected.json```.

#### Creating the test case source file
After moving resources into the correct locations, create a new class in package ```org.toradocu``` that extends ```AbstractPrecisionRecallTestSuite```. (Note: this source file should be created under ```src/test```, not ```src/main```).

Within the constructor for this class, call the superclass's constructor, passing in the path to the sources, the path to the binaries, and the path to the expected output files. See the Javadoc for AbstractPrecisionRecallTestSuite for more details on the constructor parameters.

Then, for each method that has an expected output file, create a JUnit test case, such as:
```java
@Test
public void concurrentHashMultisetTest() throws Exception {
  test("com.google.common.collect.ConcurrentHashMultiset", 0.818, 0.692);
}
```


## Code style

The source code of this project follows the
[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html). The
style of the code is automatically checked by a Git pre-commit hook. Also, the
hook prevents any commits of files containing trailing spaces. The hook is
automatically installed as soon as any Gradle task is executed.

If a commit fails due to improper formatting in a source file, you can format your code
according to the style guide using the following command:

	python run-google-java-format.py [file1 file2 ...]

<!--
LocalWords:  ARGS shadowJar Toradocu's org toradocu gradle JSON java dir src Foo json AbstractPrecisionRecallTestSuite concurrentHashMultisetTest TestCaseStats assertThat getPrecision closeTo getRecall pre google py file1 file2
-->
