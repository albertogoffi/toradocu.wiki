## Precision/Recall test suite
When you modify Toradocu is important to check the effect of the change
measuring its impact on the precision/recall.
Toradocu already includes an automatic way to compute its precision and recall,
given a target class and the expected output (the expected output is a text
file.) Two examples are the test suites:
* `src/test/java/org/toradocu/PrecisionRecallGuava19.java`
* `src/test/java/org/toradocu/PrecisionRecallCommonsCollections4.java`

Expected output is specified in text files, where each line has the following format:  
`<Javadoc signature> throws <Javadoc @throws exception comment> ==> [<expected boolean condition>]`  
Examples can be found in:
* `src/test/resources/Guava-19`
* `src/test/resources/CommonsCollections-4.1`

To run a test suite use the command:
`./gradlew test --tests org.toradocu.<test suite name>`  
Example: `./gradlew test --tests org.toradocu.PrecisionRecallGuava19`

Precision and recall will be printed on the standard output.

## Toradocu Dependencies
* `lib/tools-jdk1.8.0_72.jar`: the custom doclet depends on this jar that is
  part of the standard JDK distribution (original name: tools.jar).
  Other dependencies are listed in `build.gradle` and are automatically
  downloaded during the building process.

## Get the standard doclet source code
1. Download the source code from
   [here](http://hg.openjdk.java.net/jdk8/jdk8/langtools/tags)
   2. Standard doclet is in `/src/share/classes/com/sun/tools/doclets/`
   3. Change package declarations with the command:
      ``perl -pi -e 's/com.sun.tools.doclets/org.newpackge/g' `find . -name
      “*.java”` ``