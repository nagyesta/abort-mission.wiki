Detailed telemetry is one of the benefits coming from the 2.x.x release. Thanks to the data collected during each run, we can generate a nice report in the end, detailing how the execution went. This can help with fine-tuning the matcher and evaluator configurations, identification of which dependency was failing during the run, etc.

In order to let you get the most out of this tool, let us go through the contents of the report one by one.

## The template

![Since v2.1.0](https://img.shields.io/badge/Since-2.1.0-blue)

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