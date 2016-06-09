_class_ **Piegame::Rect**

_Piegame object for storing rectangular coordinates_

    Rect(left, top, width, height) -> Rect
    Rect(Point, Dimension) -> Rect

| name                  | description             |
| :-------------------- | :---------------------- |
| [Piegame::Rect.copy](#copy)	|	copy the rectangle|
| [Piegame::Rect.move](#move)	|	moves the rectangle|
| [Piegame::Rect.move_ip](#move_ip)	|	moves the rectangle, in place|
| [Piegame::Rect.inflate](#inflate)	|	grow or shrink the rectangle size|
| [Piegame::Rect.inflate_ip](#inflate_ip)	|	grow or shrink the rectangle size, in place|
| [Piegame::Rect.clamp](#clamp)	|	moves the rectangle inside another|
| [Piegame::Rect.clamp_ip](#clamp_ip)	|	moves the rectangle inside another, in place|
| [Piegame::Rect.clip](#clip)	|	crops a rectangle inside another|
| [Piegame::Rect.union](#union)	|	joins two rectangles into one|
| [Piegame::Rect.union_ip](#union_ip)	|	joins two rectangles into one, in place|
| [Piegame::Rect.unionall](#unionall)	|	the union of many rectangles|
| [Piegame::Rect.unionall_ip](#unionall_ip)	|	the union of many rectangles, in place|
| [Piegame::Rect.fit](#fit)	|	resize and move a rectangle with aspect ratio|
| [Piegame::Rect.normalize](#normalize)	|	correct negative sizes|
| [Piegame::Rect.contains](#contains)	|	test if one rectangle is inside another|
| [Piegame::Rect.collidepoint](#collidepoint)	|	test if a point is inside a rectangle|
| [Piegame::Rect.colliderect](#colliderect)	|	test if two rectangles overlap|
| [Piegame::Rect.collidelist](#collidelist)	|	test if one rectangle in a list intersects|
| [Piegame::Rect.collidelistall](#collidelistall)	|	test if all rectangles in a list intersect|
| [Piegame::Rect.collidedict](#collidedict)	|	test if one rectangle in a dictionary intersects|
| [Piegame::Rect.collidedictall](#collidedictall)	|	test if all rectangles in a dictionary intersect|

Piegame uses Rect objects to store and manipulate rectangular areas. A Rect can be created from a combination of left, top, width, and height values. Rects can also be created from python objects that are already a Rect or have an attribute named “rect”.

Any Piegame function that requires a Rect argument also accepts any of these values to construct a Rect. This makes it easier to create Rects on the fly as arguments to functions.

The Rect functions that change the position or size of a Rect return a new copy of the Rect with the affected changes. The original Rect is not modified. Some methods have an alternate “in-place” version that returns None but effects the original Rect. These “in-place” methods are denoted with the “ip” suffix.

The Rect object has several virtual attributes which can be used to move and align the Rect:

    x,y
    top, left, bottom, right
    topleft, bottomleft, topright, bottomright
    midtop, midleft, midbottom, midright
    center, centerx, centery
    size, width, height
    w,h

All of these attributes can be assigned to:

rect1.right = 10
rect2.center = (20,30)

Assigning to size, width or height changes the dimensions of the rectangle; all other assignments move the rectangle without resizing it. Notice that some attributes are integers and others are pairs of integers.

If a Rect has a nonzero width or height, it will return True for a nonzero test. Some methods return a Rect with 0 size to represent an invalid rectangle.

The coordinates for Rect objects are all integers. The size values can be programmed to have negative values, but these are considered illegal Rects for most operations.

There are several collision tests between other rectangles. Most python containers can be searched for collisions against a single Rect.

The area covered by a Rect does not include the right- and bottom-most edge of pixels. If one Rect’s bottom border is another Rect’s top border (i.e., rect1.bottom=rect2.top), the two meet exactly on the screen but do not overlap, and rect1.colliderect(rect2) returns false.

The Rect class can be subclassed. Methods such as copy() and move() will recognize this and return instances of the subclass.

### copy()
_copy the rectangle_

    copy() -> Rect

Returns a new rectangle having the same position and size as the original.

### move()
_moves the rectangle_

    move(x, y) -> Rect
    move(Point) -> Rect

Returns a new rectangle that is moved by the given offset. The x and y arguments can be any integer value, positive or negative.

### move_ip()
_moves the rectangle, in place_

    move_ip(x, y) -> None
    move_ip(Point) -> None

Same as the Rect.move() method, but operates in place.

### inflate()
_grow or shrink the rectangle size_

    inflate(w, h) -> Rect
    inflate(Dimension) -> Rect

Returns a new rectangle with the size changed by the given offset. The rectangle remains centered around its current center. Negative values will shrink the rectangle.

### inflate_ip()
_grow or shrink the rectangle size, in place_

    inflate_ip(w, h) -> None
    inflate_ip(Dimension) -> Rect

Same as the Rect.inflate() method, but operates in place.

### clamp()
_moves the rectangle inside another_

    clamp(x, y, w, h) -> Rect
    clamp(Rect) -> Rect

Returns a new rectangle that is moved to be completely inside the argument Rect. If the rectangle is too large to fit inside, it is centered inside the argument Rect, but its size is not changed.

### clamp_ip()
_moves the rectangle inside another, in place_

    clamp_ip(x, y, w, h) -> None
    clamp_ip(Rect) -> None

Same as the Rect.clamp() method, but operates in place.

### clip()
_crops a rectangle inside another_

    clip(x, y, w, h) -> Rect
    clip(Rect) -> Rect

Returns a new rectangle that is cropped to be completely inside the argument Rect. If the two rectangles do not overlap to begin with, a Rect with 0 size is returned.

### union()
_joins two rectangles into one_

    union(x, y, w, h) -> Rect
    union(Rect) -> Rect

Returns a new rectangle that completely covers the area of the two provided rectangles. There may be area inside the new Rect that is not covered by the originals.

### union_ip()
_joins two rectangles into one, in place_

    union_ip(x, y, w, h) -> None
    union_ip(Rect) -> None

Same as the Rect.union() method, but operates in place.

### unionall()
_the union of many rectangles_

    unionall(Rect[], size) -> Rect
    unionall(std::vector<Rect>&) -> Rect
    unionall(std::list<Rect>&) -> Rect

Returns the union of one rectangle with a sequence of many rectangles.

### unionall_ip()
_the union of many rectangles, in place_

    unionall_ip(Rect[], size) -> None
    unionall_ip(std::vector<Rect>&) -> None
    unionall_ip(std::list<Rect>&) -> None

The same as the Rect.unionall() method, but operates in place.

### fit()
_resize and move a rectangle with aspect ratio_

    fit(x, y, w, h) -> Rect
    fit(Rect) -> Rect

Returns a new rectangle that is moved and resized to fit another. The aspect ratio of the original Rect is preserved, so the new rectangle may be smaller than the target in either width or height.

### normalize()
_correct negative sizes_

    normalize() -> None

This will flip the width or height of a rectangle if it has a negative size. The rectangle will remain in the same place, with only the sides swapped.

### contains()
_test if one rectangle is inside another_

    contains(x, y, w, h) -> bool
    contains(Rect) -> bool

Returns true when the argument is completely inside the Rect.

### collidepoint()
_test if a point is inside a rectangle_

    collidepoint(x, y) -> bool
    collidepoint(Point) -> bool

Returns true if the given point is inside the rectangle. A point along the right or bottom edge is not considered to be inside the rectangle.

### colliderect()
_test if two rectangles overlap_

    colliderect(x, y, w, h) -> bool
    colliderect(Rect) -> bool

Returns true if any portion of either rectangle overlap (except the top+bottom or left+right edges).

### collidelist()
_test if one rectangle in a list intersects_

    collidelist(Rect[], size) -> index
    collidelist(std::vector<Rect>&) -> index
    collidelist(std::list<Rect>&) -> std::list<Rect>::iterator

Test whether the rectangle collides with any in a sequence of rectangles. The index (or iterator for a std::list) of the first collision found is returned. If no collisions are found an index of -1 is returned (or a iterator relative to end() of the std::list).

### collidelistall()
_test if all rectangles in a list intersect_

    collidelist(Rect[], size) -> new std::vector<int> (indices)
    collidelist(std::vector<Rect>&) -> new std::vector<int> (indices)
    collidelist(std::list<Rect>&) -> new std::vector<std::list<Rect>::iterator> (iterators)

Returns a list of all the indices (or iterators for a std::list) that contain rectangles that collide with the Rect. If no intersecting rectangles are found, an empty list is returned.