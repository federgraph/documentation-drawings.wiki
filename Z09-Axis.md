The axis example is a 3D example which serves the purpose of testing out 3D rotations.

![screenshot of drawing Z09](https://github.com/federgraph/documentation-drawings/blob/main/images/Z09-Axis.png)

In the picture you can see 16 generic buttons.

```delphi
procedure TRggDrawingZ09.InitButtons(BG: TRggButtonGroup);
begin
  { Will only be called if Buttons have been created. }
  inherited; { will call Reset }

  BG.Btn1.OnClick := Btn1Click;
  BG.Btn2.OnClick := Btn2Click;
  BG.Btn3.OnClick := Btn3Click;
  BG.Btn4.OnClick := Btn4Click;
  BG.Btn5.OnClick := Btn5Click;
  BG.Btn6.OnClick := Btn6Click;

  BG.Btn1.Text := '-X';
  BG.Btn2.Text := '+X';

  BG.Btn3.Text := '-Y';
  BG.Btn4.Text := '+Y';

  BG.Btn5.Text := '-Z';
  BG.Btn6.Text := '+Z';
end;

procedure TRggDrawingZ09.Btn1Click(Sender: TObject);
begin
  { TH is the TransformHelper } 
  TH.Rotation.X := DegToRad(10);
  TH.Rotation.Y := 0;
  TH.Rotation.Z := 0;
  TH.Draw;
  TH.GetEulerAngles;
end;
```

It is up to you to configure a button click event handler method for any or each of these generic buttons.

The buttons exist as part of the user interface (the form) and will be reset to the default caption with no event handler assigned if you select another drawing.

This example can be used to see how buttons can be configured for the drawing.

I can see that it is not easy to understand how the 3D rotations are actually done.
I am using a matrix to do the rotations.
The details are in the code of the main form and library unit.

## Home work

Make yourself familiar with how a button can be configured,
just in case you will come up with a useful use case in the future. 

- Find out what button with caption -X does.
- Rotate the graph with the mouse.
- Repeat with right mouse button down.
- Reset the sample and rotate again.
- Do it without a mouse, on a touch screen device or by using a touch pad.

Learn how to rotate a 3D graph. Stop if you know how.