Z01 means Zeichnung 01, the first example drawing.
I do not intend to do more than 99 example drawings.

A Viereck is a quadrilateral, correct me if I am wrong.

There are no computed elements in this drawing.
I do intend to make a drawing that is a basic four bar linkage later which will look similar, but which will have some computed elements.
So it is nice that we start with a basic example.

There is not much to say about  **Z01**.
I recommend that you look at the code, because it should be pretty straight forward to figure out how it works.

![screenshot of drawing Z01](https://github.com/federgraph/documentation-drawings/blob/main/images/Z01-Viereck.png)

- It is a 2D drawing.
- the drawing elements do not need to be sorted.
- It has a label which is not necessary.
- The circles are used to define the corner points of the 

Note that the circle elements are the defining points in the drawing.

- You can change the position of a Circle.
- Overridden method **InitDefaultPos** is called when you reset the drawing.

The Line elements connect the *dots* by referencing two circle elements.
Note that through the parameters of a Line you do manipulate the second point of the line.

```delphi
  L := TRggLine.Create('A0B0');
  L.StrokeColor := TRggColors.Gray;
  L.Point1 := A0;
  L.Point2 := B0;
  Add(L);
```
Elements need to be created and added to the drawing.
The order of adding elements determines the position in the list of drawing elements.
In the code and in the image above you can see that 
the Circle elements are created before the Line elements, but added to the drawing after the Line elements.

These documentation drawings do not have many elements.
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

I use a tool that can converts a help text from a text editor into code that fills a TStringsList ML.
Below you an see how the help text is initialized.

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

# Home work wanted?

I have never been a fan of home work,
but I will suggest something nonetheless, because teachers are in my target group,
and they cannot live without?

But if if this kind of thing is mandatory in your environment - I suggest the following:

- Morph the drawing in a triangle.
- Delete the help text label.

You do not have to add code.
It is easier to delete code than to add code.
Z01 is an easy example.

You want more home work?

- Use git to revert any changes to the drawing.
- Then add a diagonal line A0B.