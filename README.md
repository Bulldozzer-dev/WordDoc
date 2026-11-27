Statistical Computing and Reporting
BIT 4131 • Group Work Activities • Topics 1–23
Scope and implementation
This report follows the six required components of the assignment. All datasets are synthetic teaching examples. Python results were calculated in the accompanying notebook; R equivalents are in analysis.R but have not yet been executed. Source code, data, notebook outputs and visualizations are available in the public repository below.
GitHub repository: https://github.com/Bulldozzer-dev/Groupwork
Contents
1. Measures of central tendency and dispersion
2. Probability and conditional probability
3. Probability distributions
4. Sampling distributions and Central Limit Theorem
5. Confidence intervals
6. Hypothesis testing
7. Correlation and covariance
8. Linear regression and least squares
9. Matrix algebra in statistics
10. Eigenvalues, eigenvectors and PCA
11. Numerical optimization
12. Random numbers and Monte Carlo methods
13. Time-series analysis
14. Statistical data visualization
15. Data transformation and normalization
16. ANOVA and experimental design
17. Chi-square and categorical data analysis
18. Logistic regression
19. Non-parametric statistical methods
20. Bootstrap and resampling methods
21. Multivariate statistical analysis
22. Missing-data analysis and imputation
23. Statistical reporting and reproducible analysis
 
1. Measures of central tendency and dispersion
Theoretical explanation. Central tendency describes a typical observation. Dispersion describes how widely observations differ. The mean uses every value, the median is resistant to extreme observations, and the mode is the most frequent value. Sample variance divides by n−1 to estimate population variance.
Mathematical formulation. Mean = Σx/n; sample variance = Σ(x−mean)²/(n−1); SD = √variance; IQR = Q3−Q1.
Worked example and dataset analysis. Synthetic marks: 50, 60, 60, 70, 80. Mean = 320/5 = 64; median and mode = 60. Squared deviations total 520, so variance = 130.
Practical implementation. Run Topic 1 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Mean 64.0 Median 60.0 Mode 60 Variance 130.0 SD 11.40175425099138 Quartiles [60. 60. 70.]
 
Interpretation. The mean is slightly above the median. The IQR describes the middle half of marks; the boxplot displays their spread without assuming normality.
 
2. Probability and conditional probability
Theoretical explanation. Probability quantifies uncertainty. Conditional probability updates the probability of an event after another event is known. Independence means that knowledge of one event does not change the probability of another.
Mathematical formulation. P(A)=n(A)/n(S) for equally likely outcomes; P(A|B)=P(A∩B)/P(B); P(A∩B)=P(A|B)P(B).
Worked example and dataset analysis. For a fair die, A = even, B = greater than 3. A∩B={4,6}; P(A|B)=2/3.
Practical implementation. Run Topic 2 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Exact P(A) 0.5 P(B) 0.5 P(A and B) 0.3333333333333333 P(A|B) 0.6666666666666666 Simulated 0.5025 0.51 0.6672549019607843
 
Interpretation. The conditional probability exceeds the unconditional probability, so these events are not independent. Simulation approaches theoretical probabilities as the number of trials increases.
 
3. Probability distributions
Theoretical explanation. A distribution assigns probabilities to possible values. A discrete distribution uses a probability mass function; a continuous distribution uses a density whose area gives probability. The normal distribution has a symmetric bell-shaped density; the binomial counts successes in independent trials with fixed success probability.
Mathematical formulation. Normal density f(x)=exp(−(x−μ)²/(2σ²))/(σ√(2π)); binomial P(X=k)=C(n,k)p^k(1−p)^(n−k).
Worked example and dataset analysis. If X is normal with μ=70 and σ=10, P(X≤80)=Φ(1)≈0.8413. For 5 fair tosses, P(exactly 2 heads)=10/32.
Practical implementation. Run Topic 3 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Fitted mean, SD 69.81756407187038 9.662767588407792 P(X<=80) 0.8540082852353172 Theoretical 0.8413447460685429 Binomial 0.31249999999999983
 
Interpretation. The fitted curve summarizes the simulated measurements. Fitted parameters differ from the generating parameters because samples vary.
 
4. Sampling distributions and Central Limit Theorem
Theoretical explanation. A sampling distribution describes a statistic over repeated samples. For independent identically distributed observations with finite variance, the standardized sample mean approaches a normal distribution as sample size increases, even if individual observations are skewed.
Mathematical formulation. E(X̄)=μ; SE(X̄)=σ/√n; (X̄−μ)/(σ/√n) converges in distribution to N(0,1).
Worked example and dataset analysis. For an exponential population with mean and SD 10, samples of 25 have mean 10 and theoretical SE 2.
Practical implementation. Run Topic 4 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
1 Mean 10.179256208404512 Empirical SE 10.088697020382975 Theoretical SE 10.0
5 Mean 9.768301101918182 Empirical SE 4.359857145849323 Theoretical SE 4.47213595499958
25 Mean 9.990049913539554 Empirical SE 1.992289520341645 Theoretical SE 2.0
 
Interpretation. Larger samples yield more symmetric distributions of means and smaller standard errors. The CLT concerns sample means, not the original data.
 
5. Confidence intervals
Theoretical explanation. A confidence interval gives a range produced by a procedure with a specified long-run coverage rate. A Student t interval estimates a population mean when the population SD is unknown, assuming independent observations and approximate normality for small samples.
Mathematical formulation. CI = x̄ ± t(1−α/2,n−1) s/√n.
Worked example and dataset analysis. For the five marks, mean 64 and SE √(130/5)=5.099; the 95% critical t is 2.776.
Practical implementation. Run Topic 5 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Point estimate 64.0 SE 5.0990195135927845 95% CI (np.float64(49.84285223017728), np.float64(78.15714776982271))
 
Interpretation. The interval expresses sampling uncertainty. It does not mean that 95% of individual marks lie in the interval, nor that a fixed population mean has a 95% probability of being inside this particular interval.
 
6. Hypothesis testing
Theoretical explanation. A hypothesis test compares observed evidence with a null model. A p-value is the probability under the null of a statistic at least as extreme as observed. The significance level controls the long-run probability of rejecting a true null.
Mathematical formulation. One-sample t = (x̄−μ₀)/(s/√n); df=n−1; reject H₀ when p≤α.
Worked example and dataset analysis. Test H₀: μ=50 versus H₁: μ≠50 at α=.05 using the five marks. t=14/5.099.
Practical implementation. Run Topic 6 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
t 2.745625891934577 p 0.051605957811174726 Decision Fail to reject
Interpretation. The evidence is just insufficient at the 5% level. Failure to reject does not establish that the population mean equals 50.
 
7. Correlation and covariance
Theoretical explanation. Covariance measures joint variation in original units. Pearson correlation scales covariance by the standard deviations, producing a unitless measure of linear association from −1 to 1. Association alone does not establish causality.
Mathematical formulation. cov(X,Y)=Σ(x−x̄)(y−ȳ)/(n−1); r=cov(X,Y)/(sₓsᵧ).
Worked example and dataset analysis. Synthetic study hours 1–5 and marks 52, 58, 65, 67, 78; compare the paired measurements.
Practical implementation. Run Topic 7 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Covariance
        hours   mark
hours   2.50  15.25
mark   15.25  96.50 
Correlation
          hours     mark
hours  1.00000  0.98183
mark   0.98183  1.00000
 
Interpretation. A positive correlation indicates that higher study hours tend to accompany higher marks in this small illustrative dataset.
 
8. Linear regression and least squares
Theoretical explanation. Simple linear regression estimates the conditional mean of a response from a predictor. Ordinary least squares minimizes the sum of squared residuals. Inference assumes independent errors, constant error variance and normally distributed errors for exact small-sample tests.
Mathematical formulation. ŷ=b₀+b₁x; b₁=Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²; b₀=ȳ−b₁x̄; R²=1−SSE/SST.
Worked example and dataset analysis. Use the five study-hour pairs. The fitted slope estimates the change in marks per additional study hour.
Practical implementation. Run Topic 8 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Coefficients {'Intercept': 45.7, 'hours': 6.099999999999996} p-values {'Intercept': 0.0002635416089836551, 'hours': 0.002932164652414654} R2 0.9639896373056994 Residuals [0.20000000000000284, 0.10000000000000853, 1.000000000000007, -3.0999999999999943, 1.8000000000000114]
 
Interpretation. The fitted line shows a positive association. Residuals quantify differences between observed and fitted marks; a high R² on five observations is not evidence of strong out-of-sample prediction.
 
9. Matrix algebra in statistics
Theoretical explanation. Matrices organize observations and coefficients. Matrix multiplication represents linear transformations; an inverse solves a square nonsingular linear system. Statistical applications include covariance matrices and regression.
Mathematical formulation. (AB)ᵢⱼ=Σₖ AᵢₖBₖⱼ; det([[a,b],[c,d]])=ad−bc; Ax=b implies x=A⁻¹b when det(A)≠0.
Worked example and dataset analysis. A=[[2,1],[1,3]], B=[[1,2],[3,4]], b=[5,7]. det(A)=5; solution x=[1.6,1.8].
Practical implementation. Run Topic 9 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Sum
[[3 3]
 [4 7]]
Product
[[ 5  8]
 [10 14]]
Transpose
[[2 1]
 [1 3]]
Determinant
5.000000000000001
Inverse
[[ 0.6 -0.2]
 [-0.2  0.4]]
Solution
[1.6 1.8]
Interpretation. The nonzero determinant guarantees a unique solution. Direct numerical solving is generally preferable to computing an inverse explicitly.
 
10. Eigenvalues, eigenvectors and PCA
Theoretical explanation. An eigenvector retains its direction under multiplication by a matrix. PCA finds orthogonal directions of maximum variance in centered data. Standardization prevents variables with larger measurement scales from dominating.
Mathematical formulation. Sv=λv; S=ZᵀZ/(n−1); explained variance ratio=λᵢ/Σλ; component scores=Zv.
Worked example and dataset analysis. Use six synthetic observations on three related attributes; standardize them and diagonalize their covariance matrix.
Practical implementation. Run Topic 10 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Eigenvalues [2.83332452 0.15050242 0.01617306] Eigenvectors [[ 0.58835397 -0.25362312  0.76779875]
 [ 0.57951374 -0.52994702 -0.61912841]
 [ 0.56391793  0.80921658 -0.16481835]] Explained variance [0.94444151 0.05016747 0.00539102] Scores [[-2.2713789  -0.17664589 -0.05826124]
 [-1.26342995 -0.00951391 -0.079256  ]
 [-0.55019133  0.42712136  0.21460553]
 [ 0.35371777 -0.24745249 -0.00470134]
 [ 1.76041692  0.49188201 -0.14224027]
 [ 1.97086549 -0.48539107  0.06985331]]
 
Interpretation. The first component captures the largest share of standardized variance. Component signs may differ between software without changing the PCA solution.
 
11. Numerical optimization
Theoretical explanation. Optimization seeks parameter values minimizing or maximizing an objective function. Gradient methods use derivatives to locate stationary points; convergence criteria assess whether an algorithm has reached a suitable solution.
Mathematical formulation. min f(x)=(x−3)²+2; f′(x)=2(x−3); f″(x)=2>0.
Worked example and dataset analysis. Setting f′(x)=0 gives x=3 and f(3)=2, the global minimum because the function is strictly convex.
Practical implementation. Run Topic 11 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Optimum [3.] Objective 2.0 Converged True
 
Interpretation. The numerical solution agrees with the analytical minimum. This small example demonstrates the principle used in least squares and likelihood estimation.
 
12. Random numbers and Monte Carlo methods
Theoretical explanation. Pseudorandom generators produce reproducible sequences given a seed. Monte Carlo estimates quantities by repeated random sampling. For independent bounded draws, the law of large numbers supports convergence and Monte Carlo error decreases approximately as 1/√N.
Mathematical formulation. π≈4/N Σ I(Uᵢ²+Vᵢ²≤1), with independent U,V uniform on [0,1].
Worked example and dataset analysis. A quarter unit circle covers π/4 of the unit square. Multiplying the simulated fraction inside by four estimates π.
Practical implementation. Run Topic 12 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
First draws [[0.01123995 0.38742297]
 [0.58026272 0.30853331]
 [0.73048868 0.2953587 ]] Estimate 3.1432 Absolute error 0.0016073464102071
 
Interpretation. The running estimate fluctuates initially and generally stabilizes with more draws. Python and R use different random generators and need not produce identical estimates.
 
13. Time-series analysis
Theoretical explanation. Time series are observations ordered in time. Trend describes long-term movement; seasonality repeats at a fixed period; autocorrelation measures dependence between lagged values. Forecasting should respect chronological order.
Mathematical formulation. Additive model yₜ=Tₜ+Sₜ+eₜ; lag-k ACF = Σ(yₜ−ȳ)(yₜ₋ₖ−ȳ)/Σ(yₜ−ȳ)² over available pairs.
Worked example and dataset analysis. Synthetic monthly demand: linear upward trend, repeating annual pattern and random noise; train on 36 months and forecast the next 3.
Practical implementation. Run Topic 13 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
ACF lag 1 and 12 [0.88078859 0.08061394] Forecast [152.35479012 159.49672884 165.2700717 ] Actual [153.41183814 160.92952951 170.7615714 ] MAE 2.6604494602201876
 
Interpretation. The increasing trend and annual oscillation justify a seasonal forecasting approach. The three held-out observations provide an illustrative error check, not a definitive validation.
 
14. Statistical data visualization
Theoretical explanation. A good graph matches the data type and analytical question. Histograms display distributions, boxplots compare spread and potential outliers, scatterplots show relationships, and line graphs represent ordered changes. Labels and units make figures interpretable.
Mathematical formulation. Histogram density in bin j = countⱼ/(n × bin widthⱼ); boxplot fences = Q1−1.5IQR and Q3+1.5IQR.
Worked example and dataset analysis. Use synthetic marks and study hours to compare the distribution, spread, association and ordered sequence.
Practical implementation. Run Topic 14 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Bin counts [2 2 1] Quartiles {0.25: 58.0, 0.5: 65.0, 0.75: 67.0}
 
Interpretation. The graphs reveal complementary aspects of the same data. The last graph connects observations ordered by study hours; it does not establish change over time.
 
15. Data transformation and normalization
Theoretical explanation. Transformation changes the representation of data, for example through logarithms. Standardization centers and scales variables; min-max normalization maps observed values to a chosen range. Fit preprocessing on training data only in predictive tasks.
Mathematical formulation. z=(x−μ)/σ; min-max=(x−min)/(max−min); log transform = ln(x), x>0.
Worked example and dataset analysis. For marks 50–80, a value of 60 has min-max value (60−50)/30=0.3333.
Practical implementation. Run Topic 15 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
original         z   minmax      log
       50 -1.372813 0.000000 3.912023
       60 -0.392232 0.333333 4.094345
       60 -0.392232 0.333333 4.094345
       70  0.588348 0.666667 4.248495
       80  1.568929 1.000000 4.382027
 
Interpretation. Scaling preserves ordering here but changes units. Standardization uses population SD to match StandardScaler; the normalized values range from zero to one.
 
16. ANOVA and experimental design
Theoretical explanation. One-way ANOVA compares means across independent groups. Random assignment, replication and control help support causal interpretation in a real experiment. Classical ANOVA assumes independent normal errors with equal group variances. Tukey comparisons control family-wise error for pairwise mean differences.
Mathematical formulation. F=MS_between/MS_within; SS_between=Σnⱼ(x̄ⱼ−x̄)²; SS_within=ΣΣ(xᵢⱼ−x̄ⱼ)².
Worked example and dataset analysis. Three synthetic teaching methods have marks A: 60,62,64,66; B: 68,70,72,74; C: 76,78,80,82. Group means are 63,71,79.
Practical implementation. Run Topic 16 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
method
A    63.0
B    71.0
C    79.0
Name: mark, dtype: float64
           sum_sq   df     F    PR(>F)
C(method)   512.0  2.0  38.4  0.000039
Residual     60.0  9.0   NaN       NaN
Multiple Comparison of Means - Tukey HSD, FWER=0.05 
====================================================
group1 group2 meandiff p-adj   lower   upper  reject
----------------------------------------------------
     A      B      8.0 0.0045  2.9025 13.0975   True
     A      C     16.0    0.0 10.9025 21.0975   True
     B      C      8.0 0.0045  2.9025 13.0975   True
----------------------------------------------------
 
Interpretation. The group means differ in this constructed example; post-hoc tests identify which pairs differ. Because the data are synthetic, they provide no evidence about actual teaching methods.
 
17. Chi-square and categorical data analysis
Theoretical explanation. A chi-square test of independence assesses whether two categorical variables are associated. It compares observed counts to expected counts under independence. Observations should be independent and expected counts sufficiently large.
Mathematical formulation. Eᵢⱼ=row totalᵢ × column totalⱼ / grand total; χ²=Σ(O−E)²/E; df=(r−1)(c−1).
Worked example and dataset analysis. Synthetic counts of pass/fail by two learning modes: A=(30,10), B=(20,20). Expected counts per row are (25,15).
Practical implementation. Run Topic 17 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Observed
[[30 10]
 [20 20]]
Expected
[[25. 15.]
 [25. 15.]]
Chi-square
5.333333333333334
df
1
p
0.020921335337794004
 
Interpretation. At 5% significance, the uncorrected Pearson test indicates an association in the illustrative counts. Association does not identify a causal effect.
 
18. Logistic regression
Theoretical explanation. Binary logistic regression estimates the probability of an outcome through the log-odds. Coefficients describe changes in log-odds; exponentiated coefficients are odds ratios. Classification requires a threshold and performance should be checked on separate data.
Mathematical formulation. log(p/(1−p))=β₀+β₁x; p=1/(1+exp(−η)); OR=exp(β₁); accuracy=(TP+TN)/n.
Worked example and dataset analysis. Use synthetic study hours and binary pass outcomes with overlapping classes to avoid perfect separation; reserve the last six observations for testing.
Practical implementation. Run Topic 18 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Coefficients [-3.12069904  0.8916283 ] Odds ratios [0.04412631 2.43909799] Test probabilities [0.09717013 0.20793096 0.39035645 0.60964355 0.79206904 0.90282987] Confusion matrix [[2 1]
 [1 2]] Accuracy 0.6666666666666666
 
Interpretation. A positive coefficient means increasing hours are associated with increasing estimated odds of passing. The small held-out set illustrates classification evaluation but is insufficient for reliable real-world performance estimates.
 
19. Non-parametric statistical methods
Theoretical explanation. Rank-based tests compare groups without assuming normally distributed observations. The Mann–Whitney U test assesses whether independent observations tend to be larger in one group than the other. A median-shift interpretation requires similarly shaped distributions.
Mathematical formulation. U₁=R₁−n₁(n₁+1)/2; R₁ is the sum of ranks in group 1.
Worked example and dataset analysis. Synthetic scores A=(2,4,5,7,8), B=(6,9,10,12,14). Pooled ranks for A are 1,2,3,5,6; U=17−15=2.
Practical implementation. Run Topic 19 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
U 2.0 p 0.031746031746031744 Welch t -2.8964222318174606 p 0.02118130678732533
 
Interpretation. The rank test and Welch test address different null hypotheses, so their p-values need not match. Neither requires equal variances in the same way as a pooled t-test, although rank-test interpretation has its own assumptions.
 
20. Bootstrap and resampling methods
Theoretical explanation. The nonparametric bootstrap repeatedly samples observations with replacement from the observed data. It estimates a statistic’s sampling distribution and uncertainty. It assumes the sample is representative and observations are independent for this ordinary bootstrap.
Mathematical formulation. θ*ᵦ=T(X*ᵦ); SE_boot=SD(θ*₁,…,θ*ᴮ); percentile CI=(q.025,q.975).
Worked example and dataset analysis. Resample the five marks with replacement 10,000 times and calculate each resampled mean.
Practical implementation. Run Topic 20 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
First samples [[60 50 60 60 80]
 [60 60 60 50 70]
 [60 60 60 80 80]] Estimate 64.0 Bootstrap SE 4.567967411511082 95% percentile CI [56. 74.]
 
Interpretation. The distribution approximates variability of the mean under repeated sampling from the empirical distribution. A percentile interval based on only five observations should be interpreted cautiously.
 
21. Multivariate statistical analysis
Theoretical explanation. Multivariate analysis studies several variables jointly. Clustering is an unsupervised method that groups similar observations. K-means minimizes within-cluster squared distances, and standardized covariance summarizes relationships among attributes.
Mathematical formulation. min Σᵢ||zᵢ−μ_{cᵢ}||²; S=ZᵀZ/(n−1) for centered standardized Z.
Worked example and dataset analysis. Six synthetic student profiles have three attributes; the first three are relatively low and the last three relatively high. Cluster standardized profiles into two groups.
Practical implementation. Run Topic 21 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Means [5.33333333 5.16666667 5.5       ] Covariance [[1.2        1.14639918 1.10183473]
 [1.14639918 1.2        1.11038052]
 [1.10183473 1.11038052 1.2       ]] Clusters [1 1 1 0 0 0] Centers [[ 0.98787834  0.97341717  0.95058638]
 [-0.98787834 -0.97341717 -0.95058638]] Within SS 1.0376456646257157
 
Interpretation. The profiles form two distinct groups in the constructed data. Cluster labels are arbitrary; the number of clusters and stability would need further assessment for real data.
 
22. Missing-data analysis and imputation
Theoretical explanation. Missing data can be missing completely at random, missing at random conditional on observed variables, or missing not at random. Imputation replaces missing values using a stated method. Simple mean imputation preserves the observed mean but usually understates variance and uncertainty.
Mathematical formulation. Missing rateⱼ = missing countⱼ/n; mean imputation x_missing=Σ observed x/n_observed.
Worked example and dataset analysis. Synthetic marks and hours contain one missing value per column. Fill each missing value with its observed column mean.
Practical implementation. Run Topic 22 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
Missing counts {'hours': 1, 'mark': 1} Before  hours  mark
   1.0  50.0
   2.0   NaN
   NaN  60.0
   4.0  70.0
   5.0  80.0 After  hours  mark
   1.0  50.0
   2.0  65.0
   3.0  60.0
   4.0  70.0
   5.0  80.0 Variance before {'hours': 3.3333333333333335, 'mark': 166.66666666666666} Variance after {'hours': 2.5, 'mark': 125.0}
 
Interpretation. The dataset becomes complete, but variability declines. The missingness mechanism is not established by these patterns; for inference, model-based or multiple imputation may be preferable.
 
23. Statistical reporting and reproducible analysis
Theoretical explanation. Reproducible reporting combines data provenance, code, results, figures and interpretation so another analyst can rerun the analysis. A fixed seed supports reproducibility for stochastic methods. Versioned dependencies and transparent assumptions are important.
Mathematical formulation. For this report, mean=Σx/n and sample SD=√[Σ(x−x̄)²/(n−1)]. Reproducibility is a workflow property rather than a separate statistical estimator.
Worked example and dataset analysis. Read the synthetic marks dataset generated in Topic 1, create a summary table and plot, and write a concise interpretation.
Practical implementation. Run Topic 23 in analysis.ipynb (Python) and the corresponding section in analysis.R (R). The complete code for both languages is also in REPORT.md.
Statistical output (Python)
mark
count   5.000000
mean   64.000000
std    11.401754
min    50.000000
25%    60.000000
50%    60.000000
75%    70.000000
max    80.000000
Conclusion: Mean mark is 64; the sample SD is about 11.40. Synthetic marks are not representative of actual students.
 
Interpretation. The notebook and scripts connect the reported results to the underlying data and calculations. The report can be reproduced by running the notebook in order with the required packages.
 
References and reproducibility
Assignment source: BIT 4131: Statistical Computing and Reporting, Group Work Activities, pp. 1–3.
Additional documentation for further reading (not sources of the synthetic data):
OpenStax, Introductory Statistics: https://openstax.org/details/books/introductory-statistics-2e
NIST/SEMATECH e-Handbook of Statistical Methods: https://www.itl.nist.gov/div898/handbook/
SciPy statistics reference: https://docs.scipy.org/doc/scipy/reference/stats.html
R documentation: https://stat.ethz.ch/R-manual/R-devel/library/stats/html/00Index.html
statsmodels documentation: https://www.statsmodels.org/stable/
scikit-learn documentation: https://scikit-learn.org/stable/
# WordDoc
