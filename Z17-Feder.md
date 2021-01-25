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

## Home work

- Regard the term Feder as something positive.
- Learn how it is pronounced in German language.

Feder is an overloaded term.
In German language it has two meanings.

Spring in English language also has two meanings, at least.

Spring in the domain of software development is something completely different,
and you don't even know whether I am thinking of java development or Delphi development.
Further, I can assure you that *my Feder* has nothing to do with the Feder in the Apache project logo.

> A Feder is simply a **Maschinenbauelement**.

There are three basic mechanical elements: Feder, Masse, Dämpfung.
In electric circuits the equivalent would be: Inductivity, Capacity, Resistance.

Give me one reason why I should not have some consistency in my terminology.