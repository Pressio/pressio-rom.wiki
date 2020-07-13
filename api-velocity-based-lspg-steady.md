The current **velocity-based API** for regular LSPG is:
```c++
class LSPGVelocityAPI{
public:
  using scalar_type = 
  using state_type = 
  using residual_type = 
  using dense_matrix_type = 

public:
  residual_type createResidual() const{
    residual_type r(/*whatever_it_needs_to_be_constructed*/);
    return r;
  }

  // computes: A = Jac B
  dense_matrix_type createApplyJacobianResult(const dense_matrix_type & B) const{
    dense_matrix_type A( /*whatever_it_needs_to_be_constructed*/ );
    return A;
  }

  void residual(const state_type  & state, residual_type & f) const{
    //...
  }

  // computes: A = Jac B
  void applyJacobian(const state_type & state,
                     const dense_matrix_type & B,
                     dense_matrix_type & A) const{
    //...
  }
};
```