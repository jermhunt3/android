# Changelog


## 2019-05-16
- Remove the feature flag now that the feature is fully rolled out

## 2019-05-16
- Clean up the test fixtures and move shared data to a single file

## 2019-06-03
- Bump the library version and pin the dependency in requirements

## 2019-06-07
- Handle the redirect response and follow it to get the final resource

## 2019-06-13
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2019-06-17
- Refactor utils to use a single source of truth for default values

## 2019-06-19
- Support environment-specific overrides via separate config files

## 2019-06-19
- Improve the setup script to check for required tools before running

## 2019-06-19
- Implement a simple health check endpoint for the load balancer

## 2019-06-21
- Adjust the pool size to match the actual concurrency we need

## 2019-06-23
- Clean up unused imports and fix formatting to match the project style guide

## 2019-06-27
- Implement a small in-memory cache for the config to avoid re-reading

## 2019-07-07
- Simplify the validation flow by reusing the same schema

## 2019-07-17
- Support passing secrets via a separate file for security

## 2019-07-17
- Add validation for the config schema before applying settings

## 2019-07-19
- Add a note in the README about the breaking change in 2.0

## 2019-07-19
- Improve the error recovery when the database connection is lost

## 2019-07-25
- Clean up the TODO comments that were already addressed

## 2019-07-25
- Implement proper backoff with jitter for the retry logic

## 2019-07-29
- Implement fallback to default value when config key is missing

## 2019-07-29
- Add integration tests for the new export endpoint

## 2019-08-06
- Fix the encoding issue when reading config files with non-ASCII

## 2019-08-20
- Update documentation to reflect the new API and usage examples

## 2019-08-28
- Add integration test that covers the full flow from request to response

## 2019-08-28
- Support config reload without restart via SIGHUP or file watch

## 2019-08-30
- Update dependencies and resolve compatibility warning from pytest

## 2019-09-11
- Correct the docstring to match the actual behavior of the function

## 2019-09-11
- Clean up the formatting and run the linter on the changed files

## 2019-09-13
- Remove the feature flag now that the feature is fully rolled out

## 2019-09-13
- Refactor the data layer to separate read and write paths

## 2019-09-19
- Clean up the commented-out code that was left from debugging

## 2019-09-21
- Adjust default timeout value to prevent premature connection drops

## 2019-09-25
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2019-10-07
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2019-10-07
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2019-10-11
- Refactor exports so the public API is clearer and easier to use

## 2019-10-11
- Support both YAML and JSON config formats for flexibility

## 2019-10-15
- Correct the logic that determined whether to use cache or not

## 2019-10-15
- Support custom headers in the client for API key or auth tokens

## 2019-10-23
- Improve logging so we can trace requests through the pipeline in production

## 2019-10-25
- Adjust the batch size to reduce memory usage on large inputs

## 2019-10-31
- Update documentation to reflect the new API and usage examples

## 2019-10-31
- Remove the feature flag now that the feature is fully rolled out

## 2019-11-04
- Correct the docstring to match the actual behavior of the function

## 2019-11-06
- Support config reload without restart via SIGHUP or file watch

## 2019-11-06
- Correct the logic that determined whether to use cache or not

## 2019-11-12
- Support config reload without restart via SIGHUP or file watch

## 2019-11-16
- Clean up the commented-out code that was left from debugging

## 2019-11-18
- Support both relative and absolute paths for the config file

## 2019-11-18
- Correct the docstring to match the actual behavior of the function

## 2019-11-20
- Clean up the test fixtures and move shared data to a single file

## 2019-11-20
- Implement fallback to default value when config key is missing

## 2019-11-26
- Handle missing optional field in the response without raising

## 2019-11-26
- Handle connection reset by the peer without crashing the worker

## 2019-11-28
- Implement proper backoff with jitter for the retry logic

## 2019-11-28
- Clean up the test fixtures and move shared data to a single file

## 2019-11-28
- Handle missing optional field in the response without raising

## 2019-12-02
- Bump version to 1.2.0 and add changelog entry for the new features

## 2019-12-10
- Correct the timestamp format to use ISO 8601 for consistency

## 2019-12-12
- Simplify the main loop by extracting request handling into a dedicated function

## 2019-12-12
- Adjust the threshold so we only log when it's actually an issue

## 2019-12-18
- Fix incorrect type hint that was causing mypy to fail in CI

## 2019-12-18
- Support passing options through the config file as well as CLI

## 2019-12-24
- Correct the default path used when no config file is specified

## 2019-12-24
- Clean up debug print statements before the release

## 2020-01-01
- Support both relative and absolute paths for the config file

## 2020-01-11
- Handle the duplicate key case by merging the values instead of failing

## 2020-01-11
- Bump the CI image to use the latest stable runner version

## 2020-01-13
- Correct the default so it matches what the documentation says

## 2020-01-15
- Refactor the client to use async context manager for the session

## 2020-01-15
- Remove hardcoded credentials and move to env-based configuration

## 2020-01-15
- Remove the feature flag now that the feature is fully rolled out

## 2020-01-17
- Handle timeout gracefully and return a clear error to the caller

## 2020-01-31
- Add a small delay between retries to avoid thundering herd

## 2020-02-04
- Adjust the default concurrency limit based on load test results

## 2020-02-06
- Support passing options through the config file as well as CLI

## 2020-02-12
- Remove deprecated CLI flag and update docs to use the new option

## 2020-02-14
- Handle timeout gracefully and return a clear error to the caller

## 2020-02-18
- Refactor utils to use a single source of truth for default values

## 2020-02-18
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2020-02-20
- Clean up the test fixtures and move shared data to a single file

## 2020-02-28
- Bump the tool version and update the pre-commit hook config

## 2020-02-28
- Implement request ID propagation for better tracing across services

## 2020-03-03
- Refactor the parser to use a proper state machine instead of regex

## 2020-03-03
- Remove the unused parameter that was left from an old refactor

## 2020-03-05
- Bump the library version and pin the dependency in requirements

## 2017-05-25
- Fix the memory leak in the long-running worker process

## 2017-05-29
- Clean up unused imports and fix formatting to match the project style guide

## 2017-06-02
- Remove redundant check that was already covered by the validator

## 2017-06-02
- Remove the feature flag now that the feature is fully rolled out

## 2017-06-08
- Remove hardcoded credentials and move to env-based configuration

## 2017-06-12
- Clean up the commented-out code that was left from debugging

## 2017-06-16
- Refactor config loading into a separate module for better testability

## 2017-06-22
- Clean up duplicate logic between the sync and async code paths

## 2017-06-22
- Refactor the main entry point to make it easier to test

## 2017-06-24
- Correct the formula used for calculating the backoff delay

## 2017-06-26
- Adjust the default concurrency limit based on load test results

## 2017-06-28
- Fix the ordering of middleware so auth runs before the handler

## 2017-06-30
- Support custom headers in the client for API key or auth tokens

## 2017-06-30
- Support both YAML and JSON config formats for flexibility

## 2017-07-04
- Update dependencies and resolve compatibility warning from pytest

## 2017-07-04
- Improve test coverage for the helpers module to above 90%

## 2017-07-06
- Clean up the deprecated alias and point callers to the new name

## 2017-07-08
- Handle edge case when the response body is empty but status is 200

## 2017-07-10
- Support both YAML and JSON config formats for flexibility

## 2017-07-10
- Add a note in the README about the breaking change in 2.0

## 2017-07-12
- Implement request ID propagation for better tracing across services

## 2017-07-14
- Simplify the validation flow by reusing the same schema

## 2017-07-14
- Add integration tests for the new export endpoint

## 2017-07-14
- Fix the test that was flaky due to reliance on system time

## 2017-07-20
- Update the license file and add the new third-party notices

## 2017-07-24
- Adjust buffer size for the stream reader to reduce memory usage

## 2017-07-24
- Refactor utils to use a single source of truth for default values

## 2017-07-24
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2017-07-26
- Simplify the validation flow by reusing the same schema

## 2017-07-26
- Refactor config loading into a separate module for better testability

## 2017-08-01
- Simplify the build script by using the same steps for dev and prod

## 2017-08-03
- Remove obsolete workaround now that the upstream bug is fixed

## 2017-08-11
- Correct the formula used for calculating the backoff delay

## 2017-08-11
- Simplify the config merge logic so overrides are predictable

## 2017-08-15
- Implement a simple metrics endpoint for Prometheus scraping

## 2017-08-15
- Implement proper backoff with jitter for the retry logic

## 2017-08-31
- Fix incorrect type hint that was causing mypy to fail in CI

## 2017-08-31
- Simplify the validation flow by reusing the same schema

## 2017-09-04
- Implement proper backoff with jitter for the retry logic

## 2017-09-04
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2017-09-10
- Handle the case when the external service returns an empty list

## 2017-09-28
- Support optional config file path via env var for easier deployment

## 2017-10-04
- Support both YAML and JSON config formats for flexibility

## 2017-10-06
- Remove deprecated CLI flag and update docs to use the new option

## 2017-10-06
- Update README with installation steps and environment variable documentation

## 2017-10-06
- Remove the unused parameter that was left from an old refactor

## 2017-10-06
- Clean up the deprecated alias and point callers to the new name

## 2017-10-10
- Adjust buffer size for the stream reader to reduce memory usage

## 2017-10-16
- Handle connection reset by the peer without crashing the worker

## 2017-10-16
- Improve test coverage for the helpers module to above 90%

## 2017-10-26
- Clean up unused imports and fix formatting to match the project style guide

## 2017-11-01
- Implement proper cleanup of resources when the process receives SIGTERM

## 2017-11-13
- Improve the startup time by lazy-loading the heavy modules

## 2017-11-15
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2017-11-17
- Remove the temporary debug endpoint before the release

## 2017-11-17
- Implement proper cleanup of resources when the process receives SIGTERM

## 2017-11-19
- Refactor the main entry point to make it easier to test

## 2017-11-21
- Handle timeout gracefully and return a clear error to the caller

## 2017-11-21
- Remove the unused parameter that was left from an old refactor

## 2017-11-23
- Bump version to 1.2.0 and add changelog entry for the new features

## 2017-11-29
- Add integration tests for the new export endpoint

## 2017-12-01
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2017-12-05
- Remove the temporary debug endpoint before the release

## 2017-12-05
- Support custom headers in the client for API key or auth tokens

## 2017-12-07
- Refactor config loading into a separate module for better testability

## 2017-12-07
- Refactor config loading into a separate module for better testability

## 2017-12-13
- Handle the case when the config file exists but is not readable

## 2017-12-17
- Remove the unused parameter that was left from an old refactor

## 2017-12-19
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2017-12-21
- Clean up unused imports and fix formatting to match the project style guide

## 2018-01-10
- Implement a small in-memory cache for the config to avoid re-reading

## 2018-01-16
- Support custom headers in the client for API key or auth tokens

## 2018-01-18
- Remove the deprecated wrapper and use the library API directly

## 2018-01-18
- Simplify the main loop by extracting request handling into a dedicated function

## 2018-01-30
- Handle connection reset by the peer without crashing the worker

## 2018-01-30
- Adjust the queue size to prevent drops under burst traffic

## 2018-02-05
- Handle missing optional field in the response without raising

## 2018-02-07
- Bump version to 1.2.0 and add changelog entry for the new features

## 2018-02-15
- Implement a simple health check endpoint for the load balancer

## 2018-02-15
- Adjust buffer size for the stream reader to reduce memory usage

## 2018-02-17
- Refactor utils to use a single source of truth for default values

## 2018-02-19
- Improve the startup time by lazy-loading the heavy modules

## 2018-02-21
- Correct the timestamp format to use ISO 8601 for consistency

## 2018-02-21
- Clean up debug print statements before the release

## 2018-02-21
- Update the deployment docs with the new environment variables

## 2018-02-25
- Support config reload without restart via SIGHUP or file watch

## 2018-02-27
- Adjust the default concurrency limit based on load test results
