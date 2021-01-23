Suffice it to say that I needed a Feder element, which in English is a spring (but not a season of the year).

![screenshot of drawing Z17](https://github.com/federgraph/documentation-drawings/blob/main/images/Z17-Feder.png)

The drawing is a demonstration of the Feder element.

```delphi
  TRggFederLine = class(TRggPolyLine)
  private
    function RotateDegrees(ov: TPoint3D; wi: single): TPoint3D;
  public
    constructor Create(ACaption: string = '');
    procedure Draw(g: TCanvas); override;
  end;
```

TRggFederLine inherits from TRggPolyLine,
which inherits from TRggLine,
which means that it is a TRggLine,
between two points.
