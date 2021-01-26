Z01 means Zeichnung 01, the first example drawing.
I do not intend to do more than 99 example drawings.

A Viereck is a quadrilateral, correct me if I am wrong.

There are no computed elements in this drawing.
It is nice that we start with a basic example.
Later I intend to make a drawing that is a basic four bar linkage which will look similar, but which will have some computed elements.

There is not much to say about  **Z01**.
I recommend that you look at the code, it should be pretty straight forward to figure out how it works.

![screenshot of drawing Z01](https://github.com/federgraph/documentation-drawings/blob/main/images/Z01-Viereck.png)

- Z01 is a 2D drawing.
- The drawing elements do not need to be sorted.
- It has a label which is not necessary.
- Circle elements are used to define the corner points of the Viereck.
- You can change the position of a Circle.
- You can also change the length and angle of a Line element.

Elements need to be created and added to the drawing.
The order of adding elements determines the position in the list of drawing elements.
In the code and in the image above you can see that 
the Circle elements are created before the Line elements, but added to the drawing after the Line elements.

```delphi
constructor TRggDrawingZ01.Create;
var
  L: TRggLine;
begin
  inherited;
  Name := 'Z01-Viereck';
  WantSort := False;

  { Help Text }

  HT := TRggLabel.Create;
  HT.Caption := 'HelpText';
  HT.Text := GetHelpText;
  HT.StrokeColor := TRggColors.Tomato;
  HT.IsMemoLabel := True;
  HT.Position.Y := 500;
  Add(HT);

  { Points }

  A0 := TRggCircle.Create('A0');
  A0.StrokeColor := TRggColors.Orangered;

  B0 := TRggCircle.Create('B0');
  B0.StrokeColor := TRggColors.Blue;

  A := TRggCircle.Create('A');
  A.StrokeColor := TRggColors.Orangered;

  B := TRggCircle.Create('B');
  B.StrokeColor := TRggColors.Blue;

  InitDefaultPos;

  { Lines }

  L := TRggLine.Create('A0B0');
  L.StrokeColor := TRggColors.Gray;
  L.Point1 := A0;
  L.Point2 := B0;
  Add(L);

  L := TRggLine.Create('A0A');
  L.StrokeColor := TRggColors.Red;
  L.Point1 := A0;
  L.Point2 := A;
  Add(L);

  L := TRggLine.Create('B0B');
  L.StrokeColor := TRggColors.Blue;
  L.Point1 := B0;
  L.Point2 := B;
  Add(L);

  L := TRggLine.Create('AB');
  L.StrokeColor := TRggColors.Lime;
  L.Point1 := A;
  L.Point2 := B;
  Add(L);

  { Add points last so that they are drawn in front. }
  Add(A0);
  Add(B0);
  Add(A);
  Add(B);
end;
```

A Circle element - an instance of the TRggCircle class - is a point or a *dot* with coordinates.

The Line elements connect the *dots* by referencing two Circle elements.
Note that through the parameters of a Line you do manipulate the second point of the Line.

Overridden method **InitDefaultPos** is called when you reset the drawing.
You find it in the code, in the GitHub repository, in the source code file for the drawing.
InitDefaultPos is a good place to specify the initial coordinate values of the Circle elements.

```delphi
procedure TRggDrawingZ01.InitDefaultPos;
begin
  A0.Center.X := 100;
  A0.Center.Y := 400;
  A0.Center.Z := 0;

  { similar for B0, A, B}
end;
```

Documentation drawings do not have many elements.
When you create a drawing you will need to be clear about the structure of the drawing of course,
but you do not need to know how it will be drawn to the *canvas*.

> The pink text in the image above is the HelpText label.

## Optional Help Text label

Given below is the content of the help text label.
If you want to improve on it, start by editing the text here:

```
First select a drawing element, Circle or Line, and play with Params.

Change Param 1 with mouse wheel.
Change Param 2 with Shift-Wheel.
  Make sure the mouse is over the drawing when you wheel.

A Circle element can be moved in x and y direction.
A Line element maps length and angle to params 1 and 2.

Drag a Selected circle with the mouse.

Press Esc key to reset the drawing.
  For other keyboard shortcuts see drawing Z10-Lager.
```

I use a tool to convert help text taken from a text editor into code that fills a TStringList.
Below you can see how the help text is initialized in the samples.

```delphi
type
  TRggDrawingZ01 = class(TRggDrawing)
  private
    function GetHelpText: string;
  public
    A0: TRggCircle;
    B0: TRggCircle;
    A: TRggCircle;
    B: TRggCircle;
    HT: TRggLabel;
    constructor Create;
    procedure InitDefaultPos; override;
  end;

constructor TRggDrawingZ01.Create;
begin
  { Help Text }

  HT := TRggLabel.Create;
  HT.Caption := 'HelpText';
  HT.Text := GetHelpText;
  HT.StrokeColor := TRggColors.Tomato;
  HT.IsMemoLabel := True;
  HT.Position.Y := 500;
  Add(HT);
end;

function TRggDrawingZ01.GetHelpText: string;
begin
  ML.Add('First select a drawing element, Circle or Line, and play with Params.');
  ML.Add('');
  ML.Add('Change Param 1 with mouse wheel.');
  ML.Add('Change Param 2 with Shift-Wheel');
  ML.Add('  Make sure the mouse is over the drawing when you wheel.');
  ML.Add('');
  ML.Add('A Circle element can be moved in x and y direction.');
  ML.Add('A Line element maps length and angle to params 1 and 2.');
  ML.Add('');
  ML.Add('Drag a Selected circle with the mouse.');
  ML.Add('');
  ML.Add('Press Esc key to reset the drawing.');
  ML.Add('  For other keyboard shortcuts see drawing Z10-Lager.');
  result := ML.Text;
  ML.Clear;
end;
```

Help text on the drawing is entirely optional,
and should perhaps be added when you think you have finished the drawing?

# Home work wanted?

I have never been a fan of home work,
but I will suggest something nonetheless, because teachers are in my target group,
and they cannot live without?

So - if this kind of thing is mandatory in your environment - I suggest the following:

- Morph the drawing into a triangle.
- Delete the help text label.

It is easier to delete code than to add code.

You want more home work?

- Use git to revert any changes to the drawing.
- Then add a diagonal line A0B.