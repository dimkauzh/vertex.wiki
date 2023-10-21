# Api to entity
Import it like this:
```go
import (
  "github.com/dimkauzh/vertex/src/window"
)
```
## Structs
```go
type Window struct {
  window *glfw.Window
  width  int
  height int
  title  string
}
```

## Functions
```go
func (w *Window) Loop() -> bool
func (w *Window) Refresh()
func NewWindow(width int, height int, title string) -> Window
```