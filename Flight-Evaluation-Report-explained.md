> WORK IN PROGRESS, please come back later

The 4.x.x release added a new level of detail in the telemetry data collected during test execution. Thanks to these enhancements, the report can contain the following details about each run:

- launchId - A unique identifier of each launch
- start time
- end time
- class name - The name of the class or feature file which was launched
- method name - The name of the method or scenario launched
- stage name - An indicator, whether the launch was a countdown (test instance preparation) or mission (actual test execution)
- thread name - The name of the Java thread used for running the test
- matchers - The Abort-Mission matchers matching to the run
- result - The result of the launch (success, failure, aborted, suppressed)
- display name - The name of the launch using the display name notation of the test runner (e.g. the name used by Jupiter, Cucumber or others)
- exception class - The type of the exception thrown if the launch ended with an exception
- exception message - The message of the aforementioned exception if there was any
- exception stack trace - The stack trace entries of the exception if there was any, filtered based on the global configuration

This can help with fine-tuning the matcher and evaluator configurations, identification of which dependency was failing during the run, as well as let you see what your tests were doing and when. This can help with identification of issues related to poor test case isolation or simply help you understand which actions contributed to the test failures you are facing.

In order to let you get the most out of this tool, let us go through the contents of the report one by one.

## The template

![Since v4.0.0](https://img.shields.io/badge/Since-2.1.0-blue)

![Flight evaluation report described](https://github.com/nagyesta/abort-mission/raw/wiki_assets/.github/assets/flight-evaluation-report-description.png)

## The sections

| Section name                           | Description                                                                                                         |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Header                                 | Contains timing related information, like when did the first countdown start and when did the last test complete    |
| Class view - collapsed                 | Contains only the vital summary of a class                                                                          |
| Class view - expanded                  | Contains detailed information about a class                                                                         |
| Class name                             | The name of an individual test class. Can be used to collapse/expand the class view                                 |
| Relevant matchers                      | Lists all of the matchers which were used/matched during the execution of the test class/method it belongs to       |
| Class summary                          | Shows the class level summary when the class view is expanded                                                       |
| Method name                            | The name of a single test method, can be used to show/hide additional information about the relevant matchers       |       
| Method stats                           | Contains aggregated statistics about all of the execution attempts for a given test method                          |
| Post-processing stats                  | Contains aggregated statistics about all post-processing attempts related to a given class                          |
| Execution count                        | The number of times countdown or mission executions happened in the scope of the entry represented by the given row | 
| Total time spent                       | The total time spent with countdown or mission execution in the scope of the entry represented by the given row     | 
| Min duration                           | The shortest duration measured for a single countdown or mission execution in the scope of the entry                | 
| Average duration                       | The average duration measured for countdown or mission executions in the scope of the entry                         | 
| Max duration                           | The longest duration measured for a single countdown or mission execution in the scope of the entry                 | 
| Success                                | The number of successful countdown or mission executions in the scope of the entry                                  | 
| Failure                                | The number of failed countdown or mission executions in the scope of the entry                                      | 
| Abort                                  | The number of aborted countdown or mission executions in the scope of the entry                                     | 
| Suppressed                             | The number of countdown or mission executions in the scope of the entry when the abort was suppressed               |
| Class post-processing totals           | The combined statistics of all of the class post-processing attempts captured                                       |
| Test execution totals                  | The combined statistics of all test execution attempts captured                                                     |
| Post-processing and execution together | The combined statistics of the class and test method level information                                              |

## An example with the test data

![Since v2.1.0](https://img.shields.io/badge/Since-2.1.0-blue)

![Flight evaluation report example](https://github.com/nagyesta/abort-mission/raw/wiki_assets/.github/assets/example-abort-mission-report.png) 