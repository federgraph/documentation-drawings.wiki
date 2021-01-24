Compare this drawing to the basic Triangle example.
Here I have added the angles - the *angles* are TRggArc elements.

```
  W := TRggArc.Create('Alpha');
  W.StrokeColor := TRggColors.Red;
  W.Point1 := A;
  W.Point2 := B;
  W.Point3 := C;
  Add(W);
```

![screenshot of drawing Z08](https://github.com/federgraph/documentation-drawings/blob/main/images/Z08-Arc.png)

There is no computation to be done in the drawing.

When you look at the code of the drawing you can see that it is not necessary to have a field for the element in the definition of the class.
Sometimes it is enough to add elements to the list of elements.

Examine the code:
- Angle Alpha is a field of class TRggDrawingZ08.
- Angle Beta is not.

You need to hold on to the object reference of the element if you want to use it in a computation.
But this drawing does not do any computations.

You may want to change the position where the arc itself and the caption of the arc are displayed before you make a screenshot for some static documentation.

## Home work

It is not easy to get the Arcs right, can you please test again?

Are the Arcs always displayed correctly when you move a triangle corner point or change a triangle side length?

- What happens when you swap Point1 and Point3 of an Arc in code?
- Try changing the radius of the Arc with the mouse wheel.
- Change the location of the caption of an Arc, interactively. Use Ctrl and Shift-Ctrl while wheeling.