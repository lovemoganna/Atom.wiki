## animation

由于场景和节点得知,每个节点都具有局部变换.

这种变换可以通过在被给予`matrix`的节点的属性或使用`translation`，`rotation`以及`scale`（TRS）的性质。

当变换由TRS特性给出，一个[`animation`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-animation)可被用于描述如何`translation`，`rotation`或`scale`随时间变化的节点的变化。

以下是之前显示的[最小glTF文件](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_003_MinimalGltfFile.md)，但是使用动画进行了扩展。本节将介绍为添加此动画而进行的更改和扩展。

```json
{
  "scenes" : [
    {
      "nodes" : [ 0 ]
    }
  ],

  "nodes" : [
    {
      "mesh" : 0,
      "rotation" : [ 0.0, 0.0, 0.0, 1.0 ]
    }
  ],

  "meshes" : [
    {
      "primitives" : [ {
        "attributes" : {
          "POSITION" : 1
        },
        "indices" : 0
      } ]
    }
  ],

  "animations": [
    {
      "samplers" : [
        {
          "input" : 2,
          "interpolation" : "LINEAR",
          "output" : 3
        }
      ],
      "channels" : [ {
        "sampler" : 0,
        "target" : {
          "node" : 0,
          "path" : "rotation"
        }
      } ]
    }
  ],

  "buffers" : [
    {
      "uri" : "data:application/octet-stream;base64,AAABAAIAAAAAAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAAAAACAPwAAAAA=",
      "byteLength" : 44
    },
    {
      "uri" : "data:application/octet-stream;base64,AAAAAAAAgD4AAAA/AABAPwAAgD8AAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAD0/TQ/9P00PwAAAAAAAAAAAACAPwAAAAAAAAAAAAAAAPT9ND/0/TS/AAAAAAAAAAAAAAAAAACAPw==",
      "byteLength" : 100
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
      "byteLength" : 36,
      "target" : 34962
    },
    {
      "buffer" : 1,
      "byteOffset" : 0,
      "byteLength" : 100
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
      "bufferView" : 2,
      "byteOffset" : 0,
      "componentType" : 5126,
      "count" : 5,
      "type" : "SCALAR",
      "max" : [ 1.0 ],
      "min" : [ 0.0 ]
    },
    {
      "bufferView" : 2,
      "byteOffset" : 20,
      "componentType" : 5126,
      "count" : 5,
      "type" : "VEC4",
      "max" : [ 0.0, 0.0, 1.0, 1.0 ],
      "min" : [ 0.0, 0.0, 0.0, -0.707 ]
    }
  ],

  "asset" : {
    "version" : "2.0"
  }

}
```

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/animatedTriangle.gif)

唯一的节点现在有一个`rotation`属性。这是一个数组，包含描述旋转的[四元数](https://en.wikipedia.org/wiki/Quaternion)的四个浮点值:

```
 "nodes" : [
    {
      "mesh" : 0,
      "rotation" : [ 0.0, 0.0, 0.0, 1.0 ]
    }
  ],
```

所述给定值是描述四元数“旋转大约0度”，所以三角将在其初始取向被示出。

## 动画数据

三个元件已经被添加到glTF JSON的顶层阵列来编码的动画数据：

- 一种新的`buffer`包含原始的动画数据;
- 一个新的`bufferView`，指缓冲区;
- 两个新`accessor`对象，用于向动画数据添加结构信息。

### 该`buffer`和`bufferView`对原始动画数据

`buffer`添加了一个新的，包含原始动画数据。这个缓冲器也使用[数据URI](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_002_BasicGltfStructure.md#binary-data-in-data-uris)以编码动画数据包括的100个字节

```
  "buffers" : [
    ...
    {
      "uri" : "data:application/octet-stream;base64,AAAAAAAAgD4AAAA/AABAPwAAgD8AAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAD0/TQ/9P00PwAAAAAAAAAAAACAPwAAAAAAAAAAAAAAAPT9ND/0/TS/AAAAAAAAAAAAAAAAAACAPw==",
      "byteLength" : 100
    }
  ],

  "bufferViews" : [
    ...
    {
      "buffer" : 1,
      "byteOffset" : 0,
      "byteLength" : 100
    }
  ],
```

还有一个新的`bufferView`，在这里仅仅是指新的`buffer`索引1，其中包含整个动画缓冲区中的数据。使用`accessor`下面描述的对象添加进一步的结构信息。

请注意，还可以将动画数据附加到已包含三角形几何数据的现有缓冲区。在这种情况下，新的缓冲区视图将引用`buffer`带有索引0，并使用适当的方式`byteOffset`来引用随后包含动画数据的缓冲区部分。

在此处显示的示例中，动画数据被添加为新缓冲区，以保持几何数据和动画数据分离。

### `accessor`动画数据的对象

添加了两个新`accessor`对象，描述了如何解释动画数据。

第一存取描述了*时代*的动画关键帧。

有五个元素（如`count`5所示），每个元素都是一个标`float`量值（总共20个字节）。

第二个访问器表示在前20个字节之后，有五个元素，每个元素都是带有`float`组件的4D向量。

这些是与动画的五个关键帧对应的*旋转*，以四元数形式给出。

```
 "accessors" : [
    ...
    {
      "bufferView" : 2,
      "byteOffset" : 0,
      "componentType" : 5126,
      "count" : 5,
      "type" : "SCALAR",
      "max" : [ 1.0 ],
      "min" : [ 0.0 ]
    },
    {
      "bufferView" : 2,
      "byteOffset" : 20,
      "componentType" : 5126,
      "count" : 5,
      "type" : "VEC4",
      "max" : [ 0.0, 0.0, 1.0, 1.0 ],
      "min" : [ 0.0, 0.0, 0.0, -0.707 ]
    } 
  ],
```

*时间*访问器和*旋转*访问器使用示例中缓冲区中的数据提供的实际数据如下表所示

| *时代*访问者 | *旋转*访问器                | 含义                        |
| ------- |:---------------------- | ------------------------- |
| 0.0     | （0.0,0.0,0.0,1.0）      | 在0.0秒处，三角形具有0度的旋转         |
| 0.25    | （0.0,0.0,0.707,0.707）  | 在0.25秒时，它绕z轴旋转90度         |
| 0.5     | （0.0,0.0,1.0,0.0）      | 在0.5秒时，它绕z轴旋转180度         |
| 0.75    | （0.0,0.0,0.707，-0.707） | 在0.75秒时，它绕z轴旋转270（= -90）度 |
| 1.0     | （0.0,0.0,0.0,1.0）      | 在1.0秒时，它绕z轴旋转360（= 0）度    |

此动画描述了围绕z轴旋转360度，持续1秒

## `animation`

最后，这是添加实际动画的部分。顶级`animations`数组包含单个`animation`对象。它由两个元素组成：

- `samplers`，它们描述了动画数据的来源;
- `channels`，其可以被想象为一个动画数据的“源”连接到“目标”。

在给定的示例中，有一个采样器。每个采样器定义一个`input`和一个`output`属性。

它们都引用了访问器对象。这里，这些是上面已经描述的*时间*访问器（具有索引2）和*旋转*访问器（具有索引3）。此外，采样器定义了一个`interpolation`类型，`"LINEAR"`在此示例中。

`channel`示例中还有一个。此通道引用唯一的采样器（索引为0）作为动画数据的来源。

动画的目标在`channel.target`对象中编码：它包含一个`id`引用其属性应该被动画化的节点。

实际的节点属性在`path`。中命名。因此，给定示例中的通道目标表示`"rotation"`应该为索引为0的节点的属性设置动画。

```
 "animations": [
    {
      "samplers" : [
        {
          "input" : 2,
          "interpolation" : "LINEAR",
          "output" : 3
        }
      ],
      "channels" : [ {
        "sampler" : 0,
        "target" : {
          "node" : 0,
          "path" : "rotation"
        }
      } ]
    }
  ],
```

在动画期间，从*旋转*访问器获得动画值。

它们基于当前模拟时间和*时间*访问器提供的关键帧时间线性插值。然后将内插值写入`"rotation"`索引为0的节点的属性中。

## Animation

这次，动画包含两个通道。一个动画转换动画，另一个动画转动节点

```json
"animations": [
    {
      "samplers" : [
        {
          "input" : 2,
          "interpolation" : "LINEAR",
          "output" : 3
        },
        {
          "input" : 2,
          "interpolation" : "LINEAR",
          "output" : 4
        }
      ],
      "channels" : [ 
        {
          "sampler" : 0,
          "target" : {
            "node" : 0,
            "path" : "rotation"
          }
        },
        {
          "sampler" : 1,
          "target" : {
            "node" : 0,
            "path" : "translation"
          }
        } 
      ]
    }
  ],
```

## 动画采样器

该`samplers`数组包含的[`animation.sampler`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#animation-sampler)对象定义了如何在关键帧之间插入访问器提供的值.

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/animationSamplers.png)

为了计算当前动画时间的平移值，可以使用以下算法:

- 让当前动画时间为`currentTime`。

- 计算*次*访问者的下一个较小和下一个较大的元素：

  `previousTime`=*时间*访问器中最大的元素小于`currentTime`

  `nextTime`=*时间*访问器中的最小元素大于`currentTime`

- 从*translation*访问器中获取与这些时间对应的元素：

  `previousTranslation`=与*翻译*访问器对应的元素`previousTime`

  `nextTranslation`=与*翻译*访问器对应的元素`nextTime`

- 计算插值。这是在0.0和1.0描述之间的值*的相对*的位置`currentTime`，之间`previousTime`和`nextTime`：

  `interpolationValue = (currentTime - previousTime) / (nextTime - previousTime)`

- 使用插值来计算当前时间的平移：

        `currentTranslation = previousTranslation + interpolationValue * (nextTranslation - previousTranslation)`

### EL

想象一下`currentTime`是**1.2**。*时间*访问器中的下一个较小元素是**0.8**。下一个更大的元素是**1.6**。所以

```
previousTime = 0.8
nextTime     = 1.6
```

可以查找来自*translation*访问器的相应值

```
previousTranslation = (14.0, 3.0, -2.0)
nextTranslation     = (18.0, 1.0,  1.0)
```

插值可以计算:

```
interpolationValue = (currentTime - previousTime) / (nextTime - previousTime)
                   = (1.2 - 0.8) / (1.6 - 0.8)
                   = 0.4 / 0.8         
                   = 0.5
```

根据插值，可以计算当前平移：

```
currentTranslation = previousTranslation + interpolationValue * (nextTranslation - previousTranslation)
                   = (14.0, 3.0, -2.0) + 0.5 * ( (18.0, 1.0,  1.0) - (14.0, 3.0, -2.0) )
                   = (14.0, 3.0, -2.0) + 0.5 * (4.0, -2.0, 3.0)
                   = (16.0, 2.0, -0.5)
```

所以当当前时间是**1.2时**，那么`translation`节点的是**（16.0,2.0，-0.5）**。

## 动画频道

动画包含一组[`animation.channel`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#channel)对象。

通道建立输入之间的连接，输入是从采样器计算的值，输出是动画节点属性。

因此，每个通道使用采样器的索引引用一个采样器，并包含一个[`animation.channel.target`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-target)。

所述`target`指节点，使用节点的索引，并且包含`path`定义应的动画的节点的属性。

采样器的值将写入此属性。

在上面的示例中，动画有两个通道。

两者都指向同一节点。

第一通道的路径指`translation`的是节点的路径，第二通道的路径指的是节点的路径`rotation`。

因此，附加到节点的所有对象（网格）都将被动画平移和旋转，如图7b所示

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/animationChannels.png)
