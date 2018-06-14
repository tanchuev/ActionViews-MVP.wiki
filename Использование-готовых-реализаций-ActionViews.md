## Использование
Все готовые реализации ActionViews вы можете посмотреть [тут](https://github.com/tanchuev/ActionViews-MVP/tree/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/widget).  
Ниже приводятся инструкции по использованию готовых реализаций ActionViews

### ProgressBar
* **Код:** [widget.ProgressBar](https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/widget/ProgressBar.kt)  
* **Родитель:** [view.TopLoadingView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#toploadingview) и [android.widget.ProgressBar](https://developer.android.com/reference/android/widget/ProgressBar)  
* **Как выглядит:** Также, как и [android.widget.ProgressBar](https://developer.android.com/reference/android/widget/ProgressBar)  
* **Добавление в layout:**
```xml
<com.tanchuev.actionviews.mvp.widget.ProgressBar
        android:id="@+id/loadingView"
        style="?android:attr/progressBarStyleHorizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:indeterminate="true"
        android:visibility="gone"
        app:progressColor="@color/black"
        tools:visibility="visible" />
```
* **Атрибуты View:**
  * Установить цвет progress bar - `app:progressColor="@color/black"`

### SwipeRefreshLayout
* **Код:** [widget.SwipeRefreshLayout](https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/widget/SwipeRefreshLayout.kt)  
* **Родитель:** [view.LoadingView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#loadingview) и [android.support.v4.widget.SwipeRefreshLayout](https://developer.android.com/reference/android/support/v4/widget/SwipeRefreshLayout)   
* **Как выглядит:** Также, как и [android.support.v4.widget.SwipeRefreshLayout](https://developer.android.com/reference/android/support/v4/widget/SwipeRefreshLayout)  
* **Добавление в layout:**  
* **Особенности:**
  * Обязан содержать внутри себя другие ActionViews:
```xml
<com.tanchuev.actionviews.mvp.widget.SwipeRefreshLayout
        android:id="@+id/loadingView"
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        <!--few ActionViews which you need-->

        <SomeContentView android:id="@+id/contentView">
                <!--your views for show data-->
        </SomeContentView>
</com.tanchuev.actionviews.viewmodel.widget.SwipeRefreshLayout>
```

### NoInternetView
* **Код:** [widget.NoInternetView](https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/widget/NoInternetView.kt)  
* **Родитель:** [view.NoInternetView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#nointernetview)  
* **Как выглядит:**  
![NoInternetView](https://raw.githubusercontent.com/tanchuev/ActionViews-MVP/master/images/no_internet.png)  
* **Добавление в layout:**
```xml
<com.tanchuev.actionviews.mvp.widget.NoInternetView
    android:id="@+id/noInternetView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_gravity="center"
    android:background="@color/white"
    android:gravity="center"
    android:visibility="gone"
    app:buttonText="@string/tryAgain"
    app:icon="@drawable/ic_no_internet"
    app:text="@string/errorNoInternet" />
```
* **Атрибуты View:**
  * Установить текст для кнопки - `app:buttonText="@string/yourButtonText"`
  * Установить иконку - `app:icon="@drawable/ic_no_internet"`
  * Установить текст - `app:text="@string/errorNoInternet"`  
* **Особенности:**
  * setButtonClickListener - можно установить действие по нажатию на кнопку:  
`noInternetActionView!!.setButtonClickListener(View.OnClickListener { /*your code*/ })`

### EmptyContentView
* **Код:** [widget.EmptyContentView](https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/widget/EmptyContentView.kt)  
* **Родитель:** [view.EmptyContentView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#emptycontentview)  
* **Как выглядит:**  
![EmptyContentView](https://raw.githubusercontent.com/tanchuev/ActionViews-MVP/master/images/empty_content.png)  
* **Добавление в layout:**
```xml
<com.tanchuev.actionviews.mvp.widget.EmptyContentView
    android:id="@+id/emptyContentView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_gravity="center"
    android:gravity="center"
    android:visibility="gone"
    app:buttonText="@string/tryAgain"
    app:icon="@drawable/ic_empty_content"
    app:text="@string/errorEmptyContent" />
```
* **Атрибуты View:**
  * Установить текст для кнопки - `app:buttonText="@string/yourButtonText"`
  * Установить иконку - `app:icon="@drawable/ic_no_internet"`
  * Установить текст - `app:text="@string/errorNoInternet"`  
* **Особенности:**
  * setButtonClickListener - можно установить действие по нажатию на кнопку:  
`emptyContentActionView!!.setButtonClickListener(View.OnClickListener { /*your code*/ })`

### SimplePlaceholderView
* **Описание:** Аналог и родитель EmptyContentView и NoInternetView.  
* **Код:** [widget.SimplePlaceholderView](https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/widget/SimplePlaceholderView.kt)  

### ToastView
* **Код:** [widget.ToastView](https://github.com/tanchuev/ActionViews-MVP/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/mvp/widget/ToastView.kt)  
* **Родитель:** [view.ErrorView](%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-ActionViews#errorview)  
* **Как выглядит:**  
![ToastView](https://raw.githubusercontent.com/tanchuev/ActionViews-MVP/master/images/toast.png)    
* **Добавление в layout:** не требуется  
* **Особенности:**
  * При использовании ActionsActivity/ActionsFragment является реализацией view.ErrorView по умолчанию  

## Создание своей реализации ActionView
[Создание CustomActionView](https://github.com/tanchuev/ActionViews-MVP/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-CustomActionView)