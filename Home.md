Welcome to the yang wiki!
# 矩阵论复习总结

[TOC]

## 1 线性空间与线性变换

******

### 1.2 基变换与坐标变换

这一节主要有两个公式：**基变换的公式**和**坐标变换公式**（<font color=red>一定注意方向，谁→谁  很关键！！！</font>）

基变换公式：（**注意：$\alpha=(\alpha_1,\alpha_2,\cdots,\alpha_n)$ → $\beta=(\beta_1,\beta_2,\cdots,\beta_n )$**的过渡矩阵）
$$
\beta=\alpha A
$$

==坐标变换公式：坐标和基有关，<font color=blue>脱离基谈坐标就是毫无意义的</font> 某向量在$\alpha$下的坐标为$\epsilon$，在$\beta$下的坐标为$\eta$ ，则坐标之间的关系为==
$$
f=\alpha\epsilon \ \  \ \\=\beta \eta\\ \ \ =\alpha A\eta\\
\eta=A^{-1} \epsilon
$$
如：求解两个基下坐标相同的==向量==
$$
\epsilon X_{\alpha}=\eta X_{\beta}\\
X_{\alpha}=X_{\beta}=X\\
(\epsilon-\eta) X=0
$$
==得到的解为$\epsilon X$==

> 这里的解空间得到的是坐标并非向量,求取向量需要带入坐标求取，即：$\epsilon X$

### 1.3 子空间与维数定理

这一节主要有两个问题：**子空间的判定** 和 **维数定理公式**

> <font color=red>多项式$\mathrm{R}[t]_n$表示**次数不超过n**的多项式构成的空间（$1, t,t^2,\cdots,t^{n-1}$)，这个空间的维数是n</font>

子空间的判定(下面给出两个常见子空间)：**满足加法、数乘、0向量**
$$
V_1+V_2 \\
V_1\cap V_2
$$
> 和空间就利用span法求解，交空间利用解方程的思想

如：求$\{X\mid AX=0\}$和$\{X|BX=0\}$的交空间，交空间满足（交空间是下面方程的基础解系）
$$
\left[\begin{matrix}
A\\
B
\end{matrix}\right] X=0
$$
​		 求$V_1+V_2$
$$
L(\alpha_1,\alpha_2)+L(\alpha_3,\alpha_4)=L(\alpha_1,\alpha_2 ,\alpha_3,\alpha_4)
$$
维数定理：
$$
\dim(V_1+V_2)=\dim(V_1)+\dim(V_2)-\dim(V_1\cap V_2)
$$
直和：$V=V_1+V_2$ ==<font color=blue>唯一分解！</font>==证明中常用：			 		$\alpha=\alpha_1+\alpha_2\\
\alpha_1\cap\alpha_2=0$

> 直和的证明方法：①能分解 ②交集为0向量

### 1.5 &1.6 线性变换

这一节主要是在于 **定义** 和 **矩阵**

线性变换定义：==**加法** 、**数乘**、 **0向量**==

线性变换的矩阵：==矩阵是依托基的，<font color=red>有基才有矩阵</font>==， 这里==取$\alpha=(\alpha_1,\alpha_2,\cdots,\alpha_1)$为基 ，$A$是矩阵==。
$$
T（\alpha）=\alpha A
$$
​		 其$\beta=(\beta_1,\beta_2,\cdots,\beta_n)$为基，$B$是矩阵：
$$
T(\beta)=\beta B
$$
​		 $\alpha$→$\beta$的过渡阵为$C$，则$A$和$B$之间的关系为：
$$
T\beta=(T\alpha)C=\alpha AC=\beta C^{-1}AC \\B=C^{-1}AC
$$

## 2 内积空间

******

### 2.1 内积空间的概念

内积空间的验证：**加法**、**数乘**、**正定**

内积空间的不等式：$(\alpha ,\beta)^2\le (\alpha ,\alpha)(\beta, \beta)$

### 2.2 正交基及子空间的正交关系

正交的定义：$i\neq j \ \ \ \ \ \ \ \ \ \  (\alpha_i ,\alpha_j)=0$             $i=j \ \ \ \ \ \ \ \ \ \ (\alpha_i,\alpha_j)=1$

施密特（Schmidt）正交化过程：（<font color=red>求的是正交基而非正交标准基!</font>）
$$
\beta_n=\alpha_n+l_1\beta_1+l_2\beta_2+...+l_{n-1}\beta_{n-1}\\
l_i=-\frac{(\alpha_n,\beta_i)}{(\beta_i,\beta_i)}
$$
<font color=blue>标准化过程就是除以其模值即可</font>：$\gamma_i=\frac{\beta_i}{|\beta_i|}$

==<font color=red>投影矩阵</font>: $P=A（A^TA）^{-1}A^T$——即$b$向量在矩阵$A$平面的投影为$Pb$（<font color=blue>这个关系到最小二乘法!</font>）==

> 已知几个正交向量，则解$A^{H}X=O$的基础解系就是新补充的正交向量

### 2.4 正交变换

正交变换：正交变换==保内积不变==		 $(T\alpha,T\beta)=(\alpha, \beta)$  	<font color=blue>==正交变换一定是线性变换==，脱离线性变换的前提就是毫无意义的</font>

在<font color=red>线性变换</font>的前提下以下命题等价：

- $T$是正交变换
- $T$保持向量长度不变，即$\forall \alpha\in V$ 都有$|T\alpha|=|\alpha|$
- $\epsilon$是标准正交基，==则$T\epsilon$也是标准正交基==
- $T$在$V$中任一标准正交基下的矩阵是==正交矩阵（$A^TA=AA^T=E$）==

### 2.6 酉空间

酉空间的定义：**加法**、**数乘**、**正定**、**交换取共轭**

酉空间不等式：$|(\alpha,\beta)|\le|\alpha|\cdot|\beta| $

酉变换：<font color=red>在酉空间里的线性变换并保持内积不变!   </font>  <font color=blue>脱离酉空间的定义、脱离线性变换是毫无意义的</font>

> 酉内积就是复数内积，交换时一定加共轭

在<font color=blue>酉空间</font>的<font color=red>线性变换</font>的前提下以下命题等价

- $T$是酉变换
- $T$保持向量长度不变，即$\forall \alpha\in V$ 都有$|T\alpha|=|\alpha|$
- $\epsilon$是标准正交基，==则$T\epsilon$也是标准正交基==
- $T$在$V$中任一标准正交基下的矩阵是==正交矩阵（$A^HA=AA^H=E$）==

酉矩阵A具有以下性质：

- 行列式的模等于1（==不能反推==）
- $A^{-1}=A^{H}$，$(A^{-1})^{H}=(A^{H})^{-1}$
- $A^{-1}$也是酉矩阵，两个n阶酉矩阵的乘积也是酉矩阵
- $A$的每个列（行）向量是单位向量；不同的两个列（行）向量是酉正交的

### 2.7 正规矩阵（<font color=red>重点</font>）

正规矩阵：$A^{H}A=AA^{H}$ 则称$A$为 **正规矩阵**

**正规矩阵**：==**实对称阵**、**实反对称阵**==<font color=blue>（**注意对称阵和反对称阵一定是实的**，**不是实的可能不是正规阵**）</font>==**厄米特阵**、**反厄米特阵**、**正交阵**、**酉矩阵**==

​					  正规阵的充要条件：==（<font color=blue> **酉相似是一种很强条件** </font>）==
$$
Q^{H}AQ=Q^{-1}AQ=diag\{ \lambda_1, \lambda_2,\lambda_3 \cdots \lambda_n \}\\
Q^{H}Q=E
$$
​					  **推论**1: <font color=red>设$A$为正规阵 （这是前提）</font>，其特征值为$\lambda_1,\lambda_2, \cdots,\lambda_n \ $，则

​						(1)$A$是厄米特阵的充要条件是：$A$的特征值全是实数

​						(2)$A$是反厄米特阵的充要条件是：$A$的特征值为零或纯虚数

​					 （3)$A$是酉矩阵的充要条件是:$A$的每个特征值的模为1					

 					 **推论**2：厄米特阵$A\in \C^{n \times n}$ 的任两个不同特征值$\lambda,\mu$，所对应的特征向量$X,Y \in \C^{n}$ 是正交的
$$
\P_2^{H}A\P_1=\lambda\P_2^{H}\P_1 \\
(\P_1^{H}A\P_2)^{H}=\P_2^{H}A\P_1=\mu\P_2^{H}\P_1 \\
(\lambda-\mu)\P_2^{H}\P_1=O
$$


### 2.8 厄米特二次型（<font color=red>重点</font>）

**厄米特二次型的定义**：若$X\in(x_1,x_2,\cdots,x_n)^{T}\in \C^{n}$，又$A=(a_{ij})\in\C^{n\times n}$为厄米特阵，则二次型
$$
f(X)=\sum_{i,j=1}^{n}a_{ij}\bar{x}_{i}x_j
$$
​		 即
$$
f(X)=X^HAX
$$
​		称为厄米特二次型，A的秩称作二次型的秩

**厄米特二次型满秩变换依然是厄米特二次型**，每个厄米特二次型$f(X)=X^{H}AX$，都存在酉变换		      $X=QY,(Q^{H}=Q^{-1})$使其化作标准型:
$$
f=\lambda_1\bar y_1y_1+\lambda_2\bar y_2y_2+\cdots+\lambda_n\bar y_ny_n
$$
$\lambda_i$为特征值

厄米特二次型$f(X)=X^{H}AX$为正定的充要条件是：$A$**的特征值全为正数**

厄米特二次型$f(X)=X^{H}AX$为正定的充要条件是：$A$**的各阶顺序主子式大于0**

若$A$为厄米特阵，则下列两个条件中的任何一个都是正定矩阵的充要条件：

- 存在满秩阵$C$，使得$C^{H}AC=E$
- <font color=red>存在满秩阵$B$，使得$A=B^{H}B$</font> 

**定理**：设$f(x_1,x_2,\cdots,x_n)=X^{H}AX,\ \ \ g(x_1,x_2,\cdots,x_n)=X^{H}BX$ 是两个厄米特二次型，且$g=X^{H}AX$正定，则存在满秩线性变换$X=CY$使得两个二次型同时化为标准形
$$
f=\sum_{k=1}^{n}\lambda_k|y_k|^2, \ \ \ g=\sum_{k=1}^{n}|y_k|^2
$$
这里$\lambda_1,\lambda_2,\cdots,\lambda_n$是方程$|\lambda B-A|=0$的根。

## 3 矩阵标准形

******

### 3.1 矩阵相似对角形

**相似的概念**：设$V$是复数域$\C$上的n维线性空间，$T$是$V$的一个线性变换，又$\alpha_1,\alpha_2,\cdots,\alpha_n$与$\beta_1,\beta_2,\cdots,\beta_n$是$V$的两个基，从第一个基到第二个基的过渡矩阵$P$，==则线性变换$T$的这两个基下的矩阵$A$和$B$相似==，即
$$
B=P^{-1}AP
$$
> 相当于换了个基而已

**相似到对角形**：设想矩阵$A$能相似一个对角形矩阵，即设
$$
P^{-1}AP=\left[\begin{matrix}
\lambda_1\\
\ & \lambda_2\\
\ & \ & \ddots \\
\ & \ &  \ & \lambda_n
\end{matrix}\right]
$$
因而有
$$
AP=(AX_1,AX_2,\cdots,AX_n)=P\left[\begin{matrix}
\lambda_1\\
\ & \lambda_2\\
\ & \ & \ddots \\
\ & \ &  \ & \lambda_n
\end{matrix}\right]=(\lambda_1X_1,\lambda_2X_2,\cdots,\lambda_nX_n)
$$
可得特征多项式<font color=red>$(\lambda E-A)X=0$</font>，（特征值的求法：$|\lambda E-A|=0$，该方程有n个根，且满足$\sum\limits^{n} _{i=1}a_{ii}=trA=\sum\limits^{n}_{i=1}\lambda_i$）

> <font color=red> **相似矩阵具有相同的特征多项式，从而有相同的特征值**</font>

<font color=blue>**相似对角形的充要条件**</font>：矩阵$A$有<font color=red>n</font>个线性无关的特征向量

> <font color=green>若n阶矩阵$A$有n个不同的特征值，则$A$可与对角形矩阵相似</font><font color=red>（**充分条件**）</font>

### 3.2 矩阵的Jordan标准形

下面以举例形式说明特征矩阵几个因子

- 行列式因子$D_i（\lambda）$：是求公因式的过程，求的是i阶特征值的公因式！

- 不变因子$d_i(\lambda)$：可以由行列式因子得到，也可以由初等因子得到

- 初等因子$（\lambda-\lambda_i）^{e_{ij}}$：把每个次数大于0的不变因子分解为互不相同的因式乘积，所有的这些因式乘作初等因子

$$
\lambda E-A=\left[\begin{matrix}
\lambda+1\\
\ & \lambda-1\\
\ & \ & \lambda-2 
\end{matrix}\right] \\
D_1(\lambda)=[\lambda+1,\lambda-1,\lambda-2]=1\\
D_2(\lambda)=[(\lambda+1)(\lambda-1),(\lambda+1)(\lambda-2),(\lambda-1)(\lambda-2)]=1 \\
D_3(\lambda)=[(\lambda+1)(\lambda-1)(\lambda-2)]=(\lambda+1)(\lambda-1)(\lambda-2)\\
d_1=D_1=1\\
d_2=\frac{D_2}{D_1}=1\\
d_3=\frac{D_3}{D_2}=(\lambda+1)(\lambda-1)(\lambda-2)
\\
(\lambda+1) \ \ 1 \ \ 1
\\(\lambda-1) \ \ 1 \ \ 1
\\(\lambda-2) \ \ 1 \ \ 1
$$

**相似Jordan形**：<font color=blue>**除去Jordan块的排列次序外，Jordan阵$J$是被矩阵$A$唯一确定的**</font>
$$
P^{-1}AP=J=\left[\begin{matrix}
J_1\\
\ & \ J_2\\
\ & \ & \ddots \\
\ & \ &  \ & J_s
\end{matrix}\right]\\
J_i=\left[\begin{matrix}
\lambda_i\\
1 & \lambda_i\\
\ & 1 & \ddots \\
\ & \ & \ddots & \ddots \\
\ & \ & \ &  1 & \lambda_i
\end{matrix}\right] \  \   \  (i=1,2,\cdots,s)
$$


​				**推论：**复数矩阵$A$与对角形矩阵相似的充要条件是$A$的初级因子全为一次因式

### 3.3 Hamilton-Cayley 定理

**Hamilton-Cayley 定理**：由特征多项式$f(\lambda)=|\lambda E-A|=\lambda^n+a_1\lambda^{n-1}+,\cdots,+a_{n-1}\lambda$→矩阵多项式（零化多项式）$f(A)=A^n+a_1A^{n-1}+,\cdots,+a_{n-1}A=0$

**最小多项式：**首项系数为1的次数最小的零化多项式$m(\lambda)$，称作$A$的**最小多项式**，且$m(\lambda)=d_n(\lambda)$

> <font color=blue>最小多项式是任何零化多项式的因子</font>
>
> <font color=blue>最小多项式是唯一的</font>
>
> <font color=blue>最小多项式的根是$A$的特征根，$A$的特征根也是最小多项式的根</font>

### 3.4 多项式矩阵与Smith标准形

**多项式矩阵的性质：**

- $A(\lambda)$可逆的充要条件是其行列式为非零常数

- 初等变换：（1）互换 （2）非零数乘 （3）多项式==$\varphi(\lambda)$==乘以矩阵某一行（列）并加到零一行（列）

- 经过有限次初等变换——$A(\lambda)$→$B(\lambda)$，则二者等价（等价的充要条件是<font color=blue>**有相同的行列式因子或相同的不变因子**</font><font color=red>**注意不是初等因子!**</font> 

  > 等价有相同的初级因子但有初等因子相同不能得到等价，初等因子相同+秩相同才是充要条件！

**Smith标准形**：一般求法和利用初等因子求法

> 一般性求法就是利用初等变换去求解

任何一个非零多项式矩阵$A(\lambda)=(a_{ij}(\lambda))_{m\times n}$都等价于一个如下标准对角形($d$是不变因子)
$$
A(\lambda)=J(\lambda)=\left[\begin{matrix}
d_1\\
\ & d_2\\
\ & \ & \ddots \\
\ & \ & \ & d_r \\
\ & \ & \ & \ & 0 \\
\ & \ & \ & \ & \ & \ddots \\
\ & \ & \ & \ & \ & \ &0 \\
\end{matrix}\right] \\
$$


> **矩阵相似$\Leftrightarrow$特征矩阵等价$\Leftrightarrow$有相同的不变因子$\Leftrightarrow$ 有相同的行列式因子**

**初等因子和不变因子的关系很重要，常用于求解Smith标准形**

**举例**说明如何从初等因子得到不变因子

​	如：$A$是4阶矩阵，初等因子为：$\lambda,\lambda,\lambda^2,\lambda+1,（\lambda+1）^2,\lambda-2,\lambda-2$求$A$的不变因子和Smith标	准形

​     根据初等因子作如下排列：

​	$\lambda+1$的排列： $(\lambda+1)^2,(\lambda+1),1,1$  (由于是4阶矩阵，需要**补两个1**)

​	         $\lambda$的排列：        $\lambda^2$,             $ \lambda$,       $\lambda$, 1  (由于是4阶矩阵，需要**补一个1**)  

​    $\lambda-2$的排列：   $\lambda-2$,		$\lambda-2$,   1, 1 (由于是4阶矩阵，需要**补两个1**)

​				根据初等因子可以求得不变因子：$d_4=(\lambda+1)^2\lambda^2(\lambda-2)$

​																				   $d_3=(\lambda+1)\lambda(\lambda-2)$

​																			   	$d_2=1\cdot\lambda\cdot1$

​																			   	$d_1=1\cdot1\cdot1$			

   							 Smith标准形为：
$$
\left[\begin{matrix}
d_1\\
\ & \ d_2\\
\ & \ & d_3\\
\ & \ &  \ & d_4
\end{matrix}\right]\\
$$
<font color=red>**块对角阵的初等因子是$B_1(\lambda),B_2(\lambda),\cdots,B_s(\lambda)$的所有<font color=blue>初级因子</font>组成**</font>

### 3.8 &3.9 矩阵分解

矩阵分解有三种：$QR$分解（**方阵**）、Schur分解（**方阵**）、SVD分解

**QR分解：**设$A$为n阶复数矩阵，则存在酉矩阵$Q$及上三角矩阵$R$，使得 $A=QR$

<font color=blue>**Schur分解：**</font>若$A\in\C^{n \times n}$，则存在酉矩阵$U$使得 $U^{H}AU=T$，这里$T$为上三角，主元为$A$ 特征值

> <font color=red>正规阵的Schur分解是对角阵</font>

<font color=blue>**SVD分解：**</font>设$A\in\C^{m\times n}$，则存在酉矩阵$P,Q$，使得 $P^{H}AQ=\mathrm{diagonal}\{d_1,d_2,\cdots,d_r\}$，且$d_1\ge d_2\ge \cdots\ge d_r$

## 4 矩阵函数及其应用

******

### 4.1 &4.2 范数

**向量范数定义：**（1)正定性： $\alpha \ne 0$，都有$\|\alpha\|>0$

​     							 (2)齐次性： $\forall k\in\P$,  都有$\|k\alpha\|=|k|\cdot \|\alpha\|$

​								  <font color=red>(3)三角不等式： $\forall \alpha,\beta\in V$, 都有 $\|\alpha+\beta\|\le \|\alpha\|+\|\beta\|$</font>

> P范数：$\|\alpha\|_p=(\sum\limits_{i=1}^{n}|x|^p)^{\frac{1}{p}}$,无穷范数为$\max\limits_{1\le i \le n}|x_i|$ , 2范数为欧几里得范数

**矩阵范数的定义：**(1)正定性：$A\ne0$, 则$\|A\|>0$

​								    (2)齐次性：$\forall k\in \P$, 都有$\|kA\|=|k|\cdot\|A\|$

​									<font color=blue>(3)三角不等式：$\|A+B\|\le\|A\|+\|B\|$</font>

​									<font color=blue>(4)$\|AB\|\le\|A\|\cdot\|B\|$</font>

> 矩阵范数与向量范数相容：$\|A\alpha\|_a\le\|A\|\cdot\|\alpha\|_a$

**几种常见的矩阵范数**

- Frobenius 范数 $\|A\|_F=\sqrt{\sum\limits_{i,j=1}^n|a_{i,j}|^2}=\sqrt{\mathrm{tr}(A^{H}A) }$  <font color=red>（看到所有元素的绝对值之和，立马要想到F范数）</font>

> <font color=blue>==F范数乘以酉矩阵$U$后原矩阵的范数不变$\|UA\|_F=\|A\|_F=\|AU\|_F=\|U^{H}AU\|_F=\|T\|_F$(**证明中常用到Schur分解**)==</font>

- $\|A\|_1=\max\limits_{1\le j\le n}\sum\limits_{i=1}^n|a_{ij}|$  （列模和最大者）
- $\|A\|_\infty =\max\limits_{1\le i\le n}\sum\limits_{j=1}^n|a_{ij}|$（行模和最大者）
- $\|A\|_2=\sqrt{\lambda_{A^HA}}$               ==(最大特征值)==

> <font color=blue>诱导范数：$\|A\|_v=\max\limits_{x\ne0}\frac{\|AX\|_v}{\|x\|_v}=\max\limits_{\|x\|_v=1}\|Ax\|_v$</font>

矩阵$A$的每一个特征值$\lambda$的模值都不大于矩阵$A$的任一范数$\|A\|$，即$\rho(A)\le\|A\|$  <font color=red>==（**谱半径是范数的下确界**！）==</font>

> <font color=blue>$\rho(A)=\|A\|_2$$\Leftrightarrow$$A$是正规阵</font>
>
> <font color=blue>$\|A\|<1$则$E\pm A$是可逆的</font>

### 4.3 &4.4 &4.5 &4.6 &4.7 极限 级数 函数 微分 积分 常见函数性质

**极限**：$\lim\limits_{m\to\infty}a_{ij}^{m}=a_{ij} \Leftrightarrow \lim\limits_{m\to\infty}A_m=A\Leftrightarrow \lim\limits_{m\to\infty}\|A_m-A\|=0$

- $\lim\limits_{m\to\infty}A_m=A$，则对$\C^{n \times n}$中任何方阵范数$\|\cdot\|$，$\|A_m\|$有界
- 若$A_m\to A, B_m \to B, a_m\to a, b_m\to b$，则有$\lim\limits_{m\to\infty}(a_mA_m+b_mB_m)=aA+bB,\  \ \       \lim\limits_{m\to\infty}A_mB_m=AB$
- 若$A_m\to A$，且$A^{-1}_m$及$A^{-1}$都存在，则$\lim\limits_{m\to\infty}A_m^{-1}=A^{-1}$
- $\lim\limits_{m\to\infty}A_m=0 \Leftrightarrow \|A\|<1\Leftrightarrow \rho(A)<1$

**级数：**$\sum\limits_{m=0}^{\infty}A_m$收敛$\Leftrightarrow $$n^2$个数值级数$\sum\limits_{m=0}^{\infty}(A_m)_{ij}$收敛

- $\sum\limits_{m=0}^{\infty}A_m$绝对收敛，则它一定收敛，且交换各项的次序所得新级数仍收敛，和也不变

- $\sum\limits_{m=0}^{\infty}A_m$绝对收敛$\Leftrightarrow$$\sum\limits_{m=0}^{\infty}\|A_m\|$收敛

  > 交错级数收敛：①极限为0 ②单调减

- $\sum\limits_{m=0}^{\infty}A_m$收敛$\Rightarrow\sum\limits_{m=0}^{\infty}PA_mQ=P(\sum\limits_{m=0}^{\infty}A_m)Q$

- 复幂级数$\sum\limits_{m=0}^{\infty}c_mz_m$的收敛半径为R,而方阵$A \in \C^{n\times n}$的谱半径为$\rho(A)$,则

  > $\rho(A)<$R时，方阵幂级数绝对收敛
  >
  > $\rho(A)>$R时，方阵幂级数发散

**函数**：

​						$e^{z}=\sum\limits_{m=0}^{\infty} \frac{1}{m !} z^{m}$ 										   	$e^{A}=\sum\limits_{m=0}^{\infty} \frac{1}{m !} A^{m}$

​						$\sin z=\sum\limits_{m=1}^{\infty} \frac{(-1)^{m-1}}{(2 m-1) !} z^{2 m-1}$ 					 $\sin A=\sum\limits_{m=1}^{\infty} \frac{(-1)^{m-1}}{(2 m-1) !} A^{2 m-1}$

​						$\cos z=\sum\limits_{m=0}^{\infty} \frac{(-1)^{m}}{(2 m) !} z^{2 m}$			 				$\cos A=\sum\limits_{m=0}^{\infty} \frac{(-1)^{m}}{(2 m) !} A^{2 m}$

​						  $\frac{1}{1-z}=\sum\limits_{m=0}^{\infty}z^m$   										$\frac{1}{E-A}=(E-A)^{-1}=\sum\limits_{m=0}^{\infty}A^m$								

​						  $\frac{1}{1+z}=\sum\limits_{m=0}^{\infty}(-1)^mz^m$							$\frac{1}{E+A}=(E+A)^{-1}=\sum\limits_{m=0}^{\infty}(-A)^m$

<font color=blue>**最一般的形式**：$\sum\limits_{m=0}^{\infty} c_{m} z^{m}=f(z)$	→ $\sum\limits_{m=0}^{\infty} c_{m} A^{m}=f(A)$</font>

若$\forall A\in \C^{n\times n}$，$A=\mathrm{diag}\{A_1,A_2,\cdots,A_k\}$ 则 $f(A)=\mathrm{diag}\{f(A_1),f(A_2),\cdots,f(A_k)\}$

若存在复变函数$f(z)$且有$J(\lambda)=\left(\begin{array}{ccccc}{\lambda} \\ {1} & {\lambda} \\ {} & {\ddots} & {} \\ {} & {} & {\ddots} & {\lambda} \\ {} & {} & {} & {1} & {\lambda}\end{array}\right)$，则$f(J)=\left(\begin{array}{ccccc}{f(\lambda)} & {} & {} & {} & {} \\ {f^{\prime}(\lambda)} & {\ddots} & {} & {} \\ {\frac{f^{\prime \prime}(\lambda)}{2 !}} & {\ddots} & {\ddots} & {} \\ {\vdots} & {\ddots} & {\ddots} & {\ddots} \\ {\frac{f^{(n-1)}(\lambda)}{(n-1) !}} & {\cdots} & {\frac{f^{\prime \prime}(\lambda)}{2 !}} & {f^{\prime}(\lambda)} & {f(\lambda)}\end{array}\right)$,

> 当 $i\ge j$ 时 $a_{i j}(\lambda)=\frac{f^{(i-j)}(\lambda)}{(i-j) !}$, $i\le j$ 时 $a_{i j}(\lambda)=$0
>
> ==<font color=red>**这里导数是对$\lambda$求导，而不是对其他的变量求导！**</font>==

<font color=blue>**求$f(A)$ 或$f(At)$ 的方法**</font>

- 利用相似标准形

1、$A=P\left(\begin{array}{cccc}{\lambda_{1}} \\ {} & {\lambda_{2}} \\ {} & {} & {\ddots} \\ {} & {} & {} & {\lambda_{n}}\end{array}\right) \boldsymbol{P}^{-1} \Rightarrow f(A)=P\left(\begin{array}{cccc}{f\left(\lambda_{1}\right)} & {} & {} & {} \\ {} & {f\left(\lambda_{2}\right)} & {} & {} \\ {} & {} & {\ddots} & {} \\ {} & {} & {} & {f\left(\lambda_{n}\right)}\end{array}\right) P^{-1} $

2、$A=P\left(\begin{array}{cccc}{J_{1}\left(\lambda_{1}\right)} & {} & {} & {} \\ {} & {J_{2}\left(\lambda_{2}\right)} & {} & {} \\ {} & {} & {\ddots} & {} \\ {} & {} & {} & {J_{k}\left(\lambda_{k}\right)}\end{array}\right) P^{-1} \Rightarrow f(A)=P\left(\begin{array}{cccc}{f\left(J_{1}\left(\lambda_{1}\right)\right)} & {} & {} & {} \\ {} & {f\left(J_{2}\left(\lambda_{2}\right)\right)} & {} & {} \\ {} & {} & \ddots \\{} & {} & {} & {f\left(J_{k}\left(\lambda_{k}\right)\right)}\end{array}\right) P^{-1}$

3、$A=P\left(\begin{array}{cccc}{\lambda_{1}} \\ {} & {\lambda_{2}} \\ {} & {} & {\ddots} \\ {} & {} & {} & {\lambda_{n}}\end{array}\right) \boldsymbol{P}^{-1} \Rightarrow f(A t)=P\left(\begin{array}{ccc}{f\left(\lambda_{1} t\right)} & {} & {} \\ {} & {f\left(\lambda_{2} t\right)} & {} \\ {} & {} & {\ddots} \\ {} & {} & {} & {f\left(\lambda_{n} t\right)}\end{array}\right) P^{-1}$

4、$A=P\left(\begin{array}{cccc}{J_{1}\left(\lambda_{1}\right)} & {} & {} & {} \\ {} & {J_{2}\left(\lambda_{2}\right)} & {} & {} \\ {} & {} & {\ddots} & {} \\ {} & {} & {} & {J_{k}\left(\lambda_{k}\right)}\end{array}\right) P^{-1} \Rightarrow f(A t)=P\left(\begin{array}{cccc}{f\left(J_{1} t\right)} & {} & {} & {} \\ {} & {f\left(J_{2} t\right)} & {} & {} \\ {} & {} & {} & {\ddots} \\ {} & {} & {} & {}&{f\left(J_{k} t\right)}\end{array}\right) P^{p-1}$

> 其中$f(J_st)$的第i行第j列的元素为$i\ge j \  \ \ \ a_{i j}\left(\lambda_{s} t\right)=\frac{1}{(i-j) !} \frac{\mathbf{d}^{(i-j)} f\left(\lambda_{s} t\right)}{\mathbf{d} \lambda_{s}^{(i-j)}} \  \ \ \ i\le j \  \ \ \ a_{i j}=0$
>
> $f\left(J_{s} t\right)=\left(\begin{array}{ccccc}{f(\lambda, t)} & {} & {} & {} & {} \\ {t f^{\prime}\left(\lambda_{s} t\right)} & {} & {\ddots} & {} \\ {\frac{t^{2} f^{\prime \prime}\left(\lambda_{s} t\right)}{2 !}} & {\ddots} & {\ddots} & {\ddots} \\ {\vdots} & {\ddots} & {\ddots} & {\ddots} \\ {\frac{t^{n_{s}-1} f^{\left(n_{s}-1\right)}\left(\lambda_{s} t\right)}{\left(n_{s}-1\right) !}} & {\cdots} & {\frac{t^{2} f^{\prime \prime}\left(\lambda_{s} t\right)}{2 !}} & {t f^{\prime}\left(\lambda_{s} t\right)} & {f\left(\lambda_{s} t\right)}\end{array}\right)$

- ==利用最小多项式==

> <font color=red>说明1：这里不是指能利用的仅仅只有最小多项式，特征多项式也是可以的，==只不过最小多项式的次数低==，容易计算</font>
>
> 说明2：这里运用到是数值分析中插值函数的思想，插值函数的思想就意味着我们可以用Newton插值法来做不一定锁死再Hermite插值上
>
> 说明3：插值法的余项为0
>
> 说明4：最小多项式为m次，则插值多项式为m-1次即可
>
> 说明5：最小多项式在某点有r重根，则利用该点作插值时就求r-1次导

​     **以举例的形式说明该方法**

​	 **举例**：设$A=\left(\begin{array}{lll}{2} & {1} & {4} \\ {0} & {2} & {0} \\ {0} & {3} & {1}\end{array}\right)$，求$e^{At}$

​	**解**    ：$m(\lambda)=(\lambda-1)(\lambda-2)^{2}$ 时矩阵的最小多项式，可见有两个根1和2，在2处为二重根，需要求1次导数

   			 由于最小多项式为3次，则插值多项式为2次   $f(\lambda)=a_{0}(t)+a_{1}(t) \lambda+a_{2}(t) \lambda^{2}$，这里$f(\lambda)=e^{\lambda}$

​				在1处的插值：$a_{0}(t)+a_{1}(t)+a_{2}(t)=e^{t}$

​				在2处的插值：$ {a_{0}(t)+a_{1}(t) \cdot 2+a_{2}(t) \cdot 2^{2}=e^{2 t}} \\  a_{1}(t)+2 a_{2}(t) \cdot 2=\frac{de^{\lambda t}}{d\lambda}|_{\lambda=2}=te^{2t} $

​				三个未知数，三个方程可解：

​											$\begin{array}{l}{a_{0}(t)=4 e^{t}-3 e^{2 t}+2 t e^{2 t}} \\ {a_{1}(t)=-4 e^{t}+4 e^{2 t}-3 t e^{2 t}} \\ {a,(t)=e^{t}-e^{2 t}+t e^{2 t}}\end{array}$

  			  则可得          ：$\begin{array}{l}{f(A t)=e^{A t}=r(A)=a_{0}(t) E+a_{1}(t) A+a_{2}(t) A^{2}} \\ {=\left(\begin{array}{ccc}{e^{2 t}} & {12 e^{t}-12 e^{2 t}+13 t e^{2 t}} & {-4 e^{t}+4 e^{2 t}} \\ {0} & {e^{2 t}} & {0} \\ {0} & {-3 e^{t}+3 e^{2 t}} & {e^{t}}\end{array}\right)}\end{array}$

**微分：**$\frac{\mathrm{d}}{\mathrm{d} \lambda} A(\lambda)=\left(\frac{\mathrm{d}}{\mathrm{d} \lambda} a_{i j}(\lambda)\right)_{m \times n}$

> $\begin{array}{l}{[A(\lambda)+B(\lambda)]^{\prime}=A^{\prime}(\lambda)+B^{\prime}(\lambda)} \\ {\text [A(\lambda) B(\lambda)]^{\prime}=A^{\prime}(\lambda) B(\lambda)+A(\lambda) B^{\prime}(\lambda)}\end{array}$
>
> $\mathrm{A}(u)=\left(a_{i j}(u)\right)_{m \times n}, u=f(\lambda), \Rightarrow \frac{\mathrm{d} A(\lambda)}{\mathrm{d} \lambda}=\frac{\mathrm{d} A(u) }{\mathrm{d} u} \frac{\mathrm{d} u}{\mathrm{d\lambda}}$
>
> **矩阵可逆，矩阵和其逆矩阵可导的情况下**：$\frac{\mathbf{d} A^{-1}(\lambda)}{\mathbf{d} \lambda}=-A^{-1}(\lambda) \cdot \frac{\mathbf{d} A(\lambda)}{\mathbf{d} \lambda} \cdot A^{-1}(\lambda)$
>
> 一般地，$\frac{d}{d t} A^{2}(t) \neq 2 A(t) \frac{d}{d t} A(t)$

**积分：**$\int A(\lambda) \mathrm{d} x=\left(\begin{array}{ccc}{\int a_{11}(\lambda) \mathrm{d} \lambda} & {\cdots} & {\int a_{1 n}(\lambda) \mathrm{d} \lambda} \\ {\vdots} & {\cdots} & {\vdots} \\ {\int a_{m 1}(\lambda) \mathrm{d} \lambda} & {\cdots} & {\int a_{m n}(\lambda) \mathrm{d} \lambda}\end{array}\right)$

> $\int A^{T}(\lambda) \mathrm{d} x=[\int A(\lambda) \mathrm{d}\lambda]^{T} $
>
> $\int[a A(\lambda)+b B(\lambda)] \mathrm{d} \lambda=a \int A(\lambda) \mathrm{d} \lambda+b \int B(\lambda) \mathrm{d} \lambda$
>
> $\int C_{s \times m} A(\lambda)_{m \times n} \mathrm{d} \lambda=C_{s \times m} \int A(\lambda) \mathrm{d} \lambda$
>
> $\int A(\lambda) B^{\prime}(\lambda) \mathrm{d} \lambda=A(\lambda) B(\lambda)-\int A^{\prime}(\lambda) B(\lambda) \mathrm{d} \lambda$
>
> $\frac{d}{d t} \int_{a}^{t} A(\lambda) d \lambda=A(t)$

虽然高等数学中关于微分和积分的==许多性质对于函数矩阵来说仍是成立的，但由于矩阵乘法不可交换，所以有些性质不能**照搬**！==

**常见函数的性质：**

> $\frac{\mathbf{d}}{\mathrm{d} t} \boldsymbol{e}^{A t}=A e^{A t}=e^{A t} A$
>
> $A B=B A$ $e^{A t} B=B e^{A t}$ $ e^{A} e^{B}=e^{B} e^{A}=e^{A+B}$
>
> $e^{i A}=\cos A+i \sin A$  $\cos A=\frac{1}{2}(e^{i A}+e^{-i A})$ $ \sin A=\frac{1}{2 i}(e^{i A}-e^{-i A})$ $\cos (-A)=\cos A$ $\sin (-A)=-\sin A$
>
> $A B=B A$ $\begin{array}{l}{\cos (A+B)=\cos A \cos B-\sin A \sin B} \\ {\sin (A+B)=\sin A \cos B+\cos A \sin B}\end{array}$
>
> $\begin{array}{l}{\sin ^{2} A+\cos ^{2} A=E} \\ {\sin (A+2 \pi E)=\sin A \\ \cos (A+2 \pi E)=\cos A}\end{array}$

### 4.8 微分方程

<font color=blue>**齐次方程：**$\left\{\begin{array}{l}{\frac{\mathbf{d} X}{\mathbf{d} t}=A X} \\ {X(t_0)=\left(x_{1}(t_0), \cdots, x_{n}(t_0)\right)^{T}}\end{array}\right.$, 解为：$X(t)=e^{A\left(t-t_{0}\right)} X\left(t_{0}\right)$</font>



**非齐次方程**：$\left\{\begin{array}{c}{\frac{\mathbf{d} X}{\mathbf{d} t}=A X+F(t)} \\ {\left.{X}\right|_{t=t_{0}}=X\left(t_{0}\right)}\end{array}\right.$, 解为：$X(t)=e^{A\left(t-t_{0}\right)} X\left(t_{0}\right)+e^{A t} \int_{t_{0}}^{t} e^{-A \tau} F(\tau) \mathrm{d} \tau$

## 5 特征值的估计与广义逆矩阵

******

### 5.1 &5.2 &5.3 特征值估计

- $$\sum\limits_{i=1}^{n}\left|\lambda_{i}\right|^{2} \leq \sum\limits_{i=1}^{n} \sum\limits_{j=1}^{n}\left|a_{i j}\right|^{2}$$, 当且仅当$A$为正规阵时等号成立！

- 任一复矩阵$A$均可以表示为一个厄米特矩阵$B$与一个反厄米特矩阵$C$之和,$\begin{array}{l}{B=\left(b_{i j}\right)_{n \times n}=\frac{A+A^{H}}{2}, \quad\left(b_{i j}=\frac{a_{i j}+\bar a_{j i}}{2}\right)} \\ {C=\left(c_{i j}\right)_{n \times n}=\frac{A-A^{H}}{2}, \quad\left(c_{i j}=\frac{a_{i j}-\bar{a}_{j i}}{2}\right)}\end{array}$

  > $\begin{array}{l}|{\lambda_{i}\left|\leq n \cdot \max _{1 \leq i, j \leq n}\right| a_{i j} |} \\ {\left|\operatorname{Re}\left(\lambda_{i}\right)\right| \leq n \cdot \max\limits _{1 \leq i, j \leq n} | b_{i j}|} \\ {\left|\operatorname{Im}\left(\lambda_{i}\right)\right| \leq n \cdot \max\limits _{1 \leq i, j \leq n} | c_{i j}|}\end{array}$ 
  >
  > 设A为n阶实矩阵,则$\left|\operatorname{Im} \lambda_{k}\right| \leq \sqrt{\frac{n(n-1)}{2}} \max \limits_{i, j}\left|c_{i j}\right|$

**圆盘定理：**$A$的特征值都在复平面上的n个圆盘，$\left|z-a_{i i}\right| \leq R_{i}(i=1,2, \cdots, n)$

> $A$的一切特征值都在它的n个盖尔圆$S_i$的并集之内，即$A$的任一特征值$λ$满足$\lambda \in S=\bigcup\limits_{i=1}^{n} S_{i}$
>
> 设矩阵$A$的n个盖尔圆中有k个互相连通且与其余n−k个不相交，则这个连通区域中恰有$A$的k个特征值(当$A$的主对角线上有相同元素时，则按重复次数计算，有特征值相同时也按重复次数计算)

(1) $A$的n个盖尔圆**两两互不相交**（都是孤立的），则$A$相似于**对角**矩阵

> 互不相交则意味着特征值不同

(2)  设n阶实矩阵$A$的n个盖尔圆**两两互不相交**，<font color=blue>**则**$A$**的特征值全为实数**</font>

> 实数方程中复数根总是成对出现的

**==谱半径估计：==**$\rho(A)=\max \limits_{1 \leq i \leq n}\left|\lambda_{i}\right|\le\|A\|$

> $\begin{array}{l}{\rho(A) \leq \max\limits _{1 \leq i \leq n} \sum\limits_{j=1}^{n}\left|a_{i j}\right|=\|A\|_{\infty}} \\ {\rho(A) \leq \max\limits_{1 \leq j \leq n} \sum\limits_{i=1}^{n}\left|a_{i j}\right|=\|A\|_{1}}\end{array}$
>
> $\rho(A) \leq \min \left\{\max\limits_{1 \leq i \leq n} \sum\limits_{j=1}^{n}\left|a_{i j}\right|, \max\limits _{1 \leq j \leq n} \sum\limits_{i=1}^{n}\left|a_{i j}\right|\right\}$
>
> $\rho(A) \leq\|A\|_{2}=\sqrt{\lambda_{{A}^{H}A}}$（**正规阵取等号**）

### 5.4 &5.5 广义逆

四个定义式：(1) $AGA=A$   (2) $GAA=G$   (3) $(GA)^{H}=GA$   (4) $(AG)^{H}=AG$   

|  $A^{-}$  |    1    |       减号逆       | $P A Q=\left(\begin{array}{ll}{E_{r}} & {0} \\ {0} & {0}\end{array}\right)$      $A^-=\left\{Q\left(\begin{array}{ll}{E_{r}} & {A_{1}} \\ {A_{2}} & {A_{3}}\end{array}\right) P\right\}$ $\left(\begin{array}{cc}{P} & {0} \\ {0} & {E}\end{array}\right)\left(\begin{array}{cc}{A} & {E} \\ {E} & {*}\end{array}\right)\left(\begin{array}{cc}{Q} & {0} \\ {0} & {E}\end{array}\right)=\left(\begin{array}{cc}{P A Q} & {P} \\ {Q} & {*}\end{array}\right)$ | <font color=blue>可逆阵的广义逆唯一！</font> | <font color=red>$AX=b$有解，则解为：${X}={A}^{-} {b}+\left({E}_{n}-{A}^{-} {A}\right) {Z} \ \ \  $</font> | 相容判定条件：$AA^-b=b$ |
| :-------: | :-----: | :----------------: | :----------------------------------------------------------: | :------------------------------------------- | ------------------------------------------------------------ | :---------------------- |
| $A_m^{-}$ |   1 3   |   **最小范数逆**   |                                                              |                                              | <font color=red>$AX=b$有解，其**最小范数解**是唯一的(逆不唯一)为：$X^{*}=A^{-} b=A_{m}^{-}b $</font> |                         |
|  $A_l^-$  |   1 4   | **最小二乘广义逆** |                                                              |                                              | <font color=red>$AX=b$无解，则存在**最小二乘解的通解**为：${X}={A}_l^{-} {b}+\left({E}_{n}-{A}_l^{-} {A}\right) {Z} \ \ \  $</font> | **不相容**              |
|   $A^+$   | 1 2 3 4 |     **加号逆**     | 奇异值分解法：$A=P\left(\begin{array}{ll}{D} & {0} \\ {0} & {0}\end{array}\right) Q^{H}\ \  \ A^{+}=Q\left(\begin{array}{cc}{D^{-1}} & {\mathbf{0}} \\ {\mathbf{0}} & {\mathbf{0}}\end{array}\right) \boldsymbol{P}^{H} $        满秩分解法：$A=BC \ \ \ A^{+}=C^{H}\left(C C^{H}\right)^{-1}\left(B^{H} B\right)^{-1} B^{H}$ | <font color=blue>**加号逆存在且唯一**</font> | 相容就是最小范数解：$X=A^{+} b$  不相容是最小范数最小二乘解：$X=A^{+} b$ |                         |

$A^{+}$在行/列满秩下的求法：

| 行满秩 | $A^{H}(AA^{H})^{-1}$ |
| :----: | :------------------: |
| 列满秩 |   $(A^{H}A)^{-1}A$   |

以上四个运用到求方程的通解都是：$$X=G b+\left(E-G A\right) Z$$，但是根据所问的结果不同洗出来的表达式也不同

> $A^+$的性质：$\begin{array}{l}{\left(A^{+}\right)^{+}=A} \\ {\left(A^{H}\right)^{+}=\left(A^{+}\right)^{H}} \\ {\left(A^{H} A\right)^{+}=A^{+}\left(A^{H}\right)^{+} ;\left(A A^{H}\right)^{+}=\left(A^{H}\right)^{+} A^{+}} \\ {A^{+}=\left(A^{H} A\right)^{+} A^{H}=A^{H}\left(A A^{H}\right)^{+}} \\ {\left(A^{H} A\right)^{+}=A^{+}\left(A A^{H}\right)^{+} A}\end{array}$
>
> **举例满秩分解的过程**：$A=\left(\begin{array}{cccc}{1} & {0} & {-1} & {1} \\ {0} & {2} & {2} & {2} \\ {-1} & {4} & {5} & {3}\end{array}\right)  $进行 **行变换** 得到$A=\left(\begin{array}{cccc}{1} & {0} & {-1} & {1} \\ {0} & {2} & {2} & {2} \\ {-1} & {4} & {5} & {3}\end{array}\right) \rightarrow\left(\begin{array}{cccc}{1} & {0} & {-1} & {1} \\ {0} & {1} & {1} & {1} \\ {0} & {0} & {0} & {0}\end{array}\right)$,行变换不改变列向量之间的关系 $A=\left(\alpha_{1}, \alpha_{2}, \alpha_{3}, \alpha_{4}\right)=\left(\alpha_{1}, \alpha_{2}\right)\left(\begin{array}{ccc}{1} & {0} & {-1} \\ {0} & {1} & {1}\end{array}\right)$ 得到$B=(\alpha_1,\alpha_2)=\left(\begin{array}{cc}{1} & {0} \\ {0} & {2} \\ {-1} & {4}\end{array}\right),C=\left(\begin{array}{llll}{1} & {0} & {-1} & {1} \\ {0} & {1} & {1} & {1}\end{array}\right)$

<p align="right">完结</p>
<p  style="font-family:楷体" align="right" ><font size=4>From 杨雪峰 </font></p>
<p  style="font-family:Georgia"  align="right"><font size=6>Dec 25,2019</font></p>