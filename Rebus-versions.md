For historical reasons, there's something called "Rebus 1" (which is NuGet package versions <= 0.84.0), and there's something called "Rebus 2" (which is NuGet package versions >= 0.90.0).

"Rebus 1" and "Rebus 2" are NOT wire-compatible. "Rebus 2" is wire-compatible with all subsequent versions though, so if you're using NuGet package version 5, your endpoint can also communicate with endpoints of versions 4, 3, and 2(*).

Here's a table that gives an overview of the version history so far.

| NuGet package version | Comment       | Release date |
| ----------------------|---------------|--------------|
| 0.9.1-alpha           | First version | 2012-02-25   |
|       ...             |               |              |
| 0.16.0                | First non-pre | 2012-08-20   |
|       ...             |               |              |
| 0.84.0                | Last Rebus 1  | 2015-05-15   |
| 0.90.0                | First Rebus 2 | 2015-07-29   |
|       ...             |               |              |
| 2.0.1                 | First stable  | 2016-09-20   |
|       ...             |               |              |
| 3.0.0                 |               | 2017-01-04   |
|       ...             |               |              |
| 4.0.0                 | First stable  | 2017-08-15   |
|       ...             |               |              |
| 5.0.0                 | First stable  | 2018-10-08   |
|       ...             |               |              |

Check out [Rebus on NuGet.org](https://www.nuget.org/packages/Rebus) for information about the most recently released versions.

[The changelog](https://github.com/rebus-org/Rebus/blob/master/CHANGELOG.md) has information about which features/changes were made in each version.