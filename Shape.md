# Api to shape module
Import it like this:
```go
import (
    "github.com/dimkauzh/vertex/src/shape"
)
```

## Structs
```go
type Rect struct {
  Pos    vector.Vector2D
  Width  float32
  Height float32
  Color  [3]float32
}
```

## Functions
```go
func (r *Rect) Draw()
func NewRect(x, y, width, height float32, color [3]float32) -> *Rect
```