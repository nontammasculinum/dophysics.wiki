Newtonian physics define 3 laws
* An object in motion stays at motion (this one is free because v + (0, 0) = v lol)
* F = ma (this one is just a rule I have to follow in my collision code)
* For each action there is an equal and opposite reaction (this one sucked :|)

An object that follows these laws are here defined as rigidbodies, the structure looks like this:
```C
struct rigidbody {
  struct vector2 position, lastposition, velocity, bounds;
  struct collider collider;
  float mass;
};
```
position is the position of the rigidbody, velocity is the change in position per timestep and bounds define where the rigidbody is allowed to move, collider defines the size of the rigidbody and whether or not the rigidbody is colliding, and the mass is the 'm' is F = ma

rigidbodies have the following functions:
```C
/*creates a rigidbody with a collider and a radius of (radius)*/
struct rigidbody _rb_new(struct vector2 position, float mass, float radius);

/*creates a rigidbody with an AABB collider and a size of (size.x, size.y)*/
struct rigidbody _rb_new_aabb(struct vector2 position, float mass, struct vector2 size)

/*adds a boundary to rb with value bounds*/
int _rb_add_bounds(struct rigidbody *rb, struct vector2 bounds);

/*adds a force with value F to rb.velocity*/
int _rb_add_force(struct rigidbody *rb, struct vector2 force);

/*changes the velocities of rb and rb2 as though they had collided*/
int _rb_collision(struct rigidbody *rb, struct rigidbody *rb2);

/*moves the rigidbody and checks if it is out of bounds, if it is it returns one of the following:
  BOUND_IN, BOUND_OUT_MAX_X, BOUND_OUT_X_MIN, BOUND_OUT_Y_MAX, BOUND_OUT_Y_MIN
  depending on which direction the collider is out of bounds in
  time should be equal to the difference in timesteps between call in _rb_handle for this rigidbody (i.e deltatime)*/
enum out_of_bounds _rb_handle(struct rigidbody *rb, float time);

/*returns 1 if rb and rb2 are colliding otherwise return 0*/
int _rb_is_colliding(struct rigidbody rb, struct rigidbody rb2)

/*a default function for handling out of bounds for a rigidbody, this one causes a negation in the given axis velocity*/
int _rb_default_bounce_bound_handling(struct rigidbody *rb, enum out_of_bounds handled);

/*similar to _rb_default_bounce_bound_handling but it causes the rigidbody to stop on the given axis upon bound exit*/
int _rb_default_stop_bound_handling(struct rigidbody *rb, enum out_of_bounds handled);
```
I must also mention the collider struct:
```C
enum collider_types {
  RADIUS,
  AABB
};
union col {
  float radius;
  struct vector2 size
};
struct collider { enum collider_types type; struct vector2 size; float radius; };
```
you shouldnt ever have to touch the collider code directly

Currently circle, AABB, and circle/AABB collisions are supported.



