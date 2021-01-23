Z01 means Zeichnung 01, the first example drawing.
I do not intend to do more than 99 example drawings.

There are no computed elements in this drawing.

![screenshot of drawing Z01](https://github.com/federgraph/documentation-drawings/blob/main/images/Z01-Viereck.png)

- It is a 2D drawing.
- the drawing elements do not need to be sorted.
- It has a label which is not necessary.
- The circles are used to define the corner points of the 

Note that the circle elements are the defining points in the drawing.

- You can change the position of a Circle.
- Overridden method **InitDefaultPos** is called when you reset the drawing.

The Line elements connect the *dots* by referencing two circle elements.
Note that through the parameters of a Line you do manipulate the second point of the line.

```delphi
  L := TRggLine.Create('A0B0');
  L.StrokeColor := TRggColors.Gray;
  L.Point1 := A0;
  L.Point2 := B0;
  Add(L);
```
Elements need to be created and added to the drawing.
The order of adding elements determines the position in the list of drawing elements.
In the code and in the image above you can see that 
the Circle elements are created before the Line elements, but added to the drawing after the Line elements.

These documentation drawings do not have many elements.
When you create a drawing you will need to be clear about the structure of the drawing of course,
but you do not need to know how it will be drawn to the *canvas*.

> The pink text in the image above is the HelpText label.
