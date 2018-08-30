## 简单的相机

先前的切片显示如何与几何对象基本场景结构在glTF资产被表示，和材料如何不同可以应用于这些对象。

这还没有包含有关应该用于渲染场景的视图配置的信息。

该视图配置通常被描述为包含在场景中，在特定位置并指向特定方向的虚拟*相机*。

以下是一个简单，完整的glTF资产。

它类似于已经被示出的资产：它定义了一个简单`scene`包含`node`对象和被给定为一个单一的几何对象`mesh`，附接到所述节点之一。

但是这个资产还包含两个[`camera`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-camera)对象：

```json

{
  "scenes" : [
    {
      "nodes" : [ 0, 1, 2 ]
    }
  ],
  "nodes" : [
    {
      "rotation" : [ -0.383, 0.0, 0.0, 0.924 ],
      "mesh" : 0
    },
    {
      "translation" : [ 0.5, 0.5, 3.0 ],
      "camera" : 0
    },
    {
      "translation" : [ 0.5, 0.5, 3.0 ],
      "camera" : 1
    }
  ],

  "cameras" : [
    {
      "type": "perspective",
      "perspective": {
        "aspectRatio": 1.0,
        "yfov": 0.7,
        "zfar": 100,
        "znear": 0.01
      }
    },
    {
      "type": "orthographic",
      "orthographic": {
        "xmag": 1.0,
        "ymag": 1.0,
        "zfar": 100,
        "znear": 0.01
      }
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

  "buffers" : [
    {
      "uri" : "data:application/octet-stream;base64,AAABAAIAAQADAAIAAAAAAAAAAAAAAAAAAACAPwAAAAAAAAAAAAAAAAAAgD8AAAAAAACAPwAAgD8AAAAA",
      "byteLength" : 60
    }
  ],
  "bufferViews" : [
    {
      "buffer" : 0,
      "byteOffset" : 0,
      "byteLength" : 12,
      "target" : 34963
    },
    {
      "buffer" : 0,
      "byteOffset" : 12,
      "byteLength" : 48,
      "target" : 34962
    }
  ],
  "accessors" : [
    {
      "bufferView" : 0,
      "byteOffset" : 0,
      "componentType" : 5123,
      "count" : 6,
      "type" : "SCALAR",
      "max" : [ 3 ],
      "min" : [ 0 ]
    },
    {
      "bufferView" : 1,
      "byteOffset" : 0,
      "componentType" : 5126,
      "count" : 4,
      "type" : "VEC3",
      "max" : [ 1.0, 1.0, 0.0 ],
      "min" : [ 0.0, 0.0, 0.0 ]
    }
  ],

  "asset" : {
    "version" : "2.0"
  }
}
```

此资产中的几何图形是一个简单的单位平方。

它围绕x轴旋转-45度，以强调不同相机的效果。

图17a显示了用于呈现该资产的三个选项。第一个示例使用资产中的摄像头。

最后一个示例显示了场景从外部用户定义的视点看起来如何。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/cameras.png)

使用不同的相机渲染场景的效果.

## 相机定义

这个glTF资产的新顶级元素是`cameras`数组，其中包含以下[`camera`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-camera)对象：

```
"cameras" : [
 {
 "type": "perspective",
 "perspective": {
 "aspectRatio": 1.0,
 "yfov": 0.7,
 "zfar": 100,
 "znear": 0.01
 }
 },
 {
 "type": "orthographic",
 "orthographic": {
 "xmag": 1.0,
 "ymag": 1.0,
 "zfar": 100,
 "znear": 0.01
 }
 }
],
```

定义了摄像机对象后，可以将其附加到`node`。

这是通过将摄像机的索引分配给`camera`节点的属性来实现的。

在给定的示例中，场景图中添加了两个新节点，每个节点对应一个摄像头：

```
"nodes" : {
  ...
  {
    "translation" : [ 0.5, 0.5, 3.0 ],
    "camera" : 0
  },
  {
    "translation" : [ 0.5, 0.5, 3.0 ],
    "camera" : 1
  }
},
```

透镜和正交摄影机之间的差异及其属性，将摄像机连接到节点的效果以及多个摄像机的管理将在[摄像机](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_018_Cameras.md)部分详细说明.

### camera

# 相机

“[简单相机”](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_017_SimpleCameras.md)部分中的示例显示了如何定义透视和正交相机，以及如何通过将它们附加到节点来将它们集成到场景中。

本节将解释两种类型的摄像机之间的差异，以及一般的摄像机处理。

## 透视和正交相机

有两种相机：*透视*相机，其中观察体积是截头金字塔（通常称为“观察截头体”），以及*正交*相机，其中观察体积是矩形盒。

主要区别在于使用*透视*相机进行渲染会导致适当的透视失真，而使用*正交*相机进行渲染会导致长度和角度的保留。

“[简单相机”](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_017_SimpleCameras.md)部分中的示例包含每种类型的一个摄像头，索引为0的透视摄像头和索引为1的正交摄像头：

```
"cameras" : [
  {
    "type": "perspective",
    "perspective": {
      "aspectRatio": 1.0,
      "yfov": 0.7,
      "zfar": 100,
      "znear": 0.01
    }
  },
  {
    "type": "orthographic",
    "orthographic": {
      "xmag": 1.0,
      "ymag": 1.0,
      "zfar": 100,
      "znear": 0.01
    }
  }
],
```

`type`照相机的被给定为一个字符串，其可以是`"perspective"`或`"orthographic"`。

根据此类型，`camera`对象包含[`camera.perspective`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-perspective)对象或[`camera.orthographic`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-orthographic)对象。

这些对象包含定义实际查看量的其他参数。

该`camera.perspective`对象包含一个`aspectRatio`属性，用于定义视口的宽高比。

此外，它包含一个名为的属性`yfov`，它代表*Y方向上的Field Of View*。

它定义了摄像机的“开启角度”，以弧度表示。

该`camera.orthographic`对象包含`xmag`和`ymag`属性。

这些定义了相机在x和y方向上的放大率，并且基本上描述了观察体积的宽度和高度。

两种相机类型还包含`znear`和`zfar`属性，它们是近剪裁平面和远剪裁平面的坐标。

对于透视摄像机，该`zfar`值是可选的。当它缺失时，将使用一个特殊的“无限投影矩阵”。

解释相机，查看和投影的细节超出了本教程的范围。

重要的是，大多数图形API都提供了定义直接基于这些参数的查看配置的方法。

通常，这些参数可用于计算*相机矩阵*。

可以反转相机矩阵以获得*视图矩阵*，该*视图矩阵*稍后将与*模型矩阵*进行后乘，以获得渲染器所需的*模型视图矩阵*。

# 相机方向

`camera`可以将A变换为在场景中具有特定的方向和观察方向。

这是通过将相机连接到一个`node`。

每个都[`node`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-node)可以包含`camera`附加到它的索引。

在简单的相机示例中，相机有两个节点。

第一个节点是指索引为0的透视摄像头，第二个节点是指索引为1的正交摄像头：

```
"nodes" : {
  ...
  {
    "translation" : [ 0.5, 0.5, 3.0 ],
    "camera" : 0
  },
  {
    "translation" : [ 0.5, 0.5, 3.0 ],
    "camera" : 1
  }
},
```

如[场景和节点](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_004_ScenesNodes.md)部分所示，这些节点可能具有定义节点的变换矩阵的属性。

然后，节点的[全局变换](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_004_ScenesNodes.md#global-transforms-of-nodes)定义场景中摄像机的实际方向。通过选择将任意[动画](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_007_Animations.md)应用于节点，甚至可以定义相机飞行。

当相机节点的全局变换是单位矩阵时，则相机的眼点位于原点，并且观察方向沿着负z轴。

在给定的示例中，节点都具有`translation`约`(0.5, 0.5, 3.0)`，

这使得相机被相应地变换：在x方向和y方向上平移约0.5，以查看单位正方形的中心，并且沿着z轴方向移动3.0。

，将它移动远离物体。

## 相机实例化和管理

在glTF的JSON部分中可能定义了多个摄像机。

每个摄像机可以由多个节点引用。

因此，出现在glTF资产中的摄像机实际上是实际摄像机*实例的*“模板”：每当节点指向一个摄像机时，就会创建该摄像机的新实例。

glTF资产没有“默认”摄像头。

相反，客户端应用程序必须跟踪当前活动的摄像头。

例如，客户端应用程序可以提供下拉菜单，该下拉菜单允许人们选择活动相机并因此在预定义视图配置之间快速切换。

通过更多的实现工作，客户端应用程序还可以为摄像机控件定义自己的摄像头和交互模式（例如，使用鼠标滚轮进行缩放）。

但是，在这种情况下，导航和交互的逻辑必须仅由客户端应用程序实现[图17a](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_017_SimpleCameras.md#cameras-png)示出了这种实现的结果，其中用户可以从glTF资产中定义的活动相机中选择活动相机，或者可以用鼠标控制“外部相机”。
