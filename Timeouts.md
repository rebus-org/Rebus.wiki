Similarly to how [[Pub-sub-messaging]] requires more or less configuration depending on the choice of transport, the same thing holds for timeouts.

"Timeouts" are deferred messages, i.e. when you `await bus.Defer(TimeSpan.FromMinutes(2), new WakeMeUp())` in order to have the `WakeMeUp` messaged delivered to yourself in 2 minutes.