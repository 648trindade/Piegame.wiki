_class_ **Piegame::Color**

_Piegame object for color representations_
    
    Color(htmlcolor) -> Color
    Color(r, g, b, a) -> Color
    Color(rgbvalue) -> Color

| value            | description |
| :--------------- | :---------- |
| [Piegame::Color.r](#r) |	Gets or sets the red value of the Color. |
| [Piegame::Color.g](#g) |	Gets or sets the green value of the Color. |
| [Piegame::Color.b](#b) |	Gets or sets the blue value of the Color. |
| [Piegame::Color.a](#a) |	Gets or sets the alpha value of the Color. |
| [Piegame::Color.cmy](#cmy) |	Gets or sets the CMY representation of the Color. |
| [Piegame::Color.hsva](#hsva) |	Gets or sets the HSVA representation of the Color. |
| [Piegame::Color.hsla](#hsla) |	Gets or sets the HSLA representation of the Color. |
| [Piegame::Color.i1i2i3](#i1i2i3)        |	Gets or sets the I1I2I3 representation of the Color. |
| [Piegame::Color.normalize](#normalize)     |	Returns the normalized RGBA values of the Color. |
| [Piegame::Color.correct_gamma](#correct_gamma) |	Applies a certain gamma value to the Color. |

The Color class represents RGBA color values using a value range of 0-255. It allows basic arithmetic operations — binary operations +, -, *, //, %, and unary operation ~`` — to create new colors, supports conversions to other color spaces such as ``HSV or HSL and lets you adjust single color channels. Alpha defaults to 255 when not given. The arithmetic operations and correct_gamma() method preserve subclasses. For the binary operators, the class of the returned color is that of the left hand color object of the operator.

‘rgbvalue’ can be either a color name, an HTML color format string, a hex number string, or an integer pixel value. The HTML format is ‘#rrggbbaa’, where rr, gg, bb, and aa are 2 digit hex numbers. The alpha aa is optional. A hex number string has the form ‘0xrrggbbaa’, where aa is optional.

Color objects support equality comparison with other color objects and 3 or 4 element tuples of integers.

The floor division, //, and modulus, %, operators do not raise an exception for division by zero. Instead, if a color, or alpha, channel in the right hand color is 0, then the result is 0. For example:

    # These expressions are True
    Color(255, 255, 255, 255) // Color(0, 64, 64, 64) == Color(0, 3, 3, 3)
    Color(255, 255, 255, 255) % Color(64, 64, 64, 0) == Color(63, 63, 63, 0)

### r
_Gets or sets the red value of the Color._

    r -> int

The red value of the Color.

### g
_Gets or sets the green value of the Color._

    g -> int

The green value of the Color.

### b
_Gets or sets the blue value of the Color._

    b -> int

The blue value of the Color.

### a
_Gets or sets the alpha value of the Color._

    a -> int

The alpha value of the Color.

### cmy()
_Gets or sets the CMY representation of the Color._

    cmy -> new double[3]

The CMY representation of the Color. The CMY components are in the ranges C = [0, 1], M = [0, 1], Y = [0, 1]. Note that this will not return the absolutely exact CMY values for the set RGB values in all cases. Due to the RGB mapping from 0-255 and the CMY mapping from 0-1 rounding errors may cause the CMY values to differ slightly from what you might expect.

### hsva()
_Gets or sets the HSVA representation of the Color._

    hsva -> new double[4]

The HSVA representation of the Color. The HSVA components are in the ranges H = [0, 360], S = [0, 100], V = [0, 100], A = [0, 100]. Note that this will not return the absolutely exact HSV values for the set RGB values in all cases. Due to the RGB mapping from 0-255 and the HSV mapping from 0-100 and 0-360 rounding errors may cause the HSV values to differ slightly from what you might expect.

### hsla()
_Gets or sets the HSLA representation of the Color._

     hsla -> new double[4]

The HSLA representation of the Color. The HSLA components are in the ranges H = [0, 360], S = [0, 100], V = [0, 100], A = [0, 100]. Note that this will not return the absolutely exact HSL values for the set RGB values in all cases. Due to the RGB mapping from 0-255 and the HSL mapping from 0-100 and 0-360 rounding errors may cause the HSL values to differ slightly from what you might expect.

### i1i2i3()
_Gets or sets the I1I2I3 representation of the Color._

    i1i2i3 -> new double[3]

The I1I2I3 representation of the Color. The I1I2I3 components are in the ranges I1 = [0, 1], I2 = [-0.5, 0.5], I3 = [-0.5, 0.5]. Note that this will not return the absolutely exact I1I2I3 values for the set RGB values in all cases. Due to the RGB mapping from 0-255 and the I1I2I3 mapping from 0-1 rounding errors may cause the I1I2I3 values to differ slightly from what you might expect.

### normalize()
_Returns the normalized RGBA values of the Color._

    normalize() -> new double[4]

Returns the normalized RGBA values of the Color as floating point values.

### correct_gamma()
_Applies a certain gamma value to the Color._

    correct_gamma (gamma) -> Color

Applies a certain gamma value to the Color and returns a new Color with the adjusted RGBA values.