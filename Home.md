Welcome to the LOHTutorial wiki!

# Framework

## UIKit

### UIResponder

UIResponder 会处理 UIKit 分发给它的 **events**(UIEvent)。UIResponder 为了处理这些事件需要 override 相应的方法。当某个 UIResponder 没有处理该事件时，它会将未处理的事件传递给 UIResponder chain(由UIKit动态管理该chain) 上的其他 UIResponder。比如：view 能将事件传递给它归属的 superview，root view能将事件传递给它所属的view controller。

除了处理事件，另一个很重要的场景就是 UIResponder 会通过input view来接受input。比如，系统键盘就是一个input view。当用户点击 UITextField 或者 UITextView 的时候，该view(UITextField 或者 UITextView)很自然的成为first responder并显示他的input view（系统键盘）。所以我们能自定义input view，并将其赋值给 UIResponder的 inputView 属性，从而形成绑定，当该 UIReponder 成为 first responder的时候，该自定义的input view就会为其接收input。