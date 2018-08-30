## 简单的变形目标

从版本2.0开始，glTF支持网格的*变形目标*的定义。

变形目标存储某些网格属性的位移或差异。

在运行时，可以将这些差异添加到具有不同权重的原始网格，以便为网格的部分动画。

这经常用在角色动画中，例如，用于编码虚拟角色的不同面部表情。

以下是显示具有两个变形目标的网格的最小示例。

这里将总结新元素，并将在下一节中解释变形目标的更广泛概念及其在运行时的应用方式。

```json
{
  "scenes":[
    {
      "nodes":[
        0
      ]
    }
  ],
  "nodes":[
    {
      "mesh":0
    }
  ],
  "meshes":[
    {
      "primitives":[
        {
          "attributes":{
            "POSITION":1
          },
          "targets":[
            {
              "POSITION":2
            },
            {
              "POSITION":3
            }
          ],
          "indices":0
        }
      ],
      "weights":[
        1.0,
        0.5
      ]
    }
  ],

  "animations":[
    {
      "samplers":[
        {
          "input":4,
          "interpolation":"LINEAR",
          "output":5
        }
      ],
      "channels":[
        {
          "sampler":0,
          "target":{
            "node":0,
            "path":"weights"
          }
        }
      ]
    }
  ],

  "buffers":[
    {
      "uri":"data:application/gltf-buffer;base64,AAABAAIAAAAAAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAA/AAAAPwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAIC/AACAPwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAIA/AACAPwAAAAA=",
      "byteLength":116
    },
    {
      "uri":"data:application/gltf-buffer;base64,AAAAAAAAgD8AAABAAABAQAAAgEAAAAAAAAAAAAAAAAAAAIA/AACAPwAAgD8AAIA/AAAAAAAAAAAAAAAA",
      "byteLength":60
    }
  ],
  "bufferViews":[
    {
      "buffer":0,
      "byteOffset":0,
      "byteLength":6,
      "target":34963
    },
    {
      "buffer":0,
      "byteOffset":8,
      "byteLength":108,
      "byteStride":12,
      "target":34962
    },
    {
      "buffer":1,
      "byteOffset":0,
      "byteLength":20
    },
    {
      "buffer":1,
      "byteOffset":20,
      "byteLength":40
    }
  ],
  "accessors":[
    {
      "bufferView":0,
      "byteOffset":0,
      "componentType":5123,
      "count":3,
      "type":"SCALAR",
      "max":[
        2
      ],
      "min":[
        0
      ]
    },
    {
      "bufferView":1,
      "byteOffset":0,
      "componentType":5126,
      "count":3,
      "type":"VEC3",
      "max":[
        1.0,
        0.5,
        0.0
      ],
      "min":[
        0.0,
        0.0,
        0.0
      ]
    },
    {
      "bufferView":1,
      "byteOffset":36,
      "componentType":5126,
      "count":3,
      "type":"VEC3",
      "max":[
        0.0,
        1.0,
        0.0
      ],
      "min":[
        -1.0,
        0.0,
        0.0
      ]
    },
    {
      "bufferView":1,
      "byteOffset":72,
      "componentType":5126,
      "count":3,
      "type":"VEC3",
      "max":[
        1.0,
        1.0,
        0.0
      ],
      "min":[
        0.0,
        0.0,
        0.0
      ]
    },
    {
      "bufferView":2,
      "byteOffset":0,
      "componentType":5126,
      "count":5,
      "type":"SCALAR",
      "max":[
        4.0
      ],
      "min":[
        0.0
      ]
    },
    {
      "bufferView":3,
      "byteOffset":0,
      "componentType":5126,
      "count":10,
      "type":"SCALAR",
      "max":[
        1.0
      ],
      "min":[
        0.0
      ]
    }
  ],

  "asset":{
    "version":"2.0"
  }
}
```

资产包含一个动画，该动画在单个三角形的不同变形目标之间进行插值。此资产的屏幕截图如图21a所示.photo GGl额.

此资产的大多数元素已在前面的部分中进行了解释：它包含`scene`一个单独`node`的单个元素`mesh`。有两个`buffer`对象，一个存储几何数据，一个存储数据`animation`，以及几个`bufferView`和`accessor`提供对此数据访问的对象。

为了定义变形目标而添加的新元素包含在`mesh`和`animation`:

```
"meshes":[
    {
      "primitives":[
        {
          "attributes":{
            "POSITION":1
          },
          "targets":[
            {
              "POSITION":2
            },
            {
              "POSITION":3
            }
          ],
          "indices":0
        }
      ],
      "weights":[
        0.5,
        0.5
      ]
    }
  ],
```

该`mesh.primitive`包含的阵列[变形`targets`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#morph-targets)。

每个变形目标都是将属性名称映射到`accessor`对象的字典。

在该示例中，有两个变形目标，两者都将`"POSITION"`属性映射到包含变形顶点位置的存取器。

网格还包含一个数组，`weights`用于定义每个变形目标对最终渲染网格的贡献。

这些权重也是`channel.target`的`animation`包含在资产：

```
  "animations":[
    {
      "samplers":[
        {
          "input":4,
          "interpolation":"LINEAR",
          "output":5
        }
      ],
      "channels":[
        {
          "sampler":0,
          "target":{
            "node":0,
            "path":"weights"
          }
        }
      ]
    }
  ],
```

这意味着动画将修改`weights`由网格引用的网格`target.node`。

将动画应用于这些权重的结果以及最终渲染网格的计算将在下一部分关于[变形目标](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_018_MorphTargets.md)中更详细地解释。

## Morph target

这意味着动画将修改`weights`由网格引用的网格`target.node`。

将动画应用于这些权重的结果以及最终渲染网格的计算将在下一部分关于[变形目标](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_018_MorphTargets.md)中更详细地解释。

```
{
  "meshes":[
    {
      "primitives":[
        {
          "attributes":{
            "POSITION":1
          },
          "targets":[
            {
              "POSITION":2
            },
            {
              "POSITION":3
            }
          ],
          "indices":0
        }
      ],
      "weights":[
        1.0,
        0.5
      ]
    }
  ],
```

网格的实际基础几何体，即三角形几何，由被`mesh.primitive`调用的属性定义`"POSITIONS"`。

`mesh.primitive`字典的变形目标是将属性名称映射`"POSITIONS"`到`accessor`包含每个顶点的*位移的*对象的字典。

图像22a示出了黑色的初始三角形几何形状，并且第一变形目标的位移为红色，第二变形目标的位移为绿色。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleMorphInitial.png)

上面是初始三角形和变形目标位移.

该`weights`网格的确定这些变形目标位移如何加入到初始几何结构，以获得的几何形状的当前状态。

用于计算网格的渲染顶点位置的伪代码`primitive`如下： 

```
renderedPrimitive.POSITION = primitive.POSITION + 
  weights[0] * primitive.targets[0].POSITION +
  weights[1] * primitive.targets[1].POSITION;
```

这意味着网格图元的当前状态是通过获取初始网格图元几何并添加变形目标位移的线性组合来计算的，其中这些`weights`是线性组合的因子。

该资产还包含`animation`影响变形目标权重的资源。下表显示了动画权重的关键帧：

| 时间  | 权重      |
| --- | ------- |
| 0.0 | 0.0,0.0 |
| 1.0 | 0.0,1.0 |
| 2.0 | 1.0,1.0 |
| 3.0 | 1.0,0.0 |
| 4.0 | 0.0,0.0 |

在整个动画中，权重被线性插值，并应用于变形目标位移。

在每个点处，相应地更新网格图元的渲染状态。以下是在1.25秒计算的状态的示例。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleMorphIntermediate.png)

变形目标动画的中间状态.
