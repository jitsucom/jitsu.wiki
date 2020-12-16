Drivers are used for loading data from sources to destinations. Description of how synchronization works may be found at [EN source documentation page](https://docs.eventnative.org/configuration-1/sources-configuration#how-it-works)

## Time chunks
As different sources have a different structure of data, we use time intervals to configure if the data should be loaded in time chunks, or all data is loaded in one piece. To configure this parameter, we have the following structure:
```go
type TimeInterval struct {
	TimeZoneId string

	granularity Granularity
	time        time.Time
}

func NewTimeInterval(granularity Granularity, t time.Time) *TimeInterval {
	return &TimeInterval{
		TimeZoneId:  time.UTC.String(),
		granularity: granularity,
		time:        t,
	}
}
```

Granularity defines a size of a time chunk to sync. All the synchronized data from one chunk is stored in one transaction. Time defines some timestamps within the time interval. Based on time and granularity, we define the boundaries of the synchronized period.
For data that has no related timestamp, we have a special ALL granularity. It means that the data is not split into time intervals and should be loaded in one chunk.

## Driver implementation
To implement a driver, one should create a structure that meets the following requirements:
- implement driver instance constructor function with the signature:
```go
func(ctx context.Context, config *SourceConfig, collection *Collection) (Driver, error)
```
- implement init function that registers driver constructor per driver type:
```go
func init() {
	if err := RegisterDriverConstructor(driverType, NewDriverConstructorFunc); err != nil {
		logging.Errorf("Failed to register driver %s: %v", driverType, err)
	}
}
```
- implement drivers/Driver interface

The full template of driver:
```go
const driverType = "new_driver_type"

type SomeDriver struct {
	// driver fields
}

func NewSomeDriver(ctx context.Context, sourceConfig *SourceConfig, collection *Collection) (Driver, error) {
	// driver creation implementation
}

func init() {
	if err := RegisterDriverConstructor(driverType, NewYourDriver); err != nil {
		logging.Errorf("Failed to register driver %s: %v", driverType, err)
	}
}

func (g *SomeDriver) GetAllAvailableIntervals() ([]*TimeInterval, error) {
	// return time intervals. If objects of data source have no timestamps, return time interval with ALL granularity
}

func (g *SomeDriver) GetObjectsFor(interval *TimeInterval) ([]map[string]interface{}, error) {
	// data loading logic
}

func (g *SomeDriver) Type() string {
	return driverType
}

func (g *SomeDriver) Close() error {
	// close all clients and connections created by driver
}
```
