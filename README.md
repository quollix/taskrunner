# Taskrunner

Handling CI-related tasks such as building, testing, and deploying can be automated using bash scripts, but these can quickly get messy.
Managing multiple processes, handling cleanup, aborting on failure, adding pretty colored output, and more can lead to complex bash code.
That's why Taskrunner was created.
It is a simple, open source library to replace bash scripts for CI tasks with cleaner, more maintainable code written in Go.

## Installation

```bash
go get github.com/quollix/taskrunner
```

## Usage Example

```go

var (
    backendDir = "../backend"
    frontendDir = "../frontend"
    frontendTestsDir = "../frontend_tests"
)

func TestFrontend() {
    tr := taskrunner.GetTaskRunner()

    tr.Log.Info("Testing Integrated Components")
    defer tr.Cleanup() // shuts down the daemon processes at the end
    tr.Cmd().Dir(backendDir).AllowFail().Run("rm ./backend")
    tr.Cmd().Dir(backendDir).Run("go build")
    tr.Cmd().Dir(backendDir).Env("PROFILE", "TEST").AsDaemon("backend-process").Run("./backend")
    tr.WaitUntilPortIsReady("8080")

    tr.Cmd().Dir(frontendDir).Run("npm install")
    tr.Cmd().Dir(frontendDir).Env("PROFILE", "TEST").AsDaemon("frontend-process").Run("npm run serve")
    tr.WaitForWebPageToBeReady("http://localhost:8081/")

    tr.Cmd().Dir(frontendTestsDir).Run("npm run test")

    tr.Cmd().Run("go test ./...")
}
```

The idea is to write simple functions like this and build a CLI tool, e.g., by using [cobra](https://github.com/spf13/cobra), to call these functions.
The final use of the CLI tool might look like this:

```bash
go build
./ci-runner test frontend
```

It is good practice for your CLI program to print a final success line after the root command has completed successfully:

```go
tr.Log.Info("final exit code: 0")
```

CI logs can be large and may contain error messages even when a run succeeds, for example when testing edge cases.
Therefore, a clear final line makes it easy for developers to see whether the overall run succeeded.
Taskrunner itself prints the matching non-zero final exit code line when it exits through `ExitWithError()`.
So, the failure case is already covered by taskrunner.

## Contributing

Please read the [Community](https://quollix.org/docs/project/community/) articles for more information on how to contribute to the project and interact with others.

## License

This project is licensed under the [MIT License](LICENSE).
