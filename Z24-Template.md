
I will use the template drawing to explain how to setup a TRggParam instance.

## TRggParam

The visual of the TRggParam element consists two lines and the text.

```Delphi
type
  TRggParam = class(TRggElement)
  private
    FOriginValue: single;
    FPixelValue: single;
    FScale: single;
    FBaseValue: single;
    procedure SetPixelValue(const Value: single);
    function GetParamValue: single;
    procedure SetParamValue(const Value: single);
    procedure SetScale(const Value: single);
    procedure SetBaseValue(const Value: single);
  public
    StartPoint: TPointF;
    Text: string;
    constructor Create;
    procedure Reset;
    procedure Param1(Delta: single); override;
    procedure Draw(g: TCanvas); override;
    property PixelValue: single read FPixelValue write SetPixelValue;
    property BaseValue: single read FBaseValue write SetBaseValue;
    property OriginValue: single read FOriginValue;
    property ParamValue: single read GetParamValue write SetParamValue;
    property Scale: single read FScale write SetScale;
  end;

implementation

constructor TRggParam.Create;
begin
  inherited;
  TypeName := 'Param';
  FScale := 1.0;
  FOriginValue := 400;
  FPixelValue := FOriginValue;
  StartPoint := TPointF.Create(10, 10);
  StrokeThickness := 2.0;
  StrokeColor := TRggColors.Gray;
  ShowCaption := True;
end;

function TRggParam.GetParamValue: single;
begin
  result := FBaseValue + (FPixelValue - FOriginValue) * FScale;
end;

procedure TRggParam.SetParamValue(const Value: single);
begin
  FPixelValue := FOriginValue - (FBaseValue - Value) / FScale;
end;
```

**ParamValue** represents the actual value.
- Use ParamValue to update the Text.
- Use ParamValue in the computations.

The context of **Text** is perceived as the Label of the Param.
- You need to update the Text in the compute method of the drawing.

The **StartPoint** is the position of the element where it is drawn to the canvas (top and left position of element visual).

**OriginValue** corresponds to the zero position of the *thumb*.
- It is the value of the *Origin*, the default position.
- It is a constant value, equal to the length of the yellow line in pixels.
- It is the right end of the yellow line in pixels, measured from the start of the yellow line.
- It should be perceived as the (horizontal) middle of the element.

**PixelValue** is the value that is changed with the mouse wheel.
- It is equal to the length of the blue (navy) line in pixels.
- Most of the time you will NOT set the PixelValue programmatically.

**BaseValue** is the *offset* of the actual value.
- It is the actual value corresponding to OriginValue.
- ParamValue = BaseValue when PixelValue = OriginalValue.
- The default value for BaseValue is zero.

## Example

> ParamValue in ( 2 ... 4 )

You have a Param that should start out with the default value of 3.
And you want to change the value with the mouse wheel between 2 and 4.

When the drawing is first shown the length of the blue line should be equal to the length of the yellow line.

When you select Param as the current element and scroll the mouse wheel,
the length of the blue line will change to reflect the actual value of the parameter.

```Delphi
constructor TRggDrawingZ24.Create;
begin
  Param := TRggParam.Create;
  Param.Caption := 'Input';
  Param.StrokeColor := TRggColors.Teal;
  Param.StartPoint.Y := 2 * Raster;
  Param.BaseValue := 3;
  Param.Scale := 2 / Param.OriginValue;
  Add(Param);
end;

procedure TRggDrawingZ24.Compute;
begin
  inherited;
  Param.Text := Format('ParamValue = %.2f', [Param.ParamValue]);
end;

procedure TRggDrawingZ24.InitDefaultPos;
begin
  { When reset button is clicked: }
  Param.ParamValue := 3;
end;
```

Watch the Text to see the value.
When you scroll to a value of 2 it will be half the length of the yellow line. 

When you reset the value the blue line will jump back as expected.

Note that at this time of writing I have not implemented any constraints on the value (Minimum and Maximum).


