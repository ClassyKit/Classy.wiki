The following example shows how to set the background color of a UIButton using a class category with properties.

We want to be able to set the background color by simply setting a UIColor property.

To do this, we start with the following category on UIColor, courtesy of [Zachary Wilson](https://github.com/zmonteca/UIButton-PLColor):

#### UIButton+PLColor.h
```objective-c
#import <UIKit/UIKit.h>

@interface UIButton (PLColor)
@property (nonatomic, strong) UIColor *backgroundColor;

- (void)setBackgroundColor:(UIColor *)color forState:(UIControlState)state;

@end
```

#### UIButton+PLColor.m
```objective-c
#import "UIButton+PLColor.h"

@implementation UIButton (PLColor)


+ (UIImage *)imageWithColor:(UIColor *)color
{
    CGRect rect = CGRectMake(0.0f, 0.0f, 1.0f, 1.0f);
    UIGraphicsBeginImageContext(rect.size);
    CGContextRef context = UIGraphicsGetCurrentContext();

    CGContextSetFillColorWithColor(context, [color CGColor]);
    CGContextFillRect(context, rect);

    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();

    return image;
}

- (void)setBackgroundColor:(UIColor *)color forState:(UIControlState)state
{
    UIImage *image = [UIButton imageWithColor:color];

    [self setBackgroundImage:image forState:state];
}

@end
```

