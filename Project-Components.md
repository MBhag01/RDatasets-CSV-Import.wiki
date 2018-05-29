RDatasets-CSV-Import
* Pending

Regressions for Data path
* Bayesian
1. 
* Linear
* Forest

Consider a standard linear regression problem, in which for {\displaystyle i=1,...,n} i=1,...,n we specify the conditional distribution of {\displaystyle y_{i}} y_{i} given a {\displaystyle k\times 1} k \times 1 predictor vector {\displaystyle \mathbf {x} _{i}} \mathbf {x} _{i}:

{\displaystyle y_{i}=\mathbf {x} _{i}^{\rm {T}}{\boldsymbol {\beta }}+\epsilon _{i},} y_{i} = \mathbf{x}_{i}^{\rm T} \boldsymbol\beta  + \epsilon_{i},
where {\displaystyle {\boldsymbol {\beta }}} {\boldsymbol {\beta }} is a {\displaystyle k\times 1} k \times 1 vector, and the {\displaystyle \epsilon _{i}} \epsilon _{i} are independent and identical normally distributed random variables:

{\displaystyle \epsilon _{i}\sim N(0,\sigma ^{2}).} \epsilon_{i} \sim N(0, \sigma^2).
This corresponds to the following likelihood function:

{\displaystyle \rho (\mathbf {y} |\mathbf {X} ,{\boldsymbol {\beta }},\sigma ^{2})\propto (\sigma ^{2})^{-n/2}\exp \left(-{\frac {1}{2{\sigma }^{2}}}(\mathbf {y} -\mathbf {X} {\boldsymbol {\beta }})^{\rm {T}}(\mathbf {y} -\mathbf {X} {\boldsymbol {\beta }})\right).} \rho(\mathbf{y}|\mathbf{X},\boldsymbol\beta,\sigma^{2}) \propto (\sigma^{2})^{-n/2} \exp\left(-\frac{1}{2{\sigma}^{2}}(\mathbf{y}- \mathbf{X} \boldsymbol\beta)^{\rm T}(\mathbf{y}- \mathbf{X} \boldsymbol\beta)\right).
The ordinary least squares solution is to estimate the coefficient vector using the Moore-Penrose pseudoinverse:

{\displaystyle {\hat {\boldsymbol {\beta }}}=(\mathbf {X} ^{\rm {T}}\mathbf {X} )^{-1}\mathbf {X} ^{\rm {T}}\mathbf {y} }  \hat{\boldsymbol\beta} = (\mathbf{X}^{\rm T}\mathbf{X})^{-1}\mathbf{X}^{\rm T}\mathbf{y}
where {\displaystyle \mathbf {X} } \mathbf {X}  is the {\displaystyle n\times k} n \times k design matrix, each row of which is a predictor vector {\displaystyle \mathbf {x} _{i}^{\rm {T}}} \mathbf{x}_{i}^{\rm T}; and {\displaystyle \mathbf {y} } \mathbf {y}  is the column {\displaystyle n} n-vector {\displaystyle [y_{1}\;\cdots \;y_{n}]^{\rm {T}}} [y_1 \; \cdots \; y_n]^{\rm T}.

This is a frequentist approach, and it assumes that there are enough measurements to say something meaningful about {\displaystyle {\boldsymbol {\beta }}} {\boldsymbol {\beta }}. In the Bayesian approach, the data are supplemented with additional information in the form of a prior probability distribution. The prior belief about the parameters is combined with the data's likelihood function according to Bayes theorem to yield the posterior belief about the parameters {\displaystyle {\boldsymbol {\beta }}} {\boldsymbol {\beta }} and {\displaystyle \sigma } \sigma . The prior can take different functional forms depending on the domain and the information that is available a priori.