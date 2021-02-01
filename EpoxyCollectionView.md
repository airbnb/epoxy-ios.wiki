There are two main classes you will interact with when using `EpoxyCollectionView`: `CollectionView` and `CollectionViewController`. The former is a `UICollectionView` subclass that acts as the main entry point to using Epoxy, while the latter is a `UIViewController` that can be subclassed and used to easily spin up a new Epoxy-backed screen. However, before we dive into the view layer, we need to introduce `ItemModel` which is the data layer of Epoxy.

## `ItemModel` and `ItemModeling`
`ItemModels` are the view models of Epoxy - they contain all of the information Epoxy needs to render a view for a given cell in the `CollectionView`. `ItemModels` have a few core properties:

```swift
// A simplified version of ItemModel to help explain the important properties
struct ItemModel<View: UIView, Content: Equatable> {
  // A unique and stable ID that identifies this model.
  let dataID: AnyHashable

  // The content used to populate the view backed by the model. Content must be equatable for proper cell reuse.
  let content: Content

  // A closure invoked with context from Epoxy to give you a chance to set your view's content
  let setContent: (CallbackContext, Content) -> Void

  // A closure that returns the view that Epoxy will render inside the CollectionView cell. This will only be called when
  // needed as views are reused.
  let makeView: () -> View
}
```

### Using `EpoxyableView`

As long as your `UIView` subclass conforms to `EpoxyableView` from `EpoxyCore` you can generate `ItemModels` with a much nicer syntax than initializing them manually. In this example I have an `ImageRow` component that conforms to `EpoxyableView`:

```swift
ImageRow.itemModel(
  dataID: DataID.imageRow,
  content: .init(
    title: "Title text",
    subtitle: "Subtitle text",
    imageURL: URL(string: "...")!),
  style: .standard)
```

This convenience method will generate the `setContent` and `makeView` closures for you.

To construct an `ItemModel` without conforming to `EpoxyableView` looks like this:
```swift
let model = ItemModel<ImageRow>(
  dataID: DataID.imageRow,
  params: ImageRowStyle.standard,
  content: ImageRowContent(
    title: "Title text",
    subtitle: "Subtitle text",
    imageURL: URL(string: "...")!),
  makeView: { params in 
    ImageRow(style: params)
  },
  setContent: { context, content in 
    context.view.setContent(content)
  })
```

`ItemModels` are immutable, but you can use a chaining syntax to create new `ItemModels` with set properties just like you would with `SwiftUI` `Views`:

```swift
let item = ImageRow.itemModel(
  dataID: DataID.imageRow,
  content: .init(
    title: "Title text",
    subtitle: "Subtitle text",
    imageURL: URL(string: "...")!),
  style: .standard)
  .didSelect { context in 
    // Handle selection of this cell
  }
```
Here are a list of modifiers you can use and how they relate to `UICollectionView`:

| Modifier | Discussion |
| -------- | ---------- |
| `alternateStyleID` | Used to prevent cell reuse bugs when using the same View type with different initialized styles. This is discussed in more detail below. |
| `content` | Data that will be included in the `context` struct that is passed into most Epoxy callbacks. This is data you need to populate the content of your view. |
| `dataID` | A unique identifier for this model. This must be unique for each model in a given section. |
| `didChangeState` | A closure invoked when the cell's state changes. The closure is provided a `context` struct which contains `EpoxyCellState` which is one of `.normal`, `.highlighted`, or `.selected` |
| `didEndDisplaying` | A closure invoked when the cell containing this model's view stop being displayed |
| `isMovable` | Whether or not this item can be moved in the CollectionView. This property is associated with the `CollectionViewEpoxyReorderingDelegate` |
| `makeView` | A closure invoked to build a view for this model when needed. This view will be reused. |
| `selectionStyle` | The style of selection for cells in the `UICollectionView`. Options are `.noBackground` and `.color(UIColor)` |
| `setBehaviors` | A closure invoked when the cell needs behaviors reset. This is discussed in further detail below. |
| `setContent` | Closure called to set the content on the view. This is called whenever the `UICollectionView` asks for a cell to render. |
| `willDisplay` | A closure invoked when the cell containing this model's view will be displayed. |

### `CollectionViewController`
`CollectionViewController` can be used as-is by passing in a set of sections, or you can subclass it and set the sections yourself. Here's an example of a subclass:

```swift
final class FeatureViewController: CollectionViewController {

  init() {
    super.init(layout: UICollectionViewCompositionalLayout.list())
    setSections(sections, animated: false)
  }

  var sections: [SectionModel] {
    [
      SectionModel(items: items)
    ]
  }

  private enum DataIDs {
    case title
  }

  private var items: [ItemModeling] {
    [
      ItemModel<UILabel, String>(
        dataID: DataIDs.title,
        content: "This is my title",
        configureView: { context in
          // context contains data coming from Epoxy to populate the content of your view
          context.view.text = context.content
        })
    ]
  }

}
```

I could have created the same `ViewController` by initializing a `CollectionViewController` with the sections I want to render:

```swift
let viewController = CollectionViewController(
  layout: UICollectionViewCompositionalLayout.list(), 
  sections: sections)
```

### `CollectionView`

You can also use `CollectionView` by itself without using `CollectionViewController`. The `CollectionView` class is a subclass of `UICollectionView`, but must be configured using `SectionModels` instead of using a delegate and data source. All you need to do is set up the `CollectionView` with a layout, add it to the view hierarchy, and call `setSections(_ sections: [SectionModel], animated: Bool)` to have Epoxy render your content. Here's an example implementation:

```swift
final class CustomCollectionViewController: UIViewController {

  override func viewDidLoad() {
    super.viewDidLoad()
    view.addSubview(collectionView)
    NSLayoutConstraint.activate([
      collectionView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
      collectionView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
      collectionView.topAnchor.constraint(equalTo: view.topAnchor),
      collectionView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
    ])
    updateSections(animated: false)
  }

  // MARK: Private

  // set up whatever UICollectionViewLayout you want
  private lazy var collectionView = CollectionView(layout: ...)

  private func updateSections(animated: Bool) {
    collectionView.setSections(sections, animated: animated)
  }

  private var sections: [SectionModel] {
    [
      // set up items just as before
      SectionModel(items: ...)
    ]
  }

}
```

### 

### `UICollectionViewFlowLayout`
You can use `CollectionView` and `CollectionViewController` with a standard `UICollectionViewFlowLayout` while leveraging `Epoxy`'s declarative API. There are extensions to `ItemModeling` and `SectionModel` that provide a chain-able syntax for all of the `UICollectionViewDelegateFlowLayout` methods. You can find a working example of this in the Example app under "Flow Layout demo".

`ItemModeling` supports setting an item size like this:
```swift
Row.itemModel(
  dataID: DataIDs.row,
  content: .init(title: "My Row"),
  style: .small)
  .flowLayoutItemSize(.init(width: 250, height: 120))
```
As long as you initialize the `CollectionView` or `CollectionViewController` with a `UICollectionViewFlowLayout` these values will automatically be used for the size of the item.

`SectionModel` also has support for item size, and it applies that item size to every item in that section. `SectionModel` has support for the rest of the normal delegate callbacks as well:

```swift
SectionModel(items: [...])
  .flowLayoutSectionInset(.init(top: 0, left: 24, bottom: 0, right: 24))
  .flowLayoutMinimumLineSpacing(8)
  .flowLayoutMinimumInteritemSpacing(8)
  .flowLayoutHeaderReferenceSize(.init(width: 0, height: 50))
  .flowLayoutFooterReferenceSize(.init(width: 0, height: 50))
```