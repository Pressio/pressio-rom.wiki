The current **velocity-based API** for regular LSPG is:
```c++
class LSPGVelocityAPI{
public:
  using scalar_type = 
  using state_type = 
  using velocity_type = 
  using dense_matrix_type = 

public:
  velocity_type createVelocity() const{
    velocity_type f(/*whatever_it_needs_to_be_constructed*/);
    return f;
  }

  // computes: A = Jac B
  dense_matrix_type createApplyJacobianResult(const dense_matrix_type & B) const{
    dense_matrix_type A( /*whatever_it_needs_to_be_constructed*/ );
    return A;
  }

  void velocity(const state_type  & state, 
                const scalar_type & time, 
                velocity_type & f) const{
    //...
  }

  // computes: A = Jac B
  void applyJacobian(const state_type & state,
                     const dense_matrix_type & B,
                     const scalar_type & t,
                     dense_matrix_type & A) const{
    //...
  }

  // -------------------------------
  // for preconditioned LSPG, you need the methods below
  // -------------------------------
  // TODO: fill in
};
```