# Go Learning Progress

## What You Have Learned

- [x] **Variables and types** — `int`, `float64`, and `string`
- [x] **Input and output** — `fmt.Scan`, `fmt.Print`, and `fmt.Printf`
- [x] **Pointers in input** — using `fmt.Scan(&value)` to modify a variable
- [x] **Arithmetic** — fuel-cost calculations, totals, and averages
- [x] **Type conversion** — for example, `float64(numberOfRequests)`
- [x] **Conditions** — classifying latency and sensor statuses
- [x] **Boolean logic** — methods such as `IsValid()` and the `!` operator
- [x] **Boundary testing** — checking minimum, maximum, and decimal boundaries
- [x] **Loops** — collecting and processing multiple values
- [x] **Accumulators** — calculating totals across loop iterations
- [x] **Functions** — parameters, responsibilities, and return values
- [x] **Slices** — `append`, `len`, `range`, and multiple passes over data
- [x] **Structs** — grouping related sensor properties into one entity
- [x] **Value receivers** — read-only methods such as `Status()`
- [x] **Pointer receivers** — modifying the original value with `Calibrate()`
- [x] **Code organization** — collect, process, and report phases
- [x] **Data modelling** — separating source data from derived data

## Six Important Topics Remaining Before the First Project

- [ ] **1. Multiple return values and errors**
  - Validate operations without silently producing incorrect results.

- [ ] **2. Maps**
  - Find sensors efficiently by name instead of searching the entire slice.

- [ ] **3. Strings, `switch`, and command parsing**
  - Handle commands such as `add`, `list`, `update`, and `exit`.

- [ ] **4. Go modules and packages**
  - Separate models, business logic, storage, and CLI code.

- [ ] **5. JSON and file operations**
  - Save sensor information and load it when the program restarts.

- [ ] **6. Unit tests**
  - Automatically test statuses, invalid ranges, calibration, and edge cases.

## First Project Readiness

After completing the six remaining topics, begin a **Telemetry Monitor CLI** that can:

- Add and list sensors
- Search for sensors by name
- Update and calibrate sensor values
- Calculate status and deviation
- Save and load data using JSON
- Verify business logic with automated tests

Advanced topics such as interfaces, generics, goroutines, channels, `select`, HTTP servers, and databases can be learned through later project versions.
