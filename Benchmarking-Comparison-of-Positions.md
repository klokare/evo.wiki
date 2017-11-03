 # We can't always get what we want
After I had decided to promote substrates to a top level concept, I wanted to make the Position type as generic as possible, allowing as many dimensions as the user would like. Something along the lines of 

```go
type Position []float64

func (a Position) Compare(b Position) int { ... }
```

This does work, of course, and makes all things in the library much cleaner in appearance, even making it possible to make an HyperNEAT transcriber, and its variants, that allowed more than 2 dimensions without any specialised code. In fact, I went down the this line at first only to discover the performance implications of comparing slices instead of structs.

Ultimately, I settled on a Layer + 3D position scheme that allowed me to implement multidimensional ES-HyperNEAT while remaining performant.  The final type definition is

```go
type Position struct {
	Layer   float64
	X, Y, Z float64
}

func (a Position) Compare(b Position) int { ... }
```

This does limit the total number of dimensions and, as you will see in a later post, requires separate implementations for 2D and 3D HyperNEAT variants. This structure, however, is approximately 3.25x faster for comparisons which is, simply, too much of a performance issue to settle for the prettier, slice-based implementation.

## Benchmarking
The performance of the Compare method was my largest concern given its use throughout the library, in comparing distance and sorting genes for instance. I put together 4 implementations which to determine the best type and Compare method implementation:
• Type is a slice and simple for-loop comparison
• Type is a slice and compare checks values at indices first
• Type is a struct and using `if-then-else` in the Compare method
• Type is a struct and using `switch` in the Compare method

### Test cases
The test cases for the benchmarks step through the dimensions so as too see if there are any performance benefits or hindrances among the different methods as the number of  dimensions increases. Here is the set using the struct type above. The same values were used in a slices for benchmarks using the other type.

```go
var structCases = []struct {
	Name string
	A, B PositionStruct
}{
	{Name: "Same Layer", A: PositionStruct{Layer: 0}, B: PositionStruct{Layer: 0}},
	{Name: "Lesser Layer", A: PositionStruct{Layer: 0}, B: PositionStruct{Layer: 1}},
	{Name: "Greater Layer", A: PositionStruct{Layer: 1}, B: PositionStruct{Layer: 0}},
	{Name: "Same X", A: PositionStruct{Layer: 0, X: 0}, B: PositionStruct{Layer: 0, X: 0}},
	{Name: "Lesser X", A: PositionStruct{Layer: 0, X: 0}, B: PositionStruct{Layer: 0, X: 1}},
	{Name: "Greater X", A: PositionStruct{Layer: 0, X: 1}, B: PositionStruct{Layer: 0, X: 0}},
	{Name: "Same Y", A: PositionStruct{Layer: 0, X: 0, Y: 0}, B: PositionStruct{Layer: 0, X: 0, Y: 0}},
	{Name: "Lesser Y", A: PositionStruct{Layer: 0, X: 0, Y: 0}, B: PositionStruct{Layer: 0, X: 0, Y: 1}},
	{Name: "Greater Y", A: PositionStruct{Layer: 0, X: 0, Y: 1}, B: PositionStruct{Layer: 0, X: 0, Y: 0}},
	{Name: "Same Z", A: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 0}, B: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 0}},
	{Name: "Lesser Z", A: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 0}, B: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 1}},
	{Name: "Greater Z", A: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 1}, B: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 0}},
}
```

### The results
The benchmarking implementation produces results for each test case multiplied by 2 type implementations, both of which have 2 Compare methods. Here are the aggregate results (averaged for each Compare method) followed by the detail for each run.

#### Summary

Scenario|Mean ns/op
--|--
Struct - If|2.560909091
Struct - Switch|2.503636364
Slice - For|8.594545455
Slice - Index|8.100909091

#### Detail
Struct is faster than slice. `switch` is (slightly) faster than `if`. The earlier (lower dimension) a difference can be found, the faster the compare method, with the equal being the slowest case.
```text
goos: darwin
goarch: amd64
BenchmarkPositionStructIf/Same_Layer-4          500000000                3.10 ns/op
BenchmarkPositionStructIf/Lesser_Layer-4        2000000000               1.98 ns/op
BenchmarkPositionStructIf/Greater_Layer-4       1000000000               1.98 ns/op
BenchmarkPositionStructIf/Same_X-4              500000000                3.06 ns/op
BenchmarkPositionStructIf/Lesser_X-4            1000000000               2.01 ns/op
BenchmarkPositionStructIf/Greater_X-4           2000000000               2.06 ns/op
BenchmarkPositionStructIf/Same_Y-4              500000000                3.16 ns/op
BenchmarkPositionStructIf/Lesser_Y-4            1000000000               2.48 ns/op
BenchmarkPositionStructIf/Greater_Y-4           1000000000               2.49 ns/op
BenchmarkPositionStructIf/Same_Z-4              500000000                3.05 ns/op
BenchmarkPositionStructIf/Lesser_Z-4            500000000                2.80 ns/op
BenchmarkPositionStructIf/Greater_Z-4           1000000000               2.91 ns/op
BenchmarkPositionStructSwitch/Same_Layer-4      500000000                2.91 ns/op
BenchmarkPositionStructSwitch/Lesser_Layer-4    1000000000               1.99 ns/op
BenchmarkPositionStructSwitch/Greater_Layer-4   2000000000               1.99 ns/op
BenchmarkPositionStructSwitch/Same_X-4          1000000000               2.90 ns/op
BenchmarkPositionStructSwitch/Lesser_X-4        1000000000               2.02 ns/op
BenchmarkPositionStructSwitch/Greater_X-4       1000000000               2.10 ns/op
BenchmarkPositionStructSwitch/Same_Y-4          1000000000               2.93 ns/op
BenchmarkPositionStructSwitch/Lesser_Y-4        1000000000               2.46 ns/op
BenchmarkPositionStructSwitch/Greater_Y-4       1000000000               2.46 ns/op
BenchmarkPositionStructSwitch/Same_Z-4          500000000                2.88 ns/op
BenchmarkPositionStructSwitch/Lesser_Z-4        1000000000               2.90 ns/op
BenchmarkPositionStructSwitch/Greater_Z-4       500000000                2.94 ns/op
BenchmarkPositionSliceFor/Same_Layer-4          100000000               10.6 ns/op
BenchmarkPositionSliceFor/Lesser_Layer-4        300000000                5.59 ns/op
BenchmarkPositionSliceFor/Greater_Layer-4       200000000                5.78 ns/op
BenchmarkPositionSliceFor/Same_X-4              100000000               10.3 ns/op
BenchmarkPositionSliceFor/Lesser_X-4            200000000                7.57 ns/op
BenchmarkPositionSliceFor/Greater_X-4           200000000                7.20 ns/op
BenchmarkPositionSliceFor/Same_Y-4              100000000               10.3 ns/op
BenchmarkPositionSliceFor/Lesser_Y-4            200000000                8.39 ns/op
BenchmarkPositionSliceFor/Greater_Y-4           200000000                8.43 ns/op
BenchmarkPositionSliceFor/Same_Z-4              100000000               10.4 ns/op
BenchmarkPositionSliceFor/Lesser_Z-4            200000000                9.98 ns/op
BenchmarkPositionSliceFor/Greater_Z-4           100000000               10.5 ns/op
BenchmarkPositionSliceIndex/Same_Layer-4        200000000                9.55 ns/op
BenchmarkPositionSliceIndex/Lesser_Layer-4      300000000                5.67 ns/op
BenchmarkPositionSliceIndex/Greater_Layer-4     300000000                5.59 ns/op
BenchmarkPositionSliceIndex/Same_X-4            200000000                9.58 ns/op
BenchmarkPositionSliceIndex/Lesser_X-4          200000000                6.67 ns/op
BenchmarkPositionSliceIndex/Greater_X-4         200000000                6.96 ns/op
BenchmarkPositionSliceIndex/Same_Y-4            200000000                9.44 ns/op
BenchmarkPositionSliceIndex/Lesser_Y-4          200000000                8.18 ns/op
BenchmarkPositionSliceIndex/Greater_Y-4         200000000                8.01 ns/op
BenchmarkPositionSliceIndex/Same_Z-4            200000000                9.61 ns/op
BenchmarkPositionSliceIndex/Lesser_Z-4          200000000                9.85 ns/op
BenchmarkPositionSliceIndex/Greater_Z-4         100000000               10.1 ns/op
```

### The Benchmarks
The code for the benchmarks
```go
package evo

import "testing"

type PositionStruct struct {
	Layer   float64
	X, Y, Z float64
}

func (a PositionStruct) CompareIf(b PositionStruct) int {
	if a.Layer == b.Layer {
		if a.X == b.X {
			if a.Y == b.Y {
				if a.Z == b.Z {
					return 0
				} else if a.Z < b.Z {
					return -1
				}
				return 1
			} else if a.Y < b.Y {
				return -1
			}
			return 1
		} else if a.X < b.X {
			return -1
		}
		return 1
	} else if a.Layer < b.Layer {
		return -1
	}
	return 1
}

func (a PositionStruct) CompareSwitch(b PositionStruct) int {
	switch {
	case a.Layer == b.Layer:
		switch {
		case a.X == b.X:
			switch {
			case a.Y == b.Y:
				switch {
				case a.Z == b.Z:
					return 0
				case a.Z < b.Z:
					return -1
				default: // a.Z > b.Z
					return 1
				}
			case a.Y < b.Y:
				return -1
			default: // a.Y > b.Y
				return 1
			}
		case a.X < b.X:
			return -1
		default: // a.X > b.X
			return 1
		}
	case a.Layer < b.Layer:
		return -1
	default: // a.Layer > b.Layer
		return 1
	}
}

var structCases = []struct {
	Name string
	A, B PositionStruct
}{
	{Name: "Same Layer", A: PositionStruct{Layer: 0}, B: PositionStruct{Layer: 0}},
	{Name: "Lesser Layer", A: PositionStruct{Layer: 0}, B: PositionStruct{Layer: 1}},
	{Name: "Greater Layer", A: PositionStruct{Layer: 1}, B: PositionStruct{Layer: 0}},
	{Name: "Same X", A: PositionStruct{Layer: 0, X: 0}, B: PositionStruct{Layer: 0, X: 0}},
	{Name: "Lesser X", A: PositionStruct{Layer: 0, X: 0}, B: PositionStruct{Layer: 0, X: 1}},
	{Name: "Greater X", A: PositionStruct{Layer: 0, X: 1}, B: PositionStruct{Layer: 0, X: 0}},
	{Name: "Same Y", A: PositionStruct{Layer: 0, X: 0, Y: 0}, B: PositionStruct{Layer: 0, X: 0, Y: 0}},
	{Name: "Lesser Y", A: PositionStruct{Layer: 0, X: 0, Y: 0}, B: PositionStruct{Layer: 0, X: 0, Y: 1}},
	{Name: "Greater Y", A: PositionStruct{Layer: 0, X: 0, Y: 1}, B: PositionStruct{Layer: 0, X: 0, Y: 0}},
	{Name: "Same Z", A: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 0}, B: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 0}},
	{Name: "Lesser Z", A: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 0}, B: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 1}},
	{Name: "Greater Z", A: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 1}, B: PositionStruct{Layer: 0, X: 0, Y: 0, Z: 0}},
}

func BenchmarkPositionStructIf(b *testing.B) {
	for _, x := range structCases {
		b.Run(x.Name, func(b *testing.B) {
			for i := 0; i < b.N; i++ {
				x.A.CompareIf(x.B)
			}
		})
	}
}

func BenchmarkPositionStructSwitch(b *testing.B) {
	for _, x := range structCases {
		b.Run(x.Name, func(b *testing.B) {
			for i := 0; i < b.N; i++ {
				x.A.CompareSwitch(x.B)
			}
		})
	}
}

type PositionSlice []float64

func (a PositionSlice) CompareFor(b PositionSlice) int {
	for i := 0; i < len(a); i++ {
		if a[i] < b[i] {
			return -1
		} else if a[i] > b[i] {
			return 1
		}
	}
	return 0
}

func (a PositionSlice) CompareIndex(b PositionSlice) int {
	if a[0] == b[0] {
		if a[1] == b[1] {
			if a[2] == b[2] {
				if a[3] == b[3] {
					return 0
				} else if a[3] < b[3] {
					return -1
				}
				return 1
			} else if a[2] < b[2] {
				return -1
			}
			return 1
		} else if a[1] < b[1] {
			return -1
		}
		return 1
	} else if a[0] < b[0] {
		return -1
	}
	return 1
}

var sliceCases = []struct {
	Name string
	A, B PositionSlice
}{
	{Name: "Same Layer", A: PositionSlice{0, 0, 0, 0}, B: PositionSlice{0, 0, 0, 0}},
	{Name: "Lesser Layer", A: PositionSlice{0, 0, 0, 0}, B: PositionSlice{1, 0, 0, 0}},
	{Name: "Greater Layer", A: PositionSlice{1, 0, 0, 0}, B: PositionSlice{0, 0, 0, 0}},
	{Name: "Same X", A: PositionSlice{0, 0, 0, 0}, B: PositionSlice{0, 0, 0, 0}},
	{Name: "Lesser X", A: PositionSlice{0, 0, 0, 0}, B: PositionSlice{0, 1, 0, 0}},
	{Name: "Greater X", A: PositionSlice{0, 1, 0, 0}, B: PositionSlice{0, 0, 0, 0}},
	{Name: "Same Y", A: PositionSlice{0, 0, 0, 0}, B: PositionSlice{0, 0, 0, 0}},
	{Name: "Lesser Y", A: PositionSlice{0, 0, 0, 0}, B: PositionSlice{0, 0, 1, 0}},
	{Name: "Greater Y", A: PositionSlice{0, 0, 1, 0}, B: PositionSlice{0, 0, 0, 0}},
	{Name: "Same Z", A: PositionSlice{0, 0, 0, 0}, B: PositionSlice{0, 0, 0, 0}},
	{Name: "Lesser Z", A: PositionSlice{0, 0, 0, 0}, B: PositionSlice{0, 0, 0, 1}},
	{Name: "Greater Z", A: PositionSlice{0, 0, 0, 1}, B: PositionSlice{0, 0, 0, 0}},
}

func BenchmarkPositionSliceFor(b *testing.B) {
	for _, x := range sliceCases {
		b.Run(x.Name, func(b *testing.B) {
			for i := 0; i < b.N; i++ {
				x.A.CompareFor(x.B)
			}
		})
	}
}

func BenchmarkPositionSliceIndex(b *testing.B) {
	for _, x := range sliceCases {
		b.Run(x.Name, func(b *testing.B) {
			for i := 0; i < b.N; i++ {
				x.A.CompareIndex(x.B)
			}
		})
	}
}
```