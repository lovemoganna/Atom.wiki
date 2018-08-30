## material

glTF的目的是定义3D资产的传输格式。

如前几节所示，这包括有关场景结构和场景中出现的几何对象的信息。

但glTF资产还可以包含有关对象*外观*的信息;也就是说，这些对象应该如何在屏幕上呈现。

材质属性有不同的可能表示形式，*着色模型*描述了如何处理这些属性。

简单的着色模型，如[Phong](https://en.wikipedia.org/wiki/Phong_reflection_model)或[Blinn-Phong](https://en.wikipedia.org/wiki/Blinn%E2%80%93Phong_shading_model)，直接由OpenGL或WebGL等常用图形API支持。

这些着色模型基于一组基本材料属性。

例如，材料属性涉及关于漫反射光的颜色（通常以纹理的形式），镜面反射光的颜色和光泽度参数的信息。

许多文件格式都包含这些参数。

例如，[Wavefront OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file)文件与`MTL`包含此纹理和颜色信息的文件。

渲染器可以读取此信息并相应地渲染对象。

但是为了描述更真实的材料，需要更复杂的阴影和材料模型。

## 基于物理的渲染（PBR）

为了允许渲染器在不同光照条件下显示具有逼真外观的对象，着色模型必须考虑对象表面的*物理*属性。

这些物理材料属性有不同的表示。

经常使用的是*金属粗糙度模型*。

这里，有关对象表面的信息用三个主要参数编码：

- *基本颜色*，这是物体表面的“主”的颜色。
- *金属*的价值。这是一个参数，描述了材料的反射行为与金属的反射行为有多大。
- *粗糙度*值，表示表面粗糙如何是，影响了光的散射。

金属粗糙度模型是glTF中使用的表示。

其他材料表示，如*镜面光泽度模型*，通过扩展支持。

此图中显示了不同金属和粗糙度值的影响：

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/metallicRoughnessSpheres.png)

基色，金属和粗糙度属性可以作为单个值给出，然后应用于整个对象。

为了将不同的材料属性分配给对象表面的不​​同部分，这些属性也可以以纹理的形式给出。

这使得可以模拟具有逼真外观的各种真实世界的材料。

根据着色模型，可以对对象表面应用其他效果。这些通常作为纹理和缩放因子的组合给出：

- 一个*发射*纹理描述了对象表面的发射光的一种特定的颜色的部件。
- 所述*闭塞*纹理可以用于模拟的对象自阴影彼此的效果。
- 该*法线图*是施加到调制表面的方式，使得有可能更精细的模拟几何细节而不更高网格分辨率为代价正常的纹理。

glTF支持所有这些附加属性，并为省略这些属性的情况定义合理的默认值。

以下部分将说明如何在glTF资产中编码这些材料属性，包括各种材料示例：

- [简单的材料](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_011_SimpleMaterial.md)
- [纹理，图像和采样器](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_012_TexturesImagesSamplers.md)，用作定义材料属性的基础
- [简单纹理，](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_013_SimpleTexture.md)显示如何使用[材质的纹理](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_013_SimpleTexture.md)的示例
- [级材质](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_014_AdvancedMaterial.md)组合多个纹理，以实现对象的复杂表面外观


## 简单的材料

前面部分中给出的glTF资产示例包含基本场景结构和简单几何对象。

但它们不包含有关物体外观的信息。如果没有给出这样的信息，鼓励观众使用“默认”材料渲染对象。

并且如[最小glTF文件](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_003_MinimalGltfFile.md)的屏幕截图所示，根据场景中的光照条件，此默认材质会使对象呈现均匀的白色或浅灰色。

本节将从一个非常简单的材料示例开始，并解释不同材料属性的影响。

这是一个简单的glTF资产，材料简单：

```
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
        "indices" : 0,
        "material" : 0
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

  "materials" : [
    {
      "pbrMetallicRoughness": {
        "baseColorFactor": [ 1.000, 0.766, 0.336, 1.0 ],
        "metallicFactor": 0.5,
        "roughnessFactor": 0.1
      }
    }
  ],
  "asset" : {
    "version" : "2.0"
  }
}
```

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleMaterial.png)

渲染时，此资产将显示带有新材质的三角形，如图11a所示。

## 材料定义

glTF JSON中添加了一个新的顶级数组来定义此材质：`materials`数组包含一个定义材质及其属性的元素：

```
 "materials" : [
    {
      "pbrMetallicRoughness": {
        "baseColorFactor": [ 1.000, 0.766, 0.336, 1.0 ],
        "metallicFactor": 0.5,
        "roughnessFactor": 0.1
      }
    }
  ],
```

这里的实际定义[`material`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-material)仅由[`pbrMetallicRoughness`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-pbrmetallicroughness)对象组成，该对象定义了*金属粗糙度模型中*材料的基本属性。

（因此，所有其他材料属性将具有默认值，稍后将对此进行说明。）

`baseColorFactor`包含材料主色的红色，绿色，蓝色和alpha分量 - 此处为亮橙色。

`metallicFactor`0.5表明，该材料应该具有金属和非金属材料的之间的反射特性。

的`roughnessFactor`原因所述材料不是完美的镜面状，而是散射的反射光位。

## 将材质指定给对象

`mesh.primitive`通过使用其索引引用材料，将材质指定给三角形

```
"meshes" : [
    {
      "primitives" : [ {
        "attributes" : {
          "POSITION" : 1
        },
        "indices" : 0,
        "material" : 0
      } ]
    }
```

下一节将简要介绍如何在glTF资产中定义纹理。然后，纹理的使用将允许定义更复杂和更现实的材料.

## Textures, Images, and Samplers

## 纹理，图像和采样器

纹理是赋予对象逼真外观的重要方面。它们可以定义对象的主要颜色，以及材质定义中使用的其他特征，以便精确描述渲染对象的外观。

glTF资产可以定义多个[`texture`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-texture)对象，这些对象可以在渲染期间用作几何对象的纹理，并且可以用于编码不同的材料属性。

根据图形API，可能有许多功能和设置会影响纹理映射的过程。

其中许多细节超出了本教程的范围。

有专门的教程可以解释所有纹理映射参数和设置的确切含义;例如，在[webglfundamentals.org](http://webglfundamentals.org/webgl/lessons/webgl-3d-textures.html)，[open.gl](https://open.gl/textures)和其他人。

本节仅概述有关纹理的信息如何在glTF资产中编码。

glTF JSON中有三个用于定义纹理的顶级数组。

的`textures`，`samplers`和`images`字典包含[`texture`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-texture)，[`sampler`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-sampler)和[`image`](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0/#reference-image)对象，分别。

以下是[Simple Texture](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_013_SimpleTexture.md)示例的摘录，将在下一节中介绍：

```
"textures": {
  {
    "source": 0,
    "sampler": 0
  }
},
"images": {
  {
    "uri": "testTexture.png"
  }
},
"samplers": {
  {
     "magFilter": 9729,
     "minFilter": 9987,
     "wrapS": 33648,
     "wrapT": 33648
   }
},
```

它`texture`本身使用索引来指代一个`sampler`和一个`image`。这里最重要的元素是对它的引用`image`。

它包含一个URI，该URI链接到将用于纹理的实际图像文件。

有关如何读取此图像数据的信息，请参阅有关[图像数据`images`](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_002_BasicGltfStructure.md#image-data-in-images)的部分。

下一节将展示如何在材质内使用这种纹理定义。

## 简单的纹理

如前面部分所示，glTF资产中的材料定义包含材料颜色的不同参数或材料在光影响下的整体外观。

这些属性可以通过单个值给出，例如，定义整个对象的颜色或粗糙度。

或者，可以通过映射在对象表面上的纹理来提供这些值。

以下是glTF资产，它定义了具有简单单一纹理的材质：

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
        "POSITION" : 1,
        "TEXCOORD_0" : 2
      },
      "indices" : 0,
      "material" : 0
    } ]
  } ],

  "materials" : [ {
    "pbrMetallicRoughness" : {
      "baseColorTexture" : {
        "index" : 0
      },
      "metallicFactor" : 0.0,
      "roughnessFactor" : 1.0
    }
  } ],

  "textures" : [ {
    "sampler" : 0,
    "source" : 0
  } ]
  "images" : [ {
    "uri" : "testTexture.png"
  } ],
  "samplers" : [ {
    "magFilter" : 9729,
    "minFilter" : 9987,
    "wrapS" : 33648,
    "wrapT" : 33648
  } ],

  "buffers" : [ {
    "uri" : "data:application/gltf-buffer;base64,AAABAAIAAQADAAIAAAAAAAAAAAAAAAAAAACAPwAAAAAAAAAAAAAAAAAAgD8AAAAAAACAPwAAgD8AAAAAAAAAAAAAgD8AAAAAAACAPwAAgD8AAAAAAAAAAAAAAAAAAAAAAACAPwAAAAAAAAAA",
    "byteLength" : 108
  } ],
  "bufferViews" : [ {
    "buffer" : 0,
    "byteOffset" : 0,
    "byteLength" : 12,
    "target" : 34963
  }, {
    "buffer" : 0,
    "byteOffset" : 12,
    "byteLength" : 96,
    "byteStride" : 12,
    "target" : 34962
  } ],
  "accessors" : [ {
    "bufferView" : 0,
    "byteOffset" : 0,
    "componentType" : 5123,
    "count" : 6,
    "type" : "SCALAR",
    "max" : [ 3 ],
    "min" : [ 0 ]
  }, {
    "bufferView" : 1,
    "byteOffset" : 0,
    "componentType" : 5126,
    "count" : 4,
    "type" : "VEC3",
    "max" : [ 1.0, 1.0, 0.0 ],
    "min" : [ 0.0, 0.0, 0.0 ]
  }, {
    "bufferView" : 1,
    "byteOffset" : 48,
    "componentType" : 5126,
    "count" : 4,
    "type" : "VEC2",
    "max" : [ 1.0, 1.0 ],
    "min" : [ 0.0, 0.0 ]
  } ],

  "asset" : {
    "version" : "2.0"
  },
}
```

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/testTexture.png)

纹理组成的实际图像存储为一个名为的PNG文件`"testTexture.png"`.

在渲染器中将所有这些结合在一起将导致在图像15b中渲染场景。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/simpleTexture.png)

单位正方形上的简单纹理。

## 纹理材料定义

此示例中的材料定义与前面显示的[简单材质](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_011_SimpleMaterial.md)不同。虽然简单材质仅为整个对象定义了单一颜色，但材质定义现在指的是新添加的纹理：

```
"materials" : [ {
 "pbrMetallicRoughness" : {
 "baseColorTexture" : {
 "index" : 0
 },
 "metallicFactor" : 0.0,
 "roughnessFactor" : 1.0
 }
} ],
```

这`baseColorTexture`是将应用于对象表面的纹理的索引。在`metallicFactor`与`roughnessFactor`还是单身的值。这些属性也通过纹理给出的更复杂的材料将在下一节中显示。

为了将纹理应用于网格图元，必须有关于应该用于每个顶点的纹理坐标的信息。纹理坐标只是其中定义的顶点的另一个属性`mesh.primitive`。默认情况下，纹理将使用具有属性名称的纹理坐标`TEXCOORD_0`。如果有多组纹理坐标，则可以通过向`texCoord`纹理参考添加属性来选择应该用于一个特定纹理的纹理坐标：

```
“ baseColorTexture ” ： {
   “ index ” ： 0，
   “ texCoord ”： 2   
}，
```

在这种情况下，纹理将使用所调用属性中包含的纹理坐标`TEXCOORD_2`。

## 高级材质

上一节中的[简单纹理](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_013_SimpleTexture.md)示例显示了使用纹理定义“基色”的材质。但除了基色之外，还可以通过纹理定义材料的其他属性。这些属性已在“[材料”](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_010_Materials.md)部分中进行了总结：

- 该*基地的颜色*，
- 的*金属*值，
- 表面的*粗糙度*，
- 该*发射*特性，
- 一个*闭塞*质地和
- 一张*普通的地图*。

使用平凡纹理无法正确地证明这些属性的效果。因此，这里将使用官方Khronos PBR样本模型之一，即[WaterBottle](https://github.com/KhronosGroup/glTF-Sample-Models/tree/master/2.0/WaterBottle)模型显示它们。图14a显示了此模型中涉及的纹理以及最终渲染对象的概述：

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/materials.png)

通过纹理定义表面属性的材料的示例.

解释基于物理的渲染的实现超出了本教程的范围。

官方Khronos[WebGL PBR存储库](https://github.com/KhronosGroup/glTF-WebGL-PBR)包含基于WebGL的PBR渲染器的参考实现，并提供实现提示和背景信息。

以下图像主要旨在展示在不同光照条件下不同材料属性纹理的效果。

图14b显示了粗糙纹理的效果：与具有粗糙表面结构的盖子相比，瓶子的主要部分具有低粗糙度，使其看起来有光泽。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/advancedMaterial_roughness.png)

粗糙纹理的影响。

图14c突出了金属质感的效果：瓶子反射来自周围环境地图的光线.

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/advancedMaterial_metallic.png)

金属质感的影响。

图像14d示出了纹理的发光部分：无论黑暗环境设置如何，包含在发光纹理中的文本都清晰可见。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/advancedMaterial_emissive.png)

图像14e示出了瓶盖的部分，其中定义了法线图：文本看起来被压印到盖子中。

这使得可以在表面上建模更精细的几何细节，即使模型本身仅具有非常粗糙的几何分辨率。

![](https://github.com/KhronosGroup/glTF-Tutorials/raw/master/gltfTutorial/images/advancedMaterial_normal.png)

法线贴图的效果。

这些纹理和贴图一起可以对各种真实材料进行建模。

由于常见的底层PBR模型 - 即金属粗糙度模型 - 可以通过不同的渲染器实现来一致地渲染对象。
