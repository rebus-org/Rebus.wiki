For historical reasons, there's something called "Rebus 1" (which is NuGet package versions <= 0.84.0), and there's something called "Rebus 2" (which is NuGet package versions >= 0.90.0).

"Rebus 1" and "Rebus 2" are NOT wire-compatible. "Rebus 2" is wire-compatible with all subsequent versions though, so if you're using NuGet package version 5, your endpoint can also communicate with endpoints of versions 4, 3, and 2(*).

Here's a table that gives an overview of the version history so far.

| NuGet package version | Comment       | Release date |
| ----------------------|---------------|--------------|
| 0.9.1-alpha           | First version | 2012-02-25   |
