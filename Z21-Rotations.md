This test drawing is similar to Z09, except that here I am testing Euler angles.

Rotations with the mouse are relative and accumulate in the rotation matrix.

Sometimes when I need to rebuild the rotation matrix I need to retrieve Euler angles,
because I do not keep absolute rotation angles.

![screenshot of drawing Z21](https://github.com/federgraph/documentation-drawings/blob/main/images/Z21-Rotations.png)

When you click on button 8 the following happens:
- Euler angles are computed from the matrix components.
- The transformation matrix is reset to Identity.
- The matrix is then rebuilt from absolute angles (Euler Angles).

The result of the button click should be invisible,
the graph should not jump away,
it should stay put where it is,
you may think that nothing happend,
but this is the expected,
you should be alarmed if something visible happens.

First you rotate the graph, then you click on the button and watch that nothing happens.
Sounds boring and tedious?
I think it is quite effective.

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
When there is a problem with the transformations I will come back here and retest.
In the meantime you should be glad that you can safely skip the example.

## Home Work

Study the next example and be done.

( Ignore my advise if you want to dig deeper into the mud than necessary. )

( Do you have a better test? )

( What kind of home work should I have suggested? )

You could look up the term **Euler angles** on Wikipedia.
I have been very sloppy in my wording in this wiki topic.
I am actually using Tait-Bryan angles instead of Proper Euler angles.