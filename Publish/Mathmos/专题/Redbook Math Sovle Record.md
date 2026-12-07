# 2025.03.04

## 题目1（小番茄）

$$
\dfrac{\dfrac{1}{1+x^4}\cdot 2x}{-2x^3}
$$

## 解答

$$
\dfrac{\dfrac{1}{1+x^4}\cdot 2x}{-2x^{-3}}=\dfrac{\dfrac{2x}{1+x^4}}{\dfrac{-2}{x^3}}=\dfrac{2x\cdot x^3}{-2(1+x^4)}=-\dfrac{x^4}{1+x^4}
$$

### 知识点

**幂的运算，需要掌握公式**$a^{-n}=\dfrac{1}{a^n}$.

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250310093700000-5.jpeg)

# 2025.03.09

## 题目2（深冬那抹绿）

如图，在$Rt\triangle AOB$中，$\angle AOB=90\degree,OA=3,OB=4$，以点$O$为圆心，$2$为半径的圆与$OB$交于点$C$，过点$C$作$CD\perp OB$交$AB$于点$D$，点$P$是边$OA$上的动点. 当$PC+PD$最小时，$OP$的长为__________.

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250310081300000-11.png)

## 解答

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250310084000000-5.png)

求$PC+PD$的最小值，**将军饮马，大致思路是利用对称，将2条线段分布在动点轨迹的两侧，然后化折为直，**如图，延长$CO$交圆$O$于点$E$，容易得到$PE=PC$，则$PC+PD=PE+PD$，点$P$在动，因此当$E,P,D$在一条直线上时，$PE+PD$最小**（两点之间，线段最短），**容易计算出$CO=OE=2,CD=\dfrac{1}{2}OA=\dfrac{3}{2}$，此时$OP=\dfrac{1}{2}CD=\dfrac{3}{4}$.**（三角形的中位线）.**

### 知识点

出现求线段和差的最小值，考虑将军饮马，出现了中点，考虑三角形中位线

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250310093800000-5.jpeg)

## 题目3（小红薯6622C1A9）

在矩形$ABCD$中，$AB=3,E$是$AD$边上一点，$AE=4$，连接$BE,CE,F$是$CE$的中点，连接$BF$，若$\triangle BEF$是直角三角形，则$CF$的长为_______________.

## 解答

因为题目中没有说$\triangle BEF$中哪个是直角，因此要考虑三个角都是直角的可能，但是$\angle EBF<\angle EBC<90\degree$，因此有$\angle BEF=90\degree$或者$\angle BFE=90\degree$两种情况：

<!-- Column 1 -->
![\angle BEF=90\degree](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250310081300000-12.png)

<!-- Column 2 -->
![\angle BFE=90\degree](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250310081300000-13.png)

当$\angle BEF=90\degree$时，可以考虑

$$
\tan \angle EBC=\tan \angle AEB=\dfrac{3}{4},BE=5
$$

则可算出$CE=\dfrac{15}{4}$，则$CF=\dfrac{15}{8}$.

当$\angle BFE=90\degree$时，注意到

$$
EF=CF,BF\perp CE
$$

得到$\triangle EBC$是等腰三角形，$BE=BC=5$,

则$DE=AD-AE=BC-AE=5-4=1$，$CD=3$，则

$$
CE=\sqrt{CD^2+DE^2}=\sqrt{10}
$$

则$CF=\dfrac{\sqrt{10}}{2}$.

### 知识点

遇到直角三角形要考虑哪个角为直角，遇到等腰三角形要考虑哪两条边相等，因此本题存在2种情况，直角时灵活使用了正切，垂直+中点可以想到三线合一.

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250310094900000-5.jpeg)

# 2025.03.10

## 题目4（言情诗）

约分

$$
\dfrac{2x-x^2-1}{x-x^3}
$$

## 解答

$$
\dfrac{2x-x^2-1}{x-x^3}=\dfrac{x^2-2x+1}{x^3-x}=\dfrac{(x-1)^2}{x(x^2-1)}=\dfrac{(x-1)^2}{x(x+1)(x-1)}=\dfrac{x-1}{x(x+1)}
$$

### 知识点

完全平方公式，平方差公式和提公因式，一开始分子分母同时乘$-1$，会使代数式变成“习惯”的样子.

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250311085500000-5.jpeg)

## 题目5**（深冬那抹绿）**

如图，$\odot O$的半径是$1$，锐角三角形$ABC$内接于$\odot O$，$BD\perp AC$于点$D$，$OM\perp AB$于点$M$，则$\sin \angle CBD$等于(        )

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250311090800000-8.png)

## 解答

不妨记$\angle CBD=x$，则$\angle C=90-x$，根据圆心角定理，$\angle AOB=180-2x$，又因为$OA=OB$，则$\angle OAM=x$

则$\sin \angle CBD=\sin \angle OAM=\dfrac{OM}{OA}=OM$，半径为$OA=1$.

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250311090800000-9.png)

### 知识点

灵活使用互余，圆心角，圆周角和等腰三角形导角，不妨记录一个角为$x$方便表示.

# 2025.03.11

## 题目6（使君）

已知$\sqrt[3]{0.55}=0.794,\sqrt[3]{5}=1.710,\sqrt[3]{50}=3.684,\sqrt[3]{5000}=$_____________

## 解答

由$\sqrt[3]{a\cdot b}=\sqrt[3]{a}\cdot\sqrt[3]{b}$，因此$\sqrt[3]{5000}=\sqrt[3]{1000}\cdot \sqrt[3]{5}=10\cdot \sqrt[3]{5}=17.1$

### 知识点

幂的运算，本题给的其他条件是干扰项，熟悉幂的运算法则和记住常见数字的一些幂方即可.

### 常见数字的幂（需要熟记）

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250312082300000-5.png)

## 题目7（可可）

函数$y=-\dfrac{1}{2}x^2+\dfrac{3}{2}x+2$的图象与$x$轴交于$A,B$两点.

（1）如图1，在对称轴上确定一点，使得$PA+PC$最小；

（2）如图2，若$P$为线段$BC$上一点，过点$P$作$PE\perp y$轴，垂足为$E$，作$PF\perp x$轴，垂足为$F$，连接$EF$，求$EF$的最小值.

<!-- Column 1 -->
![图1](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250312155100000-9.png)

<!-- Column 2 -->
![图2](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250312155100000-10.png)

## 解答

（1）容易计算，$A(-1,0),B(4,0),C(0,2)$，注意到，点P在对称轴上，则$PA=PB$，当$P,C,B$在一条直线上时，$PA+PC=PB+PC$取得最小值，如图3.最小值为$BC=\sqrt{4^2+2^2}=2\sqrt{5}$.

![图3](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250312171600000-4.png)

（2）注意到，直线$BC$的解析式为$y=-\dfrac{1}{2}x+2$，设$P$点的坐标为$(m,-\dfrac{1}{2}m+2)$，则$E(0,-\dfrac{1}{2}m+2),F(m,0)$，根据两点间的距离公式

$$
EF^2=m^2+(\dfrac{1}{2}m-2)^2=\dfrac{5}{4}m^2-2m+4
$$

当$m=\dfrac{4}{5}$时，$EF^2$取得最小值$\dfrac{16}{5}$.

![图2](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250312155100000-10.png)

### 知识点

第（1）问是经典的将军饮马，利用对称性将2条折线化为直线，其中蕴含的数学原理是两点之间，线段最短。第（2）问很多垂直，不妨假设其中的一个点坐标，因为点$P$在直线$BC$上运动，因此需要计算出$BC$的解析式，这样就可以用一个字母表示所有点的坐标，然后使用两点间的距离公式.

两点间的距离公式，已知$A(x_1,y_1),B(x_2.y_2)$.

$$
AB=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}
$$

## 题目8（CYL）

点$P$是平行四边形$ABCD$的对角线$AC$上的动点（不与$A,C$重合），分别过点$A,C$向直线$BP$作垂线，垂足分别为点$E,F$，点$O$为$AC$中点.

（1）略
（2）当点$P$为于如图的位置时，试证明$OE=OF$;

（3）当点$P$在线段$OC$上运动，且$\angle OEF=45\degree$时，请在备用图中画出图形并直接写出线段$CF,AE,OE$的关系.

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317111400000-1.png)

## 解答

（2）连接$OE,OF$，并延长$EO$交$CF$于点$G$，如图1

![图1](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317111700000-4.png)

注意到$\angle OEA=90\degree +\angle OEF=\angle EFG+\angle OEF=\angle CGO$，且$OC=OA,\angle EOA=\angle GOC$，则有

$\triangle OEA\cong \triangle OGC$，则$OE=OG$.

在直角三角形$\triangle EFG$中，$OF=\dfrac{1}{2}EG=OE$，得证.

（3）当点$P$在$OC$上时，按照（2）中的方法（延长$EO$交$CF$于点$G$），依然可以证明$OE=OF$，当$\angle OEF=45\degree$时，$\triangle EOF$为等腰直角三角形，$\angle EOF=90\degree$，延长$FO$交$AE$于点$H$，如图2，

![图2](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317111800000-4.png)

容易证明$\triangle COF\cong \triangle AOH$，则$CF=AH$，且$\triangle EOH$为等腰直角三角形，即$EH=\sqrt{2}OE$，则

$$
AE=CF+\sqrt{2}OE
$$

### 知识点

四边形中，出现了垂直就需要联想到矩形和矩形最著名的性质——直角三角形斜边上的中线等于斜边的一半，如第（2）问的解答一样，中学压轴题的解题方法往往可以继承，即后续问题的解题方法是继承自前面的小问，第（3）问出现了$\angle 45\degree$，在处理数量关系时要和$\sqrt{2}$挂靠.

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250313085800000-4.png)

# 2025.03.14

## 题目9（小红薯6622C1A9）

若一次函数的图象与二次函数的图象有两个交点，并且都在坐标轴上，则称二次函数是一次函数的轴点函数.

【初步理解】

（1）现有以下两个函数：①$y=x^2-1$②$y=x^2-x$，其中_______为函数$y=x-1$的轴点函数；

【尝试应用】

函数$y=x+c(c>0)$的图象与$x$轴交于点$A$，其轴点函数$y=ax^x+bx+c$与$x$轴的另一交点为点$B$，若$OB=\dfrac{1}{4}OA$，求$b$的值；

【拓展延伸】

（3）如图，函数$y=\dfrac{1}{2}x+t(t>0)$的图象与$x$轴，$y$轴分别交于点$M,C$两点，在$x$轴正半轴上取一点$N$，使得$ON=OC$.以线段$MN$的长度为长，线段$MO$的长为宽，在$x$轴的上方作矩形$MNDE$. 若函数$y=\dfrac{1}{2}x+t$的轴点函数$y=mx^2+nx+1$的顶点$P$在矩形$MNDE$的边上，求$n$的值.

## 解答

（1）①，验证即可，需要明确的，二次函数如果是一次函数的轴心函数，则二次函数要经过一次函数与$x,y$轴的交点.

（2）$y=ax^2+bx+c$是一次函数$y=x+c$的轴心函数，则一次函数与$x$轴的交点$A(-c,0)$也在二次函数图象上，题目中说到了二次函数与$x$轴另外一个交点$B$，容易计算得$B(\dfrac{1}{4}c,0)$或$(-\dfrac{1}{4}c,0)$，则有

$$
c^2-bc+c=0,
\dfrac{1}{16}c^2+\dfrac{1}{4}bc+c=0或\dfrac{1}{16}c^2-\dfrac{1}{4}bc+c=0
$$

此处也可以使用根与系数的关系：$\dfrac{1}{4}c^2=\dfrac{c}{a}$或$-\dfrac{1}{4}c^2=\dfrac{c}{a}$，亦可以得到一样的结果，即

$b=5$或$b=-3$.

（3）可以轻易求得以下点的坐标

$$
M(-2t,0),C(0,t),N(t,0),D(t,2t),E(-2t,2t)
$$

因为$y=mx^2+nx+t$是$y=\dfrac{1}{2}x+t$的轴心函数，则抛物线必过点$M,C$

当$m>0$，即开口向上时，因为函数必过$M,C$两点，且抛物线顶点在矩形的边上，则只有$M$点为顶点时，符合题意，如图，得

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317161300000-8.png)

$$
\begin{align}
-\dfrac{n}{2m} &= -2t \\
4mt^2-2nt+t &=0 
\end{align}
$$

解得$n=1$;

当$m<0$时，

因为二次函数必过$M,C$，且抛物线顶点在矩形的边上，则只能在$ED$上，如图

则可以得

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317161300000-9.png)

$$
\begin{align}
-\dfrac{4mt-n^2}{4m} &=2t \\
4mt^2-2nt+t &=0 
\end{align}
$$

解得$n=-1-\sqrt{2}$或$-1+\sqrt{2}$，因为$n<0$（由对称轴为负数可得），则$n=-1-\sqrt{2}$.

### 知识点

新定义，需要理解轴心函数的确切含义，即二次函数经过一次函数与坐标轴的交点，在作图时，要先分析图象的可能与不可能，从而排除一些情况，实际上也就

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317145500000-4.jpeg)

## 题目10（天天）

如图1，平行四边形$ABCD$中，$AB=10,AD=4\sqrt{5},\tan A=\dfrac{1}{2}$，动点$E$从点$A$出发，先沿$AD$方向以每秒$\sqrt{5}$个单位的速度运动，之后再以每秒$1$个单位的速度沿$DC$运动；同时动点$F$从点$A$出发，沿$AB$方向向终点$B$运动，速度为每秒$1$个单位，当点$F$到达终点时，点$E$也停止运动，连接$AE，EF$,设运动时间为$t$(秒).

（1）在运动过程中，当$\triangle BEF$面积为$7.5$时，求$t$的值；

（2）若将$\triangle AEF$沿$EF$翻折，得到$\triangle PEF$，

①当$t=$______________时，$P,B,C$共线；

②在运动过程中，记$\triangle PEF$与四边形$ABCD$的重叠部分的面积为$S$，请直接写出$S$关于$t$的函数表达式.

![图1](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317151000000-4.png)

## 解答

（1）如图2，$AF=t,AE=\sqrt{5}t,\tan \angle A=\dfrac{1}{2}$，当$t\leq 4$时，

$$
S_{\triangle BEF}=\dfrac{1}{2}BF\cdot EH=\dfrac{1}{2}(8-t)\cdot t=7.5
$$

解得，$t=3$

当$t>4$时，如图3，

$$
S_{\triangle BEF}=\dfrac{1}{2}BF\cdot 4=\dfrac{1}{2}(8-t)\cdot 4=7.5
$$

解得$t=\dfrac{17}{4}$.

<!-- Column 1 -->
![图2](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317151200000-4.png)

<!-- Column 2 -->
![图3](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317170300000-4.png)

（2）对折后，点$P$落在$CB$的延长线上，如图3，

作$EH\perp AB$于点$H$，因为$\tan A=\dfrac{1}{2}$，$AE=\sqrt{5}t$，则可得到$EH=t,AH=2t$，则$AF=EH=t$, 如图4，

则$\triangle EFH$是等腰直角三角形，$\angle EHF=90\degree，EH=FH$. 得到$\angle AEF=135\degree$,由对称可得，

$\angle AFP=90\degree$.

<!-- Column 1 -->
![图3](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317151800000-4.png)

<!-- Column 2 -->
![图4](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250318151600000-4.png)

则$FP=AF=t$，又由$\tan \angle FBP=\dfrac{1}{2}$，得$BF=2FP=2t$，得

$$
2t=8-t
$$

解得$t=\dfrac{8}{3}$.

（3）对折后，$\triangle PFE$与四边形$ABCD$重叠的面积，大致分析可以得到如下图三种状态

<!-- Column 1 -->
![A](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250318152700000-4.png)

<!-- Column 2 -->
![B](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250318152600000-4.png)

<!-- Column 3 -->
![C](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317153700000-12.png)

**情况A：**

这种情况最简单，根据$\tan A=\tan \angle FPE=\dfrac{1}{2}$得，$S=\dfrac{1}{2}\cdot \dfrac{1}{2}FP\cdot \dfrac{1}{\sqrt{5}}\cdot AE=\dfrac{1}{4}t^2$.

**情况B：**

这种情况是当$EP$恰好经过点$B$时，重叠部分是$\triangle EFB$，难点在于计算此时的时间，即$AF$的长度，本题很关键的地方是，$AFE$一直是$135\degree$，因此作$EH\perp AB$交其延长线于$H$，因为

$\angle EAB=\angle FPB=\angle BEH$及$\angle BHE=\angle EHA=90\degree$,则$\triangle EHB\sim \triangle AHE$，有

$$
\dfrac{EH}{AH}=\dfrac{HB}{HE}
$$

$EH=FH=4,AH=t+4,HB=t-4$，代入得$t=4\sqrt{2}$.

此时的面积$S_{\triangle EFB}=\dfrac{1}{2}\cdot FB\cdot 4=\dfrac{1}{2}\cdot (8-t)\cdot 4=16-2t$.

<!-- Column 1 -->
![B](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317153600000-4.png)

<!-- Column 2 -->
![B](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317153700000-13.png)

**情况C：**

此时，$\triangle PEF$与四边形$ABCD$的重叠部分是普通的四边形$FBIE$，可以计算出$\triangle EFH$的面积，再减去$\triangle EGH$的面积，最后减去$\triangle BGI$的面积，其中前两个三角形的面积比较好计算，重点分析$\triangle BGI$的面积

**第一步：计算**$GH$

由相似得，$\dfrac{GH}{EH}=\dfrac{EH}{AH}$，得$GH=\dfrac{16}{t+4}$；

**第二步：计算**$BG$

因为$AH=AF+FH=t+4$，$AB=8$，所以$BH=t-4$，所以$BG=BH-GH=t-4-\dfrac{16}{t+4}=\dfrac{t^2-32}{t+4}$.

**第三步：计算点**$I$**到**$BG$**的距离，记为**$h$

因为$\triangle BGI\sim \triangle CEI$，则

$$
\dfrac{h}{4-h}=\dfrac{BG}{CE}
$$

$CE=12-t$，代入得

$$
h=\dfrac{t^2-32}{2t+4}
$$

第四步：计算$S_{\triangle BGI}$

$S_{\triangle BGI}=\dfrac{1}{2}BG\cdot h=\dfrac{1}{2}\cdot \dfrac{t^2-32}{t+4}\cdot \dfrac{t^2-32}{2t+4}=\dfrac{(t^2-32)^2}{(2t+8)(2t+4)}$

则重叠部分的面积$S$

$S=S_{\triangle EFH}-S_{\triangle EGH}-S_{\triangle BGI}=8-\dfrac{32}{t+4}-\dfrac{(t^2-32)^2}{(2t+8)(2t+4)}=-\dfrac{1}{4}t^2+\dfrac{3}{2}t-\dfrac{98}{t+2}+17$


<!-- Column 1 -->
![C](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317153700000-12.png)

<!-- Column 2 -->
![C](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250317153700000-14.png)

综上，

$$
y= \begin{cases}
\dfrac{1}{4}t^2,\quad & 0<x\leq 4 \\
16-2t,\quad & 4<x\leq 4\sqrt{2} \\
-\dfrac{1}{4}t^2+\dfrac{3}{2}t-\dfrac{98}{t+2}+17.\quad & 4\sqrt{2}<x\leq 8
\end{cases} 
$$

### 知识点

本题考察对称，这道题最需要注意到的就是$\angle AFE=135\degree$，也就是直线$EF$的斜率一直是$1$，所以本题如果使用解析几何的做法，将会很简单，因为斜率为$1$的直线作为对称轴，其对称点是很好求的，那么就可以得到$P$的坐标，从而后续的所有线段都比较好计算。其中第三问的最后一种面积情况，比较复杂，使用了两次相似，其中计算过程难度较大。

## 题目11（芝士仙贝）

国际港务区计划将一块四边形空地开发为小型公园，空地的示意图如图所示，其中$AB=AD,\angle BAD=\angle BCD=90\degree,\angle ADC=60\degree,BC=100 m$.现计划将点$A$处设置为公园的入口，在$CD$边上设置一个出口$M$，并修建一条贯穿整个公园的小路$AM$. 根据规划，要求小路$AM$将整个公园分成两块面积相同和周长相同的区域（$\triangle AMD$与四边形$ABCM$的周长和面积都相同），施工队能否按照规划修建出这条小路？若能，请求出$CM$的长度；若不能，请说明理由.（小路的宽度忽略不计）

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250320094600000-4.png)

## 解答

连接$AC$，考虑将$\triangle ABC$绕点$A$逆时针旋转$90\degree$，得到$\triangle ADE$，因为$\angle ABC+\angle ADC=180\degree$，所以点$E$恰好落在$CD$的延长线上，有$DE=BC=100$，作$AH\perp CD$于$H$，利用$\angle ADC=60\degree$，不妨假设$DH=x$，则$AH=\sqrt{3}x$，考虑到$\triangle ACE$是等腰直角三角形，因此$HE=AH=\sqrt{3}x$，则有

$$
DE=HE-HD=\sqrt{3}x-x=100
$$

得到$x=50(\sqrt{3}+1)$.

再利用周长相等，即

$$
AB+BC+CM+AM=AD+DM+AM
$$

即$BC+CM=MD=DH+MH$，即$100+\sqrt{3}x-MH=x+MH$，

得到$MH=50+\dfrac{\sqrt{3}-1}{2}x$，则$CM=\sqrt{3}x-MH=\dfrac{\sqrt{3}+1}{2}x-50$，代入$x$的值，得到

$CM=50\sqrt{3}+50$.

**(此题解法为群友学海无涯提供）**

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250320141100000-4.png)

### 知识点

本题如果硬算，计算量比较大。考虑到四边形是圆内接四边形，因此可以利用本来就相等的$AB,AD$进行旋转，即$BA$转到$DA$，则亦将$CA$作一样的旋转，再利用特殊角解题.

### 笔迹

（此笔迹是群友**学海无涯**分享）

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250320143400000-4.png)

# 2025.03.18

## 题目12（深夜那抹绿）

计算：$\dfrac{1}{4}\tan^245\degree+\dfrac{1}{\sin^230\degree}-3\cos^230\degree+\dfrac{\tan45\degree}{\cos 60\degree}-\dfrac{\sin40\degree}{\cos 50\degree}$

## 解答

原式$=\dfrac{1}{4}\cdot 1^2+\dfrac{1}{(\dfrac{1}{2})^2}-3\times(\dfrac{\sqrt{3}}{2})^2+\dfrac{1}{\dfrac{1}{2}}-1=\dfrac{1}{4}+4-\dfrac{9}{4}+2-1=3$

### 知识点

考察特殊角的三角比，以及$\sin \alpha=\cos(90\degree -\alpha)$，比如$\sin40\degree=\cos50\degree$.

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250320144000000-4.png)

# 2023.03.19

## 题目13（芝士仙贝）

如图，在平行四边形$ABCD$中，$AE,CF$分别平分$\angle BAD,\angle BCD$交$BC$于$E$，交$AD$于$F$，$AE=AF$若$\angle ABC=60\degree$，且$\triangle ABE$的面积为$4\sqrt{3}$，求$AB$与$CD$的距离.

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250320145200000-4.png)

## 解答

$S_{\triangle ABE}=\dfrac{\sqrt{3}}{4}AB^2=4\sqrt{3}$，则$AB=4$，容易证明四边形$AFCE$为菱形，则四边形$ABCD$的面积为$16\sqrt{3}$.

则$AB$与$CD$的距离为$d=\dfrac{S}{AB}=\dfrac{16\sqrt{3}}{4}=4\sqrt{3}$.

### 知识点

求解高，距离等要素，都是使用面积法，以及等边三角形的面积等于$S=\dfrac{\sqrt{3}}{4}a^2$，其中$a$是等边三角形的边长.

# 2025.03.25

## 题目14（TVTtii）

$Rt\triangle ABC$中，$\angle ACB=90\degree,AC=8,BC=6,$ 点$E$和点$F$是$AB$上的动点且$AE=BF$，求$CE+CF$的最小值.

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250328150500000-5.png)

## 解答

根据$AE=BF$，构造全等三角形，从而将$CE$与$CF$拼接为一条折线，作$AG\parallel BC$，使得$AG=BC$，如图，容易证明$\triangle AEG\cong \triangle BFC$，则$CE+CF=CE+EG$，因为$C,G$为定点而$E$为动点，因此当$C,E,G$在一条直线上时，$CE+CF$最小，即图中红色辅助线，容易计算得$CG=10$.

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250328150700000-4.png)

### 知识点

逆等线专题，详细参考[[逆等线]] ，以及数学原理两点之间，线段最短.

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250328151200000-4.png)

## 题目15（TVTtii）

先化简，再求值：$(1-\dfrac{x}{x+2})\cdot\dfrac{x^2+4x+4}{x^2-4}$，其中$x=3$.

## 解答

原式$=\dfrac{2}{x+2}\cdot\dfrac{(x+2)^2}{(x+2)(x-2)}=\dfrac{2}{x-2}$，当$x=3$时，原式$=2$.

### 知识点

基础计算，通分，因式分解.

# 2025.03.26

## 题目16（芝士仙贝）

四边形$ABCD$为矩形，$\angle AMD=2\angle BAN$，点$N$为$BC$的中点，$AN=6,AM=8$，求$AD$的长.

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250326211600000-4.png)

## 解答

注意到，$\angle BAD=\angle AMD$，因为$\angle BAN=\dfrac{1}{2}\angle MAN$，则$\angle BAN=\angle MAN$，点$N$为$BC$中点，考虑**倍长中线**，连接$MN$并延长交$AB$的延长线于$G$，容易证明$\triangle BNG\cong \triangle CNM$，则有$GB=MN$，又$AN$平分$\angle GAM$，则$\triangle GAM$是等腰三角形.

因为$AN=6,AM=8$，可得$GN=2\sqrt{7}$，由等面积法可得$BN=\dfrac{3\sqrt{7}}{2}$，则$AD=3\sqrt{7}$.

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250326211700000-4.png)

### 知识点

因为$AN$是角平分线，点$N$是中点，考虑倍长中线，容易利用三线合一和等面积法.

### 笔迹

![](../../../Attachments/Images/Redbook%20Math%20Sovle%20Record_20250326212900000-4.jpg)

# 2025.03.27

## 题目17（小红薯6622C1A9)

## 解答
