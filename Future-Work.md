This page reports the future directions to improve Toradocu.

### New Features
* Exploit information in @return tags.
* Exploit information in @param to extract preconditions.
* Exploit information in Javadoc text blocks, for all purposes.

### New Applications
* Can automatic test case generators benefit from the knowledge that Toradocu extracts to guide their input generation? 

### Generalizability
* Extend the experimental evaluation by applying Toradocu to more (and different) classes. What are the more problematic  
  components of Toradocu? Why translations fail? Because of the subject matching, the predicate matching, or other?
* Consider doing a user study with people evaluating the output of
  Toradocu.  If we do this, we would want to state clear research questions
  that can only be answered via a user study.

### Handling more predicates
Currently the identified predicates are translated into Java code by string matching and heuristics.
We should examine predicates that are not correctly handled by Toradocu,
and then extend Toradocu to handle them
* Adding patterns that match the unhandled predicates.
* What about jointly match subject and predicate? We can consider as correct match subject + predicate with minimum edit 
  distance. 
* Generalize the string matching.
  Possible directions are the use of patterns instead of exact matching and NER.
  Also, consider the use of stemming and lemmatization.
  Also, consider to use different weights for different Java code elements.
  For example, this could help in case a subject matches different Java code elements.
* Push the generalization even further: is it possible to use machine learning/AI techniques to translate predicates
  into Java code? Since we have code with documentation and tests with assertions, we could try "to learn" from it.
* Better handling of partially translated conditions.
  A Safe choice would be ignore the condition altogether. Another option is
  to keep the translated part if it is a sub-condition of a disjunction.

### Oracles
* Currently Toradocu modifies test cases' bytecode. This is not optimal because developers cannot read test cases with the assertions added by Toradocu. What we would like to have is source code. Ways to get this: integration with a test case generator to directly output the test case with the assertions; source to source transformation.
* Source code output also leads to a better test case classification (pass/fail). For example, currently Toradocu does not make a test case fail if a documented exception is thrown when it should not. Test case should fail because of the exception but it is not guaranteed by Toradocu.
* Integrate Toradocu with a test case generator such as Randoop and
  experimentally determine how much better the combined system is.