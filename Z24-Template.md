The template drawing may change but the intention is to keep the screenshot valid.

The yellow line is the visual for the Param element.

![screenshot of drawing Z24](https://github.com/federgraph/documentation-drawings/blob/main/images/Z24-Template.png)

You can change the length of the blue line by scrolling the mouse wheel while Param Test is selected.
The blue line on top of the yellow background line can be shorter (for smaller values) or longer (for bigger values).
What that means in terms of the actual value depends on the *scaling* factor and *offset*.

- property Scale = scaling factor
- property BaseValue = offset
- property ParamValue = actual value

With a typical scroll bar or track bar you would expect the default position of the *thumb* to be in the middle of the control.

- Here the default thumb position is at the end of the yellow bar.
- It may extend to the right of the yellow bar.
- I have already refactored the property names at least once but not the visual representation.
- I came up with this design quick and so far I like it.

I will use the *template drawing* Z24 to explain how to setup a TRggParam instance.

## TRggParam

The visual of the TRggParam element consists two lines (yellow and blue) and the text below (here in color teal).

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

Property **ParamValue** represents the actual value.
- Use ParamValue to update the Text.
- Use ParamValue in the computations.

The content of **Text** is perceived as the Label of the Param.
- You need to update the Text in the compute method of the drawing.

**StartPoint** is the position of the element where it is drawn to the canvas (top and left position of element visual).

Property **OriginValue** corresponds to the zero position of the *thumb*.
- It is the value of the *Origin*, the default position, probably in the middle of the screen.
- It is a constant value, equal to the length of the yellow line in pixels.
- It is the right end of the yellow line in pixels, measured from the start of the yellow line.
- It should be perceived as the (horizontal) middle of the element.

Property **PixelValue** is the value that is changed with the mouse wheel.
- It is equal to the length of the blue line in pixels.
- Most of the time you will NOT set the PixelValue programmatically.

Property **BaseValue** is the *offset* of the actual value.
- It is the actual value corresponding to OriginValue.
- ParamValue = BaseValue when PixelValue = OriginValue.
- The default value for BaseValue is zero.

## Example

> ParamValue shall be in ( 2 ... 4 )

You have a Param that should start out with the default value of 3.
And you want to change the value with the mouse wheel between 2 and 4.

When the drawing is first shown the length of the blue line should be equal to the length of the yellow line.

When you select Param as the current element and scroll the mouse wheel,
the length of the blue line will change to reflect the actual value of the parameter.

```Delphi
constructor TRggDrawingZ24.Create;
begin
  Param := TRggParam.Create;
  Param.Caption := 'Test';
//  Param.OriginValue := 200;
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
//  Param.ParamValue := Param.BaseValue;
end;
```

## Home work

Select Param Test as the current element.
Then scroll the mouse wheel, or do the equivalent on a computer without mouse.

> Watch the Text of the Param element and the blue line.

When you scroll to a value of **ParamValue = 2.00** it will be half the length of the yellow line,
because of the way I have set up properties Scale and BaseValue (offset).

When you **Reset** the value (with Esc) - the blue line will jump back to BaseValue,
because I have specified this in method InitDefaultPos.

