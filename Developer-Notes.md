## Building Toradocu

To compile Toradocu, run the command: `./gradlew shadowJar`
This will create the file `build/libs/toradocu-1.0-all.jar`.
Notice that building Toradocu requires Java JDK 1.8+.


### Faster build times

It takes a long time to compile Toradocu with the command `./gradlew
shadowJar`, largely because of the time to create the massive final
.jar file. It is much faster to run `./gradlew jar` to create file
`build/libs/toradocu-1.0.jar`.

Then, you need to slightly change the way that you run Toradocu:

```java -cp toradocu-1.0.jar:toradocu-1.0-all.jar org.toradocu.Toradocu ARGS```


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

will create the file ```actual.json``` containing the actual output from the condition translator. A copy of this file can be altered to form the expected output file.

To make this easier, when the ```--condition-translator-output``` option is used, Toradocu will also print (to standard output) the line numbers of all lines that may have to be modified within the actual output file in order to form the expected output file.

Toradocu has a regression test suite that confirms that Toradocu
achieves a given precision and recall.  It runs on a subset of several Java
libraries; see files at the top level of `src/test/java/org/toradocu/` for details.

The expected output is specified in a JSON file
`<qualified_class_name>_expected.json`, one for each target
class analyzed with Toradocu. The qualified class name is the
same value you use for the option `--target-class`.

To see the structure of an expected output file, you can look at the expected
output files contained in the directory `src/test/resources/`.


## Code style

The source code of this project follows the
[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html). The
style of the code is automatically checked by a Git pre-commit hook. Also, the
hook prevents any commits of files containing trailing spaces. The hook is
automatically installed as soon as any Gradle task is executed.

If a commit fails due to improper formatting in a source file, you can format your code
according to the style guide using the following command:

	python run-google-java-format.py [file1 file2 ...]
