# Home Assistant Companion for Android

[![Build Status](https://github.com/home-assistant/android/actions/workflows/onPush.yml/badge.svg)](https://github.com/home-assistant/android/actions/workflows/onPush.yml)
[![E2E Status](https://github.com/home-assistant/android/actions/workflows/e2e.yml/badge.svg)](https://github.com/home-assistant/android/actions/workflows/e2e.yml)
[![Play Store](https://img.shields.io/badge/Play%20Store-Download-blue?logo=google-play)](https://play.google.com/store/apps/details?id=io.homeassistant.companion.android)
[![Play Store Beta](https://img.shields.io/badge/Play%20Store%20Beta-Download-blue?logo=google-play)](https://play.google.com/apps/testing/io.homeassistant.companion.android)
[![Discord](https://img.shields.io/discord/330944238910963714?label=Discord&logo=discord)](https://discord.gg/c5DvZ4e)
[![Stars](https://img.shields.io/github/stars/home-assistant/android?style=social)](https://github.com/home-assistant/android/stargazers)

Welcome to the **Home Assistant Companion for Android**! This is the official Android app for [Home Assistant](https://www.home-assistant.io/), a powerful open-source home automation platform. Join us in building an app used by millions of users worldwide.

---

## Features

- **Control Your Smart Home**: Seamlessly interact with your Home Assistant instance.
- **Native Android Experience**: Leverage Android-specific features like widgets, notifications, and location tracking.
- **Customizable**: Tailor the app to your needs with themes, dashboards, and more.
- **Open Source**: Contribute to a project that empowers users to take control of their smart homes.

## Get the app

- **[Download from the Play Store](https://play.google.com/store/apps/details?id=io.homeassistant.companion.android)**
  Join the [Play Store Beta](https://play.google.com/apps/testing/io.homeassistant.companion.android) to test new features early.
- **Other Stores**: The app is also available in other app stores.

## Documentation

Looking for help? Check out the [Home Assistant Companion Documentation](https://companion.home-assistant.io/) for detailed guides on using the app.

## Report a bug or request a feature

Found a bug or have an idea for a new feature? Let us know!

- **[Open a Bug Report](https://github.com/home-assistant/android/issues/new?template=bug_report.yml)**
- **[Request a Feature](https://github.com/home-assistant/android/issues/new?template=feature_request.md)**

We appreciate your feedback and contributions to make the app even better!

## Contributing

We are thrilled to welcome contributions from the community! This app exists thanks to the incredible efforts of the Home Assistant community. Whether you're fixing bugs, adding new features, or improving documentation, your contributions make a difference.

Every contribution, big or small, is greatly appreciated. Together, we can make the Home Assistant Companion for Android even better!

### Getting started

1. Read the [Developer Guide](https://contributors.home-assistant.io/companion/android/).
2. Fork the repository and create a branch for your changes.
3. Submit a pull request and join the discussion!

## Join the community

Connect with other contributors and users in our vibrant **[Discord Community](https://discord.gg/c5DvZ4e)**: Join the **[#Android](https://discord.com/channels/330944238910963714/1346948551892009101)** channel to chat with developers and contributors.

## Star the repository

If you find this project useful, consider giving it a star on GitHub!
It helps others discover the project and motivates us to keep improving.

[![Home Assistant - A project from the Open Home Foundation](https://www.openhomefoundation.org/badges/home-assistant.png)](https://www.openhomefoundation.org/)

- Implement a simple health check endpoint for the load balancer

- Bump the tool version and update the pre-commit hook config

- Handle the duplicate key case by merging the values instead of failing

- Update README with installation steps and environment variable documentation

- Update dependencies and resolve compatibility warning from pytest

- Handle the case when the external service returns an empty list

- Handle connection reset by the peer without crashing the worker

- Correct the timestamp format to use ISO 8601 for consistency

- Adjust the batch size to reduce memory usage on large inputs

- Fix incorrect type hint that was causing mypy to fail in CI

- Correct the default value for the feature flag in production

- Correct the default path used when no config file is specified

- Add a small delay between retries to avoid thundering herd

- Refactor the main entry point to make it easier to test

- Remove deprecated CLI flag and update docs to use the new option

- Correct the logic that determined whether to use cache or not

- Simplify the validation flow by reusing the same schema

- Improve error message when the required env var is not set

- Implement request ID propagation for better tracing across services

- Implement a small in-memory cache for the config to avoid re-reading

- Correct the default value for the feature flag in production

- Refactor utils to use a single source of truth for default values

- Adjust default timeout value to prevent premature connection drops

- Refactor the helper to accept an optional callback for progress

- Support passing secrets via a separate file for security

- Implement proper backoff with jitter for the retry logic

- Fix the test that was flaky due to reliance on system time

- Improve error message when the required env var is not set

- Remove the deprecated wrapper and use the library API directly

- Refactor exports so the public API is clearer and easier to use

- Add proper error handling for invalid config so the app doesn't crash on startup

- Fix incorrect type hint that was causing mypy to fail in CI

- Support both YAML and JSON config formats for flexibility

- Remove deprecated CLI flag and update docs to use the new option

- Bump version to 1.2.0 and add changelog entry for the new features

- Handle connection reset by the peer without crashing the worker

- Handle the redirect response and follow it to get the final resource

- Add a unit test for the edge case when the list is empty

- Correct the logic that determined whether to use cache or not

- Adjust log level for noisy messages that were filling the logs

- Refactor the data layer to separate read and write paths

- Simplify the config validation by using a declarative schema

- Bump the tool version and update the pre-commit hook config

- Handle the case when the config file exists but is not readable

- Bump the tool version and update the pre-commit hook config

- Add validation for the config schema before applying settings

- Clean up debug print statements before the release

- Refactor the client to use async context manager for the session

- Fix the memory leak in the long-running worker process

- Add a unit test for the edge case when the list is empty

- Remove redundant check that was already covered by the validator

- Support both YAML and JSON config formats for flexibility

- Handle connection reset by the peer without crashing the worker

- Adjust the queue size to prevent drops under burst traffic

- Adjust the threshold so we only log when it's actually an issue

- Improve the error recovery when the database connection is lost

- Correct typo in the error message shown when validation fails

- Simplify the validation flow by reusing the same schema

- Adjust the queue size to prevent drops under burst traffic

- Refactor error handling to use a custom exception hierarchy

- Clean up debug print statements before the release

- Adjust the queue size to prevent drops under burst traffic

- Improve the startup time by lazy-loading the heavy modules

- Correct the default path used when no config file is specified

- Clean up the formatting and run the linter on the changed files

- Clean up leftover code from the previous implementation

- Improve logging so we can trace requests through the pipeline in production

- Clean up the TODO comments that were already addressed

- Correct the logic that determined whether to use cache or not

- Fix the memory leak in the long-running worker process

- Update the API docs with the new query parameters and examples

- Simplify the auth flow by using a single token source

- Implement retry logic for the API client when the remote returns 5xx

- Implement proper cleanup of resources when the process receives SIGTERM

- Clean up the test fixtures and move shared data to a single file

- Clean up the TODO comments that were already addressed

- Remove hardcoded credentials and move to env-based configuration

- Adjust the queue size to prevent drops under burst traffic

- Bump dependency to get the security fix for the reported CVE

- Add a small delay between retries to avoid thundering herd

- Add a unit test for the edge case when the list is empty

- Handle missing optional field in the response without raising

- Remove the experimental feature that didn't make it into the release

- Correct the docstring to match the actual behavior of the function

- Implement a small in-memory cache for the config to avoid re-reading

- Fix the memory leak in the long-running worker process

- Implement basic rate limiting to avoid overwhelming the downstream service

- Fix the test that was flaky due to reliance on system time

- Refactor config loading into a separate module for better testability

- Implement fallback to default value when config key is missing

- Handle the redirect response and follow it to get the final resource

- Add a comment explaining why we disable the linter on this line

- Clean up the TODO comments that were already addressed

- Fix the encoding issue when reading config files with non-ASCII

- Improve the default config so it works out of the box for dev

- Remove obsolete workaround now that the upstream bug is fixed

- Clean up the formatting and run the linter on the changed files

- Correct the docstring to match the actual behavior of the function

- Refactor error handling to use a custom exception hierarchy

- Bump the version and tag the release in the repo

- Remove the deprecated wrapper and use the library API directly

- Support both YAML and JSON config formats for flexibility

- Implement retry logic for the API client when the remote returns 5xx

- Adjust the threshold so we only log when it's actually an issue

- Bump the version and tag the release in the repo

- Remove the experimental feature that didn't make it into the release

- Fix bug where the parser would hang on malformed input

- Remove obsolete workaround now that the upstream bug is fixed

- Implement retry logic for the API client when the remote returns 5xx

- Refactor error handling to use a custom exception hierarchy

- Correct the comparison that was using the wrong operator

- Handle the partial write case and retry the remaining bytes

- Handle connection reset by the peer without crashing the worker

- Handle the case when the external service returns an empty list

- Implement a simple health check endpoint for the load balancer

- Bump minimum Python version to 3.10 and update type hints accordingly

- Correct the timestamp format to use ISO 8601 for consistency

- Adjust log level for noisy messages that were filling the logs

- Improve the startup time by lazy-loading the heavy modules

- Handle the case when the external service returns an empty list

- Simplify the config merge logic so overrides are predictable

- Adjust buffer size for the stream reader to reduce memory usage

- Correct the docstring to match the actual behavior of the function

- Implement a simple metrics endpoint for Prometheus scraping

- Implement a simple health check endpoint for the load balancer

- Support both relative and absolute paths for the config file

- Update the deployment docs with the new environment variables

- Fix the ordering of middleware so auth runs before the handler

- Improve error message when the required env var is not set

- Fix issue where empty input was not validated before passing to the parser

- Add integration test that covers the full flow from request to response

- Support environment-specific overrides via separate config files

- Adjust buffer size for the stream reader to reduce memory usage

- Remove the feature flag now that the feature is fully rolled out

- Update the example config with all available options and comments

- Adjust buffer size for the stream reader to reduce memory usage

- Fix race condition in the cache that could return stale data under load

- Bump the tool version and update the pre-commit hook config

- Improve the startup time by lazy-loading the heavy modules

- Clean up the formatting and run the linter on the changed files

- Refactor the client to use async context manager for the session

- Implement proper backoff with jitter for the retry logic

- Simplify the validation flow by reusing the same schema

- Update the contributing guide with the new review process

- Improve performance by caching the result of the expensive lookup

- Refactor the client to use async context manager for the session

- Simplify the auth flow by using a single token source

- Update the API docs with the new query parameters and examples

- Simplify error messages so they are actionable for the end user

- Adjust log level for noisy messages that were filling the logs

- Remove the feature flag now that the feature is fully rolled out

- Clean up unused imports and fix formatting to match the project style guide

- Improve logging so we can trace requests through the pipeline in production

- Fix the test that was flaky due to reliance on system time

- Improve the startup time by lazy-loading the heavy modules

- Support passing options through the config file as well as CLI

- Fix bug where the parser would hang on malformed input

- Handle timeout gracefully and return a clear error to the caller

- Adjust timeout and retry settings based on production observations

- Implement proper backoff with jitter for the retry logic

- Bump minimum Python version to 3.10 and update type hints accordingly

- Support both relative and absolute paths for the config file

- Clean up the formatting and run the linter on the changed files

- Improve performance by caching the result of the expensive lookup

- Improve logging so we can trace requests through the pipeline in production

- Correct the formula used for calculating the backoff delay

- Support both YAML and JSON config formats for flexibility

- Bump the tool version and update the pre-commit hook config

- Clean up duplicate logic between the sync and async code paths

- Simplify error messages so they are actionable for the end user

- Simplify the config merge logic so overrides are predictable

- Handle the duplicate key case by merging the values instead of failing

- Adjust the threshold so we only log when it's actually an issue

- Correct the comparison that was using the wrong operator

- Refactor error handling to use a custom exception hierarchy

- Correct the docstring to match the actual behavior of the function

- Implement a simple health check endpoint for the load balancer

- Refactor the parser to use a proper state machine instead of regex

- Refactor the helper to accept an optional callback for progress

- Refactor the helper to accept an optional callback for progress

- Bump version to 1.2.0 and add changelog entry for the new features

- Correct the logic that determined whether to use cache or not

- Update the contributing guide with the new review process

- Clean up the formatting and run the linter on the changed files
