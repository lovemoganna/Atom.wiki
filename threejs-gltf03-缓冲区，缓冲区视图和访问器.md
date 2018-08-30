## 缓冲区

[`buffer`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-buffer)表示原始二进制数据块，没有固有的结构或含义。

该数据由缓冲区使用其引用`uri`。此URI可以指向外部文件，也可以是直接在JSON文件中编码二进制数据的[数据URI](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_002_BasicGltfStructure.md#binary-data-in-buffers)。

[最小glTF文件](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_003_MinimalGltfFile.md)包含的一个例子`buffer`，具有44个字节的数据，在数据URI编码：

```json
"buffers" : [
    {
      "uri" : "data:application/octet-stream;base64,AAABAAIAAAAAAAAAAAAAAAAAAAAAAIA/AAAAAAAAAAAAAAAAAACAPwAAAAA=",
      "byteLength" : 44
    }
  ],
```

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/buffer.png)

缓冲区数据，由44个字节组成。

数据的一部分`buffer`可能必须作为顶点属性或作为索引传递给渲染器，或者数据可能包含皮肤化信息或动画关键帧。

为了能够使用此数据，需要有关此数据的结构和类型的其他信息

## BufferViews

构造数据的第一步`buffer`是使用[`bufferView`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-bufferView)对象。A`bufferView`表示一个缓冲区的数据的“切片”。使用偏移量和长度（以字节为单位）定义此切片。在[最小glTF文件](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_003_MinimalGltfFile.md)定义了两个`bufferView`对象：

```json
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
```

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/bufferBufferView.png)

第一个`bufferView`是指缓冲区数据的前6个字节。第二个引用缓冲区的36个字节，偏移量为8个字节.

以浅灰色显示的字节是正确对齐访问器所需的填充字节，如下所述。

每个`bufferView`附加包含一个`target`属性。稍后渲染器可以使用此属性来分类缓冲区视图所引用的数据的类型或性质。

`target`可以是一个常量指示数据是用于顶点属性（`34962`，静置`ARRAY_BUFFER`），或者该数据被用于顶点索引（`34963`，静置`ELEMENT_ARRAY_BUFFER`）。

此时，`buffer`数据已被分成多个部分，每个部分由一个部分描述`bufferView`。

但是，为了在渲染器中真正使用此数据，需要有关数据类型和布局的其他信息。

## 访问器

一个[`accessor`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-accessor)对象是指一种`bufferView`和包含定义的本数据的类型和布局属性`bufferView`

### 数据类型

访问者数据的类型在`type`和`componentType`属性中编码。`type`属性的值是一个字符串，它指定数据元素是标量，向量还是矩阵。

例如，该值可以是`"SCALAR"`标量值，`"VEC3"`3D矢量或`"MAT4"`4×4矩阵。

在`componentType`指定了这些数据元素的组分的类型。

这是GL常数，例如可以是`5126`（`FLOAT`）或`5123`（`UNSIGNED_SHORT`），以分别指示元素具有`float`或`unsigned short`组件。

可以使用这些属性的不同组合来描述任意数据类型。例如，[最小glTF文件](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_003_MinimalGltfFile.md)包含两个访问器：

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

第一个访问器引用`bufferView`带索引0，它定义`buffer`包含索引的数据部分。

它`type`是`"SCALAR"`，它`componentType`是`5123`（`UNSIGNED_SHORT`）。这意味着索引存储为标`unsigned short`量值。

第二个访问器引用`bufferView`索引1，它定义`buffer`包含顶点属性的数据部分- 特别是顶点位置。

它`type`是`"VEC3"`，它`componentType`是`5126`（`FLOAT`）。因此，该访问器描述了具有浮点组件的3D矢量。

### 数据布局

其他属性`accessor`进一步指定数据的布局。

`count`访问者的属性表示它包含多少数据元素。

在上面的示例中，`3`两个访问器的计数分别代表三个索引和三角形的三个顶点。

每个访问者也有一个`byteOffset`属性。

对于上面的示例，它`0`适用于两个访问器，因为`accessor`每个访问器只有一个`bufferView`。

但是当多个访问器引用相同时`bufferView`，则`byteOffset`描述访问者的数据相对于`bufferView`它所引用的数据的开始位置。

### 数据对齐

由a引用的数据`accessor`可以被发送到图形卡用于渲染，或者在主机侧用作动画或皮肤数据。

因此，`accessor`必须根据数据的*类型*对齐数据。

例如，当`componentType`a`accessor`为`5126`（`FLOAT`）时，数据必须以4字节边界对齐，因为单个`float`值由4个字节组成。

这种对齐要求`accessor`指的是它`bufferView`和它的基础`buffer`。特别是，对准要求如下：

- 该`byteOffset`的`accessor`必须是它的大小整除`componentType`。
- 的总和`byteOffset`的存取及`byteOffset`的`bufferView`，它指的是必须是由它的大小整除`componentType`。

在上面的例子中，`byteOffset`的`bufferView`具有索引1（它指的是顶点属性）选择为`8`，以便对准访问者的数据的顶点位置到4字节边界。字节`6`和`7`的`buffer`因此*填充*不携带相关数据字节。

图5c示出了如何`buffer`使用`bufferView`对象来构造a的原始数据，并且使用对象来扩充数据类型信息`accessor`。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/bufferBufferViewAccessor.png)

定义如何解释缓冲区视图数据的访问器.

### 数据交织

存储在单个中的属性的数据`bufferView`可以存储为*结构阵列*。

`bufferView`例如，单个可以以交错的方式包含顶点位置和顶点法线的数据。

在这种情况下，`byteOffset`访问者定义了相应属性的第一个相关数据元素的开始，并`bufferView`定义了一个附加`byteStride`属性。

这是其访问器的一个元素的开始与下一个元素的开始之间的字节数。

交错位置和普通属性如何存储在a`bufferView`中的示例如图5d所示。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/aos.png)

在一个缓冲区视图中交错的acessors.

### 数据内容

一个`accessor`还包含`min`和`max`汇总其数据的内容属性。

它们是访问器中包含的所有数据元素的组件最小值和最大值。

在顶点位置的情况下，`min`和`max`属性因此定义了对象的*边界框*。

这对于下载优先级或可见性检测非常有用。

通常，此信息对于存储和处理渲染器在运行时反*量化的量化*数据也很有用，但此量化的详细信息超出了本教程的范围。

## 稀疏访问器

在2.0版本中，glTF引入了*稀疏访问器*的概念。(Sparse accessors)

这是数据的特殊表示，允许非常紧凑地存储仅具有少量不同条目的多个数据块。

例如，当存在包含顶点位置的几何数据时，此几何数据可用于多个对象。

这可以通过`accessor`从两个对象引用相同来实现。

如果两个对象的顶点位置大部分相同且仅在几个顶点上不同，则不必将整个几何数据存储两次。

相反，可以仅存储一次数据，并使用稀疏存取器仅存储第二个对象不同的顶点位置。

稀疏存取器的示例:

```
{
  "scenes" : [ {
    "nodes" : [ 0 ]
  } ],

  "nodes" : [ {
    "mesh" : 0
  } ],

  "meshes" : [ {
    "primitives" : [ {
      "attributes" : {
        "POSITION" : 1
      },
      "indices" : 0
    } ]
  } ],

  "buffers" : [ {
    "uri" : "data:application/gltf-buffer;base64,AAAIAAcAAAABAAgAAQAJAAgAAQACAAkAAgAKAAkAAgADAAoAAwALAAoAAwAEAAsABAAMAAsABAAFAAwABQANAAwABQAGAA0AAAAAAAAAAAAAAAAAAACAPwAAAAAAAAAAAAAAQAAAAAAAAAAAAABAQAAAAAAAAAAAAACAQAAAAAAAAAAAAACgQAAAAAAAAAAAAADAQAAAAAAAAAAAAAAAAAAAgD8AAAAAAACAPwAAgD8AAAAAAAAAQAAAgD8AAAAAAABAQAAAgD8AAAAAAACAQAAAgD8AAAAAAACgQAAAgD8AAAAAAADAQAAAgD8AAAAACAAKAAwAAAAAAIA/AAAAQAAAAAAAAEBAAABAQAAAAAAAAKBAAACAQAAAAAA=",
    "byteLength" : 284
  } ],

  "bufferViews" : [ {
    "buffer" : 0,
    "byteOffset" : 0,
    "byteLength" : 72,
    "target" : 34963
  }, {
    "buffer" : 0,
    "byteOffset" : 72,
    "byteLength" : 168
  }, {
    "buffer" : 0,
    "byteOffset" : 240,
    "byteLength" : 6
  }, {
    "buffer" : 0,
    "byteOffset" : 248,
    "byteLength" : 36
  } ],

  "accessors" : [ {
    "bufferView" : 0,
    "byteOffset" : 0,
    "componentType" : 5123,
    "count" : 36,
    "type" : "SCALAR",
    "max" : [ 13 ],
    "min" : [ 0 ]
  }, {
    "bufferView" : 1,
    "byteOffset" : 0,
    "componentType" : 5126,
    "count" : 14,
    "type" : "VEC3",
    "max" : [ 6.0, 4.0, 0.0 ],
    "min" : [ 0.0, 0.0, 0.0 ],
    "sparse" : {
      "count" : 3,
      "indices" : {
        "bufferView" : 2,
        "byteOffset" : 0,
        "componentType" : 5123
      },
      "values" : {
        "bufferView" : 3,
        "byteOffset" : 0
      }
    }
  } ],

  "asset" : {
    "version" : "2.0"
  }
}
```

渲染此资产的结果如图5e所示：

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleSparseAccessor.png)

该示例包含两个访问器：一个用于网格的索引，另一个用于顶点位置。

引用顶点位置的那个定义了一个附加`accessor.sparse`属性，其中包含有关应该应用的稀疏数据替换的信息：

```
"accessors" : [ 
  ...
  {
    "bufferView" : 1,
    "byteOffset" : 0,
    "componentType" : 5126,
    "count" : 14,
    "type" : "VEC3",
    "max" : [ 6.0, 4.0, 0.0 ],
    "min" : [ 0.0, 0.0, 0.0 ],
    "sparse" : {
      "count" : 3,
      "indices" : {
        "bufferView" : 2,
        "byteOffset" : 0,
        "componentType" : 5123
      },
      "values" : {
        "bufferView" : 3,
        "byteOffset" : 0
      }
    }
  } ],
```

该`sparse`对象本身定义了`count`将受替换影响的元素。该`sparse.indices`属性指的`bufferView`是包含将被替换的元素的索引。该`sparse.values`指`bufferView`包含实际数据。

在该示例中，原始几何数据存储在`bufferView`with索引1中。

它描述了一个矩形的顶点数组。的`sparse.indices`参考`bufferView`索引为2，其中包含的索引`[8, 10, 12]`。

该`sparse.values`指`bufferView`与指数3，其中包含新的顶点位置，即`[(1,2,0), (3,3,0), (5,4,0)]`。施加相应取代的效果如图5f所示。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleSparseAccessorDescription.png)

使用稀疏访问器完成的替换。
