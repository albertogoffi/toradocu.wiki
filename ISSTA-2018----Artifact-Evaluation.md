# IMPORTANT NOTE

The ISSTA submission calls our technique `JDoctor` to keep our identity confidential. The artifact instead uses the real name of the project, `Toradocu`. What we refer to as `OldToradocu` in this document is what in the paper submission we call `Toradocu` instead, and in essence it is the status of the project at the ISSTA 2016 paper.

# System Requirements

Toradocu requires `Java JDK 1.8` and `Python 2.7+`. 
It has been tested on Ubuntu and macOS.

**NOTE**: When you build `Toradocu` for the first time the build file will download the `Glove` models from our repository. This will take some time, as the models contain approximately 1GB of information.

# Reproduce accuracy experiment 
 
These steps will run the experiments described in Section 5, and will produce Table 2 in the paper.

1. Clone `Toradocu` and move to its folder:
   ```
   git clone https://github.com/albertogoffi/toradocu.git
   cd toradocu
   ```
2. Run experiments with `Toradocu` and produce its result file:
   ```
   ./stats/precision_recall_summary.sh toradocu_semantics
   ```
   This takes about 16 minutes and creates file `results_semantics.csv`.

3. Run experiments with `@tComment` and produce its result file:
   ```
   ./stats/precision_recall_summary.sh tcomment
   ```
   This takes about 5 minutes and creates file `results_tcomment.csv`.
   Some of the tests fail, this is expected and does not alter precision/recall numbers. **TODO Can we remove failing assertions??**

<!-- 4. Run experiments with `Toradocu` without its semantic-matching component and produce its result file: **TODO we do not have this in the paper though. Remove it?**
   ```
   git checkout master
   ./stats/precision_recall_summary.sh toradocu
   ```
   This takes about 13 minutes and creates file `results.csv`.
   Some of the tests fail, this is expected and does not alter precision/recall numbers. **TODO Fix assertions**
-->
4. Run experiments with `OldToradocu` and produce its result file:
   ```
   git checkout version0.1
   ./precision_recall_summary.sh
   mv results.csv results_toradocu-0.1.csv
   ```
   This takes about 4.5 minutes and creates file `results_toradocu.csv`. **TODO This is incoherent according to the mv command. Anyway if we rename the result file it must be changed also in latex script**


Once all the CSV files with results are created, in the Toradocu folder run the command:
```
./stats/latex.sh paper
```
You can inspect file `accuracy-table.tex` in the `latex` folder to see the results of Table 2 of the paper.

P.S. Notice that OldToradocu and tComment have slightly different precision/recall values according to what we reported in our submission. We found a minor bug in our older script, we will update the results in the preparation of the camera ready.

# Reproduce Randoop and Randoop+Toradocu experiments
These instructions would allow you to reproduce the results reported in Section 6. However, keep in mind that it took us **several weeks of manual effort** to produce the results. We provide links to our repositories mainly for you to assess how we ran the evaluation process:

https://gitlab.cs.washington.edu/randoop/toradocu-manual-evaluation-may-2017.git

A much easier way to verify how the integration between `Randoop` and `Toradocu` works is to run the tools on a toy example:

https://github.com/ariannab/toyproject.git


# Running `Toradocu` on any class

You may wish to try Toradocu on a particular class you desire. In order to do so, you need to build the fat jar.

Clone the master branch of the Toradocu repository if you didn't already:
```
git clone https://github.com/albertogoffi/toradocu.git 
```

and build the jar using gradle:
```
cd toradocu
./gradlew shadowJar
```
This will create a jar containing `Toradocu` and all its dependencies in `toradocu/build/libs/toradocu-1.0-all.jar`. 

**TODO add command to execute Toradocu**
