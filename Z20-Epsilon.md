This drawing uses two instances of the Chart element.

![screenshot of drawing Z20](https://github.com/federgraph/documentation-drawings/blob/main/images/Z20-Epsilon.png)

But this drawing is not a test for the Chart element.
It is a test for the **TSchnittKK** class.

Specifically, it tests a scenario where the center points of two circles with the same radius are almost identical.
The distance between them can be as small as Epsilon - a small value used when comparing two floating point values.
Position of center point 1 (MittelPunkt1) does not change while center point 2 (Mittelpunkt2) is moved along a linear path.
MittelPunkt2 will come close to MittelPunkt1.

I compute the intersections and monitor intersection point 1 (SchnittPunkt1).
- x value is plotted in ChartX
- y value in plotted in ChartY

```delphi
procedure TRggDrawingZ20.Compute;
var
  i: Integer;
  k: single;
  P: TPoint3D;
  Range: single;
  StartValue: single;
begin
  { update the visible intersection Circles, and the Label }

  SKK.SchnittEbene := seXY;
  SKK.Radius1 := 300;
  SKK.Radius2 := 300;
  SKK.MittelPunkt1 := M1.Center.C;
  SKK.MittelPunkt2 := M2.Center.C;
  S1.Center.C := SKK.SchnittPunkt1;
  S2.Center.C := SKK.SchnittPunkt2;

  Bem.Text := 'Bemerkung: ' + SKK.Bemerkung;

  { now reuse SKK to do the Chart }

  SKK.MittelPunkt1 := TPoint3D.Zero;
  SKK.SchnittEbene := seXY;
  SKK.Radius1 := ParamR.RelativeValue;
  SKK.Radius2 := SKK.Radius1;

  Range := ParamR.RelativeValue;
  StartValue := -Range * 0.5;
  P.X := StartValue;
  P.Y := ParamA.RelativeValue;
  P.Z := 0;

  {
    A Chart has IntervalCount + 1 points.

    At minimum we need one interval, or at least two points,
      a start point and an end point.

    If x is in 0..2 and IntervalWidth = 1 then
      3 samples are taken at 0, 1, 2.

    For x in -2..2 and IntervalWidth = 1,
      5 samples will be taken at -2, -1, 0, 1, 2.
      We need 5 = 2 * 2 + 1 samples.
      We need 5 - 1 = 4 Intervals. --> TRggChart.Create(4);
  }
  Assert(IntervalCount > 0);
  Assert(IntervalCount = ChartX.IntervalCount);
  Assert(IntervalCount = ChartY.IntervalCount);
  k := Range / IntervalCount;
  for i := 0 to IntervalCount do
  begin
    P.X := StartValue + i * k;
    SKK.MittelPunkt2 := P;
    ChartX.Poly[i] := SKK.SchnittPunkt1.X;
    ChartY.Poly[i] := SKK.SchnittPunkt1.Y;
  end;
  ChartX.LookForYMinMax;
  ChartY.LookForYMinMax;

  ParamA.Text := Format('Param A = %.2f', [ParamA.RelativeValue]);
  ParamR.Text := Format('Param R = %.2f', [ParamR.RelativeValue]);
end;
```

I hope that explains the name of the example.

The example has been built on top of example Z13-SchnittKK.
As a leftover of that example you can still manipulate the position of M1 and M2, but M1 and M2 do not influence the curves you see.

> The data for the chart is computed using an instance of TRggSchnittKK that is part of the TRggDrawingKK class.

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
- Look at how the data for the Chart is computed in TRggDrawingZ20.
- Play with Parameter Abstand (distance).
- Interpret the Chart curves for distance = 0.
- Convince yourself that Parameter Range should not be negative.
- Try out different number of intervals.
- Remove all unnecessary stuff.