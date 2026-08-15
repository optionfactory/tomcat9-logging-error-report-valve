# tomcat9-logging-error-report-valve

A logging `ErrorReportValve` for Tomcat. 
This project provides utility classes to enhance Tomcat's error visibility and enforce strict deployment success criteria.

## Features

This project introduces two main components for Tomcat:

* **LoggingErrorReportValve**: A custom valve extending Tomcat's `ErrorReportValve`[cite: 1]. It logs a warning via `java.util.logging.Logger` whenever a request results in an HTTP status code of 400 or higher and includes a `Throwable`[cite: 1]. The log entry captures the HTTP method, request URI, status code, exception class, and exception message[cite: 1].
* **AbortOnDeploymentFailure**: A Tomcat `LifecycleListener`[cite: 1]. It intercepts the `AFTER_START_EVENT` of the Tomcat `Server`[cite: 1]. It checks all nested containers, and if any container fails to reach the `STARTED` state, it aggregates the failures and throws an `IllegalStateException` to abort the server startup[cite: 1].

## Requirements

* **Java**: Version 21
* **Tomcat**: 9, 10, 11

## License

This project is licensed under [The BSD 2-Clause License](https://opensource.org/licenses/BSD-2-Clause)[cite: 1]. 
Developed by Roberto Ferranti at OptionFactory[cite: 1].