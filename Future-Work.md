This page reports the future directions to improve Toradocu.

### New Features
* Exploit information in @return tags.
* Exploit information in @param and Javadoc text blocks to extract preconditions.

### New Applications
* Can automatic test case generators benefit from the knowledge that Toradocu extracts to guide their input generation? 

### Generalizability
* Extend the experimental evaluation applying Toradocu on more (and different) case studies.
  This could be done with a study with people evaluating the output of Toradocu, 
  or anyway proving an expected output to use as a reference for Toradocu.

### Semantics of Natural Language
Currently the identified predicates are translated into Java code by string matching and heuristics.
This is good, but not general. List of tasks:
* Study the _variablity_ of the documentation: How many different predicates are there? What is their frequency? 
  And how many are not correctly handled by Toradocu?
* Generalize the string matching. Possible directions are the use of patterns instead of exact matching and NER.
* Push the generalization even further: is it possible to use machine learning/AI techniques to translate predicates
  into Java code? Since we have code with documentation and tests with assertions, we could try "to learn" from it.

### Output
* Better handling of partially translated conditions: safe choice would be ignore the condition altogether. Another option is to keep the translated part if it is a sub-condition of a disjunction.
* Currently Toradocu modifies test cases' bytecode. This is not optimal because developers cannot read test cases with the assertions added by Toradocu. What we would like to have is source code. Ways to get this: integration with a test case generator to directly output the test case with the assertions; source to source transformation.
* Source code output also leads to a better test case classification (pass/fail). For example, currently Toradocu does not make a test case fail if a documented exception is thrown when it should not. Test case should fail because of the exception but it is not guaranteed by Toradocu.

