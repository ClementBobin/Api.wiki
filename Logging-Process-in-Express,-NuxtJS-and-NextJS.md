# Logging Process in Express Application with Winston

This documentation provides an overview of the logging process in an Express application using the Winston logger. The logger is configured to log HTTP requests and responses, with support for custom log levels, colors, and daily log rotation.

## Environment Variables

The application uses the following environment variables, which should be defined in a `.env` file:

- `LOG_DIRECTORY`: Directory where log files will be stored (default: `./logs`).
- `ENVIRONMENT`: Application environment (e.g., `development`, `production`).
- `KEEP_LOGS_FOR`: Duration to keep log files (default: `90d`).
- `KEEP_LOGS_IN_PROD`: Whether to keep logs in production (default: `true`).
- `LOG_LEVEL`: Log level (default: `info`).
- `DATE_PATTERNS`: Date pattern for log file rotation (default: `YYYY-MM-DD`).
- `DATE_FORMAT`: Date format for log entries (default: `YYYY-MM-DD HH:mm:ss`).
- `UNIX_FORMAT`: Whether to include Unix timestamp in log entries (default: `true`).
- `LOG_TO_FILE`: Whether to log to files (default: `true`).
- `LOG_TO_CONSOLE`: Whether to log to the console (default: `true`).

## Logger Configuration

The logger is configured using the `winston` library with custom log levels and colors. It supports logging to both the console and files, with daily log rotation.

### Custom Log Levels and Colors

The custom log levels and colors are defined as follows:

- `trace`: White
- `debug`: Green
- `info`: Green
- `warn`: Yellow
- `crit`: Red
- `fatal`: Red

### Logger Instance

A logger instance is created with the custom log levels and colors. The logger is configured to log to the console and files based on the environment variables.

### Console Transport

If `LOG_TO_CONSOLE` is set to `true`, the logger will log to the console with the specified log level and format. The format includes colorization, timestamp, and Unix timestamp (if enabled).

### File Transport

If `LOG_TO_FILE` is set to `true` and the application is not in production with `KEEP_LOGS_IN_PROD` set to `false`, the logger will log to files with daily rotation. The log files are stored in the directory specified by `LOG_DIRECTORY`, with the filename pattern and date format specified by the environment variables.

### Custom Logger Methods

The logger includes custom methods for logging request start and end, handling errors, and tracking operation time.

#### `routeStart(req)`

Logs the start of a request, including the request method, URL, and headers. Returns a unique request ID.

#### `routeEnd(req, res, id, durationInMs)`

Logs the end of a request, including the status code, request ID, duration, and response headers.

#### `logWithErrorHandling(level, msg)`

Logs a message with error handling. If the message is an error, logs the stack trace.

#### `trackOperationTime(operation, operationName)`

Tracks the time taken for an operation and logs the duration with the file and function name where the operation was called.

## How to Call the Logger

To use the logger in your Express application, you can call the custom methods provided by the logger instance:

- To log the start of a request: `const requestId = logger.routeStart(req);`
- To log the end of a request: `logger.routeEnd(req, res, requestId, durationInMs);`
- To log a message with error handling: `logger.logWithErrorHandling(level, msg);`
- To track the time taken for an operation: `await logger.trackOperationTime(operation, operationName);`
To log any other use: `app.logger.info(message)`

You can also specify the log level and pass an object with additional information:

- To log with a specific level: `app.logger.crit({ message: 'This is a debug message' });`
- To log an object: `app.logger.debug({ message: 'User logged in', userId: 12345 });`

These methods ensure that your logging is consistent and includes all necessary information for debugging and monitoring your application.
