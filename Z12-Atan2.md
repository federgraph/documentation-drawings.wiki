You move point C (Circle C) and watch angle alpha (Arc alpha) as well as the content of the topmost label.

Testing out Atan instead of Atan2 is also possible,
just pass a different parameter to the constructor when you register the sample.

![screenshot of drawing Z12](https://github.com/federgraph/documentation-drawings/blob/main/images/Z12-Atan2.png)

This drawing is an example of how you can define slightly different drawings in the same class.

## Home work

Please correct me if something is wrong.

Use English language Wikipedia to learn about the Atan2 function.
There you will find a 3D plot!

Before using Atan or Atan2 functions in your own code it helps to make yourself familiar with how it is *supposed to work*,
or what the difference between them is.
This can be done interactively in a documentation drawing.

The Atan and Atan2 functions are a built in function from unit System.Math.
Documentation drawings were created to test my very own functions,
but can be used to test built in functions too.

In the picture below - can you say if this a plot of Atan or Atan2 ?

![screenshot of Atan plot](https://github.com/federgraph/documentation-drawings/blob/main/images/FC98U-ATAN-01.png)

The picture above is a screenshot of the Federgraph application.
In the *Federgraph* application you can edit and compile shader code for a plot like this.

```cpp
cbuffer VSConsts: register(b0)
{
  float4x4 MVPMatrix;

  float3 P1;
  float Divi1;
  float3 P2;
  float Divi2;
  float3 P3;
  float Divi3;
  float3 P4;
  float Divi4;

  float4 ParamL;
  float4 ParamK;
  float4 OptioM;
  float4 TE;

  float4 MP01;
  float4 MP02;
  float4 MP03;
  float4 MP04;
}

struct VSInput
{
  float3 Pos: POSITION;
};

struct VSOutput
{
  float4 Pos: SV_POSITION;
  float2 Tex: TEXCOORD;
};

VSOutput VSMain(VSInput input)
{
  VSOutput o;
  float OffsetX = MP01.x;
  float OffsetY = MP01.y;
  float OffsetZ = MP01.z;
  float RangeX = MP02.w;
  float RangeY = MP03.w;

  float x, y, z;
  x = RangeX * input.Pos.x + OffsetX;
  y = RangeY * input.Pos.y + OffsetY;
  z = atan2(x, y) * 10 - OffsetZ;

  float4 p = float4(x, y, z, 1.0);

  float te1 = TE.x;
  float te2 = TE.y;

  o.Tex.x = (input.Pos.x + te1) / te2;
  o.Tex.y = (z + te1) / te2;

  o.Pos = mul(MVPMatrix, p);
  return o;
};
```
To recreate the image in the Federgraph application you can do this:

- Start the Federgraph app (from tile in start menu).
- Bring up the *Shader Edit* form with button **SE**.
- Paste the code above into the Memo.
- Press button **VS Save**.
- Press button **VS Compile**.
- Press button **VS Update**.
- Play with the colors (color scheme and texture parameters).

> But is easier to test out Atan2 in a 2D documentation drawing.