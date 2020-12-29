## How we collect data

To help us improve **EventNative**, we collect usage metrics about how you use it and how it is working. **We don't collect any customer data**. Data-points we collect:

* Server start and stop events
* Usage snapshot: events streamed through EventNative and number of destinations. The data is sent once in 5 minutes.
* Data is sent to our own EventNative instance (we're big fans of [dog-fooding](https://en.wikipedia.org/wiki/Eating_your_own_dog_food)!) running at t.jitsu.com
* At the backend, we record time of the event, first 3 octets of IP address and the version of EventNative

## Disabling usage collection

You can disable it by setting:  `server.telemetry.disabled.usage: true` in eventnative.yaml.