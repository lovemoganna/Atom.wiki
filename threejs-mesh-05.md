

简单的网格

mesh 表示出现在场景中的几何对象.

mesh已经在最小gltf文件中显示了你的实例.

此示例有一个`mesh`附加到单个`node`，并且网格由[`mesh.primitive`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-primitive)仅包含单个属性的单个组成 - 即顶点位置的属性。

但通常，网格图元将包含更多属性。

例如，这些属性可以是顶点法线或纹理坐标。

```
{
  "scenes" : [
    {
      "nodes" : [ 0, 1]
    }
  ],
  "nodes" : [
    {
      "mesh" : 0
    },
    {
      "mesh" : 0,
      "translation" : [ 1.0, 0.0, 0.0 ]
    }
  ],
  
  "meshes" : [
    {
      "primitives" : [ {
        "attributes" : {
          "POSITION" : 1,
          "NORMAL" : 2
        },
        "indices" : 0
      } ]
    }
  ],

  "buffers" : [
    {
      "uri" : "data:application/octet-stream;base64,AAABAAIAAAAAAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAAAAACAPwAAAAAAAAAAAAAAAAAAgD8AAAAAAAAAAAAAgD8AAAAAAAAAAAAAgD8=",
      "byteLength" : 80
    }
  ],
  "bufferViews" : [
    {
      "buffer" : 0,
      "byteOffset" : 0,
      "byteLength" : 6,
      "target" : 34963
    },
    {
      "buffer" : 0,
      "byteOffset" : 8,
      "byteLength" : 72,
      "target" : 34962
    }
  ],
  "accessors" : [
    {
      "bufferView" : 0,
      "byteOffset" : 0,
      "componentType" : 5123,
      "count" : 3,
      "type" : "SCALAR",
      "max" : [ 2 ],
      "min" : [ 0 ]
    },
    {
      "bufferView" : 1,
      "byteOffset" : 0,
      "componentType" : 5126,
      "count" : 3,
      "type" : "VEC3",
      "max" : [ 1.0, 1.0, 0.0 ],
      "min" : [ 0.0, 0.0, 0.0 ]
    },
    {
      "bufferView" : 1,
      "byteOffset" : 36,
      "componentType" : 5126,
      "count" : 3,
      "type" : "VEC3",
      "max" : [ 0.0, 0.0, 1.0 ],
      "min" : [ 0.0, 0.0, 1.0 ]
    }
  ],
  
  "asset" : {
    "version" : "2.0"
  }
}
```



![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleMeshes.png)

一个简单的网格，连接到两个节点.



## 网格定义

给定示例仍包含具有单个网格基元的单个网格。但是这个网格基元包含多个属性：

```
 "meshes" : [
    {
      "primitives" : [ {
        "attributes" : {
          "POSITION" : 1,
          "NORMAL" : 2
        },
        "indices" : 0
      } ]
    }
  ],
```

除`"POSITION"`属性外，它还有一个`"NORMAL"`属性。

这指的`accessor`是提供顶点法线的对象，如[Buffers，BufferViews和Accessors](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md)部分所述。



## 渲染的网格实例

网格渲染*两次*。这是通过将网格连接到两个不同的节点来实现的.

```json
"nodes" : [
 {
 "mesh" : 0
 },
 {
 "mesh" : 0,
 "translation" : [ 1.0, 0.0, 0.0 ]
 }
 ],
```

`mesh`每个节点的属性是指使用网格索引附加到节点的网格。

其中一个节点具有`translation`导致附加网格呈现在不同位置的节点。

## Meshes

上一节中的[Simple Meshes](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_008_SimpleMeshes.md)示例显示了[`mesh`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-mesh)一个[`mesh.primitive`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-primitive)包含多个属性的对象的基本示例。

本节将解释网格图元的含义和用法，如何将网格附加到场景图的节点，以及如何使用不同的材质渲染它们。

## 网格基元

每个都`mesh`包含一个`mesh.primitive`对象数组。这些网格原始对象是较大对象的较小部分或构建块。

网格基元总结了有关如何呈现对象的相应部分的所有信息。

## 网格原始属性

网格基元使用其`attributes`字典定义对象的几何数据。

此几何数据由对`accessor`包含顶点属性数据的对象的引用给出。

[Buffers，BufferViews和Accessors](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md)部分介绍了该`accessor`概念的详细信息。

在给定的示例中，`attributes`字典中有两个条目。参赛作品参考`positionsAccessor`和`normalsAccessor`：

```
 "meshes" : [
    {
      "primitives" : [ {
        "attributes" : {
          "POSITION" : 1,
          "NORMAL" : 2
        },
        "indices" : 0
      } ]
    }
  ],
```

这些访问器的元素一起定义属于各个顶点的属性，如图9a所示。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/meshPrimitiveAttributes.png)

### 索引和非索引几何

几何数据`mesh.primitive`可以是*索引*几何或没有*索引的*几何。

在给定的示例中，`mesh.primitive`包含*索引*几何。

这由`indices`属性指示，该属性引用索引为0的访问器，定义索引的数据。对于非索引几何，省略此属性。

### 网格原始模式

默认情况下，假定几何数据描述三角形网格。

对于*索引*几何的情况，这意味着`indices`假定访问器的三个连续元素包含单个三角形的索引。

对于非索引几何，假设顶点属性访问器的三个元素包含三角形的三个顶点的属性。

其他渲染模式也是可能的：几何数据还可以描述各个点，线或三角形条带。

这由`mode`可以存储在网格图元中的指示。

它的值是一个常量，表示如何解释几何数据。

例如，该模式可以`0`是几何由点组成时，或者`4`当它由三角形组成时。

这些常数分别对应于GL常数`POINTS`或`TRIANGLES`。有关可用模式的列表，请参阅[`primitive.mode`规范](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#primitivemode)。



### 网格原始素材

网格基元还`material`可以使用该材料的索引来引用应该用于渲染的网格基元。

在给定的示例中，`material`未定义，导致使用默认材质渲染对象，该材质仅定义具有均匀50％灰色的对象。材料和相关概念的详细说明将在[材料](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_010_Materials.md)部分给出.

## 网格附加到节点

在[Simple Meshes](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_008_SimpleMeshes.md)部分的示例中，有一个`scene`包含两个节点的单个节点，并且两个节点都引用同一个`mesh`实例，其索引为 0

```
  "scenes" : [
    {
      "nodes" : [ 0, 1]
    }
  ],
  "nodes" : [
    {
      "mesh" : 0
    },
    {
      "mesh" : 0,
      "translation" : [ 1.0, 0.0, 0.0 ]
    }
  ],
  
  "meshes" : [
    { ... } 
  ],
```

第二个节点有一个`translation`属性。如[场景和节点](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_004_ScenesNodes.md)部分所示，这将用于计算此节点的局部变换矩阵。

在这种情况下，矩阵将沿x轴引起1.0的平移。

节点的所有局部变换的乘积将产生[全局变换](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_004_ScenesNodes.md#global-transforms-of-nodes)。

并且所有附加到节点的元素都将使用此全局变换进行渲染。

所以在这个例子中，网格将被渲染两次，因为它连接到两个节点：一次是第一个节点的全局变换，一个是身份变换，一次是第二个节点的全局变换，这是一个translation沿x轴的1.0。


