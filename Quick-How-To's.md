##  Animating style updates
From [Issue #65](https://github.com/ClassyKit/Classy/issues/65):

```objective-c
[UIView animateWithDuration:defaultAnimationDuration animations:^{
    [self.myButton cas_updateStyling];
}];
```

***
## Loading images from remote URLs
From [Issue #69](https://github.com/ClassyKit/Classy/issues/69)

In the stylesheet:

```stylus
MyView.myClass {
    background-image-path: "http://somewhere.com/images/icon.png"
}
```

In code, declare a property:

```objective-c
@interface MyView
@property (nonatomic) NSString* backgroundImagePath;
@end
```

Then override `cas_updateStyling` and use something like [UIKit+AFNetworking](https://github.com/AFNetworking/AFNetworking/blob/master/UIKit%2BAFNetworking/UIImageView%2BAFNetworking.h#L78) to load the image:

```objective-c
@implementation MyView 
- (void)cas_updateStyling {
    [super cas_updateStyling]
    [self.imageView setImageWithURL:[NSURL URLWithString:self.backgroundImagePath]]
}
@end
```

***

## Set a UIImageView subclass's contentMode property to aspect fit 
From [Issue #72](https://github.com/ClassyKit/Classy/issues/72)

Enums cannot be automatically picked up by reflection in objc so anything which is an enum value uses a custom mapping. For contentMode mappings, see [this code](https://github.com/ClassyKit/Classy/blob/d0ff8d87a3a1113ed7e61153740fef597af2ac7c/Classy/Parser/CASStyler.m#L492).

***

## Accessing properties in an Objective-C Category
From [Issue #73](https://github.com/ClassyKit/Classy/issues/73)

See the [Custom Views](http://classykit.github.io/Classy/custom-views/) section of the documentation.

***

## Enabling live reload under Swift
From [Issue #94](https://github.com/ClassyKit/Classy/issues/94)

Add the following to your app delegate application:didFinishLaunchingWithOptions: method:

```swift
if UIDevice.currentDevice().systemName.compare("iPhone Simulator") == .OrderedSame {
    let curFilePath = __FILE__
    let curFileDir = curFilePath.stringByDeletingLastPathComponent;
    let styleFilePath = curFileDir.stringByAppendingPathComponent("StyleSheets/stylesheet.cas")
    CASStyler.defaultStyler().watchFilePath = styleFilePath
}
```

***

## Forcing offscreen view to restyle
From [Issue #64](https://github.com/ClassyKit/Classy/issues/64)

Call the following, replacing **myView** with your view:

```objective-c
[CASStyler.defaultStyler styleItem:myView];
```

***

## Alternating styles for table view
From [Issue #48](https://github.com/ClassyKit/Classy/issues/48)

The way web devs did this before :nth-child was invented was to append a class of "even" to the even table rows and define the styles for .even in your CSS file. Could do the same with Classy and would be more in line with what I think is great about the separation between style and content that Classy provides. I can work up an example if you want more details.

***

## Xcode langspec
From [Issue #11](https://github.com/ClassyKit/Classy/issues/11)

[Classy-langspec](https://github.com/keithnorm/Classy-langspec/)
