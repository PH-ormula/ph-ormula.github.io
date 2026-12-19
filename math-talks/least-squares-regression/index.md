---
layout: default
title: "Least Squares, Regression and Correlation"
permalink: /math-talks/least-squares-regression/
toc: true
---

# Least Squares, Regression and Correlation

## 1 Least Squares and Linear Regression

Given $$n$$ observations $$(x_1,y_1),\ldots,(x_n,y_n)$$, how do we choose the straight line that best fits the data? We first need a way to compare two candidate lines.

### 1.1 Residuals and Squared Error

A line with slope $$m$$ and intercept $$b$$ predicts $$\hat y_i=mx_i+b$$. The **residual** is the signed vertical difference between the observation and the prediction,

$$
e_i=y_i-\hat y_i=y_i-(mx_i+b).
$$

A positive residual means that the line underestimates the observation. A negative residual means that it overestimates it.

Adding residuals can hide large errors. For example, the residuals $$-3$$ and $$3$$ sum to zero, even though both predictions miss by three units. The **least-squares method** chooses $$m$$ and $$b$$ to minimize the sum of squared residuals,

$$
S(m,b)=\sum_{i=1}^{n}(y_i-mx_i-b)^2.
$$

Squaring prevents cancellation and gives greater weight to large errors. Doubling a residual multiplies its contribution by four.

### 1.2 Finding the Least-Squares Line

Expanding each square and collecting like terms gives

$$
\begin{aligned}
S(m,b)={}&\sum_i y_i^2-2m\sum_i x_iy_i-2b\sum_i y_i\\
          &+m^2\sum_i x_i^2+2mb\sum_i x_i+nb^2.
\end{aligned}
$$

All sums run from $$i=1$$ to $$n$$. Write

$$
\bar x=\frac{1}{n}\sum_i x_i,\qquad
\bar y=\frac{1}{n}\sum_i y_i,\qquad
\overline{xy}=\frac{1}{n}\sum_i x_iy_i,
$$

$$
\overline{x^2}=\frac{1}{n}\sum_i x_i^2,\qquad
\overline{y^2}=\frac{1}{n}\sum_i y_i^2.
$$

The placement of the bar matters. For $$x=1,3$$, the mean of the squares is $$\overline{x^2}=5$$, while the square of the mean is $$(\bar x)^2=4$$.

Substituting these means gives

$$
S(m,b)=n\left(
\overline{y^2}-2m\overline{xy}-2b\bar y
+m^2\overline{x^2}+2mb\bar x+b^2
\right).
$$

The observations are fixed. Only $$m$$ and $$b$$ vary. On the surface $$z=S(m,b)$$, each point represents a candidate line, and its height measures the squared error of that line.

At the lowest point, the slope of the surface must vanish in both coordinate directions. Holding $$b$$ fixed first, then holding $$m$$ fixed, gives

$$
\begin{aligned}
\frac{\partial S}{\partial m}
&=2n\left(m\overline{x^2}+b\bar x-\overline{xy}\right)=0,\\
\frac{\partial S}{\partial b}
&=2n\left(m\bar x+b-\bar y\right)=0.
\end{aligned}
$$

Dividing by $$2n$$ and rearranging yields the **normal equations**

$$
\begin{aligned}
m\overline{x^2}+b\bar x&=\overline{xy},\\
m\bar x+b&=\bar y.
\end{aligned}
$$

The second equation immediately shows that the fitted line passes through $$(\bar x,\bar y)$$. It also gives $$b=\bar y-m\bar x$$. Substituting into the first equation yields

$$
m\left(\overline{x^2}-(\bar x)^2\right)
=\overline{xy}-\bar x\bar y.
$$

Provided the $$x_i$$ are not all equal, the solution is

$$
\boxed{
m=\frac{\overline{xy}-\bar x\bar y}
        {\overline{x^2}-(\bar x)^2},
\qquad b=\bar y-m\bar x.
}
$$

### 1.3 Why This Point Is a Minimum

Zero partial derivatives alone do not guarantee a minimum. Here the normal equations give us two useful identities for the fitted residuals,

$$
\sum_i e_i=0,\qquad \sum_i x_ie_i=0.
$$

The first says that the residuals balance exactly. The second says that they also balance when weighted by $$x_i$$.

Change the slope by $$h$$ and the intercept by $$k$$. The new residuals are $$e_i-hx_i-k$$, so

$$
\begin{aligned}
S(m+h,b+k)
&=S(m,b)-2h\sum_i x_ie_i-2k\sum_i e_i
  +\sum_i(hx_i+k)^2\\
&=S(m,b)+\sum_i(hx_i+k)^2\\
&\geq S(m,b).
\end{aligned}
$$

Equality requires $$hx_i+k=0$$ for every observation. If two $$x_i$$ values differ, subtracting the corresponding equations forces $$h=0$$, and hence $$k=0$$. The minimum is therefore unique.

### 1.4 A Worked Example

Consider the points $$(0,1)$$, $$(1,2)$$ and $$(2,4)$$. The four quantities needed to fit the line are

$$
\begin{array}{c|rrrr}
 &x&y&x^2&xy\\ \hline
1&0&1&0&0\\
2&1&2&1&2\\
3&2&4&4&8\\ \hline
\text{Mean}&1&7/3&5/3&10/3
\end{array}
$$

Thus

$$
m=\frac{10/3-1\cdot 7/3}{5/3-1^2}=\frac32,
\qquad b=\frac73-\frac32=\frac56.
$$

The fitted line is $$\hat y=\frac32x+\frac56$$. Its predictions and residuals are

$$
\begin{array}{c|ccc}
x&0&1&2\\ \hline
y&1&2&4\\
\hat y&5/6&7/3&23/6\\
e&1/6&-1/3&1/6
\end{array}
$$

The residuals sum to zero, yet the **residual sum of squares** is positive,

$$
\mathrm{SSE}=\left(\frac16\right)^2+
\left(-\frac13\right)^2+\left(\frac16\right)^2=\frac16.
$$

## 2 Measuring the Quality of a Fit

### 2.1 The Coefficient of Determination

How much do we gain by using $$x$$ to predict $$y$$? Without $$x$$, we could predict the same constant $$c$$ for every observation. Its squared error is

$$
T(c)=\sum_i(y_i-c)^2.
$$

Since $$T'(c)=2nc-2\sum_i y_i$$ and $$T''(c)=2n>0$$, the best constant prediction is $$c=\bar y$$. Its error is the **total sum of squares**,

$$
\mathrm{SST}=\sum_i(y_i-\bar y)^2.
$$

The regression line reduces the squared error from $$\mathrm{SST}$$ to $$\mathrm{SSE}$$. Dividing the reduction by the original error gives the **coefficient of determination**,

$$
\boxed{R^2=\frac{\mathrm{SST}-\mathrm{SSE}}{\mathrm{SST}}
=1-\frac{\mathrm{SSE}}{\mathrm{SST}}.}
$$

This definition requires $$\mathrm{SST}>0$$. The horizontal line $$y=\bar y$$ is one of the candidate lines, so a least-squares fit with an intercept can do at least as well on the fitting data. Consequently $$0\leq R^2\leq 1$$ on those data.

For the three observations above,

$$
\mathrm{SST}=\left(1-\frac73\right)^2+
\left(2-\frac73\right)^2+\left(4-\frac73\right)^2=\frac{14}{3},
$$

$$
R^2=1-\frac{1/6}{14/3}=\frac{27}{28}\approx 0.9643.
$$

Using the fitted line reduces the squared error by about $$96.4\%$$ compared with predicting the mean. This percentage measures the fraction of observed variation explained by the fitted line. It gives neither the probability of a correct prediction nor evidence of causation.

### 2.2 Root Mean Square Deviation

While $$R^2$$ measures relative improvement, the **root mean square deviation** (RMSD), also called RMSE, measures error in the original units of $$y$$. We average the squared residuals and take the square root,

$$
\boxed{\mathrm{RMSD}=\sqrt{\frac{1}{n}\sum_i e_i^2}
=\sqrt{\frac{\mathrm{SSE}}{n}}.}
$$

For our example,

$$
\mathrm{RMSD}=\sqrt{\frac{1/6}{3}}=\frac{\sqrt{2}}{6}\approx 0.236.
$$

If $$y$$ is measured in centimetres, this value is also in centimetres. Large residuals have a particularly strong effect because they are squared before averaging.

The denominator depends on the quantity being calculated. RMSD averages $$n$$ squared errors. The usual sample variance of $$y$$ divides $$\mathrm{SST}$$ by $$n-1$$. In simple linear regression with an intercept and varying $$x$$, fitting two coefficients leaves $$n-2$$ residual degrees of freedom. Under the usual regression assumptions, the residual standard error is

$$
s=\sqrt{\frac{\mathrm{SSE}}{n-2}}\qquad(n>2).
$$

For the same three points, $$s=\sqrt{1/6}\approx 0.408$$.

### 2.3 What a Residual Plot Can Reveal

Plotting $$e_i$$ against $$x_i$$ helps us see patterns that a single number can hide. A U-shaped pattern means the line tends to underestimate $$y$$ at both ends and overestimate it in the middle. A curve may capture this pattern better. Even a high $$R^2$$ cannot rule out such systematic errors.

## 3 Covariance and the Regression Slope

Variance measures how far a variable tends to lie from its mean. **Covariance** measures how two variables vary together. For random variables $$X$$ and $$Y$$ with finite variances, write $$\mu_X=E[X]$$ and $$\mu_Y=E[Y]$$. Then

$$
\begin{aligned}
\operatorname{Cov}(X,Y)
&=E[(X-\mu_X)(Y-\mu_Y)]\\
&=E[XY]-\mu_Y E[X]-\mu_X E[Y]+\mu_X\mu_Y\\
&=E[XY]-E[X]E[Y].
\end{aligned}
$$

When both observations lie above their respective means or both lie below, their product of deviations is positive. When they lie on opposite sides, it is negative. Setting $$Y=X$$ gives $$\operatorname{Cov}(X,X)=\operatorname{Var}(X)$$.

Zero covariance can coexist with a perfect nonlinear relationship. If $$X$$ takes the values $$-1,0,1$$ with equal probability and $$Y=X^2$$, then $$E[X]=E[XY]=0$$. Hence the covariance is zero even though $$X$$ determines $$Y$$ exactly.

### 3.1 Recognizing the Slope Formula

Give each observed pair probability $$1/n$$. The resulting covariance and variance are

$$
C_n=\overline{xy}-\bar x\bar y,\qquad
V_n=\overline{x^2}-(\bar x)^2.
$$

These are precisely the numerator and denominator of the slope formula. In our example,

$$
C_n=\frac{10}{3}-\frac73=1,\qquad
V_n=\frac53-1=\frac23,\qquad
m=\frac{C_n}{V_n}=\frac32.
$$

The usual sample covariance $$s_{xy}$$ and sample variance $$s_x^2$$ use $$n-1$$ in their denominators. This multiplies both $$C_n$$ and $$V_n$$ by $$n/(n-1)$$, leaving their ratio unchanged. Thus

$$
\boxed{m=\frac{s_{xy}}{s_x^2}.}
$$

### 3.2 Correlation and the Meaning of $$R^2$$

Changing the unit of $$x$$ from metres to centimetres multiplies its numerical values and the covariance by $$100$$. Dividing by both sample standard deviations removes this dependence on units. When $$s_x,s_y>0$$, the **Pearson correlation coefficient** is

$$
r=\frac{s_{xy}}{s_xs_y},\qquad
m=r\frac{s_y}{s_x}.
$$

The slope measures the change in predicted $$y$$ per unit increase in $$x$$. The correlation measures the direction and strength of the linear association on a unitless scale.

To see why $$R^2=r^2$$ for simple least-squares regression with an intercept, recall that $$\hat y_i=mx_i+b$$ and both $$\sum_i e_i$$ and $$\sum_i x_ie_i$$ vanish. It follows that

$$
\sum_i e_i(\hat y_i-\bar y)
=m\sum_i x_ie_i+(b-\bar y)\sum_i e_i=0.
$$

Squaring $$y_i-\bar y=e_i+(\hat y_i-\bar y)$$ and summing therefore gives

$$
\mathrm{SST}=\mathrm{SSE}+\sum_i(\hat y_i-\bar y)^2.
$$

Since the fitted line passes through $$(\bar x,\bar y)$$, we have $$\hat y_i-\bar y=m(x_i-\bar x)$$. Hence

$$
R^2=\frac{\sum_i(\hat y_i-\bar y)^2}{\mathrm{SST}}
=m^2\frac{s_x^2}{s_y^2}
=\left(r\frac{s_y}{s_x}\right)^2\frac{s_x^2}{s_y^2}
=\boxed{r^2}.
$$

For the three points in our example, the slope is positive, so $$r=\sqrt{27/28}\approx 0.982$$. The sign of $$r$$ records the direction of the association. Squaring removes that direction and gives the fraction of variation explained by the line.
