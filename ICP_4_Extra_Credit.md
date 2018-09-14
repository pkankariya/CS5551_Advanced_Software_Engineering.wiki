# Android Concepts

### Layouts in Android:
_**Linear Layout:**_
Linear layout is the most simple layout design used in android development. Using this layout all the elements are displayed in a linear fashion. Thus, all the child elements shall be displayed based on the orientation of its parent element. There are two types – Vertical and Horizontal.
The main attributes of linear layout are as follows.
* Orientation
* Gravity
* Layout_Weight
* weightSum

_**Framed Layout:**_
Frame layout is a simple layout to organize view controls. It helps to block areas/sections on the screen. It is generally used to hold child views to deal with the issues of overlapping when the content is displayed on the screen.
The main attributes of the framed layout are as follows.
* android:id
* android:foreground
* android:foregroundGravity
* android:visibility
* android:measureAllChildren

_**Relative Layout:**_
It is a flexible layout within android used for custom layout designing. It provides flexibility of position the elements and components per the relative’s positioning. It is the most frequently used layout along with linear layout.
The main attributes of the relative layout are as follows.
* above
* alignBottom
* alignLeft
* alignRight
* alignStart
* alignTop
* alignParentBottom
* alignParentEnd
* alignParentLeft
* alignParentRight
* alignParentStart
* alignParentTop
* centerInParent
* centerHorizontal
* centerVertical

_**Constraint Layout:**_
This layout is like the relative layout as the views are laid out based on the relationship between the child elements in accordance with their parent’s layout. It is however more flexible and works much better with Layout Editor of Android Studio.

### INTENT:
An intent, in simple terms, is intention to do an action. It is an abstract description of an operation to be performed. It is the message passed between the components such as activities, content providers, broadcast receivers and services.

_**Implicit Intent:**_
Implicit intent does not specify the components but provides information of the available components provided by the system that needs to be invoked.

_**Explicit Intent:**_
Explicit intent specifies the component, thus identifying the external class to be invoked.

### Android App and main() Method:
In Android application, there is no specific main() function to begin processing. The reason is the trigger of an application can begin from any of the following sources.
* User directly accessing the application
* User accessing one application leading to the access of another application
* Access of one application requiring the access to another application

Thus, the launch of an activity is more appropriate in beginning of an android application process. This triggers the launcher that starts the execution of the application from its onCreate function.

### References:
* https://abhiandroid.com/ui/linear-layout
* https://abhiandroid.com/ui/framelayout
* https://abhiandroid.com/ui/relative-layout
* https://abhiandroid.com/ui/constraintlayout
* https://www.tutorialspoint.com/android/android_intents_filters.htm
* https://www.javatpoint.com/android-intent-tutorial
* https://stackoverflow.com/questions/9293329/where-is-main-in-android

