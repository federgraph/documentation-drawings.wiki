This test drawing is similar to Z09, except that here I am testing Euler angles.

Rotations with the mouse are relative and accumulate in the rotation matrix.

Sometimes when I need to rebuild the rotation matrix I need to retrieve Euler angles,
because I do not keep absolute rotation angles.

![screenshot of drawing Z21](https://github.com/federgraph/documentation-drawings/blob/main/images/Z21-Rotations.png)

When you click on button 8 then I do this:
- Compute the Euler angles which are absolute angles.
- Reset the transformation.
- Rebuild the matrix from absolute angles.

The result of the button click on button 8 should be invisible.
I mean the graph should not jump away.
It should stay put where it is.

This is more difficult than it sounds and this sample serves the purpose of testing this out.

```delphi
procedure TRggDrawingZ21.Btn8Click(Sender: TObject);
var
  RotR: TPoint3D;
  mr: TMatrix3D;
begin
  RotR := TH.RotationHelper.EulerAnglesFromMatrix(TH.AccuMatrix);
  TH.Reset;
  TH.Rotation := RotR;

  if WantRotation then
  begin
    mr := TH.RotationHelper.EulerAnglesToMatrix(TH.Rotation.X, TH.Rotation.Y, TH.Rotation.Z);
    TH.BuildMatrix(mr);
    TH.UpdateTransform;
  end;

  TH.DrawToCanvas;
  TH.GetEulerAngles;
  TH.ShowRotation(TH.RotationHelper.RotD(TH.Rotation), False);
  TH.Rotation := TPoint3D.Zero;
end;
```
when there is a problem with the transformations I will come back here and test.
In the meantime you should be glad that can safely skip this example.

## Home Work

Study the next example and be done.

( Ignore my advise if you want to dig deeper into the mud than necessary. )