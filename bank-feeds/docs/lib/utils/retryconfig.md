# RetryConfig

Allows customizing the default retry configuration. It is only permitted in methods that accept retry policies.

The default configuration retries status codes `408`, `429` and `5XX`.

## Fields

| Name                    | Type                                | Description                                                                                                                                  | Default     |
| ----------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `strategy`              | `"backoff" \| "none"`               | The retry strategy to use.                                                                                                                   | `"backoff"` |
| `backoff`               | [BackoffStrategy](#backoffstrategy) | When strategy is "backoff", this configures the backoff parameters.                                                                          |             |
| `retryConnectionErrors` | `*boolean*`                         | When strategy is "backoff", this determines whether or not to retry on connection errors. A `retryConfig` that omits it does not retry them. | `true`      |

## BackoffStrategy

The backoff strategy allows retrying a request with an exponential backoff between each retry.

### Fields

| Name               | Type         | Description                               | Default   |
| ------------------ | ------------ | ----------------------------------------- | --------- |
| `initialInterval`  | `*number*`   | The initial interval in milliseconds.     | `500`     |
| `maxInterval`      | `*number*`   | The maximum interval in milliseconds.     | `60000`   |
| `exponent`         | `*number*`   | The exponent to use for the backoff.      | `1.5`     |
| `maxElapsedTime`   | `*number*`   | The maximum elapsed time in milliseconds. | `3600000` |