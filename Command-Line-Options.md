# Toradocu Command Line Options
Options marked with an asterisk (`*`) are mandatory.

## General Options
| Option | Description |
| :--- | --- |
| `--target-class` * | Fully-qualified name of the class for which Toradocu has to generate test oracles. |
| `--source-dir` * | Directory containing source files of the system under test (the system that includes the target class). |
| `--class-dir` * | Directory containing binary files of the system under test (the system that includes the target class). |
| `--stats-file` | File path where to save Toradocu statistics in CSV format. |
| `--help` `-h` | Print the list of available options. |
| `--debug` | Enable fine-grained logging. |

## Javadoc Extractor Options
| Option | Description |
| :--- | --- |
| `--javadoc-extractor-output` | File path where to save the Javadoc extractor output in JSON format. |
| `-J` | Toradocu relies on the `javadoc` tool to extract Javadoc comments from the source code. All the [options](http://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html#CHDFDACB) of the `javadoc` tool can be used with Toradocu. Each option must be preceded by `-J`. For example, to use the `javadoc` option `-noindex` execute Toradocu with the option `-J-noindex`. |

## Condition Translator Options

## Oracle Generator Options
