## EpoxyCollectionView

There are two main classes you will interact with when using `EpoxyCollectionView`: `CollectionView` and `EpoxyCollectionViewController`. The former is a `UICollectionView` subclass that acts as the main entry point to using Epoxy, while the latter is a `UIViewController` that can be subclassed and used to easily spin up a new Epoxy-backed screen. We'll start by taking a look at `EpoxyCollectionViewController`.

### `EpoxyCollectionViewController`
`EpoxyCollectionViewController` follows a similar convention to `UICollectionViewController` in that you are expected to subclass it and override a few methods to populate your `CollectionView` content. Here's a simple example:

```swift
final class FeatureViewController: EpoxyCollectionViewController {

  // override this method and return an array of populated `SectionModels` which will be used
  // to render the content of your ViewController
  override func epoxySections() -> [SectionModel] {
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