## Before Started

Bagus Lib's Grobal Entity Animation System is make *Almost* entity animate.

As long as the model part ID is correct, you can move that model part.

also before the start **make sure you are learned the Mojang's animation system**

## Register the Animation

first. you need register the Animation ID

If you want register Animation ID. you should call event of RegisterBagusAnimationEvents

This is How RegisterBagusAnimationEvents worked.(Don't forget @EventBusSubscriber and @SubscribeEvent)

    @EventBusSubscriber(modid = "your_mod_id")
    public class ExampleAnimations {
	    public static final ResourceLocation COUGH = ResourceLocation.fromNamespaceAndPath("your_mod_id", "cough");

	    @SubscribeEvent
	    public static void registerAnimation(RegisterBagusAnimationEvents events) {
		    events.addAnimationState(COUGH);
	    }
    }

## Use Registered Animation ID and Animate them

After the animation id is registered. when you want animate entity in **server side**. you should call This method **once**.

and don't call method Repeaty(like every tick call this method!)

    AnimationUtil.sendAnimation(livingEntity, ExampleAnimations.COUGH);

Then You need to trigger an event to trigger the animation.


### in version 1.21.5 or above

make sure call BagusModelEvent.PostAnimate

Enter the registered ID in the BaguAnimationController Class's "getAnimationState" method, and the animation will run when triggered by that ID.

**Tip: Because the bake function is used directly, an error will occur if the name of the moving part included in the animation is not in the model.
When using it, you need to specify the model to be operated under certain conditions.**

```
    @SubscribeEvent
    public static void modelEventAnimation(BagusModelEvent.PostAnimate event) {
        if (event.getModel() instanceof HumanoidModel<?>) {
            TestAnimations.COUGH.bake(event.getModel().root()).apply(event.getBaguAnimationController().getAnimationState(ExampleAnimatons.COUGH), event.getEntityRenderState().ageInTicks);
        }
    }
```


### in version 1.21.4 or below


First You should reset model part's rotation etc....

make sure Called BagusModelEvent.Init(Don't forget Those Class is Client Side and Class calling @EventBusSubscriber!)

	@SubscribeEvent
	public static void onInitModelEvent(BagusModelEvent.Init event) {
		IRootModel rootModel = event.getRootModel();
		if (rootModel != null) {
			rootModel.getBagusRoot().getAllParts().forEach(ModelPart::resetPose);
		}
	}

then call BagusModelEvent.PostAnimate

Enter the registered ID in the BaguAnimationController Class's "getAnimationState" method, and the animation will run when triggered by that ID.

	@SubscribeEvent
	public static void onAnimateModelEvent(BagusModelEvent.PostAnimate event) {
		IRootModel rootModel = event.getRootModel();
		BaguAnimationController controller = AnimationUtil.getAnimationController(event.getEntity());
		if (rootModel != null && controller != null) {
			rootModel.animateBagu(controller.getAnimationState(ExampleAnimations.COUGH), TestAnimations.COUGH, event.getAgeInTick());
		}
	}
