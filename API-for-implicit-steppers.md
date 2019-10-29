Current API admissible to use ode implicit steppers. 
This is only valid when using ImplicitEnum::Euler or BDF2. **NOT** valid for ImplicitEnum::Arbitrary.

```c++

class ImplicitOdeApi{
public:
  using scalar_type = 
  using state_type = 
  using velocity_type = 
  using jacobian_type = 

  // compute velocity, f(x,t;...), for a given state, x
  void velocity(const state_type  & state,
                const scalar_type & time,
                velocity_type     & f) const{
    //...
  }

  // first compute the Jacobian, J, 
  void jacobian(const state_type  & state,
                jacobian_type     & J)const{
    //...
  }

  // overload called once to construct initial object
  velocity_type velocity(const state_type  & state,
                         const scalar_type & t) const
  {
    velocity_type f( /*whatever_it_needs_to_be_constructed*/ );
    this->velocity(state, t, f);
    return f;
  }

  // overload called once to construct initial object
  jacobian_type jacobian(const state_t   & state,
                         const scalar_t  & t) const
  {
    jacobian_type J( /*whatever_it_needs_to_be_constructed*/ );
    this->jacobian(state, t, J);
    return J;
  }
```