## Building Toradocu

To compile Toradocu, run the command: `./gradlew shadowJar`
This will create the file `build/libs/toradocu-1.0-all.jar`.
Notice that building Toradocu requires Java JDK 1.8+.


## Faster build times

It takes a long time to compile Toradocu with the command `./gradlew
shadowJar`, largely because of the time to create the massive final
.jar file. It is much faster to run `./gradlew jar` to create file
`build/libs/toradocu-1.0.jar`.

Then, you need to slightly change the way that you run Toradocu:

```java -cp toradocu-1.0.jar:toradocu-1.0-all.jar org.toradocu.Toradocu ARGS```


## Precision/Recall test suite

Toradocu has a regression test suite that confirms that Toradocu
achieves a given precision and recall.  It runs on a subset of several Java
libraries; see files at the top level of `src/test/java/org/toradocu/` for details.

The expected output is specified in a JSON file
`<qualified_class_name>_expected.json`, one for each target
class whose comments are analyzed with Toradocu.  The
qualified class name is the same value you use for the option `--target-class`.

To know how to structure an expected output file, you can look at the expected
output files contained in the directory `src/test/resources/`.

To run all the precision/recall tests and print precision and recall values to
standard output, use the command:
```./gradlew test --tests PrecisionRecallTestSuite```.

To run one precision/recall test:
```./gradlew test --tests org.toradocu.<test suite name>```
For example, ```./gradlew test --tests org.toradocu.PrecisionRecallGuava19```.

The precision/recall test suites are also run during `./gradlew build`. This is
primarily to find regression errors during continuous integration.
