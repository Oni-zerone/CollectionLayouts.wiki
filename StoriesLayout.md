![StoriesLayout](http://studiout.it/github/StoriesLayout.png)

### Installation
* Via cocoapods:  
```ruby
pod 'StoriesLayout'
```

### Usage
This is a simple layout, just initialize your `UICollectionView` with the layout:
```swift
let collectionView = UICollectionView(frame: frame, 
                                      collectionViewLayout: StoriesCollectionViewLayout())
```
or set it in your xib:

![StoriesLayout - xib configuration](http://studiout.it/github/StoriesLayout-xib.png)

Once done that, subclass your cells from `StoriesCollectionViewCell`:
```swift
class MyStoriesCollectionViewCell: StoriesCollectionViewCell { }
```
And you are good to go, enjoy StoriesLayout!