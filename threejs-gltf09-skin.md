## 一个简单的皮肤

glTF支持*顶点蒙皮*，它允许网格的几何（顶点）根据骨架的姿势变形。

这对于给出动画几何体（例如虚拟角色）具有逼真的外观是必不可少的。

在glTF资产中定义顶点蒙皮的核心是[`skin`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-skin)，但是顶点蒙皮通常意味着到目前为止已经呈现的glTF资产的元素之间存在若干相互依赖性。



以下是glTF资产，显示简单几何体的基本顶点蒙皮。

本节将快速总结此资产的元素，并在适当的情况下参考前面的部分，并指出为顶点蒙皮功能添加的新元素。

顶点蒙皮的细节和背景信息将在下一节中给出.

```json
{
  "scenes" : [ {
    "nodes" : [ 0 ]
  } ],
  
  "nodes" : [ {
    "skin" : 0,
    "mesh" : 0,
    "children" : [ 1 ]
  }, {
    "children" : [ 2 ],
    "translation" : [ 0.0, 1.0, 0.0 ]
  }, {
    "rotation" : [ 0.0, 0.0, 0.0, 1.0 ]
  } ],
  
  "meshes" : [ {
    "primitives" : [ {
      "attributes" : {
        "POSITION" : 1,
        "JOINTS_0" : 2,
        "WEIGHTS_0" : 3
      },
      "indices" : 0
    } ]
  } ],

  "skins" : [ {
    "inverseBindMatrices" : 4,
    "joints" : [ 1, 2 ]
  } ],
  
  "animations" : [ {
    "channels" : [ {
      "sampler" : 0,
      "target" : {
        "node" : 2,
        "path" : "rotation"
      }
    } ],
    "samplers" : [ {
      "input" : 5,
      "interpolation" : "LINEAR",
      "output" : 6
    } ]
  } ],
  
  "buffers" : [ {
    "uri" : "data:application/gltf-buffer;base64,AAABAAMAAAADAAIAAgADAAUAAgAFAAQABAAFAAcABAAHAAYABgAHAAkABgAJAAgAAAAAAAAAAAAAAAAAAACAPwAAAAAAAAAAAAAAAAAAAD8AAAAAAACAPwAAAD8AAAAAAAAAAAAAgD8AAAAAAACAPwAAgD8AAAAAAAAAAAAAwD8AAAAAAACAPwAAwD8AAAAAAAAAAAAAAEAAAAAAAACAPwAAAEAAAAAA",
    "byteLength" : 168
  }, {
    "uri" : "data:application/gltf-buffer;base64,AAABAAAAAAAAAAAAAAAAAAAAAQAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAAAAAQAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAAAAAQAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAAAAgD8AAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAAAAABAPwAAgD4AAAAAAAAAAAAAQD8AAIA+AAAAAAAAAAAAAAA/AAAAPwAAAAAAAAAAAAAAPwAAAD8AAAAAAAAAAAAAgD4AAEA/AAAAAAAAAAAAAIA+AABAPwAAAAAAAAAAAAAAAAAAgD8AAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAA=",
    "byteLength" : 320
  }, {
    "uri" : "data:application/gltf-buffer;base64,AACAPwAAAAAAAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAAAAAAAAAAAgD8AAAAAAAAAvwAAgL8AAAAAAACAPwAAgD8AAAAAAAAAAAAAAAAAAAAAAACAPwAAAAAAAAAAAAAAAAAAAAAAAIA/AAAAAAAAAL8AAIC/AAAAAAAAgD8=",
    "byteLength" : 128
  }, {
    "uri" : "data:application/gltf-buffer;base64,AAAAAAAAAD8AAIA/AADAPwAAAEAAACBAAABAQAAAYEAAAIBAAACQQAAAoEAAALBAAAAAAAAAAAAAAAAAAACAPwAAAAAAAAAAkxjEPkSLbD8AAAAAAAAAAPT9ND/0/TQ/AAAAAAAAAAD0/TQ/9P00PwAAAAAAAAAAkxjEPkSLbD8AAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAAAAACAPwAAAAAAAAAAkxjEvkSLbD8AAAAAAAAAAPT9NL/0/TQ/AAAAAAAAAAD0/TS/9P00PwAAAAAAAAAAkxjEvkSLbD8AAAAAAAAAAAAAAAAAAIA/",
    "byteLength" : 240
  } ],
  
  "bufferViews" : [ {
    "buffer" : 0,
    "byteOffset" : 0,
    "byteLength" : 48,
    "target" : 34963
  }, {
    "buffer" : 0,
    "byteOffset" : 48,
    "byteLength" : 120,
    "target" : 34962
  }, {
    "buffer" : 1,
    "byteOffset" : 0,
    "byteLength" : 320,
    "byteStride" : 16
  }, {
    "buffer" : 2,
    "byteOffset" : 0,
    "byteLength" : 128
  }, {
    "buffer" : 3,
    "byteOffset" : 0,
    "byteLength" : 240
  } ],

  "accessors" : [ {
    "bufferView" : 0,
    "byteOffset" : 0,
    "componentType" : 5123,
    "count" : 24,
    "type" : "SCALAR",
    "max" : [ 9 ],
    "min" : [ 0 ]
  }, {
    "bufferView" : 1,
    "byteOffset" : 0,
    "componentType" : 5126,
    "count" : 10,
    "type" : "VEC3",
    "max" : [ 1.0, 2.0, 0.0 ],
    "min" : [ 0.0, 0.0, 0.0 ]
  }, {
    "bufferView" : 2,
    "byteOffset" : 0,
    "componentType" : 5123,
    "count" : 10,
    "type" : "VEC4",
    "max" : [ 0, 1, 0, 0 ],
    "min" : [ 0, 1, 0, 0 ]
  }, {
    "bufferView" : 2,
    "byteOffset" : 160,
    "componentType" : 5126,
    "count" : 10,
    "type" : "VEC4",
    "max" : [ 1.0, 1.0, 0.0, 0.0 ],
    "min" : [ 0.0, 0.0, 0.0, 0.0 ]
  }, {
    "bufferView" : 3,
    "byteOffset" : 0,
    "componentType" : 5126,
    "count" : 2,
    "type" : "MAT4",
    "max" : [ 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, -0.5, -1.0, 0.0, 1.0 ],
    "min" : [ 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, -0.5, -1.0, 0.0, 1.0 ]
  }, {
    "bufferView" : 4,
    "byteOffset" : 0,
    "componentType" : 5126,
    "count" : 12,
    "type" : "SCALAR",
    "max" : [ 5.5 ],
    "min" : [ 0.0 ]
  }, {
    "bufferView" : 4,
    "byteOffset" : 48,
    "componentType" : 5126,
    "count" : 12,
    "type" : "VEC4",
    "max" : [ 0.0, 0.0, 0.707, 1.0 ],
    "min" : [ 0.0, 0.0, -0.707, 0.707 ]
  } ],
  
  "asset" : {
    "version" : "2.0"
  }
}
```

渲染此资产的结果如图19a所示.

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleSkin.gif)

具有简单顶点蒙皮的场景.

## 简单皮肤例子的元素

这里简要总结了给定示例的元素：

- 这些`scenes`和`nodes`元素已在[场景和节点](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_004_ScenesNodes.md)部分中进行了解释。对于顶点蒙皮，添加了新节点：索引1和2处的节点定义了*骨架*的新节点层次结构。这些节点可以被认为是最终导致网格变形的“骨骼”之间的关节。
- 新的顶级字典`skins`在给定示例中包含单个外观。稍后将解释该皮肤对象的属性。
- [动画](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_007_Animations.md)部分`animations`已经解释了概念。在给定的示例中，动画引用*骨架*节点，以便在动画期间实际可见顶点蒙皮的效果。[](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_007_Animations.md)
- 该[网格](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_009_Meshes.md)节已经解释的内容`meshes`和`mesh.primitive`对象。在此示例中，添加了新的网格图元属性，这些属性是顶点蒙皮所需的，即`"JOINTS_0"`和`"WEIGHTS_0"`属性。
- 有几个新的`buffers`，`bufferViews`和`accessors`。它们的基本属性已在[Buffers，BufferViews和Accessors](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BufferBufferViewsAccessors.md)部分中描述。在给定的示例中，它们包含顶点蒙皮所需的附加数据。

有关这些元素如何相互连接以实现顶点蒙皮的详细信息将在“[外观”](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_020_Skins.md)部分中进行说明。

## Skin

顶点蒙皮的过程有点复杂。它汇集了glTF资产中包含的几乎所有元素。

本节将根据“[简单外观”](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_019_SimpleSkin.md)部分中的示例解释顶点蒙皮的基础知识。

## 几何数据

顶点蒙皮示例的几何图形是索引三角形网格，由8个三角形和10个顶点组成。

它们在xy平面中形成一个矩形，左下点位于原点（0,0,0），右上点位于（1,2,0）。所以顶点的位置是:

```
0.0, 0.0, 0.0,
1.0, 0.0, 0.0,
0.0, 0.5, 0.0,
1.0, 0.5, 0.0,
0.0, 1.0, 0.0,
1.0, 1.0, 0.0,
0.0, 1.5, 0.0,
1.0, 1.5, 0.0,
0.0, 2.0, 0.0,
1.0, 2.0, 0.0
```

并且三角形的索引是:

```
0, 1, 3,
0, 3, 2,
2, 3, 5,
2, 5, 4,
4, 5, 7,
4, 7, 6,
6, 7, 9,
6, 9, 8,
```

原始数据存储在第一个中`buffer`。

索引和顶点位置由`bufferView`索引0和1处的对象定义，索引0和1处的相应`accessor`对象提供对这些缓冲区视图的类型访问。

图像20a示出了具有轮廓渲染的这种几何形状以更好地显示结构。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleSkinOutline01.png)

在初始配置中使用轮廓渲染的蒙皮示例的几何图形.

此几何数据包含在唯一网格的网格基元中，该网格基础附加到场景的主节点。

网格基元包含其他属性，即`"JOINTS_0"`和`"WEIGHTS_0"`属性。这些属性的目的将在下面解释。

## 骨架结构

在给定的示例中，有两个节点定义骨架。

它们被称为“骨架节点”或“关节节点”，因为它们可以被想象为骨架骨骼之间的关节。

该`skin`指这些节点，在其上市的指数`joints`财产。

```json
 "nodes" : [ 
   ...
   {
    "children" : [ 2 ],
    "translation" : [ 0.0, 1.0, 0.0 ]
   }, 
   {
    "rotation" : [ 0.0, 0.0, 0.0, 1.0 ]
   }
  ],
```

第一个关节节点具有`translation`属性，沿y轴定义大约1.0的平移。

第二个关节节点具有`rotation`最初描述大约0度旋转的属性（因此，根本没有旋转）。

稍后将通过动画更改此旋转，以使骨架左右弯曲并显示顶点蒙皮的效果。

## The Skin

`skin`是顶点蒙皮的核心元素。在示例中，有一个皮肤：

```
"skins" : [ 
   {
    "inverseBindMatrices" : 4,
    "joints" : [ 1, 2 ]
   }
  ],
```

外观包含一个名为的数组`joints`，该数组列出了定义骨架层次结构的节点的索引。

此外，皮肤包含对属性中的访问者的引用`inverseBindMatrices`。

该访问器为每个关节提供一个矩阵。

这些矩阵中的每一个将几何形状转换成相应关节的空间。

这意味着每个矩阵在其初始配置中是相应关节的全局变换的*倒数*。

在给定的示例中，初始全局变换的这个逆对于两个联合节点都是相同的：

```
1.0   0.0   0.0    0.0   
0.0   1.0   0.0   -1.0   
0.0   0.0   1.0    0.0   
0.0   0.0   0.0    1.0  
```

该矩阵沿y轴平移网格约-1，如图20b所示。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/skinInverseBindMatrix.png)

使用关节1的逆绑定矩阵对几何体进行变换.

乍一看，这种转变看起来可能违反直觉。但是这种变换的目的是“撤销”由相应联合节点的初始全局变换完成的变换，以便可以基于它们的实际全局变换来计算关节对网格顶点的影响.

## 顶点蒙皮实现

现有渲染库的用户几乎不必手动处理glTF资产中包含的顶点蒙皮数据：实际蒙皮计算通常在顶点着色器中进行，顶点着色器是相应库的低级实现细节。

但是，了解如何处理顶点蒙皮数据可能有助于创建具有顶点蒙皮的正确有效模型。

因此，本节将使用GLSL中的一些伪代码和示例，简要概述如何应用顶点蒙皮。

### 联合矩阵

蒙皮网格的顶点位置最终由顶点着色器计算。

在这些计算过程中，顶点着色器必须考虑骨架的当前姿势，以便计算适当的顶点位置。

该信息作为矩阵数组传递给顶点着色器，即作为*联合矩阵*。

这是一个数组 - 即一个`uniform`变量 - 包含骨架每个关节的一个4×4矩阵。

在着色器中，这些矩阵被组合以计算每个顶点的实际蒙皮矩阵：

```
...
uniform mat4 u_jointMat[2];

...
void main(void)
{
    mat4 skinMat =
        a_weight.x * u_jointMat[int(a_joint.x)] +
        a_weight.y * u_jointMat[int(a_joint.y)] +
        a_weight.z * u_jointMat[int(a_joint.z)] +
        a_weight.w * u_jointMat[int(a_joint.w)];
    ....
}
```

每个关节的关节矩阵必须对顶点执行以下转换：

- 必须准备顶点以利用关节节点的*当前*全局变换进行变换。因此，它们用`inverseBindMatrix`关节点转换。当尚未应用动画时，这是联合节点*在其原始状态*下的全局变换的反转。
- 必须使用关节节点的*当前*全局变换来变换顶点。与来自的变换一起`inverseBindMatrix`，这将导致仅在当前关节节点的坐标空间中基于节点的当前变换来变换顶点。
- 顶点必须使用网格附加到的节点的全局变换的*逆*变换，因为该变换已经使用模型视图矩阵完成，因此必须从蒙皮计算中抵消。

因此，用于计算关节关节矩阵的伪代码`j`可能如下所示：

```
jointMatrix(j) =
  globalTransformOfNodeThatTheMeshIsAttachedTo^-1 *
  globalTransformOfJointNode(j) *
  inverseBindMatrixForJoint(j);
```

注意：在其他上下文中的顶点蒙皮通常涉及称为“绑定形状矩阵”的矩阵。

该矩阵应该将蒙皮网格的几何变换为关节的坐标空间。

在glTF中，省略了该矩阵，并且假设该变换与网格数据预乘，或者后变换到逆绑定矩阵。

图20c示出了使用关节1的关节矩阵对[简单皮肤](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_019_SimpleSkin.md)示例中的几何进行的变换。

该图像示出了动画的中间状态的变换，即，当关节点的旋转已经是通过动画修改，描述围绕z轴旋转约45度。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/skinJointMatrices.png)

图20c的最后一个面板显示了如果*仅*使用关节1的关节矩阵进行变换，几何体的外观将如何。

几何体的这种状态永远不可见：在顶点着色器中计算的*实际*几何体将*组合*几何体因为它们是根据下面解释的关节和重量从不同的关节矩阵创建的。

### 剥皮关节和重量

如上所述，网格图元包含顶点蒙皮所需的新属性。特别是，这些是`"JOINTS_0"`和`"WEIGHTS_0"`属性。每个属性引用一个访问器，为网格的每个顶点提供一个数据元素。

该`"JOINTS_0"`属性指的是一个访问器，它包含在蒙皮过程中应该对顶点产生影响的关节索引。为了简单和高效，这些索引通常存储为4D向量，将可能影响顶点的关节数量限制为4.在给定的示例中，关节信息非常简单：

```
Vertex 0:  0, 1, 0, 0,
Vertex 1:  0, 1, 0, 0,
Vertex 2:  0, 1, 0, 0,
Vertex 3:  0, 1, 0, 0,
Vertex 4:  0, 1, 0, 0,
Vertex 5:  0, 1, 0, 0,
Vertex 6:  0, 1, 0, 0,
Vertex 7:  0, 1, 0, 0,
Vertex 8:  0, 1, 0, 0,
Vertex 9:  0, 1, 0, 0,
```

这意味着每个顶点都应该受到关节0和关节1的影响。（这里忽略每个向量的最后2个组件。如果有多个关节，那么这个访问器的一个条目可以包含，例如，

```
3, 1, 8, 4,
```

意味着相应的顶点应该受到关节3,1,8和4的影响.

该`"WEIGHTS_0"`属性指的是一个访问器，它提供有关每个关节应该如何影响每个顶点的信息。在给定的示例中，权重如下：

```
Vertex 0:  1.00,  0.00,  0.0, 0.0,
Vertex 1:  1.00,  0.00,  0.0, 0.0,
Vertex 2:  0.75,  0.25,  0.0, 0.0,
Vertex 3:  0.75,  0.25,  0.0, 0.0,
Vertex 4:  0.50,  0.50,  0.0, 0.0,
Vertex 5:  0.50,  0.50,  0.0, 0.0,
Vertex 6:  0.25,  0.75,  0.0, 0.0,
Vertex 7:  0.25,  0.75,  0.0, 0.0,
Vertex 8:  0.00,  1.00,  0.0, 0.0,
Vertex 9:  0.00,  1.00,  0.0, 0.0,
```

同样，每个条目的最后两个组件都不相关，因为只有两个关节。

组合`"JOINTS_0"`和`"WEIGHTS_0"`属性可以得到关于每个关节对每个顶点的影响的准确信息。例如，给定的数据意味着顶点6应该受到关节0的25％和关节1的75％的影响。

在顶点着色器中，此信息用于创建关节矩阵的线性组合。该矩阵称为相应顶点的*皮肤矩阵*。因此，`"JOINTS_0"`和`"WEIGHTS_0"`属性的数据将传递给着色器。在这个例子中，它们分别作为`a_joint`和`a_weight`属性变量给出：

```
...
attribute vec4 a_joint;
attribute vec4 a_weight;

uniform mat4 u_jointMat[2];

...
void main(void)
{
    mat4 skinMat =
        a_weight.x * u_jointMat[int(a_joint.x)] +
        a_weight.y * u_jointMat[int(a_joint.y)] +
        a_weight.z * u_jointMat[int(a_joint.z)] +
        a_weight.w * u_jointMat[int(a_joint.w)];
    vec4 pos = u_modelViewMatrix * skinMat * vec4(a_position,1.0);
    gl_Position = u_projectionMatrix * pos;
}
```

然后使用肤色矩阵在用模型视图矩阵变换顶点之前变换顶点的原始位置。

可以将该变换的结果想象为具有各个关节矩阵的顶点的加权变换，如图20d所示。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/skinSkinMatrix.png)

皮肤基质的计算。



此皮肤矩阵应用于给定示例的顶点的结果如图20e所示。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleSkinOutline02.png)

动画期间带有轮廓渲染的蒙皮示例的几何图形。


