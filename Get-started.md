To get started, download/clone code, open in Visual Studio and run.

As an alternative to running the tests, VectorAccelerator.Launcher is provided. This Console App runs a selection of demonstrative tests.

The code was developed using Visual Studio 2015 on Windows 10. It is also designed to work with Mono/.NET Core – and the build is tested on Linux – however the only accelerated vector primitives calculations currently provided use Intel VML on Windows. The tests will therefore only pass on Windows at time of writing, until a native Linux dll is produced.