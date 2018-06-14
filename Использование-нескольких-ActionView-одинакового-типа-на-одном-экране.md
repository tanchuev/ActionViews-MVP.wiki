## Описание

Если у вас есть необходимость в использовании нескольких ActionView одинакового типа в одном layout, то вы можете передать ссылки на новые LoadingView и ContentView в ваш Presenter. Далее, нужно передать их в метод `.withActionsView`.

## Пример
Например, у нас в layout у нас есть 2 LoadingView и мы хотим отображать одну loadingView, когда загружаются данные, а другую, когда мы ставим лайк:  
* layout:
```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <include layout="@layout/w_simple_no_internet_view" />

    <include layout="@layout/w_simple_empty_view" />

    <tanchuev.actionviews.mvp.widget.ProgressBar
        android:id="@+id/loadingView"
        style="?android:attr/progressBarStyleHorizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:indeterminate="true"
        android:visibility="gone"
        app:progressColor="@color/black"
        tools:visibility="visible" />

    <ScrollView
        android:id="@+id/contentView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
        <!-- some views -->
    </ScrollView>

    <FrameLayout
        android:layout_width="match_parent"
        android:layout_height="40dp"
        android:layout_gravity="bottom"
        android:orientation="horizontal">

        <com.tanchuev.actionviews.mvp.widget.ProgressBar
            android:id="@+id/likeLoadingView"
            style="?android:attr/progressBarStyleHorizontal"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center" />

        <Button
            android:id="@+id/likeButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:text="@string/like" />
    </FrameLayout>
</FrameLayout>
```

* Presenter:
```kotlin
class DataPresenter constructor(view: DataView, val dataRepository: DataRepository) : BasePresenter(view) {

    fun getData() {
        dataRepository.getAll()
                .withActionViews(view)
                .execute({
                    view.setData(it)
                })
    }

    fun like(loadingView: LoadingView, contentView: View) {
        dataRepository.like()
                .withActionViews(
                        view,
                        loadingView = loadingView,
                        contentView = contentView)
                .execute({
                    view.setLikeState(it)
                })
    }
}
```

[Кастомное поведение](https://github.com/tanchuev/ActionViews-MVP/wiki/%D0%9A%D0%B0%D1%81%D1%82%D0%BE%D0%BC%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5) может быть использовано вместе с несколькими ActionView одинакового типа на одном экране