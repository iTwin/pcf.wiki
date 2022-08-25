# What makes an iModel?

This page documents the different node types in PCF. It contains everything you need to build an iModel.

The universe of an iModel has four fundamental components: elements, models, and aspects, and the relationships that unite them.

Each node is responsible for exactly one IR entity in PCF and transforming its IR instances into EC instances. There are a few exceptions. Some nodes, like `ModelNode`, stand for exactly one EC instance in the iModel, and aren't responsible for any IR entities. You'll know if a node is responsible for an IR entity if PCF makes you attach a DMO to it. The IR entity is tucked away in the DMO.

Each node also has a unique identifier that you need to fill in, called a `key`. Usually it's a good idea to make this the same as the node's IR entity if it's responsible for one.

If you're intimately familiar with BIS and EC, you may notice that PCF has taken to calling all EC classes EC entities, even though an [EC relationship is an EC class that is not an EC entity](https://www.itwinjs.org/bis/ec/ec-class). This distinction isn't really important. For the scope of PCF, EC refers to the iModel _thing_ and IR refers to the corresponding PCF thing.

# The nodes of PCF

Here are all of them. `ModeledElementNode` is new in `0.4.0-beta-1` and has not yet been published.

- [`SubjectNode`](#subjects)
- [`ModelNode`](#models)
- [`ElementNode`](#elements)
- [`ModeledElementNode`](#modeled-elements)
- [`RelationshipNode`](#relationships)
- [`RelatedElementNode`](#navigation-properties)
- [`ElementAspectNode`](#aspects)
- [`LoaderNode`](#loaders)


## Subjects

A subject node represents exactly one subject in an iModel, so you can't attach a DMO to it. You'll see this pattern throughout the rest of this page. If the node represents only one thing in the iModel, it doesn't accept DMOs.

Subjects are more constrained than subjects in BIS. This means that PCF can represent a subset of the iModels that BIS allows. Subjects in PCF [cannot nest](https://www.itwinjs.org/bis/guide/data-organization/top-of-the-world/#subjects).

## Models

A model node represents exactly one top-level model in an iModel. A top-level model is one that forms a modeling perspective for the elements in a subject. In detail, it has a partition as its modeled element, and a subject as the partition's parent.

If you're brand new to BIS, these are the only models you need to know about.

Further reading:

- [_Top of the world_](https://www.itwinjs.org/bis/guide/data-organization/top-of-the-world) by Casey Mullen

## Elements

An element is [something in the real world](https://www.itwinjs.org/bis/guide/fundamentals/element-fundamentals).

In detail, element nodes represent [EC entities](https://www.itwinjs.org/bis/ec/ec-entity-class). Although we've used EC entities to mean iModel _things_ in PCF's documentation, here I'm using the exact definition in EC.

PCF elements are different from BIS elements to keep the API simple for newcomers to infrastructure modeling. If you're familiar with BIS the mixed vocabulary may be confusing at first.

Every element in PCF must have exactly one of two properties: a model, or a parent.

1. The model property must point to a model node. The element will nest inside of the top-level model.
2. The parent property can point to either another element node or a modeled element node. If it points to another element it will become a child of that element, and you can specify the class of the embedding relationship. If it points to a modeled element, it will nest inside of the submodel that belongs to that element.

In summary, submodels in PCF behave like parent-child relationships. PCF assumes that a child element lives in the same model as its parent, so you can give an element a submodel and pretend it's just a regular element. PCF images an iModel as a forest of trees dangling from each of the top-level models. More on modeled elements right now.

## Modeled elements

If you want to give an element a submodel, use a modeled element node. It's the same as a regular element except that you have to give it the class of the model [you want it to own](https://www.itwinjs.org/bis/domains/biscore.ecschema/#modelmodelselement).

In the diagram below, the tree on the left is a subtree of an iModel seen through the eyes of BIS. On the right is the same subtree as seen by PCF. The rectangles are models, and the circles elements. In the left subtree, the dashed element represents a submodeled element. In the right subtree, that same element looks like it only contains children. The submodel is abstracted away even though the effect is the same.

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

## Relationships

`// TODO`

## Navigation properties

`// TODO`

## Aspects

`// TODO`

## Loaders

`// TODO`
