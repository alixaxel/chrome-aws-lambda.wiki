Because `chrome-aws-lambda` is compiled specifically for AWS Lambda (Linux x64), the binary might not be compatible with your system.

For this reason, the `headless` getter returns `false` which in turn will have a bunch of side-effects:

* the `args` getter will return different flags
  * `--single-process` flag will be omitted
  * `--start-maximized` flag with be present
* the `defaultViewport` getter will return a different configuration
  * `width=0` (maximized) instead of `width=1920`
  * `height=0` (maximized) instead of `height=1080`
* the `font()` method becomes no-op to avoid polluting the user space
* the `executablePath` getter returns `null` and Chromium / SwiftShader will **not** be extracted

It's possible to trick the `headless` getter into returning `true` by setting any of the following environment variables:

* `AWS_LAMBDA_FUNCTION_NAME` (used by AWS Lambda)
* `FUNCTION_NAME` (used by Google Cloud Functions)
* `FUNCTION_TARGET` (used by Google Cloud Functions)

Additionally, to be able to use the bundled `iltorb` decompression module, you need to be running Node 8.10 and set:

* `AWS_EXECUTION_ENV=AWS_Lambda_nodejs8.10`

> Note that this approach is not recommended, as it may not be compatible with your system.

