#Adding User Defined Runtime Attributes  

Add initialization of custom runtime attributes to objects that do not have a corresponding Interface Builder inspector. When the nib file is loaded, each of the custom attributes you specify is initialized with a call to `setValue:forKeyPath:.`

###Steps  
1. Open a storyboard or xib file in Interface Builder.  

2. In Interface Builder, select the object to add the attribute to.

3. Choose View > Utilities > Show Identity Inspector.  
  The Identity inspector appears in the utility area. As shown below, the user defined runtime attributes editor is one of the items in the inspector.

![](https://developer.apple.com/library/mac/recipes/xcode_help-interface_builder/Art/IB_H_user_rt_attribs_pane_2x.png)   
4. Click the Add button (+) in the lower left of the user defined runtime attributes editor.
  A new runtime attribute appears in the editor as shown below.

![](https://developer.apple.com/library/mac/recipes/xcode_help-interface_builder/Art/IB_H_user_rt_attribs_types_2x.png)  
5. Double-click on the Key Path field of the new attribute to edit the key path for the attribute.  
  For example, to initialize a runtime property called `isDataLoaded`, replace "keyPath" with "isDataLoaded". Similarly, to initialize the `yoga` key in the `exercise` dictionary, enter "excersize.yoga".  
  Press Return to accept the value.

6. Click on the Type attribute for the item and choose a type from pop-up menu that appears.

![](https://developer.apple.com/library/mac/recipes/xcode_help-interface_builder/Art/IB_H_user_rt_attribs_types_2x.png)  
7. Set the initial value for the new custom attribute in the Value field.
  The editor for the value depends on the Type set in step 6.

**Value Type** | **Object Types** | **Editor**  
---------- | ---------- | ----------  
Boolean | `NSNumber` | A checkbox. Checked is true, unchecked is false.  
Number | `NSNumber` | A text editor that accepts a valid numerical value. Entering an invalid numerical value results in Xcode presenting an error dialog.  
String | `NSString` | A text editor that accepts any valid string.  
Localized String | `NSLocalizedString` | A text editor that accepts any valid string. Adds an entry to strings files for the localized string.  
Point | `CGPoint` | A text editor that accepts a pair of numbers in the form {x, y} where x and y are both valid CGFloat values.  
Size | `CGSize` | A text editor that accepts a pair of numbers in the form {width, height} where width and height are valid CGFloat values.  
Rect | `CGRect` | A text editor that accepts two pairs of numbers in the form {{x, y}, {width, height}} where all entries are valid CGFloat values.  
Range | `NSRange` | A text editor that accepts a pair of numbers in the form {location, range} where location and range are valid NSUInteger values.  
Color | `CGColor` | A color editor.  
Image | `UIImage` on iOS or `NSImage` on OS X. | The name of an image in an Asset Catalog or of a resource file containing an image.  
Nil | `Nil` | No editor.  

Use user defined runtime attributes to set an initial value for objects that do not have an interface builder inspector. For example, if you add the following entries in the identity inspector for a custom view:

![](https://developer.apple.com/library/mac/recipes/xcode_help-interface_builder/Art/IB_H_user_rt_attribs_eg_2x.png)  
The custom view will get this message when the nib is loaded:

```objective-c
[customView setValue:[NSNumber numberWithBoolean:NO] forKeyPath:@"isDataLoaded"];
[customView setValue:@"Hatha" forKeyPath:@"excersize.yoga"];
[customView setValue:nil forKeyPath:@"myData"];  
```

> **Important:** The property or key path for the user defined runtime attribute must exist in the object otherwise an exception will occur.  

### Related Articles  
### Definitive Discussion  
(None)