## 场景和节点

可能有多个场景存储在一个glTF文件中，但在许多情况下，只有一个场景，这也是默认场景。

每个场景都包含一个数组`nodes`，它们是场景图的根节点的索引。

同样，可能存在多个根节点，形成不同的层次结构，但在许多情况下，场景将具有单个根节点。

最简单的可能场景描述已在上一节中显示，包含具有单个节点的单个场景：

```
  “scene” ： [
    {
      “node” ： [ 0 ]
    }
  ]

  “scene” ： [
    {
      “node” ： 0
    }
  ]
```

### 节点形成场景图

每个都[`node`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-node)可以包含一个名为`children`包含其子节点索引的数组。

因此，每个节点是节点层次结构的一个元素，并且它们一起将场景的结构定义为场景图。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/sceneGraph.png)

`scene`可以遍历在其中给出的每个节点，以递归方式访问其所有子节点，以处理附加到节点的所有元素。

此遍历的简化伪代码可能如下所示：

```
traverse(node) {
    // Process the meshes, cameras, etc., that are
    // attached to this node - discussed later
    processElements(node);

    // Recursively process all children
    for each (child in node.children) {
        traverse(child);
    }
}
```

在实践中，将需要遍历一些附加信息：附加到节点将需要约信息，一些元件的处理*，其*它们所连接到的节点。

另外，必须在遍历期间累积关于节点变换的信息。

### local global变换

每个节点都可以有一个变换。

这种变换将定义平移，旋转和/或缩放。

此转换将应用于附加到节点本身及其所有子节点的所有元素。

因此，节点的层次结构允许人们构造应用于场景元素的平移，旋转和缩放。

#### 节点的局部变换

对于节点的局部变换存在不同的可能表示。

变换可以由`matrix`节点的属性直接给出。

这是一个由16个浮点数组成的数组，以列主要顺序描述矩阵。

例如，以下矩阵描述了关于（2,1,0.5）的缩放，围绕x轴旋转约30度，以及关于（10,20,30）的平移：

```
“ NODE0 ”： {
     “matrix”： [
         2.0，     0.0，     0.0，     0.0，
         0.0，     0.866，   0.5，     0.0，
         0.0，    - 0.25，    0.433，   0.0，
        10.0，    20.0，    30.0，     1.0
    ]
}
```

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/matrix.png)

变换节点的，也可以使用给定的`translation`，`rotation`和`scale`一个节点，其有时缩写为的属性*TRS*

```
"node0": {
    "translation": [ 10.0, 20.0, 30.0 ],
    "rotation": [ 0.259, 0.0, 0.0, 0.966 ],
    "scale": [ 2.0, 1.0, 0.5 ]
}
```

这些属性中的每一个都可用于创建矩阵，然后这些矩阵的乘积是节点的局部变换：

- 该`translation`只包含在x，y和z方向的平移。例如，从translation中`[ 10.0, 20.0, 30.0 ]`，可以创建包含此translation作为其最后一列的translation矩阵，如图4c所示。

  ![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/translationMatrix.png)

- 它`rotation`是作为[四元数](https://en.wikipedia.org/wiki/Quaternion)给出的。四元数的数学背景超出了本教程的范围。目前，最重要的信息是四元数是围绕任意角度和任意轴旋转的紧凑表示。例如，四元数`[ 0.259, 0.0, 0.0, 0.966 ]`描述围绕x轴旋转约30度。因此，此四元数可以转换为旋转矩阵，如图4d所示。![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/rotationMatrix.png)

- `scale`包含沿x比例因子，y轴和z轴。可以通过使用这些缩放因子作为矩阵对角线上的条目来创建相应的矩阵。例如，缩放因子的缩放矩阵`[ 2.0, 1.0, 0.5 ]`如图4e所示![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/scaleMatrix.png)

当计算节点的最终局部变换矩阵时，这些矩阵被相乘。

以正确的顺序执行这些矩阵的乘法非常重要。

局部变换矩阵总是必须被计算为`M = T * R * S`，零件`T`的矩阵在哪里，是`translation`零件`R`的矩阵`rotation`，并且`S`是零件的矩阵`scale`。所以计算的伪代码是

```javascript
translationMatrix = createTranslationMatrix(node.translation);
rotationMatrix = createRotationMatrix(node.rotation);
scaleMatrix = createScaleMatrix(node.scale);
localTransform = translationMatrix * rotationMatrix * scaleMatrix;
```

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/productMatrix.png)

根据TRS属性计算的最终局部变换矩阵.

该矩阵将导致网格的顶点进行缩放，然后旋转，然后根据`scale`，`rotation`和`translation`已在节点被赋予属性。

未给出三个属性中的任何一个时，将使用单位矩阵。类似地，当节点既不包含`matrix`属性也不包含TRS属性时，其局部变换将是单位矩阵。

#### 节点的全局变换

无论JSON文件中的表示如何，节点的局部变换都可以存储为4×4矩阵。节点的*全局*变换由从根到相应节点的路径上的所有本地变换的乘积给出：

```
Structure:           local transform      global transform
root                 R                    R
 +- nodeA            A                    R*A
     +- nodeB        B                    R*A*B
     +- nodeC        C                    R*A*C
```

重要的是要指出，在加载文件之后，这些全局变换*不能*只计算一次。

稍后，它将展示*动画*如何可以修改各个节点的局部变换。

这些修改将影响所有后代节点的全局变换。

因此，当需要节点的全局变换时，必须直接从所有节点的当前局部变换计算它。

或者，作为潜在的性能改进，实现可以缓存全局变换，检测祖先节点的局部变换中的变化，并且仅在必要时更新全局变换。

对此的不同实现选项将取决于编程语言和客户端应用程序的要求，因此超出了本教程的范围。

### 四元数(Quaternion)

你知道复数吧.好吧,我也忘的差不多.抱歉,我们先来学会`MathJax`

#### MathJax

`$\sum_{i=0}^N\int_{a}^{b}g(t,i)\text{d}t$`

$\sum_{i=0}^N\int_{a}^{b}g(t,i)\text{d}t$

`$$\sum_{i=0}N\int_{a}{b}g(t,i)\text{d}t$$`

$$\sum_{i=0}N\int_{a}{b}g(t,i)\text{d}t$$

如果有需要的话,葫芦画瓢.

$\sum_{i=0}^n i^2 = \frac{(n^2+n)(2n+1)}{6}$ 

##### 希腊字母

`\$Gamma$`

$\Gamma$

[连接](https://www.jianshu.com/p/a0aa94ef8ab2)

##### 上下标

`$c_n^2$`

$c_n^2$

##### 矢量

`/vec a`

${x^y}^z$    

##### 矩阵边框

```
$$\begin{bmatrix} 
{a_{11}}&{a_{12}}&{\cdots}&{a_{1n}}\\ 
{a_{21}}&{a_{22}}&{\cdots}&{a_{2n}}\\ 
{\vdots}&{\vdots}&{\ddots}&{\vdots}\\ 
{a_{m1}}&{a_{m2}}&{\cdots}&{a_{mn}}\\ 
\end{bmatrix}$$
```

$$\begin{bmatrix} {a_{11}}&{a_{12}}&{\cdots}&{a_{1n}}\\ {a_{21}}&{a_{22}}&{\cdots}&{a_{2n}}\\ {\vdots}&{\vdots}&{\ddots}&{\vdots}\\ {a_{m1}}&{a_{m2}}&{\cdots}&{a_{mn}}\\ \end{bmatrix}$$

#### 四元组

人们在复数的基础上创造了四元数并以$a+bi+cj+dk$的形式说明空间点所在位置。

 i、j、k作为一种特殊的虚数单位参与运算，并有以下运算规则：$i^0=j^0=k^0=1$，$i^2=j^2=k^2=-1$

如把四元数的[集合](https://zh.wikipedia.org/wiki/%E9%9B%86%E5%90%88 "集合")考虑成多维[实数](https://zh.wikipedia.org/wiki/%E5%AF%A6%E6%95%B8 "实数")空间的话，四元数就代表着一个[四维空间](https://zh.wikipedia.org/wiki/%E5%9B%9B%E7%BB%B4%E7%A9%BA%E9%97%B4 "四维空间")，相对于复数为[二维空间](https://zh.wikipedia.org/wiki/%E4%BA%8C%E7%BB%B4%E7%A9%BA%E9%97%B4 "二维空间")。

对于I,J,K,本身,就是一种旋转.

其中i旋转代表X轴与Y轴相交平面中X轴正向向Y轴正向的旋转，j旋转代表Z轴与X轴相交平面中Z轴正向向X轴正向的旋转，k旋转代表Y轴与Z轴相交平面中Y轴正向向Z轴正向的旋转，-i、-j、-k分别代表i、j、k旋转的反向旋转。

他们的关系:

$i^2 = -1$

四元数都是由实数加上三个安苏$i,j,k$组成他们的关系如下:

$i^2 = j^2 = k^2 =ijk = -1$    

每个四元数都是$i,j,k$的线性组合,即四元数一般可表示为$a+bi+cj+dk$

要把两个四元数相加只需要将相类的系数跳起来就可以,类似于复数.

矩阵表示

$$\begin{bmatrix} {{\chi},{1},{i},{j},{k}}\\{{1},{1},{i},{j},{k}}\\{{i},{i},{-1},{k},{-j}}\\{{j},{j},{-k},{-1},{i}}\\{{k},{k},{j},{-i},{-1}}\\\\ \end{bmatrix}$$

计算的例子

$$x = 3+i$$

$$y = 5i+j-2k$$

a + bi + cj + dk

(3,1,0,0)

(0,5,1,-2)

$x+y =3+6i+j-2k$    

$$x*y=(3+i)*(5i+j-2k)=-5+15i+5j-5k$$

(-5,15,5,-5)

()
