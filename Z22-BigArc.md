I will let the picture *speak* for itself since I have previously worked on the help text for the sample.

![screenshot of drawing Z22](https://github.com/federgraph/documentation-drawings/blob/main/images/Z22-BigArc.png)

You can use the big arc element as a replacement for the hardware compasses (Zirkel) that I used when I was younger.

```delphi
  Arc := TRggBigArc.Create('C');
  Arc.Point1 := A;
  Arc.Point2 := B;
  Arc.StrokeThickness := 1;
  Arc.StrokeColor := TRggColors.Plum;
  Add(Arc);
```

## Home work

- Select the **BigArc** element and scroll the wheel.
- Watch how the big arc gets *wider or narrower*.