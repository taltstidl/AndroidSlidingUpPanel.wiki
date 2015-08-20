## Overview
The `ViewPager` component is commonly used for switching between different pages with scrollable views in a `SlidingUpPanelLayout`. The new version of the `SlidingUpPanelLayout` has finally brought support for the usage of scrollable views inside the panel with proper transfer of the touch events. When using the `ViewPager` though you'll have to miss out on this at first glance because it requires the `View` id of the scrollable view which you can not refer to when using a `ViewPager` (which creates fragments/views at runtime). Here's a short tutorial on how you can take advantage of the new scrollable view support nonetheless.

## XML Setup
Make sure that **every** layout that gets inflated into a fragment has the proper ids set for the `dragView` and `scrollableView`. Those ids will later be used to retrieve the currently needed instances for usage inside the `SlidingUpPanelLayout`. A common `fragment_???.xml` layout file might thus look like this:
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/dragView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#ffffff"
    android:clickable="true"
    android:focusable="false"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="68dp">
        <!-- Header content here-->
    </LinearLayout>

    <ScrollableViewClass
        android:id="@+id/scrollableView"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />
</LinearLayout>
```
Note that the `ScrollableViewClass` can be one of either `ListView`, `ScrollView` or `android.support.v7.widget.RecyclerView` and needs its' id set to `@+id/scrollableView` regardless of the specific class you use (or any other id you can come up with, the important thing is that the id stays the same across multiple fragment layouts). The id of the drag view also needs to be set to `@+id/dragView`.

## Java Setup
Then the only thing left to do is to update the dragView and scrollableView when switching the pages via `setDragView(View view)` and `setScrollableView(View view)`. This will be done in the `PagerAdapter`:
```java
private class ScrollablePagerAdapter extends FragmentStatePagerAdapter {
    private SlidingUpPanelLayout mSlidingUpPanelLayout;

    public ScrollablePagerAdapter(FragmentManager fm, SlidingUpPanelLayout supl) {
        super(fm);
        mSlidingUpPanelLayout = supl;
    }

    // This gets called whenever a new primary item (the currently visible fragment) is displayed
    @Override
    public void setPrimaryItem(ViewGroup container, int position, Object item) {
        super.setPrimaryItem(container, position, item);
        if (item instanceof Fragment) {
            View primaryView = ((Fragment) item).getView();
            if (primaryView != null) {
                // Set new scrollableView and dragView
                mSlidingUpPanelLayout.setScrollableView(primaryView.findViewById(R.id.scrollableView));
                mSlidingUpPanelLayout.setDragView(primaryView.findViewById(R.id.dragView));
            }
        }
    }

    @Override
    public Fragment getItem(int position) { ... }

    @Override
    public int getCount() { ... }
}
```
So, what specifically needs to be changed? First off you'll have to make sure to pass you `SlidingUpPanelLayout` to your `PagerAdapter` subclass, so the adapter can update the views when necessary. Second you'll have to override the `setPrimaryItem(ViewGroup container, int position, Object item)` method of your `PagerAdapter`. The first thing to do here is call `super`. After that you should do some sanity checks: make sure that the `Object` passed to this method is really a `Fragment` and that it actually has a `View`. If everything fits we can then set the scrollableView and the dragView to those of the current primary item (aka the one currently visible to the user; all others won't really matter because they won't get any touch events). Now the `SlidingUpPanelLayout` has the proper view instances and can thus tranfer the touch events back and forth enabling the smooth scroll experience.

## Notes
* Switching between pages isn't as easy anymore when enabling the scrollableView support. Often the horizontal swipes will be canceled and the `SlidingUpPanelLayout` will take over. (See [Issue #518](https://github.com/umano/AndroidSlidingUpPanel/issues/518))
* You can find the full demo in the [viewpager-demo](https://github.com/TR4Android/AndroidSlidingUpPanel/tree/viewpager-demo) of this repository.