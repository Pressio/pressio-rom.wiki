Here is the residual API for LSPG: 

```c++

class SampleResidualApi
{
public:
  using scalar_type	= //..;
  using state_type	= //...;
  using residual_type	= //...;
  using jacobian_type	= //...;
  using dense_matrix_type = //...;

public:
  template <typename step_t, typename ... Args>
  void timeDiscreteResidual(const step_t & step,
  			    const scalar_type & time,
  			    const scalar_type & dt,
  			    residual_type & R,
  			    Args && ... states) const
  {
    this->timeDiscreteResidualImpl(step, time, dt, R, std::forward<Args>(states)... );
  }

  template <typename step_t, typename ... Args>
  residual_type timeDiscreteResidual(const step_t & step,
  				     const scalar_type & time,
  				     const scalar_type & dt,
  				     Args && ... states) const
  {
    residual_type R(/* construct this somehow */);
    this->timeDiscreteResidualImpl(step, time, dt, R, std::forward<Args>(states)... );
    return R;
  }

  template <typename step_t, typename ... Args>
  void applyTimeDiscreteJacobian(const step_t & step,
  				 const scalar_type & time,
  				 const scalar_type & dt,
  				 const dense_matrix_type & B,
  				 int id,
  				 dense_matrix_type & A,
  				 Args && ... states) const
  {
    // id is the state wrt which we compute time-discrete jacobian   
    // so when id=0, it means compute J = dR/dyn (i.e. wrt current state)
    // so when id=1, it means compute J = dR/dynm1 (i.e. wrt previous)

    this->applyTimeDiscreteJacobianImpl(step, time, dt, B, id, A, std::forward<Args>(states)...);
  }

  template <typename step_t, typename ... Args>
  dense_matrix_type applyTimeDiscreteJacobian(const step_t & step,
  					      const scalar_type & time,
  					      const scalar_type & dt,
  					      const dense_matrix_type & B,
  					      int id,
  					      Args && ... states) const
  {
    // first compute the time discrete Jacobian, J, then apply it to B
    dense_matrix_type A(/* construct this somehow */;
    this->applyTimeDiscreteJacobianImpl(step, time, dt, B, id, A, std::forward<Args>(states)...);
    return A;
  }


private:
  // case when we only have a single auxiliary state, e.g. BDF1
  // add another overload if you need more auxiliary states
  template <typename step_t>
  void timeDiscreteResidualImpl(const step_t & step,
				const scalar_type & time,
				const scalar_type & dt,
				residual_type & R,
				const state_type & yn,
				const state_type & ynm1) const
  {
    // compute the time-discrete residual at t=time 
    // e.g. BDF1: R = yn - ynm1 - dt * f;
  }

  // case when we only have a single auxiliary state, e.g. BDF1
  // add another overload if you need more auxiliary states
  template <typename step_t, typename state_t>
  void applyTimeDiscreteJacobianImpl(const step_t & step,
				     const scalar_type & time,
				     const scalar_type & dt,
				     const dense_matrix_type & B,
				     int id,
				     dense_matrix_type & A,
				     const state_t & yn,
				     const state_t & ynm1) const
  {
    // id is the state wrt which we compute time-discrete jacobian   
    // so when id=0, it means compute J = dR/dyn (i.e. wrt current state)
    // so when id=1, it means compute J = dR/dynm1 (i.e. wrt previous)

    // compute Jacobian
    // compute time discrete Jacobian
    // compute A = J * B
  }
};
```