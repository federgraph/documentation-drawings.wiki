This drawing uses two instances of the Chart element.

![screenshot of drawing Z20](https://github.com/federgraph/documentation-drawings/blob/main/images/Z20-Epsilon.png)

But this drawing is not a test for the Chart element.
It is a test for the **TSchnittKK** class.

Specifically, it tests a scenario where the center points of two circles with the same radius are almost identical.
The distance between them can be as small as Epsilon - a small value used when comparing two floating point values.

I hope that explains the name of the example.

I compute the intersection points and monitor SchnittPunkt 1.
The x value is plotted in one of the Chart elements,
the y value in the other Chart element,
you see two curves.

The example has been built on top of example Z13-SchnittKK.
As a leftover of that example you can still manipulate the position of M1 and M2, but M1 and M2 do not influence the curves you see.

> The data for the chart is computed using an instance of the TRggSchnittKK that is part of the TRggDrawingKK class.

```delphi
  TRggDrawingKK = class(TRggDrawing)
  protected
    SKK: TRggSchnittKK;
  public
    constructor Create;
    destructor Destroy; override;
  end;
```
## Home work

- Find the TRggDrawingKK class in the library unit.
- Look at how the data for the chart is computed in TRggDrawingZ20.
- Play with Parameter Abstand (distance).
- Interpret the Chart curves for distance = 0.
- Convince yourself that the parameter Range should not be negative.
- Remove all unnecessary stuff.