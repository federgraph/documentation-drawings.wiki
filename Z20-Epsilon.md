This drawing uses two instances of the Chart element.

![screenshot of drawing Z20](https://github.com/federgraph/documentation-drawings/blob/main/images/Z20-Epsilon.png)

Actually it is a test for the TSchnittKK class.

What is tested is a scenario where the center points of two circles with the same radius are almost identical,
different only by a small value,
similar to Epsilon,
a small values used when comparing two floating point values.

I computer the intersection points and monitor SchnittPunkt 1.
The x value is plotted in one of the Chart elements,
and the y value in the other Chart element,
you see two curves.

Thes example has been built on top of Z13-SchnittKK.
You can play with M1 and M2, but these do not have any influence on the Charts.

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
- Convince yourself the parameter Range should not be negative.