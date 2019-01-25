Traces is where you draw traces.There are a plethora of methods there.
My favorite way of using it is calling `pcb.Traces.SetStartPoint()` which can take a point, a via or a pad (most useful), and then use `pcb.Traces.Continue...` methods, which will continue the trace with various lines or arcs. 
Adding a via (using `DrawVia` or `ContinueWithVia` will switch the drawing to the other side of the board.
Calling any relevant function will return the corresponding object (`Line`, `Arc`, or `Via`)  
