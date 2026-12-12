# releasewarden-enforce-sandbox

Disposable test repository for ReleaseWarden enforce mode
(https://github.com/Silentpartnercoding/minority-prophet-gate).

The workflow runs two checks, `test-a` and `test-b`, then a `deploy` job
that targets the `releasewarden-sandbox` environment and only prints a line.
The deploy job waits for both checks to finish whatever their result, so the
environment's protection rule makes the call.

Run it from the Actions tab (workflow_dispatch) and tick `fail_a` or
`fail_b` to force a check to fail.

Nothing here is deployed anywhere.
