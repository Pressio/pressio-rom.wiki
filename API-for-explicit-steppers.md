To use the explicit steppers in the ode package, a class needs to expose the following API:

```c++
class ExplicitOdeAPI{
public:
  using scalar_type = 
  using state_type = 
  using velocity_type = 

  // compute velocity, f(x,t;...), for a given state, x
  void velocity(const state_type  & state, 
                const scalar_type & time,
                velocity_type     & f) const{
    //...
  }

  // overload called once to construct initial object
  velocity_type velocity(const state_type &  state,
                         const scalar_type & time) const
  {
    velocity_type f( /*whatever_it_needs_to_be_constructed*/ );
    this->velocity(state, time, f);
    return f;
  }
```