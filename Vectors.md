In mathematics a vector is a structure that holds multiple values in an order i.e

(0, 2) is a vector

(4, 1, 13) is a vector

(-1, 12) is a vector

In dophysics we have only a definition for vectors with two elements:
```C
struct vector2 { float x, y; };
```
in which the x and why elements hold scalar values.

A scalar is just any decimal number.

In dophysics the functions are as so:
```C
/*creates a new vector2 with the value (x, y)*/
struct vector2 _v2_new(float x, float y);

/*creates a new vector2 with the value (v.x + v2.x, v.y + v2.y)*/
struct vector2 _v2_add(struct vector2 v, struct vector2 v2);

/*creates a new vector2 with the value (v.x - v2.x, v.y - v2.y)*/
struct vector2 _v2_sub(struct vector2 v, struct vector2 v2);

/*creates a new vector2 with the value (v.x * scalar, v.y * scalar)*/
struct vector2 _v2_smul(struct vector2 v, float scalar);

/*creates a new vector2 with the value (v.x / scalar, v.y / scalar)*/
struct vector2 _v2_sdiv(struct vector2 v, float scalar);

/*creates a new vector2 with the value (-v.x, -v.y)*/
struct vector2 _v2_negate(struct vector v);

/*returns the magnitude of the vector, equal to sqrt(v.x*v.x + v.y*v.y)*/
struct vector2 _v2_mag(struct vector v);

/*returns v.x == v2.x && v.y == v2.y*/
int _v2_equ(struct vector2 v, struct vector2 v2);

/*creates a new vector with the values (v.x, v.y)*/
struct vector2 _v2_cpy(struct vector2 v);
```
and thats all the vector functions :)


