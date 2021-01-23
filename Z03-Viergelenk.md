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

Imagine that you use compasses to construct first point B and then point C.

![screenshot of drawing Z03](https://github.com/federgraph/documentation-drawings/blob/main/images/Z03-Viergelenk.png)

Note that there is a Line A0A, but no Line AB.
A TSchnittKKCircle element is a special circle element which computes the coordinates of the intersections of two circles.
You can specify which intersection you want to use, when there are two.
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

Do not forget that you can scroll the mouse wheel to change angle Phi - when
RotaLine A0A is selected.

Also watch what happens when you select Arc Phi and change it, surprised?

## Home work

You should look briefly at the source code for the TSchnittKKCircle element,
and inspect how it is used in this example.

- Schnitt is German slang for intersection.
- Kreis is German slang for circle.
- We need to intersect two circles (K and K).
- Here we use first intersection, which is the default to take.


