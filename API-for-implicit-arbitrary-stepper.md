The API to let user define how to do a single step. 
The user is in charge of computing the time-discrete operator at each step. 

```c++
class ImplicitOdeArbitraryApi{
public:
  using scalar_type = 
  using state_type = 
  using residual_type = 
  using jacobian_type = 

  template <typename step_t, typename ... Args>
  void timeDiscreteResidual(const step_t & step,
                            const scalar_type & time,
                            const scalar_type & dt,
                            residual_type & R,
                            Args & ... states) const
  {
    // forward to whatever approriate impl method, e.g.
    // timeDiscreteResidualImpl<step_t>( step, time, f, std::forward<Args>(states)... );
  }

  template <typename step_t, typename ... Args>
  void timeDiscreteJacobian(const step_t & step,
                            const scalar_type & time,
                            const scalar_type & dt,
                            jacobian_type & J,
                            Args & ... states) const
  {
    // forward to whatever approriate impl method, e. g.
    // timeDiscreteJacobianImpl<step_t>( step, time, f, std::forward<Args>(states)... );
  }

  template <typename step_t, typename ... Args>
  residual_type timeDiscreteResidual(const step_t & step,
                                     const scalar_type & time,
                                     const scalar_type & dt,
                                     Args & ... states) const
  {
    // initialize (depends on the app and data structure types used)
    residual_type R( /*whatever_it_needs_to_be_constructed*/ );
    this->timeDiscreteResidual(step, time, R, std::forward<Args>(states)...);
    return R;
  }

  template <typename step_t, typename ... Args>
  jacobian_type timeDiscreteJacobian(const step_t & step,
                                     const scalar_type & time,
                                     const scalar_type & dt,
                                     Args & ... states) const
  {
    // initialize (depends on the app and data structure types used)
    jacobian_type J( /*whatever_it_needs_to_be_constructed*/ );
    this->timeDiscreteJacobian(step, time, J, std::forward<Args>(states)...);
    return J;
  }
```


