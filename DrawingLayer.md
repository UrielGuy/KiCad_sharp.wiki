Drawings layer are either the EdgeCuts, FSilk or BSilk layers. You can draw lines, circles, arcs, and text.
Text is text, Just look at the AddText method. 
For all of the other the trick is you can continuously draw - every time an arc or a line ends the library saves all of the details to continue drawing from the same point. All of the methods called "Continue... " make use of that and allow various ways to continue. To set a start point either draw a line/arc with a begining and an end, or my prefered method - call SetTraceStart, which takes a Pad, a point or a via.

My favorite feature: continue line with an arc of a certain angle. useful for boards with rounded corners:

```
            PointF start = new PointF(corner_r, 0);
            pcb.Edge.AddLine(start, new PointF(size.Width - corner_r, 0));
            pcb.Edge.ContinueArc(3, -90);
            pcb.Edge.ContinueLine(new PointF(size.Width, size.Height - corner_r));
            pcb.Edge.ContinueArc(3, -90);
            pcb.Edge.ContinueLine(new PointF(corner_r, size.Height));
            pcb.Edge.ContinueArc(3, -90);
            pcb.Edge.ContinueLine(new PointF(0, corner_r));
            pcb.Edge.ContinueArc(3, -90);
            pcb.Edge.ContinueLine(start);
```
Using this you can easily create any polygon with ease. 