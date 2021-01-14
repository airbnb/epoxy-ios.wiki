# Tutorial: Product Detail Page

**Technologies covered in this tutorial**
* `EpoxyCollectionView`
* `EpoxyBars`

**Expected time taken:** about 30 minutes

## Part 1: Setup

In this tutorial we will be building a simple page used to display a product. Here is a screenshot of what the final page will look like:

<img width="350" src="https://user-images.githubusercontent.com/796488/104637155-43880d80-5659-11eb-916d-b4b3729aafc1.png" alt="A product page with an image and some text about the product" />

You can start by creating a new Xcode project and including the Epoxy package, or you can build directly in the EpoxyExample app. This tutorial will not cover setting up a new app with Epoxy as that is covered in the README. There is already a completed version of this page [in the EpoxyExample app as ProductViewController](https://git.musta.ch/airbnb/epoxy-ios/blob/master/Example/EpoxyExample/ViewControllers/ProductViewController.swift) which you can use for reference.

Start by creating a new Swift file, I called mine `ProductViewController`, but you can call it whatever you'd like. If you are working in the EpoxyExample repo you'll need to name it something else.

## Part 2: Initializing the `CollectionView`

In your newly created Swift file, you'll need to set up a new class that inherits from `EpoxyCollectionViewController`:

```swift
import Epoxy

final class ProductViewController: EpoxyCollectionViewController {

}
```

`EpoxyCollectionViewController` requires a `UICollectionViewLayout` as part of the initializer, so you'll need to provide one. In our example we want a list of items similar to a TableView without dividers, and we can do that easily with `UICollectionViewCompositionalLayout`. I've created a new file to house this extension, but you can put it inline or whatever is best for you:

```swift
// UICollectionViewCompositionalLayout+List.swift

import UIKit

extension UICollectionViewCompositionalLayout {
  static func listNoDividers() -> UICollectionViewCompositionalLayout {
    UICollectionViewCompositionalLayout { _, _ in
      let item = NSCollectionLayoutItem(
        layoutSize: .init(widthDimension: .fractionalWidth(1.0), heightDimension: .estimated(50)))

      let group = NSCollectionLayoutGroup.vertical(
        layoutSize: .init(widthDimension: .fractionalWidth(1.0), heightDimension: .estimated(50)),
        subitems: [item])

      return NSCollectionLayoutSection(group: group)
    }
  }
}
```
We can now use this layout to initialize our superclass:
```swift
final class ProductViewController: EpoxyCollectionViewController {
  init() {
    super.init(collectionViewLayout: UICollectionViewCompositionalLayout.listNoDividers())
  }
}
```

## Part 3: Rendering items in the `CollectionView`

Now that our `CollectionViewController` is properly set up, we need to tell it about the items we want to render. To do this using `EpoxyCollectionViewController` we just need to override the `epoxySections()` method and return an array of `EpoxySections`:

```swift
final class ProductViewController: EpoxyCollectionViewController {

  override func epoxySections() -> [SectionModel] {
    [
      SectionModel(items: items)
    ]
  }

  private var items: [ItemModeling] {
    [
    ]
  }

}
```
We can then start building out our page in this `items` array by creating an `ItemModel` for each view we want to render. In order to keep track of which model is which, we associate a `dataID` with each model. The easiest way to create unique IDs for your items is by creating an enum:

```swift
private enum DataIDs {
  case imageHeader
  case titleRow
  case imageRow
}
```

Now we can create our items. Let's start with the `UIImageView` at the very top:

```swift
ItemModel<UIImageView, URL>(
  datatID: DataIDs.imageHeader,
  content: URL(string: "https://picsum.photos/id/350/500/500")!,
  configureView: { context in
    // this uses a simple extension on UIImageView to download and set an image
    context.view.setURL(context.content)
  })
  .makeView {
    let view = UIImageView()
    view.contentMode = .scaleAspectFill
    view.clipsToBounds = true
    view.translatesAutoresizingMaskIntoConstraints = false
    view.heightAnchor.constraint(equalToConstant: 250).isActive = true
    return view
  }
```
You'll notice that `configureView` simply sets the content from our `CallbackContext` on the view, while `makeView` sets up the view and sets properties that only need to be set one time. If you run the app, you should see the image view show up at the top of the screen!

Try adding the title row and image row components yourself. You can see examples of implementations of these components in [Row](https://git.musta.ch/airbnb/epoxy-ios/blob/master/Example/EpoxyExample/Views/Row.swift) and [ImageRow](https://git.musta.ch/airbnb/epoxy-ios/blob/master/Example/EpoxyExample/Views/ImageRow.swift) in the Example app. Verify your implementation against the [`ProductViewController` example in the `EpoxyExample` app](https://git.musta.ch/airbnb/epoxy-ios/blob/master/Example/EpoxyExample/ViewControllers/ProductViewController.swift).

## Part 4: Adding a fixed bottom bar
We now need to add the fixed "Buy Now!" button at the bottom of the screen. We can accomplish this using `BottomBarInstaller` from `EpoxyBars`. We'll start by setting up the `BottomBarInstaller` and installing it in our `viewDidLoad` method:

```swift
final class ProductViewController: EpoxyCollectionViewController {
  ...

  override viewDidLoad() {
    super.viewDidLoad()
    bottomBarInstaller.install()
  }

  // MARK: Private
  
  private lazy var bottomBarInstaller = BottomBarInstaller(viewController: self)
}
```

Once the installer is installed, we need to provide it a set of bars to render. These follow the same conventions as `EpoxyCollectionView`:

```swift
override viewDidLoad() {
  super.viewDidLoad()
  bottomBarInstaller.setBars(bars, animated: false)
  bottomBartInstaller.install()
}

// MARK: Private

private var bars: [BarModeling] {
  [
    BarModel<ButtonRow, String>(
      content: "Buy Now",
      makeView: {
        ButtonRow()
      },
      configureView: { context in
        context.view.text = context.content
      })
  ]
}
```
This is using a simple component called `ButtonRow` which you can find [here](https://git.musta.ch/airbnb/epoxy-ios/blob/master/Example/EpoxyExample/Views/ButtonRow.swift). The `BottomBarInstaller` will handle all of the content inset adjustments and respect the `safeAreaInsets` for you, and ensure that the bar stays constrained to the bottom of the screen.

Re-run the app and you should have our final result!