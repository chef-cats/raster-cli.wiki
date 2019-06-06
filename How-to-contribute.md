**To contribute to the project you must follow the rules:**
* Open an issue describing your change (if it doesn't exists) assign it to yourself and mark it with the appropriate tags.
* Create a separate branch for your change branched from the **dev-master** branch, named **dev/_issue-number_**.
* Open a pull request.
* Wait for a code review from the **[dev](https://github.com/orgs/chef-cats/teams/raster-cli-dev)** team.

**To install Boost.Test and integrate with Visual Studio you can use:**
* `git clone https://github.com/Microsoft/vcpkg`
* `cd vcpkg`
* `.\bootstrap-vcpkg.bat` Installs vcpkg
* `.\vcpkg integrate install` Now all packages installed with vcpkg can be used in VisualStudio
* `.\vcpkg.exe install boost-test:x64-windows` Installs Boost.Test