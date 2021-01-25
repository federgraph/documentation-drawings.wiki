The sine function is used here to demo the Chart element.

The Chart is a polyline which appears inside a box. The box can be placed arbitrarily and resized.

![screenshot of drawing Z19](https://github.com/federgraph/documentation-drawings/blob/main/images/Z19-Chart.png)

You can drag points A and B to change the position and size of the Chart.

```delphi
  Chart := TRggChart.Create;
  Chart.Caption := 'Test';
  Chart.StrokeThickness := 1;
  Chart.StrokeColor := TRggColors.Dodgerblue;
  Chart.InitDefault;
  Chart.Box.X := 250;
  Chart.Box.Y := 250;
  Chart.Box.Width := 400;
  Chart.Box.Height := 200;
  Chart.WantRectangles := True;
  Chart.WantCurve := True;
```

Since an InitDefault method exists in the TRggChart class I don't have to do much.
The overloaded Compute method of the drawing merely deals with the screen size of the Chart:

```delphi
procedure TRggDrawingZ19.Compute;
var
  t: TRggPoint3D;
begin
  t := B0.Center - A.Center;

  Chart.Box.X := Round(A.Center.X);
  Chart.Box.Y := Round(A.Center.Y);

  Chart.Box.Width := Round(t.X);
  Chart.Box.Height := Round(t.Y);
end;
```