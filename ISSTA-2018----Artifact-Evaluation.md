# IMPORTANT NOTE

For anonymity, the ISSTA submission calls our technique `JDoctor`. The artifact instead uses the real name of the project, `Toradocu`.
This document uses `OldToradocu` for what the paper calls `Toradocu` instead, which is the status of the project asof the ISSTA 2016 paper.

# System Requirements

Toradocu requires `Java JDK 1.8` and `Python 2.7+`. 
It has been tested on Ubuntu and macOS.

# Building Toradocu

Clone the `Toradocu` repository and build the fat jar with gradle:
```
git clone https://github.com/albertogoffi/toradocu.git 
cd toradocu
./gradlew shadowJar
``` 
This creates a jar containing `Toradocu` and all its dependencies in `toradocu/build/libs/toradocu-1.0-all.jar`.

**NOTE**: _When you build `Toradocu` for the first time the build file will download the `Glove` models from our repository. This will take some time, as the models contain approximately 1GB of information._

# Reproduce accuracy experiment 
 
These steps run the experiments described in Section 5, and produce Table 2 in the paper.

Run these commands in the `toradocu` folder.

1. Run experiments with `Toradocu` and produce its result file:
   ```
   ./stats/precision_recall_summary.sh toradocu_semantics
   ```
   This takes about 16 minutes and creates file `results_semantics.csv`.

2. Run experiments with `@tComment` and produce its result file:
   ```
   ./stats/precision_recall_summary.sh tcomment
   ```
   This takes about 5 minutes and creates file `results_tcomment.csv`.
   Some of the tests fail, which is expected since tComment test suite oracles are the same of Toradocu. _This does not alter precision/recall numbers._ 

<!-- 3. Run experiments with `Toradocu` without its semantic-matching component and produce its result file: **TODO we do not have this in the paper though. Remove it?**
   ```
   git checkout master
   ./stats/precision_recall_summary.sh toradocu
   ```
   This takes about 13 minutes and creates file `results.csv`.
   Some of the tests fail, this is expected and does not alter precision/recall numbers. **TODO Fix assertions**
-->
3. Run experiments with `OldToradocu`, produce its result file, and return to the master branch:
   ```
   git checkout version0.1
   ./precision_recall_summary.sh
   git checkout master
   ```
   This takes about 4.5 minutes and creates file `results_toradocu-1.0.csv`. 

Once all the CSV files with results are created, run the script that produces the result table:
```
./stats/latex.sh paper
```
If you are asked whether to replace the fat jar, answer `no`.

Once completed, you can inspect file `accuracy-table.tex` in the `latex` folder to see the results of Table 2 of the paper.

**Note:**  _OldToradocu has slightly worse precision and recall than what we reported in our submission. We found a minor bug in our older script. We will update the results in the preparation of the camera ready._

# Reproduce Randoop and Randoop+Toradocu experiments
These instructions would allow you to reproduce the results reported in Section 6. However, keep in mind that it took us **several weeks of manual effort** to produce the results. We provide links to our repositories mainly for you to assess how we ran the evaluation process:

https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018.git

The repository has a branch for each project under test. In the evaluation folder, you find the `randoop-only` and `randoop-toradocu` directories. Here we have a folder for each test case generated, and each of them is explained in the evaluation-log. You will notice that for each test case we have the label `true-failure` or `false-alarm`, and under the error we explain the reason for the label. 

These are the direct link to all the tests and related logs:

**Commons-Collections**
* [randoop-only](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/commons-collections/commons-collections/evaluation/phase4)
* [randoop+toradocu](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/commons-collections/commons-collections/evaluation/phase3)

**Commons-Math**
* [randoop-only](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/commons-math/commons-math/evaluation/phase1)
* [randoop+toradocu](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/blob/commons-math/commons-math/evaluation/phase2)

**Guava**
* [randoop-only](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/guava/guava/evaluation/phase2)
* [randoop+toradocu](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/guava/guava/evaluation/phase4)

**Plume**
* [randoop-only](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/plume-lib/plume-lib/evaluation/phase1)
* [randoop+toradocu](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/plume-lib/plume-lib/evaluation/phase2)

**JGrapht**
* [randoop-only](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/jgrapht/jgrapht/evaluation/phase2)
* [randoop+toradocu](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/jgrapht/jgrapht/evaluation/phase3)

**Graphstream**
* [randoop-only](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/graphstream/graphstream/evaluation/phase1)
* [randoop+toradocu](https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-feb-2018/tree/graphstream/graphstream/evaluation/phase2)

The table in section 6 of the paper is inferred by  manually comparing the logs. To help ourselves, we add more labels: the `toradocu` label tells whether the test case was generated thanks to Toradocu's specifications, while `seen-already` means we already saw the test case during `randoop-only` experiment. 

_Notice that between the ISSTA submission and the camera-ready deadline both Toradocu and Randoop improved a lot, as well as our experimental setup. In particular, Toradocu used to produce many false positives that were influencing Randoop results (especially project Commons-Math). For example, now Toradocu includes a compiler, so it cannot produce uncompilable specifications anymore. We thus re-run the experiments in a more careful way, and the new results will be included in section 6 of the camera-ready._

## Error-revealing test cases generated with Randoop+Toradocu
While Toradocu couldn't help much on projects with scarce documentation such JGraphT or Graphstream, it helped finding errors in very well-documented project such as Guava and Commons-Collections. You find them in the `evaluation-log` files (following the links listed above), looking for the `toradocu` label.

## Toy example
A much easier way to verify how the integration between `Randoop` and `Toradocu` works is to run the tools on a toy example:

https://github.com/ariannab/toyproject.git


# Running Toradocu on any class

First, follow the instructions for building Toradocu if you haven't already.

To run Toradocu on a class `MyClass` of a certain `project`:
```
java -jar toradocu-1.0-all.jar \
   --target-class mypackage.MyClass \
   --source-dir project/src \
   --class-dir project/bin 
```

For example:
```
java -jar build/libs/toradocu-1.0-all.jar \
--target-class org.apache.commons.collections4.map.LRUMap \
--source-dir src/test/resources/src/commons-collections4-4.1-src/src/main/java \
--class-dir src/test/resources/bin/commons-collections4-4.1.jar
```

The terminal shows the output in a few seconds. It is formatted as JSON and 
contains the produced conditions for every method in the class. For each
category of tag the method's Javadoc declares (throwsTags, paramTags, returnTag)
you find the comment (field "comment") and the related translation produced by 
`Toradocu` (field "condition").
