The Logo drawing is similar to the Viereck drawing, just with more points and more lines.

![screenshot of drawing Z02](https://github.com/federgraph/documentation-drawings/blob/main/images/Z02-Logo.png)

As you can see in method **InitDefaultPos** I have carefully crafted the perfect positions for the points.

```
// setup of coordinates for the RiggVar logo.
procedure TRggDrawingZ02.InitDefaultPos;
var
  ox, oy, f: single;
begin
  f := 40;
  ox := 50;
  oy := 750;

  D0.Center.X := ox + 8 * f;
  D0.Center.Y := oy - 1 * f;
  D0.Center.Z := 0;

  P0.Center.X := ox + 3 * f;
  P0.Center.Y := oy - 4 * f;
  P0.Center.Z := 0;

  C0.Center.X := ox + 15 * f;
  C0.Center.Y := oy - 4 * f;
  C0.Center.Z := 0;

  D.Center.X := ox + 5 * f;
  D.Center.Y := oy - 10 * f;
  D.Center.Z := 0;

  P.Center.X := ox + 1 * f;
  P.Center.Y := oy - 10 * f;
  P.Center.Z := 0;

  C.Center.X := ox + 3 * f;
  C.Center.Y := oy - 16 * f;
  C.Center.Z := 0;
end;
```

Single precision floating point values are used to specify coordinates.
This is because the drawing is done using floats (singles).
The logo coordinates could be Integers.
They are all laying exactly on the raster.
This is the case only for the logo.

## Home work

You could play with the colors if you wanted.