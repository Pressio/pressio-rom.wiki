Here is the discrete-time API for LSPG: 

```c++
class Sample
{
public:
  using scalar_type	= //..;
  using state_type	= //...;
  using discrete_time_residual_type	= //...;
  using dense_matrix_type = //...;

public:
  // methods to create objects storign the TD residual and the jacobian's action 
  // these are only called by pressio at the beginning to create the objects
  discrete_time_residual_type createDiscreteTimeResidual() const
  {
    // construct and zero-initialize a time-discrete residual object R 
    discrete_time_residual_type R(/* construct this somehow since this is app dependent*/);
    return R;
  }

  dense_matrix_type createApplyDiscreteTimeJacobianResult(const dense_matrix_type & B) const
 {
    // construct and zero-initialize A 
    //(where A should be of the right size to contain the result of A = tdJ * B)
    dense_matrix_type A(/* construct A since you know how to do it */;
    return A;
  }

  template <typename step_t, typename ... Args>
  void discreteTimeResidual(const step_t & step,
  			    const scalar_type & time,
  			    const scalar_type & dt,
  			    discrete_time_residual_type & R,
                            pressio::solvers::Norm normKind,
                            scalar_type & normR,
  			    Args & ... states) const
  {
    this->discreteTimeResidualImpl(step, time, dt, R, std::forward<Args>(states)... );
  }

  template <typename step_t, typename ... Args>
  void applyDiscreteTimeJacobian(const step_t & step,
  				 const scalar_type & time,
  				 const scalar_type & dt,
  				 const dense_matrix_type & B,
  				 dense_matrix_type & A,
  				 Args & ... states) const
  {
    // id is the state wrt which we compute time-discrete jacobian   
    // so when id=0, it means compute J = dR/dyn (i.e. wrt current state)
    // so when id=1, it means compute J = dR/dynm1 (i.e. wrt previous)

    this->applyDiscreteTimeJacobianImpl(step, time, dt, B, A, std::forward<Args>(states)...);
  }


private:
  // case when we only have a single auxiliary state, e.g. BDF1
  // add another overload if you need more auxiliary states
  template <typename step_t>
  void discreteTimeResidualImpl(const step_t & step,
				const scalar_type & time,
				const scalar_type & dt,
				discrete_time_residual_type & R,
                                pressio::solvers::Norm normKind,
                                scalar_type & normR,
				const state_type & yn,
				const state_type & ynm1) const
  {
    // compute the time-discrete residual at t=time 
    // e.g. BDF1: R = yn - ynm1 - dt * f;
  }

  // case when we only have a single auxiliary state, e.g. BDF1
  // add another overload if you need more auxiliary states
  template <typename step_t, typename state_t>
  void applyDiscreteTimeJacobianImpl(const step_t & step,
				     const scalar_type & time,
				     const scalar_type & dt,
				     const dense_matrix_type & B,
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