This drawing has two computed points (**B** and **C**).

```delphi
  B := TSchnittKKCircle.Create;
  B.Caption := 'B';
  B.StrokeColor := TRggColors.Blue;
  B.MP1 := A;
  B.MP2 := B0;

  C := TSchnittKKCircle.Create;
  C.Caption := 'C';
  C.StrokeColor := TRggColors.Lime;
  C.MP1 := A;
  C.MP2 := B;
```

Imagine that you use compasses to construct point B and C.

![screenshot of drawing Z03](https://github.com/federgraph/documentation-drawings/blob/main/images/Z03-Viergelenk.png)

Note that there is a Line A0A, but no Line AB.
A TSchnittKKCircle element is a special Circle element which computes the coordinates of the intersections of two circles.
You can specify which intersection you want to use.
The TSchnittKKCircle element will draw a circle and two lines.

```delphi
  TRggDrawingZ03 = class(TRggDrawing)
  private
    Count: Integer;
    ox: single;
    oy: single;
    SchnittKK: TSchnittKK;
    rP: TRiggPoints;
    procedure UpdateKoppelkurve;
    function GetHelpText: string;
    function PsiVonPhi(phi, l1, l2, l3, l4: single; out sv: Boolean): single;
  public
    A0: TRggCircle;
    B0: TRggCircle;
    A: TRggCircle;
    B: TSchnittKKCircle;
    C: TSchnittKKCircle;

    A0B0: TRggLine;
    A0A: TRggLine;

    LabelB: TRggLabel;
    LabelC: TRggLabel;
    LabelPhi: TRggLabel;

    KK: TRggPolyCurve; // yellow KoppelKurve

    Phi: TRggArc;

    HT: TRggLabel;

    constructor Create;
    destructor Destroy; override;

    procedure InitDefaultPos; override;
    procedure Compute; override;
  end;
```

> The Viergelenk is an advanced example.

Do not forget that you can scroll the mouse wheel to change angle Phi,
when RotaLine A0A is selected.

Watch what happens when you select Arc Phi and change it, surprised?

## Home work

You should look briefly at the source code for the TSchnittKKCircle element,
and inspect how it is used in this example.

- Schnitt is German slang for intersection.
- Kreis is German slang for circle.
- We need to intersect two circles (K and K).
- Here we use the first intersection, which is the default to take.

When I talk about Circles I mean the points of the drawing.
They are drawn to the canvas (screen) as small circles.
And they are instances of the TRggCircle class.
I hope that the confusion will disappear once you have understood what I mean when I talk about Circles.
Do not confuse the TRggCircle class with the TRggBigCircle class, which you will see in Z13.
I will call instances of the TRggBigCircle class circles as well.

> Talking about code (writing Prosa) should be forbidden.

Use Ctrl-Click in the IDE code editor to jump from the declaration to the implementation in the library:

```delphi
  TRggDrawingZ03 = class(TRggDrawing)
  private
    Count: Integer;
    ox: single;
    oy: single;
    SchnittKK: TSchnittKK;
    rP: TRiggPoints;
    procedure UpdateKoppelkurve;
    function GetHelpText: string;
    function PsiVonPhi(phi, l1, l2, l3, l4: single; out sv: Boolean): single;
  public
    A0: TRggCircle;
    B0: TRggCircle;
    A: TRggCircle;
    B: TSchnittKKCircle; // <-- use Ctrl-Click to find out more!
    C: TSchnittKKCircle;

    A0B0: TRggLine;
    A0A: TRggLine;

    LabelB: TRggLabel;
    LabelC: TRggLabel;
    LabelPhi: TRggLabel;

    KK: TRggPolyCurve;

    Phi: TRggArc;

    HT: TRggLabel;

    constructor Create;
    destructor Destroy; override;

    procedure InitDefaultPos; override;
    procedure Compute; override;
  end;
```