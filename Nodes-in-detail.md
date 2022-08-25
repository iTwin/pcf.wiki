## What makes an iModel?

This page documents the different node types in PCF. It contains everything you need to build an iModel.

The universe of an iModel has four fundamental components: elements, models, and aspects, and the relationships that unite them.

Each node is responsible for exactly one IR entity in PCF and transforming its IR instances into EC instances. There are a few exceptions. Some nodes, like `ModelNode`, stand for exactly one EC instance in the iModel, and aren't responsible for any IR entities. You'll know if a node is responsible for an IR entity if PCF makes you attach a DMO to it. The IR entity is tucked away in the DMO.

Each node also has a unique identifier that you need to fill in, called a `key`. Usually it's a good idea to make this the same as the node's IR entity if it's responsible for one.

If you're intimately familiar with BIS and EC, you may notice that PCF has taken to calling all EC classes EC entities, even though an [EC relationship is an EC class that is not an EC entity](https://www.itwinjs.org/bis/ec/ec-class). This distinction isn't really important. For the scope of PCF, EC refers to the iModel _thing_ and IR refers to the corresponding PCF thing.

## The nodes of PCF

Here are all of them. `ModeledElementNode` is new in `0.3.0-beta-4` and has not yet been published.

- [`SubjectNode`](#subjects)
- [`ModelNode`](#models)
- [`ElementNode`](#elements)
- [`ModeledElementNode`](#modeled-elements)
- [`RelationshipNode`](#relationships)
- [`RelatedElementNode`](#navigation-properties)
- [`ElementAspectNode`](#aspects)
- [`LoaderNode`](#loaders)


### Subjects

`// TODO`

### Models

`// TODO`

### Elements

`// TODO`

### Modeled elements

`// TODO`

```mermaid
flowchart LR
    
    subgraph model [" "]
        1(( )) --- 2(( )) --- 3(( )) & 4(( ))
        3 --- submodel
        4 --- 7(( ))
        subgraph submodel [" "]
            direction TB
            6(( )) --- 8(( )) & 9(( ))
        end
    end

    subgraph pcf [" "]
        10(( )) --- 11(( )) --- 12(( )) & 13(( ))
        12 --- 15(( ))
        13 --- 16(( ))
        15 --- 17(( )) & 18(( ))
    end

    model --> pcf

    classDef hide visibility:hidden;
    classDef dashed stroke-dasharray:1;

    class pcf hide;
    class 3,12 dashed;
```

### Relationships

`// TODO`

### Navigation properties

`// TODO`

### Aspects

`// TODO`

### Loaders

`// TODO`