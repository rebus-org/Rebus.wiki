Rebus' timeout manager is a vital part of a Rebus installation if you want to handle timeouts with a dedicated service. 

Rebus _can_ persist timeouts locally as well, but the central timeout manager has the benefit that it is in another process as your Rebus service, and therefore will not crash with your Rebus service (if it crashes), is not temporally coupled to your Rebus service, etc.

_TODO: write some stuff about the timeout manager_