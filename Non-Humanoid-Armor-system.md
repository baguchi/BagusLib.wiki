## Before Started

Bagus Lib can make render Armor even non Humanoid entity

To render armor on non-humanoid entities, you need to implement IArmor in your EntityModel.

## How To make And How To work

implement Armor on Non Humanoid is simple.

make sure Your EntityModel Class put IArmor

```
   public class ExampleModel<T extends ExampleRenderState> extends EntityModel<T> implements IArmor {
```

also You must specify which modelpart to put the armor on.

For example, if you want to apply armor only to the head, you can implement it like this:

```
    @Override
    public Iterable<ModelPart> headPartArmors() {
        return ImmutableList.of(this.head);
    }
```

Also you can render armor with multi modelpart

and finally. you need put method how armor part render with each model part

Don't forget to adjust the render with use PoseStack
```
   @Override
    public void translateToHead(ModelPart modelPart, PoseStack poseStack) {
        modelPart.translateAndRotate(poseStack);
    }

    @Override
    public void translateToChest(ModelPart modelPart, PoseStack poseStack) {
        modelPart.translateAndRotate(poseStack);
    }

    @Override
    public void translateToLeg(ModelPart modelPart, PoseStack poseStack) {
        modelPart.translateAndRotate(poseStack);
    }

    @Override

    public void translateToChestPat(ModelPart modelPart, PoseStack poseStack) {
        modelPart.translateAndRotate(poseStack);
    }
```

and Don't forget put CustomArmorLayer in Your Entity Renderer class

```
        this.addLayer(new CustomArmorLayer<>(this, p_174304_));
```