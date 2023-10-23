# Api to draw module
Import it like this:
```go
import (
    "github.com/dimkauzh/vertex/src/draw"
)
```
## Functions
```go
func DrawLine(x1, y1, x2, y2 float32, color [3]float32)
func DrawRect(x, y float32, height, width float32, color [3]float32)
func SetBackgroundColor(color [3]float32)
func SetPixel(x, y int32, color [3]float32)
```