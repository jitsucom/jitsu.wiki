Drivers are used for loading data from sources to destinations.

To implement driver, one should create structure that meets the following requirements:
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
