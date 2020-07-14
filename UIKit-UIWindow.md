# UIWindow

UIWindow 本身并不提供可视的内容(尽管它也是UIView的子类)。除了iPad这种支持多窗口的的设备外，一般应用都只有一个UIWindow(main window)。所有可视的内容都由root view controller提供。UIWindow 的主要作用是接收来自 UIKit 的事件，并传递相关的事件给它的 root view controller 以及该控制器关联的view。

当我们用 storyboard 来构建应用的界面时，main storyboard 会自动为我们初始化一个 UIWindow 来用。我们也能根据我们的需求来创建新的 window。当我们外接设备显示屏时，我们会拥有不止一个 window。（尽管我们能创建额外的UIWindow在主屏上，但是主要的场景还是为外接屏创建）。

UIWindow 和 UIScreen 是相互关联并且容易混淆的。UIScreen 对应了真正物理意义上的显示屏。每个UIScreen对应一个显示屏。并且每个UIScreen可以对应一个甚至多个UIWindow。每个UIWindow可以在多个UIScreen之间切换。这种场景在我们接入外部显示器时是非常有用的。