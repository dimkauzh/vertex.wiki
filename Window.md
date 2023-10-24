# Api to entity
Import it like this:
```go
import (
  "github.com/dimkauzh/vertex/src/window"
)
```

## Variables
```go
const True int = 1
const False int = 0
```

## Structs
```go
type Window struct {
  Window *glfw.Window
  Width  int
  Height int
  Title  string
}
```

## Functions
```go
func (w *Window) Loop() -> bool
// Deprecated: No longer needed because of the integration into the Loop() method
func (w *Window) Refresh()
func NewWindow(width int, height int, title string) -> Window
func NewCustomWindow(width, height int, title string, resizable int) -> Window
```