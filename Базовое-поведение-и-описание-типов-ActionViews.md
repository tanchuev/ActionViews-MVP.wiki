## Содержание
* [Типы ActionViews](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#%D0%A2%D0%B8%D0%BF%D1%8B-actionviews)
* [Базовое поведение ActionViews](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-actionviews)
* [ContentView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#contentview)
* [LoadingView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#loadingview)
* [TopLoadingView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#toploadingview)
* [NoInternetView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#nointernetview)
* [EmptyContentView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#emptycontentview)
* [ErrorView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#errorview)
* [Реализации ActionViews](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#%D0%A0%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8-actionviews)

## Типы ActionViews
Все типы ActionViews находятся [тут](https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/view/).

## Базовое поведение ActionViews
**Базовое поведение** или **Стандартное поведение** - это логики скрытия и показа ActionView в строго заданные моменты.
Реализацию логик скрытия и показа ActionViews можно посмотреть тут:  
[ActionViewsExtensions](https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/utils/ActionViewsExtensions.kt)

## ContentView
* **Строго заданный id:** `contentView`  
* **Описание:** ContentView - условное обозначение любой [android.view.View](https://developer.android.com/reference/android/view/View), в которой отображаются данные. Это может быть:
  * `RecyclerView`
  * `LinearLayout` 
  * `FrameLayout`
  * `TextView`
  * `ImageView`
  * или любая другая View.
* **Отображается когда:** Ответственность за показ и скрытие ContentView лежит на других ActionViews  
* **Скрывается когда:** Ответственность за показ и скрытие ContentView лежит на других ActionViews  
* **Особенности ContentView:** 
  * ContentView и другие ActionViews, с которыми взаимодействует ContentView, должны находиться на одном и том же уровне:
```xml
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
        <!-- some views for show data -->
    </ScrollView>

    <!-- also you can add some views outside ContentView -->
</FrameLayout>
```
Исключение составляет [SwipeRefreshLayout].
  * ContentView может содержать внутри себя другие ActionViews только в том случае, если она с ними не взаимодействует. Но при этом с этими ActionViews должна взаимодействовать какая-то другая ContentView. Подробнее об этом [тут](ссылка на гайд с описанием того, как использовать несколько разных ActionViews одинакового типа на одном экране).

## LoadingView
* **Строго заданный id:** `loadingView`  
* **Код:** [LoadingView]   
* **Описание:** Используется для отображения загрузки, при этом видимость ContentView не будет изменена
* **Отображается когда:** Rx-поток начал свою работу  
* **Скрывается когда:** Rx-поток завершил свою работу  
* **Когда LoadingView отображается, то происходит следующее:**  
```kotlin 
when (this) {
    is SwipeRefreshLayout -> {
        setVisibility(View.VISIBLE, this)
        view.post {
            this.isRefreshing = true
        }
    }
    is TopLoadingView -> {
        setVisibility(View.GONE, contentView)
        setVisibility(View.VISIBLE, view)
    }
    else -> {
        setVisibility(View.VISIBLE, view)
    }
}
```
* **Когда LoadingView скрывается, то происходит следующее:**
```kotlin 
when (this) {
    null -> throw NullPointerException("LoadingView is null")
    is SwipeRefreshLayout -> this.post {
        this.isRefreshing = false
    }
    is TopLoadingView -> {
        setVisibility(View.VISIBLE, contentView)
        setVisibility(View.GONE, view)
    }
    else -> {
        setVisibility(View.GONE, view)
    }
}
```
* **Готовые реализации:**
  * [SwipeRefreshLayout]

## TopLoadingView
* **Строго заданный id:** `loadingView`  
* **Код:** [TopLoadingView]  
* **Описание:** Является наследником [LoadingView]. Используется для отображения загрузки, в том случае, когда нужно при показе TopLoadingView скрывать ContentView, а при скрытии TopLoadingView показывать ContentView   
* **Готовые реализации:**
  * [ProgressBar]

## NoInternetView
* **Строго заданный id:** `noInternetView`  
* **Код:** [NoInternetView]  
* **Описание:** Используется для отображения отсутствия соединения с сетью  
* **Отображается когда:** Произошла одна из следующих ошибок:  
`UnknownHostException::class, SocketTimeoutException::class, ConnectException::class`  
* **Скрывается когда:** Rx-поток начал свою работу  
* **Когда NoInternetView отображается, то происходит следующее:**  
```kotlin 
if (contentView !is SwipeRefreshLayout) {
    setVisibility(View.GONE, contentView)
}
setVisibility(View.VISIBLE, this as View)
```
* **Когда NoInternetView скрывается, то происходит следующее:**
```kotlin 
setVisibility(View.VISIBLE, contentView)
setVisibility(View.GONE, this as View)
```
* **Особенности NoInternetView:**
  * Можно установить ButtonClickListener:  
`fun setButtonClickListener(onClickListener: View.OnClickListener)`  
* **Готовые реализации:**
  * [NoInternetView](https://github.com/tanchuev/ActionViews-MVP/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#nointernetview)

## EmptyContentView
* **Строго заданный id:** `emptyContentView`  
* **Код:** [EmptyContentView]  
* **Описание:** Используется для отображения отсутствия данных  
* **Отображается когда:** Произошла ошибка: `NoSuchElementException::class` и когда в потоке был пустой объект или пустой List/Map  
* **Скрывается когда:** Rx-поток начал свою работу  
* **Когда EmptyContentView отображается, то происходит следующее:**  
```kotlin 
if (contentView !is SwipeRefreshLayout) {
    setVisibility(View.GONE, contentView)
}
setVisibility(View.VISIBLE, view)
```
* **Когда EmptyContentView скрывается, то происходит следующее:**
```kotlin 
setVisibility(View.GONE, view)
setVisibility(View.VISIBLE, contentView)
```
* **Особенности EmptyContentView:**  
  * Можно установить ButtonClickListener:  
`fun setButtonClickListener(onClickListener: View.OnClickListener)`
  * При использовании EmptyContentView в вашей реализации ViewModel нужно **обязательно** устанавливать значение в параметр isContentEmpty, чтобы EmptyContentView отображалась корректно:  
`isContentEmpty.postValue(data.value!!.isEmpty())` или `isContentEmpty.value = data.value!!.isEmpty()`  
* **Готовые реализации**:  
  * [EmptyContentView](https://github.com/tanchuev/ActionViews-MVP/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#emptycontentview)

## ErrorView
* **Строго заданный id:** отсутствует, так как ErrorView не добавляется в layout  
* **Код:** [ErrorView]  
* **Описание:** Используется для отображения ошибок, которые не были отображены в NoInternetView или EmptyContentView. Если в NoInternetView или EmptyContentView была отображена ошибка, то в ErrorView она отображена не будет.  
* **Отображается когда:** Произошла любая ошибка, которая не была отображена в NoInternetView или EmptyContentView. Если в NoInternetView или EmptyContentView была отображена ошибка, то в ErrorView она отображена не будет.  
* **Скрывается когда:** Никогда. Ответственность за скрытие ErrorView на себя берет реализация ErrorView.  
* **Когда ErrorView отображается, то вызывается метод:**  
`fun showError(error: Throwable)` или реализация метода `fun showError(@StringRes errorMessageId: Int)` или реализация метода `fun showError(errorMessage: String)`  
* **Когда ErrorView скрывается, то происходит следующее:** Ничего. Ответственность за скрытие ErrorView на себя берет реализация ErrorView.
* **Готовые реализации:**
  * [ToastView](https://github.com/tanchuev/ActionViews-MVP/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#toastview)

## Реализации ActionViews
* [Использование готовых реализаций ActionViews](%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews) 
* [Создание своей реализации ActionView](https://github.com/tanchuev/ActionViews-MVP/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-CustomActionView)

[SwipeRefreshLayout]: <https://github.com/tanchuev/ActionViews-MVP/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#swiperefreshlayout>

[ProgressBar]: <https://github.com/tanchuev/ActionViews-MVP/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#progressbar>

[LoadingView]: <https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/view/LoadingView.kt>

[TopLoadingView]: <https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/view/TopLoadingView.kt>

[NoInternetView]: <https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/view/NoInternetView.kt>

[EmptyContentView]: <https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/view/EmptyContentView.kt>

[ErrorView]: <https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/view/ErrorView.kt>