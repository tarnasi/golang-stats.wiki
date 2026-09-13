# Go Learning Progress

## What You Have Learned

* [x] **Variables and types** — `int`, `float64`, and `string`
* [x] **Input and output** — `fmt.Scan`, `fmt.Print`, and `fmt.Printf`
* [x] **Pointers in input** — using `fmt.Scan(&value)` to modify a variable
* [x] **Arithmetic** — calculations, totals, averages, and derived values
* [x] **Type conversion** — for example, `float64(numberOfRequests)`
* [x] **Conditions** — `if`, `else if`, and `else`
* [x] **Boolean logic** — comparisons, `!`, and validation conditions
* [x] **Boundary testing** — minimum, maximum, decimal, and invalid boundaries
* [x] **Loops** — collecting and processing multiple values
* [x] **Accumulators** — calculating totals across loop iterations
* [x] **Functions** — parameters, responsibilities, and return values
* [x] **Multiple return values** — returning both a value and an error
* [x] **Errors** — creating and handling errors with `fmt.Errorf`
* [x] **Slices** — `append`, `len`, `range`, and multiple passes over data
* [x] **Structs** — modelling related data as a single entity
* [x] **Value receivers** — read-only methods such as `Status()`
* [x] **Pointer receivers** — modifying the original value with methods such as `Calibrate()`
* [x] **Maps** — storing and retrieving data using a key
* [x] **Map iteration** — processing key/value pairs with `range`
* [x] **Map overwrite behavior** — understanding that assigning the same key replaces its previous value
* [x] **Code organization** — separating input, processing, and reporting responsibilities
* [x] **Data modelling** — separating raw/source data from derived values

---

## Current Financial Learning Project

### Portfolio Tracker

The first project domain is **finance**, while Go concepts continue to drive the implementation.

Current financial concepts:

* [x] **Asset** — an investment identified by a symbol such as `AAPL` or `BTC`
* [x] **Quantity** — how much of an asset is held
* [x] **Price** — current price of an asset
* [x] **Position value** — `quantity × price`
* [x] **Portfolio value** — sum of all position values
* [ ] **Asset lookup** — retrieve a specific asset from the portfolio
* [ ] **Cost basis**
* [ ] **Profit & Loss (P&L)**
* [ ] **Portfolio allocation**
* [ ] **Returns**
* [ ] **Risk**
* [ ] **Drawdown**
* [ ] **Volatility**
* [ ] **Portfolio optimization**
* [ ] **Prediction**

---

## Go Topics Remaining Before the First Project

* [ ] **1. Map lookup and existence checks**

  * Use `value, exists := myMap[key]`
  * Retrieve a specific asset without iterating through the entire map.

* [ ] **2. Strings and `switch`**

  * Process commands and user input such as `add`, `remove`, `update`, `list`, and `exit`.

* [ ] **3. Go modules and packages**

  * Separate models, business logic, storage, and CLI code.

* [ ] **4. JSON and file operations**

  * Persist portfolio data and load it when the program starts.

* [ ] **5. Unit tests**

  * Automatically test financial calculations, validation, portfolio operations, and edge cases.

---

## Later Go Topics

These will be learned through progressively larger projects rather than isolated exercises:

* [ ] Interfaces
* [ ] Generics
* [ ] Error design
* [ ] Concurrency
* [ ] Goroutines
* [ ] Channels
* [ ] `select`
* [ ] HTTP clients and servers
* [ ] REST APIs
* [ ] Databases
* [ ] PostgreSQL
* [ ] Context
* [ ] Project architecture
* [ ] Performance and profiling
* [ ] Distributed systems

---

## Current Position

**Go:** Beginner → early intermediate foundations

**Current concept:** Maps + map lookup

**Current domain:** Finance / Portfolio Management

**Current project:** Portfolio Tracker

**Next challenge:** Look up an asset using:

```go
asset, exists := portfolio[symbol]
```

The goal is to learn Go deeply while simultaneously building real understanding of financial systems—not just changing the example domain.
