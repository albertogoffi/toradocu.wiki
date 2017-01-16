This page suggests the future directions to improve Toradocu.

### Tasks list
A GitHub Projects record of who is doing what appears at
https://github.com/albertogoffi/toradocu/projects/1

### New features
* Exploit information in @return tags to extract postconditions. Question: how
  often are there predicates expressed in @return tags?
  As a first step before committing to this part of the project,
  examine every @return tag in our entire test suite, count them, and
  classify them.  A coarse classification would be:
   * Toradocu could create an assertion, perhaps requiring minor
     enhancements to Toradocu.
   * A human could create an assertion.
   * It seems difficult for a human to create an assertion.
  A finer classification might be useful too, such as grouping together
  @return tags that would require similar enhancements to Toradocu.
  (Classification assigned to Sergio.)
* Exploit information in @param to extract preconditions.
  As a first step, do the same counting and classification as for @return tags.
  (Classification assigned to Sergio.)
* Exploit information in inline Java comments.
  As a first step, do the same counting and classification as for @return tags.
  (Classification assigned to Sergio.)
* Exploit information in Javadoc text blocks (above the @param, @return, and
  @throws clauses), for all purposes.
* Check the behavioral subtyping. Looking at the Javadoc comments, make sure
  that a subtype's method widens the constraint that the same method has in the
  supertype.

### New applications
* Can automatic test case generators benefit from the knowledge that Toradocu extracts to guide their input generation? To evaluate this, integrate Toradocu with Randoop. (Assigned to AJ / Time Estimate: 3-4 Weeks.)

### Generalizability
* Extend the experimental evaluation by applying Toradocu to more (and
  different) classes. What are the more problematic components of Toradocu? Why
  do translations fail? Because of the subject matching, the predicate matching,
  or other?
* Consider doing a user study with people evaluating the output of
  Toradocu. If we do this, we would want to state clear research questions
  that can only be answered via a user study.

### Handling more predicates
Currently the identified predicates are translated into Java code by string matching and heuristics.
We should examine predicates that are not correctly handled by Toradocu,
and then extend Toradocu to handle them.
When improving Toradocu, eliminating incorrect output (increasing precision) may be more important to users than adding more output (increasing recall).
* Add patterns that match the unhandled predicates.
* Generalize the string matching.
  Possible directions are the use of patterns instead of exact matching and NER.
  Also, consider the use of stemming and lemmatization.
  Also, consider to use different weights for different Java code elements.
  For example, this could help in case a subject matches different Java code elements.
* Push the generalization even further: is it possible to use machine
  learning/AI techniques to translate predicates into Java code? Since we have
  code with documentation and tests with assertions, we could try "to learn"
  from it.
* Better handling of partially translated conditions.  A safe choice would be
  ignore the condition altogether. Another option is to keep the translated part
  if it is a sub-condition of a disjunction. Currently, Toradocu test suite
  considers partially translated conditions as completely wrong.

### Candidate code elements for matching
* Toradodu should not permit impure methods to be called in oracles.

### Better subject and predicate matching
* Jointly match the subject and predicate.
  The selection of the predicate depends on the subject.
  Currently, the subject is greedily chosen, and then the predicate is greedily chosen.
  Instead, Toradocu could consider all possible subject + predicate pairs, and
  choose the one with minimum overall edit distance.  (The search can be made
  efficient by using the A* heuristic to ignore subjects whose edit distance
  is worse than some known subject + predicate pair's edit distance.)
* Match against Javadoc in addition to variable names.
  Currently, Toradocu matches the English subject or predicate (extracted from Javadoc) against identifier names, using Levenshtein distance.  Toradocu could also match the subject or predicate against the Javadoc for candidate identifiers.  This could enable more sophisticated NLP matching.
* Currently, Toradocu ignores all the tags embedded in Javadoc comments. Those
  tags can sometimes contain useful information that can be exploited in the
  translation phase. For example, if a word in in a tag {@code} we can assume
  that it has to match a code element with the same name. For a real example,
  take a look at the test case in Toradocu test suite:
  `org.toradocu.PrecisionRecallCommonsMath3.functionUtilsTest()`.
  (Assigned to Alberto.)

### Oracles
* Currently Toradocu modifies test cases' bytecode. This is not optimal because developers cannot read test cases with the assertions added by Toradocu. What we would like to have is source code. Ways to get this: integration with a test case generator to directly output the test case with the assertions; source to source transformation.
* Source code output also leads to a better test case classification (pass/fail). For example, currently Toradocu does not make a test case fail if a documented exception is thrown when it should not. Test case should fail because of the exception but it is not guaranteed by Toradocu.

### Implementation
* Currently a `DocumentedMethod` can be created with inconsistent parameters (e.g., with two parameters with the same index). Also a `DocumentedMethod` can have an empty String as return type even if the `DocumentedMethod` does not represent a constructor. We should add checks (and assertions?) to ensure that a `DocumentedMethod` is built in a correct way.

### Summary
#### Done
Task | Comment
---- |--------
Refactoring | We wrote around 3400 lines of code and 1600 of comments
Extend experiments | Toradocu precision/recall evaluation has been extended
Generalize pattern matching | Better support for inequalities and constants
Improve the extraction of the Java code elements to match | E.g., static methods
Improve distance metric | Toradocu now uses a distance measure that includes word deletions

#### TODO/In progress
Task | Status | ETD | Assigned To
---- |:------:| --- |:-----------:
Release version 1.0 | TODO | 1 week | Alberto
Integration in Radoop | TODO | 4 weeks | AJ
Support for preconditions | TODO | 3 weeks | Sergio?
Support for postconditions | TODO | 3 weeks | Sergio?
Support for conditions on containers' elements | In progress | 2/3 weeks | Alberto
Use of taglets ({@code}) to improve matching | TODO | 1 week | ?