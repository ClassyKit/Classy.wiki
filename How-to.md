##  Animating style updates
From [Issue #65](https://github.com/ClassyKit/Classy/issues/65):

    [UIView animateWithDuration:defaultAnimationDuration animations:^{
        [self.myButton cas_updateStyling];
    }];

***
## Loading images from remote URLs
From [https://github.com/ClassyKit/Classy/issues/69](Issue #69)

In the stylesheet:

    MyView.myClass {
        background-image-path: "http://somewhere.com/images/icon.png"
    }

In code, declare a property:

    @interface MyView
    @property (nonatomic) NSString* backgroundImagePath;
    @end

Then override `cas_updateStyling` and use something like [https://github.com/AFNetworking/AFNetworking/blob/master/UIKit%2BAFNetworking/UIImageView%2BAFNetworking.h#L78](UIKit+AFNetworking) to load the image:

    @implementation MyView 
    - (void)cas_updateStyling {
        [super cas_updateStyling]
        [self.imageView setImageWithURL:[NSURL URLWithString:self.backgroundImagePath]]
    }
    @end


***
