# Agent Check: JMeter

## Overview

Datadog Backend Listener for Apache JMeter is a JMeter plugin used to send test results to the Datadog platform. It includes the following features:

- Real time reporting of test metrics (latency, bytes sent and more). See the Metrics section.
- Real time reporting of test results as Datadog log events.
- Ability to include sub results.

## Setup

### Installation

The Datadog Backend Listener plugin needs to be installed manually. See the latest release and more up-to-date installation instructions on its [GitHub repository][1].

You can install the plugin either manually or with JMeter Plugins Manager.

#### Manual installation

1. Download the Datadog plugin JAR file from the [release page][5].
2. Place the JAR in the `lib/ext` directory within your JMeter installation.
3. Launch JMeter (or quit and re-open the application).

#### JMeter plugins Manager

1. If not already configured, download the [JMeter Plugins Manager JAR][6].
2. Once you've completed the download, place the `.jar` in the `lib/ext` directory within your JMeter installation.
3. Launch JMeter (or quit and re-open the application).
4. Go to `Options > Plugins Manager > Available Plugins`.
5. Search for "Datadog Backend Listener".
6. Click the checbox next to the Datadog Backend Listener plugin.
7. Click "Apply Changes and Restart JMeter".

### Configuration

To start reporting metrics to Datadog:

1. Right click on the thread group or the test plan for which you want to send metrics to Datadog.
2. Go to `Add > Listener > Backend Listener`.
3. Modify the `Backend Listener Implementation` and select `org.datadog.jmeter.plugins.DatadogBackendClient` from the drop-down.
4. Set the `apiKey` variable to [your Datadog API key][7].
5. Run your test and validate that metrics have appeared in Datadog.

The plugin has the following configuration options:

| Name       | Required | Default value | description|
|------------|:--------:|---------------|------------|
|apiKey | true | NA | Your Datadog API key.|
|datadogUrl | false | https://api.datadoghq.com/api/ | You can configure a different endpoint, for instance https://api.datadoghq.eu/api/ if your datadog instance is in the EU|
|logIntakeUrl | false | https://http-intake.logs.datadoghq.com/v1/input/ | You can configure a different endpoint, for instance https://http-intake.logs.datadoghq.eu/v1/input/ if your datadog instance is in the EU|
|metricsMaxBatchSize|false|200|Metrics are submitted every 10 seconds in batches of size `metricsMaxBatchSize`|
|logsBatchSize|false|500|Logs are submitted in batches of size `logsBatchSize` as soon as this size is reached.|
|sendResultsAsLogs|false|false|By default only metrics are reported to Datadog. To report individual test results as log events, set this field to `true`.|
|includeSubresults|false|false|A subresult is for instance when an individual HTTP request has to follow redirects. By default subresults are ignored.|
|excludeLogsResponseCodeRegex|false|`""`| Setting `sendResultsAsLogs` will submit all results as logs to Datadog by default. This option lets you exclude results whose response code matches a given regex. For example, you may set this option to `[123][0-5][0-9]` to only submit errors.|
|samplersRegex|false|`""`|Regex to filter which samplers to include. By default all samplers are included.|
|customTags|false|`""`|Comma-separated list of tags to add to every metric.|
|statisticsCalculationMode|false|`ddsketch`|Algorithm for percentile calculation: `ddsketch` (approximate, default), `aggregate_report` (exact, matches JMeter Aggregate Report), or `dashboard` (interpolated, matches JMeter HTML Report).|

#### Statistics Calculation Modes

- **ddsketch** (default): Uses Datadog's DDSketch algorithm. It provides approximate percentiles with a 2% error guarantee and has a low memory footprint.
- **aggregate_report**: This matches JMeter's "Aggregate Report" listener but consumes more memory for long-running tests with many samples.
- **dashboard**: Uses a sliding window and interpolation to calculate percentiles, matching JMeter's HTML Dashboard report generation. Can be inaccurate for tests with many samples.

## Data Collected

### Metrics

See [metadata.csv][2] for a list of metrics provided by this check.

### Service Checks

JMeter does not include any service checks.

### Events

JMeter does not include any events.

## Troubleshooting

If for whatever reason you are not seeing JMeter metrics in Datadog, check your `jmeter.log` file, which should be in the `/bin` folder of your JMeter installation.

Need help? Contact [Datadog support][3].

## Further Reading

Additional helpful documentation, links, and articles:

- [Monitor JMeter test results with Datadog][4]

[1]: https://github.com/DataDog/jmeter-datadog-backend-listener
[2]: https://github.com/DataDog/integrations-core/blob/master/jmeter/metadata.csv
[3]: https://docs.datadoghq.com/help/
[4]: https://www.datadoghq.com/blog/monitor-jmeter-test-results-datadog/
[5]: https://github.com/DataDog/jmeter-datadog-backend-listener/releases
[6]: https://jmeter-plugins.org/wiki/PluginsManager/
[7]: /account/settings#api
[8]: https://github.com/DataDog/jmeter-datadog-backend-listener/issues/new
