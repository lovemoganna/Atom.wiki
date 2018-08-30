## 3D内容管道

一般的,分为两类,:第一种是用3D扫描仪获得原始3D数据,格式一般是:[OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file)，[PLY](https://en.wikipedia.org/wiki/PLY_(file_format))或[STL](https://en.wikipedia.org/wiki/STL_(file_format)文件.

然后就是得到授权的应用程序:blender,maya,unity.等格式的文件.

你可以看看他们的传输时多么的混乱,现在他们想找一个说话算话的主,来给他们制定统一的标准,来高效的域客户端进行通信

![现在的情况](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/contentPipeline.png)

注意一点,现有的文件格式都不是为在网上有效传输3D场景并尽可能高效地渲染它们的用例而设计的.

这就是GlTF诞生的使命.它在名义上不是文件格式.你可以认为这是名字叫希腊最高神的公司做的一个API.

它是3D场景*传输*格式的定义:

- 场景结构用JSON描述，它非常紧凑，可以很容易地解析.

- 对象的3D数据以可以由公共图形API直接使用的形式存储，因此没有用于解码或预处理3D数据的开销。

![支持GLTF的家族](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/contentPipelineWithGltf.png)

你可以在里面找找blender的插件,毕竟这是你进行测试的良好开端.

本章删减来自于 `Khronos`    ,你在github上可以找到 `github.com/khronos`

## 

# glTF的基本结构

glTF的核心是一个JSON文件。那我们就特别喜欢了.

该文件描述了3D场景的全部内容。

它由场景结构本身的描述组成，它由定义场景图的节点层次结构给出。

场景中出现的3D对象是使用附加到节点的网格定义的。

材质定义对象的外观。

动画描述3D对象如何随时间变换（例如，旋转到平移），并且外观定义如何基于骨架姿势变形对象的几何形状。

摄像机描述渲染器的视图配置。

结构如下:

```json
//场景对象存储在JSON文件中的数组中。可以使用数组中相应对象的索引访问它们：
"meshes" : 
[
    { ... }
    { ... }
    ...
],

// 这些索引还用于定义对象之间的关系。
// 上面的示例定义了多个网格，并且节点可以使用网格索引引用其中一个网格，以指示网格应该附加到此节点：
“ nodes：”  
[
    { “ mesh ”： 0， ... }，
    { “ mesh ”： 5， ... }，
     ... 
}
```

下面是glTF资产的JSON部分的顶级元素

![顶级元素](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/gltfJsonStructure.png)

- [`scene`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-scene)是存储在glTF的场景描述的入口点。

- [`node`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-node)是场景图层次结构中的一个节点。它可以包含变换（例如，旋转或平移），并且它可以指代其他（子）节点。另外，它可以指代`mesh`或`camera`“附着”到节点的实例，或者`skin`描述网格变形的实例。

- [`camera`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-camera)用于渲染场景定义视图的配置.

- [`mesh`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-mesh)描述了场景中出现的几何对象。它指的`accessor`是用于访问实际几何数据的对象，以及用于`material`在呈现对象时定义对象外观的s。

- [`skin`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-skin)所需要的顶点蒙皮，这允许基于虚拟角色的姿态的网眼的变形定义参数.

- 一个[`animation`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-animation)描述了某些节点（例如，旋转或平移）随着时间的变化如何转变。

- [`accessor`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-accessor)被用作任意数据的抽象源。它由所使用的`mesh`，`skin`和`animation`，并提供几何数据，所述剥皮参数和时间相关的动画值。它指的是a[`bufferView`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-bufferView)，它是[`buffer`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-buffer)包含实际原始二进制数据的a的一部分。

- [`accessor`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-accessor)被用作任意数据的抽象源。它由所使用的`mesh`，`skin`和`animation`，并提供几何数据，所述剥皮参数和时间相关的动画值。它指的是a[`bufferView`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-bufferView)，它是[`buffer`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-buffer)包含实际原始二进制数据的a的一部分。

- 在[`texture`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-texture)由定义的[`sampler`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-sampler)和[`image`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-image)。在`sampler`定义了纹理如何`image`应放置在物体上。

## 参考外部数据

二进制数据（如3D对象的几何和纹理）通常不包含在JSON文件中。比如说,GLSL着色器的配置.就是纹理的配置,它出现在JS当中.

相反，它们存储在专用文件中，而JSON部分仅包含指向这些文件的链接。

这允许二进制数据以非常紧凑的形式存储，并且可以通过网络有效地传输。

此外，数据可以以可直接在渲染器中使用的格式存储，而无需解析，解码或预处理数据。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/gltfStructure.png)

有两种类型的对象可能包含到外部资源的链接，即`buffers`和`images`    前者存储的是二进制文件,后者做法就是链接到文件.

### 阅读和管理外部数据

读取和处理glTF资产从解析JSON结构开始。解析结构后，[`buffer`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-buffer)和[`image`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-image)对象分别在顶级`buffers`和`images`数组中可用.

这些对象中的每一个可以指代二进制数据块。

为了进一步处理，将该数据读入存储器。

通常情况下，数据将被存储在一个阵列，以便它们可以使用被用于指代相同的索引中查找`buffer`或`image`它们属于对象。

#### 

#### 二进制数据`buffers`

[`buffer`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-buffer)包含一个指向包含原始二进制缓冲区数据的文件的URI：

```json
" buffer01 "： {
      "byteLength "： 12352，
     " type "： " arraybuffer "，
     " uri "： " buffer01.bin " 
}
```

这个二进制数据只是从URI的URI中读取的原始内存块`buffer`，没有固有的含义或结构。

该[缓冲器，BufferViews和存取方法](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md)部分将显示这些原始数据是如何扩展了有关数据类型和数据布局信息。

利用该信息，数据的一部分可以例如被解释为动画数据，而另一部分可以被解释为几何数据。

以二进制形式存储数据允许它比在JSON格式中更有效地在Web上传输，并且二进制数据可以直接传递给渲染器而无需解码或预处理它。

#### 

#### 图像数据`images`

一个[`image`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-image)可以是指可用于作为再现对象的纹理的外部图像文件

```json
“ image01 ”： {
     “ uri ”： “ image01.png ” 
}
```

该引用以URI的形式给出，该URI通常指向PNG或JPG文件。

这些格式显着减小了文件的大小，因此可以通过Web有效地传输它们。

在某些情况下，`image`对象可能不会引用外部文件，而是引用存储在文件中的数据`buffer`。

此间接的详细信息将在[纹理，图像和采样器](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_016_TexturesImagesSamplers.md)部分中进行说明。

#### 数据URI中的二进制数据

通常，`buffer`和`image`对象中包含的URI将指向包含实际数据的文件。

作为替代方案，可以通过使用[数据URI](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs)将[数据](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs)以二进制格式*嵌入*到JSON中。

以下是一个最小但完整的glTF资产，包含一个索引三角形。

```json
{
  "scenes" : [
    {
      "nodes" : [ 0 ]
    }
  ],

  "nodes" : [
    {
      "mesh" : 0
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
      "uri" : "data:application/octet-stream;base64,AAABAAIAAAAAAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAAAAACAPwAAAAA=",
      "byteLength" : 44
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
    }
  ],

  "asset" : {
    "version" : "2.0"
  }
}
```

#### scene & node结构

[`scene`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-scene)是存储在glTF的场景描述的入口点。解析glTF JSON文件时，场景结构的遍历将从此处开始。

每个场景都包含一个名为的数组`nodes`，其中包含[`node`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-node)对象的索引。这些节点是场景图层次结构的根节点。

```json
 “scene” ： [
    { “ nodes ”： [ 0 ]
    }
  ]， “ nodes ”： [
    { “ mesh ”：0 
    }
  ]，
```

#### `meshes`

[`mesh`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-mesh)表示场景中出现的实际几何对象。

网格本身通常没有任何属性，但只包含一个[`mesh.primitive`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-primitive)对象数组，这些对象用作较大模型的构建块。

每个网格图元都包含网格所包含的几何数据的描述。

该示例由单个网格组成，并且具有单个`mesh.primitive`对象。

网格基元有一个数组`attributes`。

这些是网格几何体顶点的属性，在这种情况下，这只是`POSITION`描述顶点位置的属性。

网格基元描述*索引*几何，由`indices`属性指示。

默认情况下，假设描述一组三角形，因此三个连续索引是一个三角形顶点的索引。

```
“scene” ： [
    { “ primitives ”： [{
         “ attributes ”： {
           “ POSITION ”：1 
        }， “ indices ”：0 
      }]
    }
  ]，
```

#### `buffer`，`bufferView`和`accessor`概念

`buffer`，`bufferView`和`accessor`对象提供有关该网格原语包括的几何形状数据的信息。

基于具体示例，它们在此处快速介绍。有关这些概念的更详细说明[，请参见Buffers，BufferViews和Accessors](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md)部分。

##### 缓冲区

[`buffer`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-buffer)定义了一块没有固有含义的原始非结构化数据块。

它包含一个`uri`，它可以指向包含数据的外部文件，也可以是直接在JSON文件中编码二进制数据的[数据URI](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_002_BasicGltfStructure.md#binary-data-in-data-uris)。

示例文件中，使用第二种方法：有一个缓冲区，包含44个字节，并且此缓冲区的数据被编码为数据URI:

```json
 "buffers" : [
    {
      "uri" : "data:application/octet-stream;base64,AAABAAIAAAAAAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAAAAACAPwAAAAA=",
      "byteLength" : 44
    }
  ]
```

此数据包含三角形的指数，和三角形的顶点位置。

但是为了将该数据实际用作网格图元的几何数据，需要有关该数据*结构*的附加信息。

此有关的结构信息在被编码`bufferView`和`accessor`对象。

##### 缓冲视图

[`bufferView`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-bufferView)描述了整个原始缓冲数据的“块”或“切片”。

在给定的示例中，有两个缓冲区视图。它们都指向相同的缓冲区。

第一个缓冲区视图指的是包含索引数据的缓冲区部分：它`byteOffset`的0表示整个缓冲区数据，a`byteLength`表示6个。

第二个缓冲区视图指的是缓冲区的一部分包含顶点位置。它从`byteOffset`8开始，有`byteLength`36;也就是说，它延伸到整个缓冲区的末尾。

```json
 “ bufferViews ” ： [
    { “ buffer ”：0，
       “ byteOffset ”：0，
       “ byteLength ”：6，
       “ target ”：34963 
    }，
    { “ buffer ”：0，
       “ byteOffset ”：8，
       “ byteLength ”：36，
       “target“： 34962 
    } 
  ]，
```

##### 访问器

它们定义了如何`bufferView`通过提供有关数据类型和布局的信息来解释a的数据。

在该示例中，有两个访问者对象。

第一个访问器描述几何数据的索引。

它引用`bufferView`with索引0，它是`buffer`包含索引的原始数据的部分。

此外，它规定了`count`与`type`元素以及他们对`componentType`。

在这种情况下，有3个标量元素，它们的组件类型由代表该`unsigned short`类型的常量给出。

第二个访问器描述顶点位置。

它包含一个参考缓冲器中的数据的相关部分，通过`bufferView`与索引1，其`count`，`type`以及`componentType`属性说，有3D矢量的三个元素，每一个都具有`float`分量。

```json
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
    }
  ],
```

`mesh.primitive`现在可以使用它们的索引来引用这些访问器.

```json
“scene” ： [
    { “ primitives ”： [{
         “ attributes ”： {
           “ POSITION ”：1 
        }， “ indices ”：0 
      }]
    }
  ]，
```

当此`mesh.primitive`必须被呈现时，渲染器可以解决基本缓冲器的观点和缓冲器，并且将所述缓冲器的所需部件发送到渲染器，与关于数据类型和布局的信息一起。

获得如何存取数据的更详细的描述和由渲染器处理在被给予[缓冲器，BufferViews和存取方法](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md)部分和[材料和技术](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_013_MaterialsTechniques.md)部。

##### `asset`

在glTF 1.0中，此属性仍然是可选的，但在随后的glTF版本中，JSON文件需要包含`asset`包含该`version`数字的属性。这里的例子说资产符合glTF 2.0版：

```json
"asset" : {
    "version" : "2.0"
  }
```

该`asset`属性可能包含[`asset`规范中](https://github.com/KhronosGroup/glTF/blob/master/specification/README.md#reference-asset)描述的其他元数据。
