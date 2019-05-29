
# Safe Area

In iOS 11 Apple has introduced the **safe area**, deprecated **topLayoutGuide** and **bottomLayout** properties from UIViewController. It is recommended to use safe area for placing controls within the container.

Sate area becomes clear when Apple introduce notch devices particularly from iPhone X. Our goal is do describe how to use safe area safely.

## Agenda
We will discuss about 
* UIView
* UIViewController
* UITableView

### UIView
`@available(iOS 11.0, *)`
`open var safeAreaInsets: UIEdgeInsets { get }`

`@available(iOS 11.0, *)`
`open var safeAreaLayoutGuide: UILayoutGuide { get }`

In iOS 11.0 Apple introduced these two properties `safeAreaInsets and safeAreaLayoutGuide` to protect control from all around the sides, basically The iPhone X has the top and the bottom safe area insets in portrait orientation. Left, right and bottom insets in landscape orientation.

| Unsafe Area portrait | Unsafe Area Landscape left| Unsafe Area Landscape right|
|----------|---------|---------|
| ![Unsafe portrait](https://github.com/mdzinuk/SafeArea/blob/master/Resources/unsafe-uiview-portrait.png)         | ![Unsafe landscape left](https://github.com/mdzinuk/SafeArea/blob/master/Resources/unsafe-uiview-landscape-left.png)        |  ![Unsafe landscape right](https://github.com/mdzinuk/SafeArea/blob/master/Resources/unsafe-uiview-landscape-right.png)       |


Continue...
