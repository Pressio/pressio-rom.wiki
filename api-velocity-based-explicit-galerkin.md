The current **velocity-based API** for explicit Galerkin is:
```c++
class ExpGalerkinVelocityAPI{
public:
  using scalar_type = 
  using state_type = 
  using velocity_type = 
  using dense_matrix_type = 

public:
  void velocity(const state_type  & state, 
                const scalar_type & time, 
                velocity_type & f) const{
    //...
  }

  velocity_type velocity(const state_type & u,
			 const scalar_type & t) const{
    velocity_type f(/*whatever_it_needs_to_be_constructed*/);
    this->velocity(u, t, f);
    return f;
  }
};
```